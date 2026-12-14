# **ð Observações**  

 nov. 24, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjExMjRUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?usp=drive_web&tab=t.vob41eiruyrc) 

  
  

### **Resumo**

Acessos e adoção da plataforma KTLO com alinhamentos estratégicos e definição de métricas  
  
**Acessos e Limpeza de Variáveis**  
Acesso de administrador concedido para gerenciar execuções. Variáveis obsoletas removidas da produção.  
  
**Adoção e Integração de Times**  
Migração de CI e CD concluída com sucesso. Times integrados à plataforma utilizando canais do Slack.  
  
**Decisão sobre Stack Tecnológica**  
Rejeitado estudo para múltiplas linguagens. Projeto continuará estritamente em TypeScript.

  
  

### **Decisões**

## **Alinhada**

  - **Separação estrutural entre Support Tooling e Core Components** Ficou acordado que os times de Support Tooling e Core Components seguirão caminhos independentes após o final do mês.

  

## **Arquivada**

  - **Rejeição de estudo de viabilidade multilíngue** O grupo determinou que a plataforma utilizará exclusivamente TypeScript, rejeitando e removendo o estudo de viabilidade para múltiplas linguagens.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Remover Variáveis: Remover duas variáveis de ambiente específicas no ambiente de produção.
  - \[Gabriel Mocelin\] Contatar Zagueta: Entrar em contato com o Zagueta para verificar o status e o interesse do time Risk Banking na adesão à plataforma.
  - \[Igor Oliveira\] Verificar Onboarding: Verificar o status do onboarding e dos testes do time de Loan Management na plataforma.
  - \[Gabriel Mocelin\] Comunicar Linguagem: Comunicar ao time de Data que a plataforma utiliza exclusivamente TypeScript e que não haverá suporte a múltiplas linguagens.
  - \[Gabriel Mocelin\] Gerar Dados: Criar uma tabela temporal com os dados estratificados de uso da plataforma por agente e tempo.
  - \[Igor Oliveira\] Alinhar Data: Organizar os alinhamentos e conversas com o time de Data para pacificar a relação e a necessidade de suporte na plataforma.
  - \[Gabriel Mocelin\] Organizar Backlog: Listar o backlog de tarefas e distribuí-lo no tempo, priorizando o que é necessário para a evolução da plataforma.

  
  

### **Detalhes**

**Acessos e Limpeza de Variáveis na Plataforma KTLO**: Gabriel Mocelin solicitou e obteve de Aurelio Saraiva acesso de administrador para gerenciar execuções travadas no GitHub Actions e verificações no projeto da plataforma KTLO ([00:00:04](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.reeubdzhobot)). Além disso, Gabriel Mocelin apontou a necessidade de remover variáveis obsoletas de aprovação (\`le\_approveil\` e listas de e-mails) em ambiente de produção, visto que o modelo atual utiliza canais privados no Slack para gerenciar aprovações de agentes ([00:01:31](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.2utnk9fv10vd)). Aurelio Saraiva concordou em excluir tais variáveis diretamente para evitar confusões operacionais na equipe ([00:02:30](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.nqx2aeazzqqf)).

-----

**Status de Adoção da Plataforma pelos Times**: Gabriel Mocelin informou que está finalizando a última atividade do épico da Fanzine e que concluiu a migração do CI/CD, enquanto os times de Core Components e Collections já convivem bem na plataforma com canais do Slack separados ([00:05:04](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.p0ostz5ylmm1)). O time Risk Banking será o próximo a integrar a ferramenta do zero, com acompanhamento de Gabriel Mocelin e articulação da troca de PMs entre Miram e Elisa junto a Zaguet e Vila ([00:06:01](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.scrbzsnw1qoj)).

-----

**Automação de Webhooks entre Jira e Slack**: Gabriel Mocelin propôs estabelecer um processo formal no Jira integrado a fluxos low-code via webhooks no Slack para disparar alertas automáticos de tickets por canal ([00:07:01](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.aw92kkgklejp)). Aurelio Saraiva questionou a viabilidade de utilizar um aplicativo do Slack para centralizar e automatizar essas configurações sem a necessidade de criar webhooks manuais para cada canal. Embora Gabriel Mocelin tenha defendido que o modelo atual funciona bem no momento, Aurelio Saraiva sugeriu investigar alternativas de simplificação futura, sem considerá-lo um bloqueio crítico ([00:09:28](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.akx3tb38dngs)).

-----

**Status do Collections e Onboarding do Loan Management**: Lucas Souza confirmou que o time de Collections está refinando os agentes e que os números de desempenho retornarão aos patamares normais até o final da semana ([00:11:14](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.9c3ntoh7ln4g)). Sobre o onboarding do Loan Management, Gabriel Mocelin destacou que o time abriu um PR e apontou três pontos de melhoria que já foram resolvidos, embora execuções em ambiente de homologação ainda não tenham sido monitoradas ([00:12:12](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.59152j4c7tf8)). Igor Oliveira assumiu a responsabilidade de contatar Renato para verificar o andamento da adoção por parte daquele time ([00:14:05](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.o5of8ukp58d7)).

-----

**Alinhamento e Conflito Técnico com o Time de Data**: Igor Oliveira relatou conversas com lideranças para alinhar a atuação da plataforma com o time de Data, reforçando que o objetivo principal é o suporte ao KTLO e que a ferramenta se adaptará às necessidades que surgirem ([00:15:06](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.prs08jkc9jwz)). Gabriel Mocelin relatou resistência anterior do time de Data em relação ao uso exclusivo de TypeScript e solicitações de suporte multilinguagem ([00:16:17](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.9bgpz7dhebkr)). Aurelio Saraiva rejeitou veementemente qualquer estudo de viabilidade para múltiplas linguagens, afirmando que o projeto continuará estritamente em TypeScript e que o time de Data deve se adequar ([00:17:39](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.c96n1puaxar)). Igor Oliveira participará como PM nos fóruns com o time de Data para pacificar o tema com suporte técnico ([00:18:48](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.h8ajvybcry9q)).

-----

**Métricas da Plataforma e Custos de Light LLM**: Igor Oliveira questionou a existência de indicadores de desempenho e dados históricos consolidados para mensurar o uso da plataforma ([00:22:01](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.lii9sifnkr6h)). Gabriel Mocelin apontou que o consumo e os custos do Light LLM por agente podem ser extraídos, embora ainda representem uma iniciativa inicial ([00:23:17](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.ql9xxwncqggi)). Igor Oliveira solicitou a Gabriel Mocelin uma tabela temporal com os dados estratificados de uso para avaliar a viabilidade de divulgação executiva, priorizando o status de migração dos times nesta etapa ([00:24:03](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.b74futwa504g)).

-----

**Separação entre Sport Tooling e Core Components**: Gabriel Mocelin levantou a questão sobre o momento em que o Sport Tooling assumirá 100% de autonomia em relação ao Core Components. Eduardo Maçan e Gabriel Mocelin alinharam que a separação definitiva ocorrerá até o final do mês, após a conclusão da migração dos agentes, momento em que os épicos restantes no quadro do Core Components serão redistribuídos para o Sport Tooling ([00:25:10](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.lxhheva5arx6)).

-----

**Instrumentação de Dados e Estratégia de Roadmap**: Aurelio Saraiva enfatizou a necessidade de instrumentar todos os eventos da aplicação — como usuário, tipo de ticket, lead time e status de resolução — enviando os dados para o Kafka para consumo posterior, evitando lacunas históricas de análise ([00:29:13](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.q3v9xyc9k0t0)). Gabriel Mocelin mencionou que o time de observabilidade demonstrou interesse em apoiar essa frente de instrumentação ([00:30:07](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.ezb0qgpknobf)). Por fim, Igor Oliveira solicitou a Gabriel Mocelin o envio do roadmap e da fila de tarefas atualizada no Asana, estabelecendo que a próxima reunião focará na revisão do backlog e na definição de um conjunto básico de métricas ([00:31:02](https://docs.google.com/document/d/1qnRs6sUL86z31onjkzzAVO5p4zB_MBGW4-DFZSFtLzE/edit?ouid=108913238464406425154#heading=h.bm7dsmwaam19)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8yqsvrHMCdSE6F6NISMfDxIYOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 24, 2026

## **KTLO Agent Platform - Transcrição**

### **00:00:04**

  

**Gabriel Mocelin:** Bom dia.

**Aurelio Saraiva:** Mene tudo ótimo.

**Gabriel Mocelin:** Tudo bom? Como é que você tá? Boa. Pessoal deve tá entrando aí. Eh, aproveitando aur eh, sua presença ilustre, eu tinha te mandado mais algumas coisas ali que eu não tenho acesso. Eu não sei se tem um caminho correto. Eh, teve alguns runs, teve um problema do no GitHub Actions esse tempo e alguns runs ficaram lá enfilerados. Eu tenho medo de que do nada ele comece a executar, então tem que ter que mandar um um remove ali, um GH delite, mas eu não tenho acesso. Eh, o um outro ponto que aí tem alguns checks que que depois que eu migrei ali pro pro CICD, pro Dev Experience, eh, tem algumas coisas que seria legal configurar. Eu não sei se tem um caminho correto também. Eh, se quebrar o Cai eh ali em teste ou lint alguma coisa,

**Aurelio Saraiva:** Uhum.

**Gabriel Mocelin:** ele tá deixando mor igual.

**Aurelio Saraiva:** Ah, tá. É o projeto de KTLO platform, né?

**Gabriel Mocelin:** Isso.

**Aurelio Saraiva:** Passa aí o teu o teu username do

  
  

### **00:01:31**

  

**Gabriel Mocelin:** Eh, Gabrielin, tudo junto?

**Aurelio Saraiva:** Ah, já já peguei aqui.

**Gabriel Mocelin:** Bom, eu tinha de mim, mas eu sumiu. Não sei se tu removeu, alguém removeu ou rota algum job, remove, sei lá. senão eu fazia

**Aurelio Saraiva:** Não faço ideia também. Talvez eu algum job meu de me removeu.

**Gabriel Mocelin:** boa.

**Aurelio Saraiva:** Ã

**Gabriel Mocelin:** E um último que eu também que eu não tenho acesso que é remover duas variáveis nucliditas em Prod.

**Aurelio Saraiva:** aqui. Pera aí. Tá. Te liberei o admin para você configurar ali. Tá.

**Gabriel Mocelin:** Beleza.

**Aurelio Saraiva:** Tá. Eh, tá. Fala de novo aí o que que é o que que as outras,

**Gabriel Mocelin:** Por último, é duas duas variáveis nucliditas para remover em prod. Eu não tenho acesso só para setar.

**Aurelio Saraiva:** mas eh tá tendo problema.

**Gabriel Mocelin:** Não,

**Aurelio Saraiva:** Ah,

**Gabriel Mocelin:** não é maisaria para não confundir o pessoal,

**Aurelio Saraiva:** então deixa lá então. Deixa lá. Ninguém ninguém deleta.

**Gabriel Mocelin:** mas é é porque são variáveis, eu eu julgo que elas são importantes que a gente remova, tá?

  
  

### **00:02:30**

  

**Gabriel Mocelin:** Porque é como funciona as aprovações do dos agentes ali de Cataló. Antes tinha um channel allow e um e um uma lista de de e-mails que podem aprovar as coisas.

**Aurelio Saraiva:** Aham.

**Gabriel Mocelin:** E daí agora eu mudei. Agora essas variáveis não funcionam, não precisam mais existir, porque agora cada squad tem um canal e quem tá no canal é quem eh pode aprovar. Aí são canais privados,

**Aurelio Saraiva:** Uhum.

**Gabriel Mocelin:** né?

**Aurelio Saraiva:** Tá.

**Gabriel Mocelin:** E daí eu acho que essas essas duas variáveis em específico elas como mais confundem do que qualquer

**Aurelio Saraiva:** Tá.

**Gabriel Mocelin:** outra coisa.

**Aurelio Saraiva:** Não beleza. Eu vou deletar elas aqui já.

**Gabriel Mocelin:** Boa. É perfumaria completamente perfumaria. Mas assim, eh, eu só achei importante mesmo

**Aurelio Saraiva:** Não, já vou fazer isso já. Eh,

**Gabriel Mocelin:** text um comando ali.

**Aurelio Saraiva:** é essas duas aqui, né? É o le approveil.

**Gabriel Mocelin:** Isso. Tá. A última mensagem que eu te mandei ali, tem o comando para já deletar as duas.

  
  

### **00:03:33**

  

**Gabriel Mocelin:** Você te acelera aí.

**Aurelio Saraiva:** Ah, tá beleza. Delear aqui.

**Gabriel Mocelin:** E antes ia ser ia ser uma m\*\*\*\* se eu não mudasse isso, porque essa prove e-mails ali era e-mail ponto e vírgula. E-mail ponto e vírgula. Daí eu acho que colocar no e-mail de todo mundo é f\*\*\*, né? E daí e também ia ser um um problema porque em pró o pessoal não sabe qual que é o valor da variável para sobrescrever, né? Então,

**Aurelio Saraiva:** Mhm.

**Gabriel Mocelin:** ia sobreescrever e colocar só os o próprio e-mail do time e ia c\*\*\*\* o resto.

**Igor Oliveira:** Tentão. Bom dia. Tudo bem com vocês?

**Gabriel Mocelin:** Tudo tranquilo.

**Lucas Souza:** E aí, beleza?

**Igor Oliveira:** Beleza. Tem mais alguém para entrar? Eu não vi o invite hoje.

**Lucas Souza:** O Mateus aceitou o Maçã também, Вот

**Igor Oliveira:** Ah, mas vamos a gente aí, quem sabe eles entram. Eh, da minha parte, turma, eh, status, tá? Queria fazer o acompanhamento mesmo. A gente tinha combinado, acho de ver o backlog de feature só para dar uma discutida, se fosse possível, mas eu queria primeiro fazer um recap aí de onde a gente tá, que que tá pensando, o que que não tá, depois a gente entra.

  
  

### **00:05:04**

  

**Igor Oliveira:** Tem alguém que tem algum ponto aí para trazer?

**Gabriel Mocelin:** Não,

**Claude (Creditas Data & Platform):** Yeah.

**Igor Oliveira:** Bom,

**Lucas Souza:** M. M.

**Gabriel Mocelin:** não, exatamente. É, eu acho que trazendo um um um status, a gente tá com uma tem uma atividade só para fechar o época que da Fazino, tá? Eu devo fechar ali hoje, é a próxima tarefa. Eh, anterior a isso, eu tava trabalhando na parte mais estrutural do do do projeto, né? Eh, então tava migrando ali o CICD e tudo mais. Eh, tava trocando uma ideia agora com Aurélio em relação a isso. Eh, e também habilitando os demais times, eh, para que eles comecem a aderir à plataforma, né? Eu acho que o principal e que liberou ali Loan, que também já abriu o PR e tudo mais, foi a questão dos canais do Slack. Acho que agora tá tá tá separado e tá tá tá funcional. Eu te deixei nos dois canais ali, Igor.

**Igor Oliveira:** Pode pôr.

**Gabriel Mocelin:** Você você tinha você tinha pedido ali para dar uma olhada,

  
  

### **00:06:01**

  

**Igor Oliveira:** Tô doando.

**Gabriel Mocelin:** mas o os times de components e de collection já estão conseguindo conviver bem ali. Em breve deve entrar entrar os cards de LAN. Eu não vi eles fazendo nenhum teste, mas também não sei o quanto eles estão investindo ali em relação a isso, né? E aí Risk Banking acho que deve deve entrar, então não sei como é que tá. Eles estavam bem interessados. Tom

**Igor Oliveira:** Eu falei com a Miram ontem, eh, que a nossa PM é tá em troca dela pra Elisa, mas ela tem bastante ingerência ali ainda. Ela vai dar uma cutucada lá no Zagueta e no Vila, porque acho que o Zagueto tava de férias, então e a gente tem que ver como é que ficou. Talvez tenha dado uma paradinha, mas aí eles vão me passar, tá? Aí eu repasso para vocês

**Gabriel Mocelin:** boa. Eu posso. O Zaget também tinha me chamado esses esses tempos ali antes de estar entar de férias. Eu vou vou dar um ping nele ali, falar que já dá para eles começarem assim, só para estimular ali o uso da plataforma.

  
  

### **00:07:01**

  

**Gabriel Mocelin:** De qualquer forma,

**Igor Oliveira:** He.

**Gabriel Mocelin:** eu eu acho que um ponto interessante aqui é que pegando alguém que não tenha um time que não tenha muito contexto da plataforma, então collections e nem core components entram nessa, Risk Banking vai ser o primeiro time que vai nascer do zero, vai criar um contexto separado e tudo mais ali. E e tá distante ali. Até long é similar, mas é um squad. Então acho que Risk Bank vai passar por todo o processo de criar um canal no Slack, de de absolutamente do zero assim a aderir a plataforma. Eu acho que vai ser uma experiência legal assim pra gente colher.

**Igor Oliveira:** Так,

**Gabriel Mocelin:** Então eu vou tentar tá bem próximo deles ali e auxiliar no que for no que for necessário, mas a priori eles devem conseguir isso eh de uma maneira tranquila assim.

**Igor Oliveira:** да.

**Gabriel Mocelin:** Aqui tem algo que eu queria trazer que é processos, né? Talvez a gente tenha que criar um processo de ter um formulário ali no no Gira para que a gente crie fique, não sei se vocês acham que é o melhor caminho, Sport Tun fique eh a cargo de criar as as os disparos automáticos ali dentro do Gira, dado que eu tenho acesso e tudo e o time também tem acesso a criar automações, os fluxos ali do do Slack também para receber esse web hook e também a criação do canal no

  
  

### **00:08:15**

  

**Eduardo Maçan:** Yeah.

**Gabriel Mocelin:** Slack, né? adicionar no criar o canal no slack, adicionar a pessoa inicial, depois o pessoal se vira adicionandoos demais, né? Mas eu acho que essa parte ainda vai, a gente tem que ter um processinho um pouquinho burocrático ali, eh, que vai depender do dos demais

**Aurelio Saraiva:** Selen, uma dúvida. Nessa parte que você comentou, os web hook ali, eh, a gente tá configurando o web hook para cada canal que a gente precisa configurar.

**Gabriel Mocelin:** precisa. Eh, eu vou exemplificar aqui, vou mostrar, tá? Aurélio, eu acho que isso vai ficar mais palpável para você. Eh, a gente tem esse esse cara aqui, eh, que vai disparando automaticamente, né, eh, aqui no canal no canal. E ele é oriundo de um de um web hook que é disparado do giro. Então, dentro do slack eu tenho eh fluxos de trabalho que

**Igor Oliveira:** Так.

**Gabriel Mocelin:** habilitam um web hook aqui. Aí esse web hook é chamado lá pelo Gira. Então o Gira tem um mecanismo de eh quando o ticket for criado e for do contexto XPTO, seja core components, collection, seja lá qual for, ele dispara o web picar.

  
  

### **00:09:28**

  

**Gabriel Mocelin:** E eu preciso ter um para cada canal.

**Aurelio Saraiva:** Tá, mas a gente não consegue usar um um Slack cap e ter isso configurado automático?

**Gabriel Mocelin:** Como você disse, como seria o gatilho então que ele verificasse sempre que um card novo chegasse ali dentro.

**Aurelio Saraiva:** Não, não sei. Slack app para não precisar de um, porque assim, eu imagino que esse web hook aí é aquela configuração do Gehub do Slack App, né? Ou seja, eu eu gero um eu gero um link de web hook para cada canal.

**Gabriel Mocelin:** Não, não, não é exatamente, é só um fluxo de trabalho do Slack, sabe? É tipo um low code aqui do do do Slack. Mas eu posso pensar alternativas para melhorar isso, tá? Eh, é algo que eu só reproduzi,

**Aurelio Saraiva:** Да.

**Gabriel Mocelin:** foi algo que eu não investi tanto tempo, que eu só reproduzi como Collection estava fazendo. Eh,

**Aurelio Saraiva:** Ага.

**Gabriel Mocelin:** por enquanto tá funcionando. Eh, eu acho que dois tá tranquilo assim, três talvez seja OK também, mas talvez lá na frente isso fique um pouco caótico.

  
  

### **00:10:26**

  

**Gabriel Mocelin:** E isso aqui não sei, eu acredito que não fica no meio do nome, tá? Mas ele deve ficar em

**Aurelio Saraiva:** Ah, entendi. Não, não. Beleza. Mas eu acho que vale depois ver para não precisar dessas configurações. Ser um negócio mais automático, tá?

**Gabriel Mocelin:** Sim.

**Aurelio Saraiva:** Eh, até porque, tá, eh, a gente, por exemplo, dá para dar uma olhada ali no, no Git Hub Act que a gente criou de pros workflow, tá rodando. Então assim, basicamente a pessoa só coloca o nome do canal, né? E o próprio workflow já tem todas as credenciais para publicar em qualquer canal, né?

**Gabriel Mocelin:** Isso sim,

**Aurelio Saraiva:** Eh,

**Gabriel Mocelin:** eu só não sei como que o Gira, como que ele faria para mandar mensagem automaticamente ali que algum que o agente tem que ser acionado, sabe? Quando um ticket for criado,

**Aurelio Saraiva:** é, não sei.

**Gabriel Mocelin:** esse para mim é o ponto.

**Aurelio Saraiva:** Acho que vale vale uma investigação depois para ver como é que a gente simplifica isso aí. Mas eu acho que não é crítico, tá?

  
  

### **00:11:14**

  

**Aurelio Saraiva:** Eu acho que tá tá fácil ali por enquanto, né? Só para ficar no radar,

**Gabriel Mocelin:** Sim, sim.

**Aurelio Saraiva:** tá?

**Gabriel Mocelin:** É, exato, exato. Eu concordo que não é melhor e e assim como mantenedor da de tudo, eu não quero que isso fique na minha mão, entendeu? Eu quero dar autonomia pros times, assim como, pô, a lista de aprovadores, beleza? É quem tá no canal, o time que tem tem autonomia total para para trabalhar ali dentro.

**Igor Oliveira:** Boa. O, deixa eu então só fazer um double check aqui nas nos estados collections, tá? OK. implementado. Eles estão trabalhando para melhorar os agentes. Ponto. Não tem nada de pendência aqui. Compons. Até onde eu tava entendendo também. Tá certo esse entendimento,

**Lucas Souza:** É isso. Aham.

**Igor Oliveira:** tá?

**Lucas Souza:** O a gente tá refinando os agentes aí dessa semana, mas com o que a gente subiu ontem e tá subindo hoje, os números já devem voltar aos níveis normais a partir do fim dessa semana paraa semana que vem, tá?

  
  

### **00:12:12**

  

**Igor Oliveira:** Oba\! Feliz Natal aqui para todo mundo, né?

**Lucas Souza:** É isso. Então,

**Igor Oliveira:** Isso mais

**Lucas Souza:** a gente já tá finalizando as últimas tarefas de ajuste. Todos os agentes que a gente tinha criado já estão na plataforma. Agora a gente tá só terminando de refinar o comportamento deles.

**Igor Oliveira:** tá bom. Os dois pedacelador aí que vocês podem salgar ao final do ano. O low management management. Eh, aqui na semana passada notícia que eles estavam parados, mas alguém sabe me dizer como é que tá o processo de onbarding deles? Se eles já tem alguma coisa?

**Gabriel Mocelin:** Eh, eles abriram per eh ali, acho que o lado positivo do PRD, ele sinalizou três pontos que a gente tem que melhorar aqui dentro. Eu já ataquei, então foram três cards que viraram ali. Eu acho que isso vai ser alguma rotina um pouco comum, eh, de novos times entrando e a ferramenta precisar evoluir e e beleza. Eu acho que é algo já previsto. Eh, mas não tive nenhum nenhuma atualização em relação a isso.

  
  

### **00:13:13**

  

**Gabriel Mocelin:** Eu não vi nenhuma menção no canal ali relacionada a Low. Eh, mesmo que manual, mesmo que em dry run, em stagion. Então, eu realmente não sei como é que tá o canal.

**Igor Oliveira:** Eles têm canal.

**Gabriel Mocelin:** Eles vão compartilhar com com collections, né? Eh, acho que um canal um canal por time,

**Igor Oliveira:** Perfeito.

**Gabriel Mocelin:** senão a gente vai poluir o Slack demais.

**Igor Oliveira:** Não, não, não, não. Tá certo, tá certo, tá certo. Eu tinha esquecido que eles estavam juntos.

**Gabriel Mocelin:** É, mas o canal de Stagem ele é compartilhado entre todas as engenharias, eles podem fazer execuções ali em Dry Run. Eu não vi nenhuma eh deles, então eu não sei efetivamente qual que é o status ali deles.

**Igor Oliveira:** Eu vou dar uma conferida.

**Gabriel Mocelin:** Eh,

**Igor Oliveira:** Eh, aí, tá bom. Eh, e a gente já finalizou as três features que eles precisavam.

**Gabriel Mocelin:** sim.

**Igor Oliveira:** É isso que você eh

**Gabriel Mocelin:** Tipo, não, não era bloque não bloqueava eles, tá? Eh, apare

**Igor Oliveira:** tá se emocionou por ter botado.

  
  

### **00:14:05**

  

**Lucas Souza:** Perdemos um guerreiro.

**Igor Oliveira:** Isso aí entra falando no mudo. É o é o combo.

**Lucas Souza:** Tá no mudo, mano.

**Igor Oliveira:** Já tá mudo.

**Gabriel Mocelin:** perdão. As features que eles eles não requisitaram efetivamente. Acho que num review que eu fiz, eh, eu o a IA acabou identificando que seria alguma coisa que a gente iria usar em uma escala até maior lá na frente, então não bloqueava a entrada deles daquele PR. Tanto que eu aprovei, ele fez o merge e só depois eu atuei. Eh, então é algo que que eles já poderiam seguir, sabe? Sem sem nenhum problema. Então eu realmente ainda só não falei mais com o Renato ali, que era quem tava puxando do lado deles e ficou por isso. Tô puxando outras coisas, não consigo dar dar essa atenção ali e cobrar eles.

**Igor Oliveira:** Não, eu colo.

**Gabriel Mocelin:** É nesse sentido.

**Igor Oliveira:** Pode deixar. Eh, tá tudo certo. Só queria saber se nossa parte tava don Bank.

**Gabriel Mocelin:** Hum. Tá.

**Igor Oliveira:** Então, é o que a gente falou antes, o zagueiro tava de férias.

  
  

### **00:15:06**

  

**Igor Oliveira:** Aí a gente vai dar um ping lá também. Eu já já cobrei o PM aí. Alto. O alinhamento que eu tenho com a Olívia, eh, que alto fica para dezembro. A gente vai correr com o com os agentes localmente ainda, precisa ganhar muita atração ainda. Então não adianta a gente olhar para isso agora. Então eles vão se dedicar a montar mais agentes antes. Então não vai entrar agora. Ou seja, a nossa fila tá meio esvaziando, tá? Tem aí lowan risk. Eh, vou começar a chacalhar a árvore lá para ver quem vem. Mas Data deve ser o próximo próximo postulante mesmo. Eh, na semana até bom Aurélio está de volta aí. Eh, na semana passada o o ruído voltou, aquele ruído ali com o time de Data. Já conversei com o Ti, já conversei com o Alê, não entrei em mérito nenhum aqui do que que é, do que não é, mas só eu falei: "Tá bom, mas vamos lá, vamos convergir." Então, acho que o próximo passo aqui, o Gabriel pode até me atualizar se eles já falaram novamente, mas é eh realmente aproximar a nossa plataforma das necessidades deles.

  
  

### **00:16:17**

  

**Igor Oliveira:** Aí eu vou corrigir até o entendimento que eles estavam trazendo lá. p\*\*\*, mas a plataforma tem outro objetivo e eu vou falar a mesma coisa que eu falei para eles, tá? Não, o objetivo da plataforma é atuar na manutenção e suporte do KTLO ponto final. Hoje, por um acaso, ela se se dedica a esse tipo de atividade que a gente tem nela, mas a partir do momento que novos eh entrantes venham com novas necessidades para cumprir a manutenção e o suporte, ela vai adquirir as funcionalidades que precisa para que isso aconteça. Então, se data, tem eh funcionalidades diferentes ou necessidades diferentes de atuação, a plataforma vai se adaptar para que ela possa atuar. Eh, aí steack eh que que linguagem que usa? Eu não vou nem entrar nesse médico, tá? É a briga de vocês. Eh, mas eu queria entender se o papo avançou, Gabriel, ou se ainda estamos parados esperando uma volta.

**Gabriel Mocelin:** Ah, não avançou. Eh, como como eu mencionei na no último papo nosso aqui, eh, eu acho que eles acabaram batendo bastante, o Felipe lá acabou batendo bastante na questão da da linguagem, entendimento, quis entender porque que foi escolhido Type script e uma série de questões ali.

  
  

### **00:17:39**

  

**Gabriel Mocelin:** É, e no final ele ele fez uma provocação de entender se a gente conseguiria habilitar e interfaces para que o time olhasse para outras outras linguagens ali dentro da mesma sem algum meio multilinguagem.

**Aurelio Saraiva:** Cara,

**Gabriel Mocelin:** Eu cadastrei um card.

**Aurelio Saraiva:** isso não tá em discussão, tá?

**Gabriel Mocelin:** Eu cadastrei o card,

**Aurelio Saraiva:** É assim.

**Gabriel Mocelin:** mas assim, um estudo de viabilidade que sei lá quando é que eu vou conseguir puxar isso. Ja.

**Aurelio Saraiva:** Não, Monceline, Monceline, assim, cara, isso não tá em discussão, tá, cara? Pode remover esse card, não existe eh estudo de viabilidade pra gente comportar dois linguagens dentro do projeto ali, sabe? Eh, cara, é TypeScript, cara, deita que se vire em aprender Typescript, cara. Eh, assim, cara, a gente tem é a gente tem o os agentes de aí que programa em qualquer linguagem, cara. A galera que aprende ali, cara, tem que fazer instrução. Não é nem a galera que vai escrever código, cara. Então, cara, isso para mim não tá em discussão, tá? Eh, e fora, a, cara, a complexidade absurda aí que a gente teria que manter um projeto com em múltiplas linguagens, né?

  
  

### **00:18:48**

  

**Aurelio Saraiva:** Não faz nenhum sentido isso, tá? Então assim, cara, isso não tá em discussão, não, tá? É, e aí, cara, tiver aí de comunicar eles, mas nem gasta tempo com isso.

**Igor Oliveira:** O que eu pedi pro eh o que eu pedi pro Gabriel até para eu tentar ajudar, é, eu atuo como PMI nessa relação com data, me coloca em todos os fóruns. E se eu puder ter um reforço técnico aí ou Aur, eu agradeceria bastante, que aí a gente já mata os assuntos na raiz, já não fica criando trades infinitas e vamos embora. O o Thiago sinalizou alinhamento, é isso aí, eu vou conversar com o time, o Ale iden, tá? Então, é uma questão da gente pacificar a mesma discussão.

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** Essa semana estamos com aquele incidente de dados lá, maluco, eh, que tá acabando com tudo e a gente tem as mfoles, então capaz que a coisa anda mais devagar, mas semana que vem eu volto com tudo no assunto, tá, Gabriel? Aí envolvo vocês dois aqui, Aurélio, Gabriel, com a turma lá e a gente vai se degladiar até sair do outro lado,

  
  

### **00:19:46**

  

**Gabriel Mocelin:** Okay.

**Igor Oliveira:** né? Não tem muito conversa, mas eu acho que é trazer eles, tá? O próximo o resumo da ópera é para mim depois de Lowan Risk aí que estão na fila, vou tentar dar uma empurrada. É, Data mesmo.

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** Tem bastante volume e bom.

**Gabriel Mocelin:** Eh, eh. Eu tô tentando refrescar a memória aqui de do que que foi conversado. Até propus que se conectasse na plataforma deles ali via NCP ou HDTP. Eu falei: "Cara, eu acho que nem viável é isso, mas tudo bem, né? Eu acho que o único ponto de preocupação em relação a data é qualquer coisa relacionada a red shift e e a fins, assim, que eu acho que a gente não não suportaria, mas eu acho que vale um innerce ali do lado deles, eh, para ajudar e talvez suportar se isso for necessário ou se for conveniente também, sabe?

**Igor Oliveira:** É isso.

**Gabriel Mocelin:** Mas de resto eu não puxei mais nada, não falei mais nada com eles ali. Eu vou sinalizar ali o o que o Aur trouxe agora e que a gente não vai olhar para isso e que a plataforma é Typescript.

  
  

### **00:20:50**

  

**Gabriel Mocelin:** E é isso aí. Não tem muito, mas não tive nenhum papo com eles, tá?

**Igor Oliveira:** Tá bom. Eu eles estão às vezes aí com também todo esse problema, mas eu vou puxando, tá? Semana que vem quero já fazer um afunilamento disso paraa gente andar com esse tema aí. Dezembro eles deviam estar aqui dentro. Eh, beleza. E aí é um pouco cultural, né? A gente tem esse movimento aí desde sempre em algumas áreas aí ficam às vezes mais se confrontando do que tá bom. Eh, aí, só para finalizar aqui com vocês, não sei se alguém quer fazer uma pauta, mas eu queria só pincelar a mãofíica cató, tá? Porque tem relação aqui conosco. Queria a opinião de vocês no mês passado, bom, tem o assunto do zelador aqui que eu Aurélio estamos levando. O Aurélio já atualizou lá, eu vou vou atualizar. Tem o assunto do sistemas, que não vem o nosso caso, mas tem o assunto da plataforma. E aí, só para refrescar a memória, nossa, na no mês passado o que eu levei foi isso aqui, ó, sobre o o programa e sobre e sobre a plataforma.

  
  

### **00:22:01**

  

**Igor Oliveira:** Não sei se vocês estão vendo já aí. Eh, eu levei o como tá os agentes, né, difundidos nos contextos e levei aquele gráficozinho, acho inspirado em algum desenho que eu acho que o Lucas fez, não lembro quem foi que fez, eh, sobre a plataforma. E aqui eu tava apresentando ela e mostrando eh como ela funciona e o cronograma, né? Aqui, obviamente que eu vou atualizar isso, esse cronograma aqui, o que a gente conseguiu, só que eu queria explorar dados já da plataforma e mas eu sinceramente eu não sei se a gente tem já um kit de dados definido de acompanhamento dela. A gente chegou a discutir isso, né? Fresca aqui, se alguém lembrar. ou não precisamos definir ainda se a gente

**Lucas Souza:** repete a pergunta, por favor, que eu me perdi.

**Igor Oliveira:** tem algum kit de dados já definido de acompanhamento da plataforma, porque aqui eu falo dos agentes e tá tudo bem, tá?

**Lucas Souza:** Uhum.

**Igor Oliveira:** gente estão aqui, eu tô demonstrando eles, mas tem algum algum alguns dados, alguns Kipis, alguns números que representaria o uso da plataforma que eu poderia começar a divulgar numa série histórica?

  
  

### **00:23:17**

  

**Igor Oliveira:** Eh, não sei, tá? Tô explorando livremente aqui para ver se a gente tem alguma coisa para levar.

**Gabriel Mocelin:** Cara, a única coisa que eu penso hoje de dados fácil de de observar é o consumo do light al LLM. Eh, acho que ali dá para ver por a gente, tá? A gente seguiu aquela aquela o que foi definido ali com o time de machine learning em relação a uso de tag e tudo mais. Então, dá para ver por a gente, dá para ver quanto tá custando e tudo mais.

**Igor Oliveira:** Consumo do que, Gabriel? Eh,

**Gabriel Mocelin:** Oi.

**Igor Oliveira:** o consumo do quê?

**Gabriel Mocelin:** Do uso da do light ll, que é o uso de da IA para resolver os tickets. Então, dá para, eu acredito que dá para ver ali a quantidade de chamadas e quanto cada gente tá tá gastando assim por hora. É, mas não é algo que a gente teve tempo de evoluir. Eu acho que isso tá como fase dois ou três ali dos nossos écodos.

**Lucas Souza:** Aceitou isso aí.

  
  

### **00:24:03**

  

**Lucas Souza:** Uhum.

**Gabriel Mocelin:** Mas a gente não tem algo robusto em relação a isso, né? Talvez lá pra frente, talvez a gente possa até pensar se a gente cria algum algum front simples aí com dash fácil para observar. Mas aí tô viajando e divagando aqui.

**Igor Oliveira:** Não. Não, tá tudo bem. Eh, me me faz um favor, só para eu ver o dado e entender que que eu se dá para fazer alguma coisa com ele. Joga isso numa tabela temporal aí, eh, do que você tem de estratificado de uso e o tempo, né? Janeiro, fevereiro, março, abril, mais junho. Eh, e aí eu vejo se dá para levar. Se não der, eu acho que tá tudo bem. O que eu levaria um status da migração, tipo, ó, tantos times já migraram, tantos estão para migrar. Eh, já separamos aí, dou um highlight nas principais entregues, ah, separamos em canais, eh, fizemos a fit e enfim, eh,

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** dou um e tá bom. Aí no mês que vem a gente começa a trazer algum tipo de recorte de número para acompanhar, porque aí já vai ter mais gente, já vai ter mais tempo, talvez faça até mais sentido.

  
  

### **00:25:10**

  

**Igor Oliveira:** Pode ser.

**Gabriel Mocelin:** Pode, pode. Vou dar uma olhada aqui que eu consigo trazer e daí eu já te passo aí o comecinho da tarde, provavelmente.

**Igor Oliveira:** Tá bom? Se alguém tiver alguma visão também de como demonstrar, tô aberto aqui, tá? para inclusive os Claudinhos que estão aqui na sala conosco, que se quiserem contribuir também, fiquem à vontade. Deonor e o Valdemir que tá aqui com a gente agora.

**Gabriel Mocelin:** Boa. Tem tem acho que um um ponto, se ninguém mais tiver alguma coisa, eh quando efetivamente eh Sport Tuling assume 100% isso. Hoje a gente tá ali, Sporting tá junto com Core Components e eu tô gostando muito que a gente tá evoluindo muito rápido. Eh, mas talvez a gente, como eu tenho olhado e mais pra evolução da plataforma e o time de Core Componies pros seus agentes, eu acho que aí talvez a gente esteja numa reta final ali e para que cada um siga o seu caminho no final do dia,

**Eduardo Maçan:** Eu diria que o período de inspiração é

**Gabriel Mocelin:** mas eu não tenho certeza.

  
  

### **00:26:07**

  

**Eduardo Maçan:** a migração desses dos agentes e cor componentes paraa plataforma.

**Gabriel Mocelin:** Perfeito. Também imaginava alguma coisa assim. A gente até conversou ali, eh, se a gente segue pelo menos até o final do mês ali, a gente já tá no dia 24 e juntos e depois a gente faz essa separação e migra os épicos ali que ficaram no bard do de core components para suportitud.

**Igor Oliveira:** É, tô com vocês. E aí a gente, eu, Maçã, Lucas e a turma conversa o que acontece com com core components aí pra sequência da temporada.

**Gabriel Mocelin:** Beleza.

**Igor Oliveira:** Eh, a dúvida é fase dois,

**Eduardo Maçan:** Что?

**Igor Oliveira:** o que o que tá eh o que tá implementado, o que falta, até para saber o tanto que componente tá enroscado ou não?

**Gabriel Mocelin:** Tem o que tá implementado de mega relevante assim de bate pronto é em relação à separação

**Aurelio Saraiva:** Yeah.

**Gabriel Mocelin:** dos canais SL que é o que efetivamente eh eu considerei que seja um um maior

**Igor Oliveira:** Ja.

**Gabriel Mocelin:** habilitador pro pra convivência entre entre times. Tem uma série de tarefas ali também que é relacionado à convivência dos times e métricas.

  
  

### **00:27:14**

  

**Gabriel Mocelin:** Eu acho que é isso que tá tá tá previsto nesse, nesse momento. E daí obviamente a velocidade vai cair, porque só só tem eu olhando para para isso nesse momento, para parte estrutural e arquitetura, uso comum ali. Então talvez a gente tenha uma demora ali nas entregas, mas como com Harnes ali validando os PRs, acho que vai ser até relativamente OK a velocidade.

**Igor Oliveira:** Tá? Então acho que pra gente focar aqui, vamos acabar qualquer pendência que tem na mão. Gabriel, e puxa as discussões de métricas, então, por favor. Eh, quais são essas métricas? O que dá para tirar, o que não dá para tirar? Eh, a gente pode definir aqui três métricas. Eu não, eu não acredito em painéis de milhares de métricas. Acho que tem que ter só aquelas que a gente usa mesmo e obviamente as operacionais aí do dia a dia, né? Mas só a gente usa.

**Gabriel Mocelin:** Eu acho que é uma provocação para ti. O que que tu quer ver?

**Igor Oliveira:** Eu o que que eu quero mostrar?

  
  

### **00:28:17**

  

**Igor Oliveira:** Vamos lá pra plataforma. Acho que a gente pode fazer a próxima sessão dessa, inclusive só disso. A gente faz um brainstorm em todo mundo, mas no mínimo eu queria ver o uso e aí eu não sei que unidade é essa que me demonstra o uso. Eh, talvez seja tokens, talvez seja, não sei, dinheiros. Eh, e eu quero ver a assertividade dos agentes. Eu queria conseguir também mostrar o tanto que eles são efetivos, quanto que eles conseguem resolver. Então eu penso em uso e qualidade, vai, vamos, vou chamar assim. Eh, mas queria explorar um pouco mais aí, usar o cérebro de vocês também. Fala aí, Orando.

**Aurelio Saraiva:** É, eh, eu acho que a gente precisa de uma, como você comentou uma sessão de discovery aí, tá? Ou um brainstorm. Acho que a gente precisa começar eh eh instrumentar, independente da das métricas que você vai precisar ou não, tá? Mas instrumentar tudo que acontece dentro do desse processo, tá? Cara, a gente tem que mandar quem que é o W, né?

  
  

### **00:29:13**

  

**Aurelio Saraiva:** Qual que é a aplicação, qual que é o TIF de ticket, qual que é o lead time, qu se resolveu ou não resolveu, se cancelou, não cancelou, assim, ó. Is isso aí são métricas informações básicas, sabe? Independente do que do dashboard que eu quero montar. Eu acho que a gente tem que estruturar isso aí e começar a a instrumentar a a aplicação de uma vez só para mandar tudo isso aí. Porque não adianta eu mandar agora,

**Gabriel Mocelin:** M.

**Aurelio Saraiva:** por exemplo, a duas métricas agora, né? E aí daqui a um mês eu quero mandar mais cinco métricas e eu não consigo retroativamente analisar isso aí. Ou seja, eu tenho, eu começo a ter um gap, tá? Não, não que a gente vai conseguir pensar em tudo, né? eh que precisa, mas se a gente não fizer um exercício inicial aqui de coletar o pelo menos o básico do todo, né, a gente Daqui a dois meses a gente não tem métricas suficientes para analisar. A gente sempre vai precisar de dois meses de de análise para gerar insumo.

  
  

### **00:30:07**

  

**Aurelio Saraiva:** Dois meses de análise para gerar para cada médica nova que a gente quiser colocar, tá?

**Igor Oliveira:** Concord.

**Aurelio Saraiva:** Então vale só a gente pensar em como que a gente instrumenta isso aí, tá?

**Gabriel Mocelin:** Boa. Eu troquei uma ideia ontem com o time, inclusive, na verdade, foi o time de observabilidade que me procurou para entender como é que eles podem ajudar. E a gente conversar um pouquinho sobre sobre métricas. Eles vão vão dar uma olhadinha. H, pareceram bem bem animados com isso. Eh, então talvez eles consigam ser um um braço que vai nos apoiar em relação a isso para pra velocidade.

**Aurelio Saraiva:** É, mas eu mas ô Marceline, eu não me eh focaria no observabilidade, tá? Assim,

**Gabriel Mocelin:** Sim, sim,

**Aurelio Saraiva:** uma coisa observabilidade da ferramenta,

**Gabriel Mocelin:** sim,

**Aurelio Saraiva:** né? E, ou seja, eu tenho uma série de médica lá,

**Gabriel Mocelin:** sim.

**Aurelio Saraiva:** eu posso até estar acompanhando no dia a dia, mas talvez a gente tenha que mandar essa esmétrica aí pro Cafca, tá? Eh, para ser consumida via shift, ali assim para liberar o Igor, fazer dashboard, outras coisas, né?

  
  

### **00:31:02**

  

**Gabriel Mocelin:** Sim,

**Aurelio Saraiva:** E até os outros times começaram a cruzar esses dados com outras fontes de dados que eles têm também, tá? Então a gente tem que talvez expandir para esse caminho aí, tá?

**Gabriel Mocelin:** beleza. Perfeito. Vou vou dar uma uma estudada aqui como é que a gente pode habilitar alguma coisa nesse sentido.

**Igor Oliveira:** Gabriel,

**Gabriel Mocelin:** M.

**Igor Oliveira:** me faz um favor, então, que eu tô ficando um pouco ansioso. Eh, tô com saudade do roadmap. Monta para mim a tua fila de tarefas aí, eh, como é que ela tá distribuída no tempo, no que é hoje, tá? Porque eu queria dar uma revisitada também. E aí, semana que vem a gente faz então uma sessão exploratória de métricas aqui. Concordo com Aurélio, ninguém precisa esperar nada, já é instrumento a tudo que que é óbvio. Eh, e aí a gente depois corre atrás de coisas específicas, dependendo das perguntas que a gente quer fazer. Eh, e manda, por favor, no assin mesmo lá no nosso canal de liderança roadmap.

  
  

### **00:31:51**

  

**Igor Oliveira:** A gente já vai discutindo, porque para mim o próximo passo é isso, métrica e o tal do, eu não sei como é que eles estão chamando lá na factory, agentop, sei lá, aquele painel de comando. Eh, nós vamos ter que eh deixar isso estruturada de algum jeito, mas a base são as métricas, né?

**Gabriel Mocelin:** Bom, eu acho que eh só antes aí é uma coisa que eu que eu quero defender que tem algumas eh evoluções para que os times convivam de uma forma mais saudável ali dentro.

**Igor Oliveira:** Então, lista tudo isso, bota o backloging no tempo, no que você acha que é a prioridade, a gente discute juntos, tá? Então, próximos, próximos manda o backlog no A5, a gente estuda. Na próxima a gente faz um pedaço que é olhar pro backlog e um segundo pedaço que é definir o kit de métricas aí básicos

**Gabriel Mocelin:** Não,

**Igor Oliveira:** projetos.

**Gabriel Mocelin:** perfeito. A transcrição dessa dessa reunião vai me trazer um backlog grande de coisas pós almoço.

**Igor Oliveira:** e deita, deixa comigo que eu vou puxar a turma lá,

**Gabriel Mocelin:** OK.

**Igor Oliveira:** vou organizar os bate-papos aí, vou pôr todo mundo para conversar.

**Gabriel Mocelin:** fechado.

**Igor Oliveira:** Algum outro pontoados?

**Gabriel Mocelin:** Isso.

**Igor Oliveira:** Valeu, turma. Yeah.

**Gabriel Mocelin:** Valeu, gente.

**Eduardo Maçan:** Valeu,

**Gabriel Mocelin:** Bom almoço aí. Até mais.

**Aurelio Saraiva:** Co?

  
  

### **A transcrição foi encerrada após 00:44:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
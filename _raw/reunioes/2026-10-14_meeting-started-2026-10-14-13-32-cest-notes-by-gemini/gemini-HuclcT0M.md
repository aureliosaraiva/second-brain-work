# **ð Observações**  

 out. 14, 2026

## **Reunião em 14 de out. de 2026 às 13:32 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?usp=drive_web&tab=t.2agy2u2283sf) 

  
  

### **Resumo**

Reorganização de acessos e catálogo estruturados com documentação unificada e agentes autônomos centralizados.  
  
**Reorganização de acessos no GitHub**  
Grupos serão criados automaticamente via Backstage correspondendo ao Code Owner. Regras bloquearão a participação simultânea em mais de 2 squads.  
  
**Estrutura do catálogo de plugins**  
Cada plugin manterá seu próprio arquivo de catálogo no repositório. Documentação de habilidades será unificada na mesma página.  
  
**Arquitetura de agentes autônomos**  
Agente zelador evoluirá para absorver tarefas evitando duplicação de esforços. Ramificação do Git será utilizada como memória do repositório.

  
  

### **Decisões**

## **Alinhada**

  - **Automação de grupos e restrição no GitHub** Os grupos de squads serão criados automaticamente no GitHub e os usuários perderão a permissão de criar teams por conta própria, devendo o spec do catálogo info corresponder ao Code Owner.
  - **Restrição de participação simultânea em squads** Foi estabelecido o bloqueio para que usuários não participem de mais de um squad ao mesmo tempo, permitindo no máximo dois squads simultâneos desde que na mesma tribe.
  - **Apontamento da documentação para o Techdocs** Ficou definido que a documentação detalhada dos plugins deve ser apontada para o Techdocs em vez de sobrecarregar o catálogo principal com informações excessivas.
  - **Centralização de capacidades no agente zelador** O agente zelador será evoluído para centralizar a execução de tarefas complexas e novas capacidades em uma única estrutura, evitando a duplicação de regras em múltiplos agentes separados.
  - **Abstenção de agentes de produto e design** A criação formal de agentes autônomos de produto e design foi adiada, permitindo apenas experimentações livres pela equipe sem intervenção estrutural imediata.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Renderizar páginas de plugin: Adaptar o catálogo para realizar a renderização das páginas de cada plugin diretamente no sistema.
  - \[Mateus Teixeira\] Evoluir Zelador: Assumir a manutenção e o desenvolvimento de novas capacidades para o agente Zelador.
  - \[O grupo\] Integrar capacidades MCP: Desenvolver e adicionar a capacidade de uso de MCP e de lidar com novas funcionalidades ao agente Zelador.

  
  

### **Detalhes**

  - **Reorganização de Acessos no GitHub e Backstage**: Aurelio Saraiva relata que um incidente recente no GitHub serviu de ensaio para uma reorganização de grupos programada para daqui a duas semanas, motivada pela perda de acessos de grupos sem classificação correta. Para resolver a desorganização gerada pela criação manual de equipes, os grupos serão criados automaticamente no GitHub via Backstage, e a especificação do catálogo precisará corresponder ao Code Owner ([00:00:16](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.pcwgqri4v3jn)). A participação nos squads será atribuída via catálogo, estabelecendo que a falta de inclusão em um squad específico impede a aprovação de alterações no repositório ([00:01:15](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.hb0uxz6g9px3)). Adicionalmente, regras bloquearão a participação simultânea em mais de um squad, permitindo no máximo dois squads na mesma tribo ([00:02:12](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.t5pwnavb1u9l)). Essa estrutura será espelhada para o Datadog e para o Slack, permitindo o envio automático de alertas para os perfis dos times com base no Special Owner ([00:03:10](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.4fxjgjd21bad)). Manoel Jose De Freitas Neto concorda com a lógica e aponta paralelos com o catálogo de plugins ([00:01:15](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.hb0uxz6g9px3)) ([00:04:06](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.7hx5okt6etiw)).
  - **Estrutura do Catálogo de Plugins e Informações de Entidades**: Aurelio Saraiva explica que o arquivo de catálogo (\`catalog-info\`) não precisa ser centralizado, permitindo que cada plugin mantenha seu próprio arquivo dentro da respectiva pasta no repositório por meio de uma entidade de localização (\`location\`) ([00:04:54](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.lb3le3bryuya)). Entidades dos tipos grupo ou usuário criadas nos arquivos do repositório são ignoradas pelo Backstage, pois existe apenas uma fonte oficial de verdade para esses dados, mas recursos e localizações funcionam adequadamente. Manoel Jose De Freitas Neto comenta que já realiza uma geração similar baseada em JSON e que será simples ajustar o processo para gerar um registro de catálogo apropriado para cada plugin ([00:06:10](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.aje59zg5vy9k)).
  - **Documentação de Skills e Integração com TechDocs**: Manoel Jose De Freitas Neto expressa o desejo de renderizar markdowns completos de habilidades (\`skills\`), bugs e agentes diretamente no catálogo para dar visibilidade e permitir que pessoas não técnicas instalem comandos facilmente ([00:08:04](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.qtzcalbnzqxb)). Aurelio Saraiva argumenta que a instalação direta pela interface do Backstage não é suportada — exigindo que comandos sejam copiados e colados —, e recomenda direcionar os links de documentação para o TechDocs específico de cada plugin para evitar complexidade na interface e duplicação de conteúdos ([00:09:05](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.sajhuu12gs2i)). Aurelio Saraiva aponta que APIs internas do Backstage e o protocolo Model Context Protocol (MCP) podem consumir e retornar dados dinamicamente ([00:11:20](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.j4iuf520vs9c)). Ao final da discussão, Manoel Jose De Freitas Neto decide unificar a renderização das habilidades e a documentação do plugin na mesma página para atender também aos agentes autônomos ([00:14:00](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.uzq1e2yvl3d3)).
  - **Arquitetura de Agentes Autônomos e Evolução do Zelador**: Manoel Jose De Freitas Neto aponta um problema de duplicação de esforços com múltiplos agentes autônomos sendo construídos do zero com as mesmas necessidades (integração com Jira, cliente interno, orçamento, memória compartilhada) para produto, design, dados, segurança e plataforma ([00:14:52](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.elhyy8pwd7io)). Aurelio Saraiva argumenta contra a pulverização em várias arquiteturas separadas para evitar a duplicação de regras de fluxo de trabalho, controle de orçamento e limite de trabalho em progresso (WIP), propondo que o agente "zelador" evolua para absorver essas tarefas por meio de ramificações internas de especialidade ([00:17:39](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.7szodboa2ob9)). Aurelio Saraiva esclarece que a ferramenta OpenHands executa os grandes modelos de linguagem dentro de contêineres Docker de forma autônoma, mas ainda não suporta subagentes internos no mesmo ciclo, e que criar uma camada superior com múltiplos contêineres comunicando-se ativamente durante o desenvolvimento seria inviável devido ao custo altíssimo e à perda de contexto de memória ([00:19:38](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.32qncwggu1jy)). Para contornar o problema da memória compartilhada, Aurelio Saraiva sugere utilizar uma ramificação (\`branch\`) do Git como memória do repositório, visto que apenas um Pull Request é executado por vez ([00:22:23](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.a0dx7sh0xgz9)).
  - **Experimentação e Capacidades Futuras de Agentes de Produto**: Aurelio Saraiva recomenda cautela com experimentos de agentes de produto e design (como testes A/B), argumentando que essas frentes ainda são nebulosas, não foram validadas e exigem contexto profundo de repositório e produto, sugerindo deixar as equipes experimentarem sem interferência pesada no momento ([00:23:36](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.11p5fptnl6nu)). Sobre os testes A/B, Aurelio Saraiva reforça que a definição do teste pertence à camada de produto, cabendo ao agente zelador apenas executar a implementação técnica gerada na tarefa. Manoel Jose De Freitas Neto propõe criar um esquema de evolução de agentes criando plugins ou habilidades manualmente primeiro, enquanto Aurelio Saraiva aponta que o zelador precisará adquirir novas capacidades, como suporte ao protocolo Model Context Protocol e integração com o Figma ([00:24:50](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.erv7hk2kxisa)). Por fim, Manoel Jose De Freitas Neto define que direcionará Mateus Teixeira para trabalhar na evolução do zelador ([00:25:26](https://docs.google.com/document/d/1Ff03ACc7lx8ZIDrdboanoMZ2T337N1QUis0HuclcT0M/edit?ouid=108913238464406425154#heading=h.cbn8m4u5w4bq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=c_PyaPyQsJ5ywhSD8C3yDxIOOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 14, 2026

## **Reunião em 14 de out. de 2026 às 13:32 CEST - Transcrição**

### **00:00:16**

  

**Manoel Jose De Freitas Neto:** E aí, velho?

**Aurelio Saraiva:** E aí, beleza?

**Manoel Jose De Freitas Neto:** Que beleza.

**Aurelio Saraiva:** Oi, aqui tentando causar um incidente no GitHam de novo.

**Manoel Jose De Freitas Neto:** Eu vi lá que parou tudo.

**Aurelio Saraiva:** Ah, pior que pior que eu não consigo recuperar toda, tá? Algumas coisas tá lá ali. Tem que Ainda bem que eh de qualquer jeito é já é um incidente eh é um ensaio de um incidente para daqui a duas semanas.

**Manoel Jose De Freitas Neto:** Aí tá não.

**Aurelio Saraiva:** Porque vai porque vai porque vai rolar de qualquer jeito essa rede eh reorganização de grupos, né? E as pessoas vão perder os acessos se não tiverem com classificação correta, né?

**Manoel Jose De Freitas Neto:** Mas tem vários grupos que são meio abandonados, né?

**Aurelio Saraiva:** Então, a gente meio que vai acabar,

**Manoel Jose De Freitas Neto:** Eh

**Aurelio Saraiva:** né? Vai ver, vai ser, cara, tem uma, a gente vai usar e na verdade é o backstage que a gente vai usar também, né? Então, existe as entidades lá de grupos, né?

  
  

### **00:01:15**

  

**Aurelio Saraiva:** Aí a gente tá querendo representação de tribe, squarees, né? e usuários, né?

**Manoel Jose De Freitas Neto:** H

**Aurelio Saraiva:** E aí meio que tá estabelecendo algumas regras ali do tipo os grupos, né? Eles vão ser criados automaticamente no GitHub, né? Então as pessoas não vão, de certa forma vão perder os acessos para criar Teams, né? Elas não vão conseguir mais criar Teams por conta própria, né? Porque isso tem gerado uma bagunça. E aí o speculer, né? Da do catálogo info, ele vai ter que bater com o Code Aner.

**Manoel Jose De Freitas Neto:** Entendi. Ah,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** faz total sentido.

**Aurelio Saraiva:** Vai ter que bater com o Calé. Então, e aí o que acontece? Eh, e quem que vai tá na no grupo no grupo ali, né, nesse squad? Isso vai ser atribuído também via, eh, por exemplo, o Manuel tem que tá dentro de um square específica. Se ele não tiver dentro desses qued específica,

**Manoel Jose De Freitas Neto:** Mhm.

  
  

### **00:02:12**

  

**Aurelio Saraiva:** dentro lá do catálogo, né, ele não vai ter acesso ao repositório. Ele, quer dizer, ele vai ter acesso ao repositório, mas ele não vai ter acesso para aprovar, fazer nada no repositório,

**Manoel Jose De Freitas Neto:** Mhm.

**Aurelio Saraiva:** sabe? Eh, meio para poder fazer as atribuições de dono, né? Então vai forçar o pessoal a a classificar, correto? E aí vai ter vai ter algumas regras de de validações, né? Do tipo eh, tipo, cara, ninguém pode estar mais em mais de uns squads ao mesmo tempo, né? A gente vai bloquear. Eh, step vai poder estar no máximo dois square e dois squares ao mesmo tempo, desde que esteja na mesma tribe, né? Se for o tribe diferente, não vai, não vai tá, por exemplo. Então, nesse caso, por exemplo, quando você saiu lá de collection lá, né, eh,

**Manoel Jose De Freitas Neto:** Eu ainda consigo aprovar tudo lá.

**Aurelio Saraiva:** por mais que você tava nos dois squad, você já não você já não ia poder, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Você ia ter que escolher um dos dois para para ficar.

  
  

### **00:03:10**

  

**Aurelio Saraiva:** Eh, não significa que você não possa atuar lá, né? Significa que você mantém mais permissão e responsabilidade sobre aquele sistema,

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** então eu ainda posso abrir prs lá, mas eu não posso aproválas,

**Aurelio Saraiva:** Você não poderia mais aprovar,

**Manoel Jose De Freitas Neto:** por exemplo.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Né?

**Manoel Jose De Freitas Neto:** Justo faz todo sentido. M.

**Aurelio Saraiva:** E aí tem umas regras aí que a gente tá tá reorganizando, né? E aí fica mais fácil porque a gente vai pegar essa mesma e eh a gente vai fazer um espelho pro GitHub, né? E depois vai fazer um espelho tanto pro Data Dog quanto também pro pro Slack. Então Slack vai ter os arroba de times automático, né? Ou seja, então você bate um alerta, olha que louco, né? Que massa. Você bate um alerta de uma aplicação X, tá? de algum problema crítico. Eh, pelo Special Auner, eu sei quem que é o Auner, eu sei quem que é o grupo do Slack e eu consigo abrir uma, mandar uma mensagem no Slack automaticamente marcando o time relacionado.

  
  

### **00:04:06**

  

**Aurelio Saraiva:** Hoje, hoje é meio que você não consegue saber isso aí.

**Manoel Jose De Freitas Neto:** É, não consegue não. Mas isso daí, isso daí massa para caramba, né? Esse contexto que a gente tá falando aqui do catálogo de plugins. Então, porque se a gente a gente tem que fazer então com que cada plugin tem retorno. Eu tava pensando nisso,

**Aurelio Saraiva:** Isso vai vai ter que ter isso.

**Manoel Jose De Freitas Neto:** eu não sabia como resolver.

**Aurelio Saraiva:** Isso vai vai ter que ter. Então, por enquanto não precisa resolver nada disso aí, tá? Mas é eh a hora que a gente rolotar isso aqui, aí a gente resolve esses outros casos a partir, né? Porque aí a gente usa a mesma lista como validação.

**Manoel Jose De Freitas Neto:** É, não, eu eh eu eu tava nesse pensamento, já tinha até falado com com o Dani, que a gente tá em muitos plugins acontecendo e todo mundo coloca a mão e a única coisa que segura ali é os Cogs.

  
  

### **00:04:54**

  

**Manoel Jose De Freitas Neto:** Mas isso daí que você tá fazendo vai ser massa para caramba mesmo. M.

**Aurelio Saraiva:** É, vai dar para dar uma organizada melhor na casa aí, melhorar o nosso inventário, né? Mas beleza, vamos lá. Eh, então, o que acontece, cara? Ah, a gente precisa daquele, por exemplo, do catálogo info, né? Não necessariamente eu preciso estar tudo dentro do catálogo info, tá? Eu posso estar em entidade separada dentro do próprio repositório, tá? Deixa eu mostrar aqui. Oh, cadê? Eh, fica mais fácil de mostrar através disso aqui, tá? O que acontece, tá?

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** O catálogo info, tá? Ele hoje o padrão dele é basicamente só esse aqui, tá?

**Manoel Jose De Freitas Neto:** Mhm.

**Aurelio Saraiva:** Então esse é do o do repositório component, né? E aí você meio que pode ir colocando outras entidades aqui, tá? Só que nem toda entidade aqui ela é ela é consumida, tá? Eh, existe existe restrições aí, tá?

  
  

### **00:06:10**

  

**Aurelio Saraiva:** De do que que pode. Por exemplo, se você criar uma entidade do tipo do tipo group ou usuário aqui, tá? O backstage vai ignorar isso porque só existe um local que é fonte da verdade sobre isso, tá? Mas se você criar aqui do tipo resource ou location, tá? Isso funciona. Então assim, aí você tem algumas opções ou você coloca tudo no mesmo arquivo, tá? O que eu acho que não é interessante ali pro mono tá? Eh, o que eu acho é que assim, dentro de cada plugin você tem o seu próprio catálogo info, tá?

**Manoel Jose De Freitas Neto:** Так.

**Aurelio Saraiva:** Sabe? Não necessariamente component, tá? Vai ser um resource, outra coisa. E aí, eh, deixa eu ver se esse aqui mostra, tá? E meio que lá no catálogo info em si, tá? Você vai criar um location, tá? E apontando, OK, né? Cada plugin, né? Qual que é o arquivo do catálogo info de cada de cada pasta?

**Manoel Jose De Freitas Neto:** Ah, é muito similar então o que eu fiz, só que eu fiz um Jon, não tá nada integrado de um catálogo inf aí.

  
  

### **00:07:14**

  

**Manoel Jose De Freitas Neto:** E aí daria, é muito fácil de eu de eu corrigir o que eu fiz, o que eu fiz aqui, então,

**Aurelio Saraiva:** Uhum.

**Manoel Jose De Freitas Neto:** porque ele já tá fazendo a geração do catálogo. Seria, no caso, só gerar um catáloguinho diferente. catalog aí cada plugin já tem ali uma um um um registro do que ele é me segue.

**Aurelio Saraiva:** Uhum. Sim, sim. Não é, é exatamente isso, tá? E é assim, não é muito muito difícil de fazer isso, não, tá? E aí é cara aqui, aqui você vai ter as entidades que você vai usar para pro que você quiser, sabe? Então assim,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** as propriedades que aí você pode colocar, cara, qual que é o nome do plugin? Sabe o nome do plugin, qual que é o comando, por exemplo, da skill, né? Você pode ter essas coisas. E aí aquele, por exemplo, aquele negócio de instalação lá que você tinha feito, né, cara?

  
  

### **00:08:04**

  

**Aurelio Saraiva:** Aquilo ali é inferido, né? Você só precisa do nome do plugin porque você sabe exatamente onde que tá o qual que é o nome do comando. Então, consegue você consegue montar todo o resto sem precisar passar o comando de stal inteiro por aqui, sabe? Угуm.

**Manoel Jose De Freitas Neto:** Sei, mas é é que eu tava querendo fazer algo no sentido de mostrar como dá uma dá visibilidade para dar skill. Você viu que eu coloquei lá o markd que renderiza skill inteiro, eh, pra pessoa ver o que que ela tá instalando. Honestamente, acho que as pessoas vão ver, não,

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** mas isso daí é meio que dá a a deixar as pessoas dar oportunidade para as pessoas, né? Então as pessoas vão conseguir também queria mostrar todos os books e os agentes. E aí, e aí eu também queria que também queria a possibilidade de pessoas não técnicas pudesse com o comando instalar, tá?

**Aurelio Saraiva:** Uhum.

**Manoel Jose De Freitas Neto:** E aí com isso daria para fazer isso daí?

  
  

### **00:09:05**

  

**Aurelio Saraiva:** Então o com que assim com o com está lá pela backstage, não tem como, sabe? Você pode copiar e colar o comando e ela ela vai e e ela vai fazer isso,

**Manoel Jose De Freitas Neto:** Não é do jeito

**Aurelio Saraiva:** tá? Agora sobre a documentação, tá? O que que eu recomendo? assim, o próprio repositório, ele tem a documentação. Então, o que que eh deveria tá tá organizando era eh que o link para documentação fosse apontado pro pro Techdocs,

**Manoel Jose De Freitas Neto:** plugin do plugin.

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** Techdog do plugin, tá? Quer ver? Deixa eu pegar aqui, deixa abrir. Ah, deixa eu ver. Eh, não.

**Manoel Jose De Freitas Neto:** Дай Так.

**Aurelio Saraiva:** Ah, tá. que tá atualizando a documentação. Então assim, aqui aqui você tem toda a documentação, tá? Então, eh, o, tá vendo até o comando do Harlins aqui, tá? Em cima.

**Manoel Jose De Freitas Neto:** É por isso daí.

**Aurelio Saraiva:** Então, o a URL aqui em cima, tá?

  
  

### **00:10:24**

  

**Aurelio Saraiva:** Eh, ela é padronizada. Então, assim, você consegue chegar, eh, construir essa URL lá no na página, tá? para ele chegar na na tela de descrição do plugin ou da skill, né? Então aí sim, aí na documentação tem todos os detalhes do que a cara, o que que a skill faz, o que que ela não faz, quais são as os hooks, né? Pessoal pode chegar no nos detalhes. Eu acho que não vale a pena entrar tanto nesses detalhes lá no no catálogo ali,

**Manoel Jose De Freitas Neto:** no catálogo, tá?

**Aurelio Saraiva:** é porque senão você vai a interface vai acabar ficando complexa e, né, e muito grande. E eu acho que vai gerar duas documentações, sabe? Uma com uma informação e outra com, sei lá, uma parte diferente. Então é legal que a gente direcionar essa pessoa já para paraa documentação,

**Manoel Jose De Freitas Neto:** E aí vai ficar sentido,

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** tá? Não faz sentido. Faz sentido sim. Não daria até para, sei lá, é que eu não queria que a pessoa ficasse navegando demais, velho.

  
  

### **00:11:20**

  

**Manoel Jose De Freitas Neto:** Não daria para carregar essa documentação dentro do do catálogo.

**Aurelio Saraiva:** lá, cara. Talvez tenha, dá para usar a própria IPA interna do backstage para obter alguma coisa, tá? Eh, não sei, tá? Eh, como vai fazer? Mas assim, cara, assim, eh, são chamadas JavaScript pro servidor, tá? Então ele já tá autentindicado. Teoricamente ele conseguiria bater nessa URL aqui e retornar os dados e abrir onde você quiser,

**Manoel Jose De Freitas Neto:** Abrir direto,

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** Sim,

**Manoel Jose De Freitas Neto:** Não.

**Aurelio Saraiva:** assim, não, não é,

**Manoel Jose De Freitas Neto:** Show de bola.

**Aurelio Saraiva:** cara. Eh, tá dentro, tá dentro do backstage, é, é consumível, sabe?

**Manoel Jose De Freitas Neto:** Entendi.

**Aurelio Saraiva:** E aí que tá tando aí dentro de entidades, tá? Isso fica disponível já via via MCP,

**Manoel Jose De Freitas Neto:** Uhum. Entendi.

**Aurelio Saraiva:** sabe? Porque eh na verdade eh eh eu acho que é onde mais a gente vai utilizar as pessoas vão acabar usando os MCP para perguntar coisas sobre do quê.

  
  

### **00:12:15**

  

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** Aqui o inventário ali,

**Manoel Jose De Freitas Neto:** todo surpreso.

**Aurelio Saraiva:** né, de interface, cara, é mais para ter uma visão global, ver uma uma visão panorama de tudo, eh talvez dá uma explorada, alguma coisa assim, mas no dia a dia a galera vai usar talvez o MCP.

**Manoel Jose De Freitas Neto:** Ah, eu vou usar mal acreditando.

**Aurelio Saraiva:** É, eu uso o MCP já faz, cara, tô usando ele já faz uns três meses já, né?

**Manoel Jose De Freitas Neto:** Mas aí,

**Aurelio Saraiva:** Agora que a gente agora a gente vai liberar ele para para todo mundo,

**Manoel Jose De Freitas Neto:** eh,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** mas aí tem uma coisa que que você falou, que você falou que é certa, tem uma documentação vai ficar esquecida, mas são duas, mas aí são duas documentações diferentes, né? E ali no catálogo eu não tenho de fato uma documentação, eu tenho o que é cada arquivo. Acho basicamente um um render de é um render de de MarkD ali,

**Aurelio Saraiva:** É um é um catálogo.

  
  

### **00:13:00**

  

**Aurelio Saraiva:** Não,

**Manoel Jose De Freitas Neto:** sabe? Eu tô renderizando a skill MD, o Hook, o Hul e tal e tudo mais. Eu não tô de fato documentando as coisas ali. Aí e aí essa e e isso daí é um tipo de é documentação explicando mesmo tudo, né? Como é que você você acha que que que é isso daí? Tipo, a gente junta esses dois, deixa separado.

**Aurelio Saraiva:** essa documentação aqui, ela deveria existir independente, tá? E aí, eh, cara, cada plugin tem sua própria documentação. O que dá para fazer lá no mono fazer alguns enforcement de padronização, né, também para garantir que cada plugin tenha o mínimo de de estrutura. Cara, quem quer, sei lá, instrução de instalação, cartão de comandos, cara, dá para dá para inventar bastante coisa aí.

**Manoel Jose De Freitas Neto:** Ah, não. Não faz sentido.

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** Faz sentido. Que que você acha então da gente deixar eh fazer?

  
  

### **00:14:00**

  

**Manoel Jose De Freitas Neto:** Eu vou eu vou tentar fazer isso. De pegar o catálogo e e pegar essa e na no catálogo, no plugin renderizar a página do plugin. E aí eu acho que que casa muito as duas documentações, tá? Que eu acho que isso dá é porque isso daí é uma documentação diferente de fábrica, é tipo explicando o plugin e tudo mais.

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** Ali é ali é é a renderização das skills e de tudo, porque até vai ser bom pro pros agentes autônomos que é que seja diferente também, porque os agentes autônomos também vai ter os skillos deles, ter, vão ter tudo e também vai ter a documentação dele. Então é bom que a gente case essas duas documentações num canto só,

**Aurelio Saraiva:** Sim, sim. Não. Beleza,

**Manoel Jose De Freitas Neto:** tá?

**Aurelio Saraiva:** fechou então.

**Manoel Jose De Freitas Neto:** Eu vou eu vou entender isso daí. tu tem mais dois minutinhos para te mostrar um problema que a gente já tá tendo que eu queria ver tua

  
  

### **00:14:52**

  

**Aurelio Saraiva:** Claro.

**Manoel Jose De Freitas Neto:** visão.

**Aurelio Saraiva:** diz aí.

**Manoel Jose De Freitas Neto:** Eh, deixa eu compartilhar contigo aqui, gente aqui tá começando a receber diversos diversos inputs de diversos inputs de diversos agentes. É, deixei pro tava eu tava pedindo um desenho aqui de cois para ver se eu consigo explicar mais ou menos o que eu tô o que eu tô querendo dizer. A gente a gente tá tá criando um diversos sistos agentes hoje que fazem a mesma coisa. Então, pega, pega, pega iso do gira, pega, tem que ter o internal client, eh, faz, tem que ter um budget, tem que ter uma memória compartilhada e,

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** e hoje cada um tá sendo refeito basicamente do zero. o mesmo problema que o converso festional agentes e o catelhor agam tendo, por exemplo, só que agora a gente tem agentes autônomos. Eu pedi pro, eu, eu fiz uma pesquisa, só que o o ele o o menino aqui criou criou uma documentação ouvindo, só que vamos lá, deixa eu fazer indo pro mais simplesinho aqui.

  
  

### **00:16:35**

  

**Manoel Jose De Freitas Neto:** Eh, só que aí agora a gente já tá começando a ter algumas questões de de do pessoal pedindo agentes autônomos que de produto, por exemplo, com aquela questão do teste AD.

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** Só que eu já tô vendo que isso daí pode evoluir para um de já evoluiu, na verdade, eles já têm um agente, já querem ter um agente autônomo de design também. Só que eu já tô prevendo que isso aí provavelmente vai ter um agente de dados. um agente de plataforma, um agente de segurança. Isso tudo vai envolver o upstream, que vai ser, poxa, esses caras aqui são só para analisar os problemas que a gente tá tendo, propor as coisas e, enfim, não vai ter código. E aí, beleza? Daqui a pouco, daqui a pouco, na verdade, não, a gente já tem hoje no Dstream o zelador e o key para code review, mas vai que a gente precisa, vai, vai que a gente já avançou aqui e alguém tem a ideia de criar um agente de segurança e vai analisar e corrigir vulnerabilidades.

  
  

### **00:17:39**

  

**Aurelio Saraiva:** Então, mas esse zelador tá fazendo já.

**Manoel Jose De Freitas Neto:** Tá. Então aí é que tá o vai você vai pegar, você vai pegar a minha visão de de para entender tudo. A gente tem um, a gente vai, vai ter um agente de teste de AB, pro, por conta do, do, do problema do Raul. E a gente pode e a gente vai ter o capeló, o capelhó. Aí, gente, a gente quer fazer aqui que o zelador seja o cara que vai fazer, vai ser o o agente gigantesco da Credito, que vai resolver muitas coisas, ou seria melhor a gente pulverizar isso numa arquitetura? mais de agentes, mais de orquestração de agentes ali.

**Aurelio Saraiva:** Eh, o zelador hoje eu acho que ele deveria, é que assim, eh, é que hoje a gente chama de zelador porque ele só tá fazendo manutenção, tá?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Mas no geral ele, cara, ele é um deve, tá? Você pode pensar,

**Manoel Jose De Freitas Neto:** Sim.

  
  

### **00:18:43**

  

**Aurelio Saraiva:** ele não deve, ele recebe uma tarefa e ele executa ela até o final, tá?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Então, cara, não importa da onde é que tá vindo o ticket. Pode ser uma uma iso manual, pode ser uma eixa de segurança, uma de plataforma, de dados, design, produto. Assim,

**Manoel Jose De Freitas Neto:** S

**Aurelio Saraiva:** ele vai simplesmente simplesmente executar. Claro, lá dentro dele ele deveria fazer bifcações, né, do tipo, cara, eh, caminhos aqui, porque, ah, agora eu tenho uma tarefa de produto, então eu tenho, eu vou carregar essa especialidade aqui, agora tem uma tarefa de dados, vou carregar essa outra especialidade. Então, mas eu acho que deveria estar tudo dentro do mesmo da mesma estrutura. Caso contrário, a gente vai, cara, duplicar, cara, uma série de regras. Por exemplo, cara, tem regra para caramba de controle de fluxo, de budget, o IP, recriar tudo isso aí em vários lugares diferentes. A gente vai ter coisas diferentes,

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** eu tava pensando exatamente isso daí, sabe?

  
  

### **00:19:38**

  

**Manoel Jose De Freitas Neto:** Por isso que eu fiquei com a pulga atrás da orelha. Eh, nesse caso, vale evoluir o zelador para ele ser uma fábrica de software ali, para ele ter fluxo vídeo orquestração e dentro dele tem vários sobre gente especializado em

**Aurelio Saraiva:** Eh,

**Manoel Jose De Freitas Neto:** diversas coisas.

**Aurelio Saraiva:** sim. Eh, sim, ele só não tem sobreagente, é assim, na verdade, ele pode ele pode ter agente especializado que eu tô executando, tá? Mas o openhends não abre sobreagente, tá?

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** Ele

**Manoel Jose De Freitas Neto:** mas muito pouco do do dos zelador, tá? do

**Aurelio Saraiva:** do Mas é toda a parte LM é dentro do operente, né? O que tá fora,

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** o que tá fora,

**Manoel Jose De Freitas Neto:** tá.

**Aurelio Saraiva:** o que tá fora é camada determinística, né? controle de wip, controle de telemetria, eh abertura de PR, comit e coisas assim, sabe? Mas assim, tudo tudo roda,

**Manoel Jose De Freitas Neto:** Mas eu não tem.

  
  

### **00:20:30**

  

**Aurelio Saraiva:** tudo roda dentro de um contêiner, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Um container Docker com operands lá dentro com autonomia, sabe? Só que ele não consegue abrir eh tipo OPS não tem capacidade para abrir ainda, né? Subagentes dentro do próprio Loop.

**Manoel Jose De Freitas Neto:** E se a gente fizesse uma camada acima do open e disparasse vários containers? Então,

**Aurelio Saraiva:** Eh, poderia, só que Aí é como que isso vai funcionar no na estrutura do na estrutura do GitHub. Pensa que assim é cada contêiner é uma estrutura docker e eu vou ter que fazer esses doc se comunicarem entre si, sabe?

**Manoel Jose De Freitas Neto:** Não, não,

**Aurelio Saraiva:** Você a

**Manoel Jose De Freitas Neto:** não necessariamente, tá, velho. Não necessariamente, porque eu só preciso de uma camada que consiga disparar o supergente. E aí eu se a gente vai fazer que nem o jogador hoje.

**Aurelio Saraiva:** não, mas ele precisa se comunicar com com quem executou ele, né? Não, não só executar o assim,

  
  

### **00:21:30**

  

**Manoel Jose De Freitas Neto:** Ah, tá.

**Aurelio Saraiva:** disparar, disparar,

**Manoel Jose De Freitas Neto:** Executou.

**Aurelio Saraiva:** disparar o agente é fácil, né? O problema é que para você devolver o resultado, ele precisa comunicar com com um agente que tá de certa forma orquestrando, né?

**Manoel Jose De Freitas Neto:** Ah, mas a gente resolveu isso com salador e o K. Eles se comunicam hoje entre com labels, mas daria para evoluir isso daí.

**Aurelio Saraiva:** Não é como é que tá? Mas comunica pro label, mas assim, eu tô eu tô dentro de um fluxo de de coding, né? que não tô, por exemplo, o zelador abre o negócio, ele para e tem um estado da do PR. Aí o K vai lá faz o negócio, né? E depois elador vem, ou seja, tá parado, né? Só que se eu tiver durante um fluxo de desenvolvimento, né? E eu tenho um loop, o loop de desenvolvimento interno da da execução, eh, eu não posso simplesmente, ah, vou abrir o PR pela metade e vou esperar a comunicação para outra regente, né? Fora que isso seria,

  
  

### **00:22:23**

  

**Manoel Jose De Freitas Neto:** F. Vamos embora.

**Aurelio Saraiva:** o custo disso aí seria altíssimo, né? porque eu perderia inclusive toda a memória.

**Manoel Jose De Freitas Neto:** Sim. Não é um dos problemas inclusive que a gente provavelmente vai ter que são que a memória compartilhada. O pessoal lá de do dos agentes de conversação já tá com esse problema.

**Aurelio Saraiva:** É, então eu tô eh tô olhando a capacidade de usar usar uma branch para como memória do repositório,

**Manoel Jose De Freitas Neto:** Hum.

**Aurelio Saraiva:** tá? É uma uma das técnicas aí, né? Fazer com que ele usa uma branch, né? E usa ela para de memória. Como como eu só tenho sempre um PR sendo executado por vez, eu não teria dois PR sobrecrever na memória ao mesmo tempo, né?

**Manoel Jose De Freitas Neto:** Uhum. Não é uma ideia, pô. Pô, eu vou pensar nisso daí porque eu tava eu tava tentando desenhar um esquema de chafis, velho. E aqui que eu acho inclusive que vai talvez funcione, mas eu eu queria muito talvez vale criar um cara parecido com o zelador, mas para fazer todas essas análises aqui.

  
  

### **00:23:36**

  

**Manoel Jose De Freitas Neto:** Cir não,

**Aurelio Saraiva:** Oi, não fala. C

**Manoel Jose De Freitas Neto:** não. Só tô falando que, tipo, vale, eu acho que vai valer a pena criar um um um velador para produto, sabe? Para fazer análise de código, fazer propor propor melhorias e tudo mais. Que você acha?

**Aurelio Saraiva:** é sim. Só que assim, eu cara, eu não iria com tanta Eh,

**Manoel Jose De Freitas Neto:** Tá fixe.

**Aurelio Saraiva:** com tanta sede assim, cara, nessa parte de produto design ainda, tá? Eh, cara,

**Manoel Jose De Freitas Neto:** Não vou não.

**Aurelio Saraiva:** a galera a galera tá tá fazendo uns testes ali, cara, assim, eh, nem validou, cara, porque assim, não é tão simples pegar o negócio de produto e sair executando o código, sabe? Eu, tipo, eu tenho que saber qual repositório, eu tenho que saber uma série de coisa e a galera não tem noção desse desses pontos, tá? Eu deixaria eles seguirem, tá? Por isso que assim, né, na na conversa ontem que a gente teve de sobre effect ali, né, cara, eu deixaria deixaria a galera seguir fazendo as experimentações deles, né, sem muita interferência, observaria, né, estaria ali junto deles para tirar dúvida e apoiar alguma coisa, né, mas eh eu não faria tanta coisa ainda porque essa parte me parece bastante nebulosa ainda,

  
  

### **00:24:50**

  

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** né,

**Manoel Jose De Freitas Neto:** então uma das coisas que eu pensei foi e eh

**Aurelio Saraiva:** e até até mesmo a parte de testa Test AB, tá, cara? Essa parte do teste AB, cara, para mim é a mais nebulosa que tem, tá?

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** Porque o teste AB,

**Manoel Jose De Freitas Neto:** não, eu eu eu

**Aurelio Saraiva:** a gente tá falando que o zelador tá fazendo, só que o teste AB que tinha que tá fazendo, cara, era lá na camada de produto. Já é a camada de produto que define o teste AB,

**Manoel Jose De Freitas Neto:** Sim.

**Aurelio Saraiva:** não o zelador. Zelador executa.

**Manoel Jose De Freitas Neto:** Ah, o zelador vai só criar o o B. Eu eu expliquei até isso pro Raul, que o zelador vai criar o B do teste, não tipo o teste só.

**Aurelio Saraiva:** Sim, cara. É tipo, teoricamente, cara, o zelador não precisa conhecer teste B, ele é ele é uma tarefa de implementar alguma coisa.

**Manoel Jose De Freitas Neto:** Exato, exatamente.

  
  

### **00:25:26**

  

**Manoel Jose De Freitas Neto:** Mas é uma coisa que eu tô que eu vou até propor ali pro pro Dani pra gente criar um um esquema de evolução de agente, tá? Então, primeiro fazer criar um de repente criar um plugin, criar uma skill antes ali para fazer de fato manual, fazer esse teste, testar se tudo tá funcionando, fazer que nem foi feito com catelhó.

**Aurelio Saraiva:** Uhum. É, cara. E assim, em último caso,

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** cara, a gente pode delegar pro zelador ali abrindo mais, cara. Se a gente fizer fizer o processo, tá? Eh, que eles estão fazendo lá de teste de produto, sei lá, qualquer coisa do gênero. E isso abriu, abriu a iso no repositório, tá? Que é um repositório só, tem que ser, tá? Eh, cara, e o zelador foi até o final e conseguiu executar, cara. Depois a gente vem e automatiza a parte de produto para ser autônomo, né? Então, eh, tentaria azeitar isso aí, porque eu acho que também tem que trazer a capacidade pro zelador lidar com features, tá?

**Manoel Jose De Freitas Neto:** Hum.

**Aurelio Saraiva:** Que hoje ele não tem,

**Manoel Jose De Freitas Neto:** É verdade.

**Aurelio Saraiva:** tipo, ele não, ele não se conecta ao Figma, por exemplo, né? Eh,

**Manoel Jose De Freitas Neto:** É verdade.

**Aurelio Saraiva:** então tem tem alguma algumas coisas que a gente precisa trazer de capacidade. Tem tem que trazer capacidade de MCP para ele, né? que hoje ele não tem.

**Manoel Jose De Freitas Neto:** Tá. Não, eu vou eu vou pra gentear no E agora que o Mateus o Mateus vai chegar aqui,

**Aurelio Saraiva:** E agora

**Manoel Jose De Freitas Neto:** Mateus Teixeira, eu vou mandar ele para vou mandar ele trabalhar. Vou tacar o zerador no peito dele.

**Aurelio Saraiva:** fechou, cara. Eu vou preciso ir lá para para outra ali.

**Manoel Jose De Freitas Neto:** Vai lá, vai lá. M. falou vai,

**Aurelio Saraiva:** F.

**Manoel Jose De Freitas Neto:** mas eu para entender muita coisa.

  
  

### **A transcrição foi encerrada após 00:27:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
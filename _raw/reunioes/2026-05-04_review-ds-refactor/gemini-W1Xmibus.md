# ð Observações  

 mai. 4, 2026

## Review DS Refactor

convidado [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Miranda De Lima](mailto:rafael.lima1@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [Review DS Refactor](https://calendar.google.com/calendar/event?eid=M2Y1ZWZpZzNlMTVqYjAzaWlidDZwMGQyZ2sga2Fyb2xpbmUuYmVuYXR0aUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?usp=drive_web&tab=t.zh3kemjfjugo) 

  
  

### Resumo

Reunião abordou a modernização do Design System com integração de IA e a estratégia para implementação.  
  
**Modernização e IA**  
A equipe modernizou o Design System utilizando Shad CN e IA para espelhamento de código. Essa estrutura garante maior compatibilidade e escalabilidade técnica.  
  
**Processos e Automação**  
Foram discutidos fluxos de automação para manutenção contínua com IA e a necessidade de revisões técnicas. Ficou decidido realizar o code review e o design critique imediatos.  
  
**Implementação e Migração**  
O foco será migrar o repositório para a organização e validar pilotos em produção. O objetivo é a migração das interfaces principais até o final do ano.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Karoline Benatti\] Puxar Critique: Puxar e coordenar design critique com product designers. O time deve revisar os componentes para fechar ajustes finais.
  - \[Carolina Gancev, Aurelio Saraiva\] Planejar Produção: Sentar separadamente para pensar como colocar os novos componentes em produção. Definir um caso piloto para o primeiro teste de migração.
  - \[Karoline Benatti\] Compartilhar Links: Passar o link do repositório para o time de engenharia. Compartilhar as instruções do comando de sincronização semanal 5DS.
  - \[O grupo\] Revisar Dicionário: Analisar o style dictionary para validar a conversão de código web para Android e iOS. Verificar se as sintaxes estão corretas no GitHub.
  - \[O grupo\] Agendar Papo: Marcar conversa mais técnica para revisar as skills de IA. Analisar como as ferramentas de harness estão funcionando.
  - \[Karoline Benatti\] Solicitar Acesso: Pedir acesso à organização Creditas no GitHub via IAM. Usar o formulário FinTech para a solicitação.
  - \[Karoline Benatti, Aurelio Saraiva\] Transferir Repositório: Transferir o repositório do Design System de sua conta privada para a organização Creditas. Aurelio Saraiva deve aprovar a transferência após a liberação do acesso.
  - \[Karoline Benatti\] Atualizar Fluxo: Atualizar o fluxo de processo do design system com a chegada das IAs. Compartilhar o fluxo revisado no canal Design System Factor.
  - \[Aurelio Saraiva\] Mobilizar Revisão: Mobilizar a Guilda de Frontend para fazer a revisão dos códigos. Garantir que os testes de migração sejam feitos em ambiente de staging.

  
  

### Detalhes

  - **Contextualização e Histórico do Design System**: Carolina Gancev iniciou a reunião dando contexto sobre a iniciativa do Design System, que ela e Aurelio Saraiva têm tentado impulsionar desde o ano passado, mas sem grande tração, pois dependia de trabalhos paralelos (side jobs) de frontends e designers. O Design System legado, chamado Greenstone, estava desatualizado, sem manutenção no Figma há três anos, e não era "AI readable" (legível por IA), conforme testes de estresse realizados com diversas ferramentas. A chegada de Karoline Benatti, uma especialista em Design System, e a decisão de usar a biblioteca Shad CN para refatoração, impulsionaram o projeto nos últimos dois meses ([00:00:45](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.r8qbfgsvovzp)).
  - **Status da Refatoração e Próximos Passos Iniciais**: A refatoração resultou em novos componentes já disponíveis no Git, sendo os próximos passos essenciais a realização de um \*design critique\* com os \*product designers\* para ajustes finais e um \*code review\* pela equipe de engenharia, pois as responsáveis não são engenheiras ([00:02:01](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.ktffnwt0jzih)). Carolina Gancev e Aurelio Saraiva precisariam planejar separadamente como colocar os novos componentes em produção, substituindo o que está em uso atualmente. Karoline Benatti foi convidada a detalhar o estado atual e as próximas etapas ([00:03:13](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.afde5jz4r94x)).
  - **Metodologia e Testes de Estresse para a Nova Estrutura**: Karoline Benatti explicou que a inteligência artificial (IA) foi usada para tornar o Design System mais compatível com o Shad CN, biblioteca escolhida pela equipe de frontend ([00:03:13](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.afde5jz4r94x)). Foram realizados testes de estresse com três bibliotecas distintas, e a que mais performou foi uma estrutura intermediária que combinava a estrutura do Shad CN com tokens mais semânticos, facilitando o uso do design. Essa biblioteca vencedora é a base da nova estrutura ([00:04:23](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.udt9elt80ab6)).
  - **Estrutura de Variáveis e Uso de AI para Espelhamento de Código**: A nova estrutura de variáveis possui uma dinâmica similar à do Shad CN, incluindo uma paleta de primitivos, tokens de marca (para Creditas e submarcas), e modos de visualização (light/dark) e responsividade ([00:05:32](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.r3tb83iq19mp)). Karoline Benatti utilizou o MCP e o \*code connect\* do Figma, ligados ao \*cloud\*, para vincular os componentes do Figma diretamente ao GitHub, validando se a IA estava espelhando corretamente o código ([00:06:46](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.b9n931ijrr8x)). O objetivo é que o Figma seja a fonte da verdade para tokens, valores e componentes, sendo o código espelhado com ele ([00:08:06](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.mtvlzo4qhmvu)).
  - **Funcionalidades no Código e Necessidade de Revisão de Engenharia**: O sistema já possui todos os componentes codificados em TSX e espelhados no Storybook, com os tokens e propriedades definidos. Karoline Benatti destacou que o \*Cloud\* gerou um \*style dictionary\* para traduzir o código do Shad CN (uso web) para Android e iOS, algo que precisa ser revisado pela equipe de engenharia para validação ([00:09:15](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.3zfbcng478ra)). A documentação (arquivos MD) e as diretrizes de uso, geradas com a ajuda da IA, também precisam de uma análise mais técnica ([00:11:50](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.rz99huv994hn)).
  - **Automação e Manutenção Contínua com IA**: Aurelio Saraiva expressou entusiasmo com o uso da IA para acelerar a padronização de componentes web, observando que o maior desafio é a manutenção contínua, não a criação inicial ([00:14:20](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.dv7x0ptvmv9n)). Manoel Jose De Freitas Neto sugeriu criar um ciclo de \*critic loop\* para que a IA possa se autocorrigir, além de usar o ZOD para validar esquemas de atributos, o que ajuda na inferência e na validação pela IA ([00:16:30](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.pkb48efefx16)). Karoline Benatti confirmou ter comandos de \*sync\* semanal que atualizam o código com o Figma e também sincronizam com o Shad CN sem alterar customizações locais, e a ideia é transformar isso em plugins que ensinarão a IA a usar o Design System ([00:18:10](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.s2vutnfot58j)). Aurelio Saraiva sugeriu que os processos sejam automatizados, talvez no GitHub, para não depender de uma única pessoa, e que venha para \*code review\* apenas o \*merge\* final ([00:20:22](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.kflscn4e1d6d)).
  - **Discussão sobre Casos de Uso em Produção e Próximas Revisões**: Em relação a casos de uso em produção, Carolina Gancev mencionou o novo Cartão e o novo Auto Equity como possíveis pilotos, embora o Auto Equity seja estratégico. A preocupação principal de Aurelio Saraiva é evitar discrepância de layout entre telas ([00:21:33](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.yfdkkzvc4vir)). Foi decidido que o próximo passo imediato é o \*code review\* e o \*design critique\* ([00:22:34](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.9ge1eklvf3jo)). Carolina Gancev propôs que, após a convergência, ela e Aurelio Saraiva pensem em um caso de teste e, futuramente, em uma estratégia de migração para que as principais interfaces em produção usem o novo DS até o final do ano ([00:23:28](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.l2g4sj8si3jo)).
  - **Alinhamento das Revisões e Autonomia para o Design System**: Aurelio Saraiva enfatizou a necessidade de envolver alguém do frontend para testar a migração e analisar o esforço necessário, já que o código legado (Acredit) é desconexo e pode exigir reescrita ([00:24:22](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.px66nk7rp1bd)). Carolina Gancev sugeriu que as equipes usem as próximas duas semanas para concluir o \*code review\* e o \*design critique\* ([00:25:27](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.s6mr2f74jp2k)). Aurelio Saraiva também levantou a importância de estruturar o repositório para garantir autonomia total ao design no uso da IA, sem depender de um desenvolvedor dedicado para manutenção, sendo o \*code review\* o ponto de controle para o \*merge\* ([00:26:22](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.ld6t6tvyf4x2)).
  - **Questões Práticas do Repositório e Próximas Etapas Concretas**: Karoline Benatti mencionou que o repositório está em sua conta pessoal, pois ela não tem acesso à organização Creditas no GitHub, mas Evandro Chimatti de Camargo e Aurelio Saraiva confirmaram que é possível transferir o repositório para a organização e orientaram Karoline Benatti a solicitar acesso via IAM ([00:28:23](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.b1lekqhqcvcj)). Karoline Benatti também expressou preocupação com a migração do Greenstone e dos muitos componentes locais existentes, reconhecendo que inicialmente o sistema poderá se tornar um "Frankenstein" ([00:31:12](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.7zvrp0e6hy1x)). Os participantes concordaram em centralizar as comunicações no canal do Slack "Design System Factor" ([00:32:24](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.l5hqqil4rvd2)).
  - **Conclusão e Plano de Ação Final**: Carolina Gancev sintetizou os próximos passos: Karoline Benatti solicitará acesso ao GitHub, migrará o repositório, e após aprovação de Aurelio Saraiva, a revisão começará. Karoline Benatti deve iniciar o \*design critique\* com os \*product designers\* (solicitando \*pré-work\* devido ao tamanho da biblioteca). Aurelio Saraiva mobilizará \*frontends\* para o \*code review\*. O objetivo é convergir essas revisões em duas semanas, e Carolina Gancev e Aurelio Saraiva planejarão um caso de teste para a migração em paralelo ([00:33:58](https://docs.google.com/document/d/1x9665RAASKItLK8El7IkQtL9xMMk4anDxHmW1Xmibus/edit?ouid=108913238464406425154#heading=h.a7q4guhcusyf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=M-k1XTW_qkdkJVNPzgupDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 4 de mai. de 2026

## Review DS Refactor - Transcrição

### 00:00:00

   
**Carolina Gancev:** Eh, e aí quando o Evandro e o Rafa, se eles chegarem, a gente passa o contexto, tá? Eh, obrigada aí todo mundo por ter vindo. A gente mudou o horário, acho que ficou melhor agora, né? Aí é para dar um contexto aqui para pra Aurélio, né? Que que que aconteceu no nos últimos? Acho que eu e o Aurélio desde o ano passado a gente vem tentando puxar essa frente de design system aqui, eh, sem muita atração, porque, enfim, todo mundo fazendo side jobs, né? Não é, não é um time que a gente montou. A gente tava pedindo encarecidamente para as pessoas, pros fronts e pros designers fazerem trabalhos paralelos aqui.  
**Aurelio Saraiva:** Não implorando,  
**Carolina Gancev:** Implorando aqui. Oi,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** Evandro, bom dia. Eh, acabamos de começar, tô dando um contexto. Bom, eu e o Aurélio desde o ano passado a gente vem tentando aí engajar product designers e frontends numa refatoração do Design System, mas a gente nunca conseguiu dar muita atração no tema porque é isso,  
   
 

### 00:00:45

   
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** a gente tava pedindo para as pessoas fazerem side jobs e e conciliar ali com que todo mundo tinha que entregar. era mais difícil até que eh chegou a IA e chegaram as conexões MCP todas. E a gente e aqui do lado de design pelo menos a gente já sabia que o nosso design system ali, o Green, eu vou falar de Greenstone que é o nosso design system legado e a gente vai dar um outro nome pro nosso novo aí. Então o Greenstur a gente sabia que ele tava legado porque fazia três anos que a gente não dava manutenção para ele no Figma e a gente sabia que ele não era AI readable de forma alguma. Tanto aqui dos testes que a gente tentou fazer com Figma, com Lovable, a gente fez alguns testes de stress, nunca dava certo. Até com o próprio cloud design não tá dando certo, tá pessoal? Novidades aí no no que a Carol montou e que é e readable não tá dando muito certo, mas é porque eu acho que as ferramentas de prototipação, elas ainda vão evoluir muito, né? Acho que a gente tá vendo o comecinho delas agora. E aí, com a chegada de tudo isso e com a chegada da Carol no time, a Carol é uma expert design system e ela gosta muito de fazer isso, ela abraçou a causa e falou: "Dá aqui que eu vou vou ressatorar".  
   
 

### 00:02:01

   
**Carolina Gancev:** Eh, e ela se juntou com o Evandro, o Evandro tava fazendo todas as conexões ali, testando MCP. Aí o time de fronte já tinha decidido a library, né, que a gente ia usar, que era o Shad CN. E aí a gente então nos últimos dois meses mais ou menos, a Carol vem trabalhando aí nessa refaturação, finalizando agora, né? Eh, vou passar para Carol contar um pouco do que que foi aí, qual que é a ideia aqui, tá? Acho que a Carol conta um pouco do que ela fez e o estado que estamos hoje. Então, nós temos novos componentes eh que já estão no Git, que eh precisaria e agora o próximo passo é fazer um design critique com os product designers pra gente fechar essa essa parte aqui e fazer ajustes sinais do nosso lado. E o time deve fazer um code review ali de tudo que a Carol conseguiu pôr diretamente no Git por meio do cloud, né? Lembrando que nós não somos eh engenheiras. Então, eu acho que é super importante essa revisão de do time aqui de engenharia. E uma vez que os que a gente faça essas revisões e chegue num denominador comum dos dois lados, aí próximos passos é fazer o lançamento oficial do nosso novo design system e começar os trabalhos que eu acho que é onde vai dar mais, vai ter mais esforço.  
   
 

### 00:03:13

   
**Carolina Gancev:** E talvez eu e o Aurélio a gente precisa sentar aqui separado e pensar como a gente coloca tudo em produção, né? Então, como a gente traz eh os novos componentes para pro que tá em produção hoje. Então, Carol, se puder contar aí um pouquinho e mostrar pro pessoal em que pé estamos, por favor. M.  
**Karoline Benatti:** Boa. Não vou me alongar muito aqui no processo, né, de como que foi, como que foi montar tudo isso com o cloud, mas a ideia foi utilizar essa inteligência artificial para poder entender como que a gente deixaria o nosso design system mais compatível, né, com o Chat CN, pra gente conseguir aproveitar essa biblioteca que já existe e usar no nosso design system, né? Então, eh, primeiro eu comecei fazendo ali um teste de stress com as com três bibliotecas para entender, eh, o que que funcionaria melhor, né? Então eu peguei a biblioteca pura do Chad CN só eh usando o team generator lá pra gente trocar pelos nossos tokens de cor. Fiz uma biblioteca nova do zero, eh, com os tokens e as variáveis numa estrutura semântica bem granular, assim, que a gente entende do lado de design que funciona bem para aplicar nos componentes e a gente conseguir entender melhor como aplicar isso nas telas.  
   
 

### 00:04:23

   
**Karoline Benatti:** e fiz uma meio termo assim, né, que foi utilizando a estrutura do Chat CN, mas trazendo eh os tokens um pouco mais semânticos, porque a estrutura do Chat CN ela é bem genérica assim, né, a a as variáveis dele, né? Então a ideia foi trazer uma coisa um pouco mais estruturada para que a gente conseguisse compatibilizar com o Chat CN e ao mesmo tempo trazer esse uso de design, né? Então, eh, nesses testes de estress, essa biblioteca meio termo meio que ganhou assim todas as os testes que eu consegui fazer. Fiz com FMA Make e com o Cloud também. eu meio que dei uma telinha para eles e falei: "Ó, eh, reproduz essa tela aí e vamos ver o que que acontece". E essa biblioteca meio termo foi a que mais performou melhor, assim, né? Então, eu utilizei essa biblioteca para poder fazer eh a nossa estrutura. Então, vou mostrar aqui um pouquinho para vocês como que ficou isso no Figma e o que que eu consegui fazer aqui também com o eh com esse espelhamento no código, né? Porque eu acho que a ideia foi validar isso o tempo todo para ver se putz aí aí tava tá valendo isso bem. Eh, como que a gente monta esses componentes ali no no código também, né?  
   
 

### 00:05:32

   
**Karoline Benatti:** Então, a nossa estrutura aqui de variables ficou eh com uma uma eh dinâmica bem parecida com a do ChatCN, né? Então, a gente tem uma eh uma paleta de primitivos aqui, onde a gente vai ter todos os valores de tokens possíveis que a gente poderia utilizar. A partir dos primitivos, a gente teria os tokens de marca aqui, né? Então, a gente consegue trazer a nossa marca da Creditas ou qualquer outra marca que a gente que a gente queira trazer para cá, até outras submarcas, né, da da Acreditas que a gente queira trazer para produtos específicos, a gente consegue setar as cores aqui, eh, e tokens, não só de cor, né, mas também de fonte, de borda, de espaçamento, tudo que a gente precisa aqui do CHCN para conseguir eh escalar aqui os nossos componentes. E aí é meio que vai usando, né? Então, a primitiva é a base, a brand usa do primitivo, o molde ele vai usar da brand pra gente entender quais modos que a gente tem aqui de visualização, né? light dark. Se quiser trazer outros modos também scale o que a gente queira trazer, a gente consegue. E a parte de responsividade também, ela bebe aqui da da estrutura de brand, né, onde a gente tem para eh os tokens de espaçamento, tipografia, basicamente para desktop mobile.  
   
 

### 00:06:46

   
**Karoline Benatti:** E aqui também a gente pode trazer outras coisas, né, que eu acho que no app, principalmente a gente tem esse essa necessidade de trazer zoom diferente, né, para quem quer para quem precisa de de mais um ali para utilizar, a gente consegue trazer isso aqui nos eh nas variables de de responsivo. Então, pro uso de design, o que que eu fiz? Eu fui pegando eh da dos kits que a gente tinha ali de exemplo do do Chad CN e eh montando os componentes aqui de acordo com o nosso uso, né? Então, a gente já tem uma certa prototipação aqui. Eu fui testando aqui com usos do nosso usos reais, né, da nossa plataforma e com quatro ou cinco componentes de eu tô dando um exemplo do card aqui, que foi o que eu mais explorei, tá? Mas com quatro ou cinco componentes eh globais aqui de card, a gente consegue atender bastante o que que a gente usa aqui na plataforma. Eh, a partir disso, dos componentes aqui, né, eu já fui fazendo o já fui linkando aqui o MCP e o code connect do do Figma, eh, com o cloud ali, né, que ele já liga o nosso componente aqui do Figma com o GitHub. Então, eh, fica mais fácil também para para inspecionar aqui os componentes que a gente fizer a partir desses caras e também usar o GitHub como fonte da verdade, né?  
   
 

### 00:08:06

   
**Karoline Benatti:** Então, a ideia é que o Figma seja fonte da verdade de tudo assim, né? De tokens de cor, valores, componentes que a gente vai ter para para utilizar, o código esteja espelhado com esse com esse Figma. E a gente também tem um storybook para conseguir fazer essas validações, entender todas as propriedades que tem cada componente para utilizar. E aí eu quero mostrar também para vocês como ficaram eh essas coisas no código aqui, né? Porque quem foi me falando aqui como é que faz isso foi o Cloud. Então eh eu não sei se está certo, se não tá certo, mas ele utilizou eh toda a CLI do CHEDCN para poder fazer esse link, né? Então eu fiz um agente lá no no Cowork que ele faz o Sync semanal do Design System. Então ele pega ali o ele lê o Figma, vê as difs ali que tem, se a gente trocou algum token, se a gente fez algum componente novo, ele me dá um push para eu para eu jogar lá no no terminal e fazer o commit aqui pro pro GitHub. Eu vou passar esse link para vocês depois, que eu acho que é aqui que fica o lugar principal que a gente precisa desse olhar de engenharia, né, para ver se putz, isso tá fazendo sentido, não tá fazendo sentido.  
   
 

### 00:09:15

   
**Karoline Benatti:** Mas a ideia aqui que a gente já tem todos os componentes já codados aqui no no TSX, né? E isso aqui já tá também espelhado lá no storybook. Então, a gente já tem todos os componentes aqui. O card, por exemplo, ele já tá codado aqui no no storybook com todos os nossos tokens, todas as propriedades. Claro que isso aqui tá bem básico ainda, né? a gente vai precisar eh trazer casos de todas as histórias de uso aqui, ligar e desligar essas propriedades para conseguir ficar uma documentação eh mais robusta, tanto pros designers conseguirem consumir para utilizar na tela, quanto pro dev também conseguir eh instalar e utilizar esse componente aqui nas telas que a gente for usando, né? Outra coisa legal também é que o Cláudio conseguiu me trazer é um é um dicion, como é que ele chamou? eh style dictionary, algo assim, que ele consegue eh traduzir, né, o código ali do do ChadCN, que ele é para uso de web também para utilizar em Android, iOS. Então, a gente tem dentro do Figma já as sintaxes. Eh, cadê? Alô, Figma. Aqui a gente tem dentro do componente, das variáveis aqui, todas as sintaxes que a gente precisa para utilizar tanto em web quanto Android, quanto em iOS.  
   
 

### 00:10:37

   
**Karoline Benatti:** E isso já tá espelhado lá no no GitHub também. Então, eh também gostaria da do apoio de vocês pra gente dar uma revisada nisso para ver se é verdade, né? Porque o Cláudio falou que dá para fazer, mas eu não sei se realmente faz eh acontece isso, porque eu não consegui testar. A único teste que eu consegui fazer foi um HTML que eu pedi pro pro cloud montar para mim os componentes para ver se aquilo tava funcionando num ambiente real assim, né, que eh em produção. Então, acho que de uso de de design é mais ou menos isso. A gente consegue utilizar esses componentes aqui para fazer as telas. A ideia agora é expandir, né? Eu já tô com quase todos os componentes aqui, só preciso dar uma um tapa na tabela que ela não ficou eh tão eh intuitiva assim de como que a gente usa pro design, mas a gente já tem também aqui todos os casos de uso que a gente poderia ter dentro dos nossas da nossa plataforma e mais um outro componente aqui de gráficos também que tá faltando fazer, mas de resto já tá tudo pronto. É, agora terminando essa reunião, eu vou fazer o sink de novo só para ver se tá tudo certinho, mas eu acho que vocês já conseguem pegar esses links e e conseguir dar uma revisada ali para ver se isso tá funcionando, que que tá faltando, como que a gente consegue utilizar, né?  
   
 

### 00:11:50

   
**Karoline Benatti:** E e é isso. Eu acho que tá faltando só isso aqui pra gente terminar de fazer e a documentação, né, pra gente conseguir ter isso tudo certinho lá no no storyebook, conseguir utilizar. E também eh o Cláudio me deu uma série de de documentos ali MD, né, para putz como que a gente usa esse design system e tudo mais, como que quais são a a as diretrizes, os princípios, as estratégias, os plugins ali, né, de design e skills que eu consegui montar junto com ele pra gente fazer esse s e tudo mais. Então, eh, não sei se você, a gente poderia marcar um papo mais técnico assim para dar uma passada por essas skills, ver como é que elas estão funcionando e pensar naquele harness também, né, pra gente conseguir montar ali uma documentação bem completa e bem eh robusta de como que o front espelha ali o design dentro das diretrizes que a gente tem, né? Então, acho que passando rápido, é mais ou menos isso, gente. Ah, também deixa eu falar para vocês, eu montei aqui o eh o gira, né? Então, eu tenho aqui no design system, eu já dei uma reestruturada aqui em todos os épicos que a gente precisa para poder fazer todas essas atividades, né?  
   
 

### 00:13:02

   
**Karoline Benatti:** Tudo que a gente já fez, como que a gente vai fazer documentação, trouxe alguns épicos novos aqui, mudei um pouco aquela aquele planejamento que a gente tinha, mas isso já aqui já tá totalmente em andamento, né? Tem bastante coisa que já tá feita dentro de cada uma dessa, de cada um desses épicos. E aí aqui é entender eh talvez como que a gente faz, né? quem que vai ser um engenheiro responsável assim para ajudar a gente com esses reviews e entender como que a gente distribui essas tarefas também. Por enquanto eu botei tudo para mim, mas tem coisa de engenharia aqui que eu também não sei se se tô fazendo direito, né? Mas depois a gente também pode dar uma passada aqui para ver como que isso pode funcionar.  
**Carolina Gancev:** Boa. É, queria ouvir vocês um pouco e acho que o chudu para essa reunião é a gente sair com  
**Karoline Benatti:** Вот.  
**Carolina Gancev:** esse esse plano de ação. Quem de engenharia pode ficar responsável e como que a gente coordena esses reviews todos. Yeah.  
**Aurelio Saraiva:** Bom, legal. Eh, bom, acho que é sensacional aí, tá? Eh, eu acho que essa parte do da IA, ela vai acelerar bastante essa parte de componentes webs aí, né, que a gente precisa padronizar, né, e talvez seja nosso funcionário de fronte para manter o negócio atualizado que a gente nunca teve, né, né?  
   
 

### 00:14:20

   
**Aurelio Saraiva:** E que assim, o problema não é criar, né? O problema é manter depois, né? Criar, a gente vai lá e cria rapidinho, depois é manter. E aí eh, eu acho que, por exemplo, da estrutura que o que o Cláudio criou ali, tá? Eh, eu não cheguei a olhar ali, tá? Mas muito provavelmente a gente vai vai acabar seguindo o que o que ele propôs ali com pequenos ajustes, tá? Eh, o que só v o que a gente vai só vai ter que rever e entender melhor, né? Eh, a criação da toda a estrutura é uma coisa, então tá OK, perfeito. Mas como que funciona a retroalimentação ao longo do tempo, né? Então, ao longo do tempo é que eu preciso manter a consistência de retroalimentação, né? Eh, do da própria IA alimentando e voltando isso aí, né? E não só a criação. A criação é muito fácil, né? Eh, para ir a, né? Avalia, cria do zero, mas depois manter isso atualizado. É que a gente vai ter que só estudar, talvez tenha que refinar alguma algumas estruturas, né?  
   
 

### 00:15:15

   
**Aurelio Saraiva:** para poder garantir que a Ia não se perca na hora que ela tá atualizando a informação, né? Eh, é isso. Qu deixar fala  
**Manoel Jose De Freitas Neto:** Pô, eu ia falar exatamente, eu ia indo nessa linha. Ô, Aur,  
**Aurelio Saraiva:** mal.  
**Manoel Jose De Freitas Neto:** o, eu tava falando com a Carol, eu até passei uma skill chamada impecable para ti. Car, não sei se você conseguiu dar uma olhada, porque ela basicamente que gera um harness próprio para pra nossa aplicação, para qualquer qualquer front end. E uma e uma coisa que eu acho legal pra gente falar exclusivamente ali de harness e de evolução contínua disso tudo, é a gente criar um ciclo de realmente criticar de da própria enfinar e a criticar o design, fazer um critic um loop de um, como é que é o nome? Critic loop para que ela consiga ela ela mesmo consiga se autocorrigir, sabe? E uma coisa que eu já vi, Carol, que você me mandou o link do do Storybook, é que cada, eu não sei se todos, mas eu vi que a maioria tem aquele Docs MT que fala sobre o que foi o que o Cláudio fez, né?  
   
 

### 00:16:30

   
**Manoel Jose De Freitas Neto:** Isso também é muito bom pra própria, pra própria IA, pro próprio Harner da IA, para ela saber como que aquele componente tem que ser utilizado, que uma coisa é você criar, outra coisa é ela ensinar para ela, né? E aí, exatamente isso. Acho que a gente pode criar um E aí eu não sei se a gente pode, Evandro, colocar no no agente que harness lá ou colocar em algum outro lugar pra gente realmente ter um algum comando de critica e aí ele gera um um MD de auditoria passando todo passando por todos esses esses documentos que que a gente tem. E aí no na em qualquer parte de a gente pode colocar isso e aí a gente vai ele vai se autocorrigindo, sabe? Uma das coisas que isso pode, isso ajuda é fazer a ensinar o desenvolvedor a fazer isso e também ele se ele ele se autocorrigir, né? Então, tipo, ele vai ter uma memória ali fixa dele que eu vou, isso aqui tá errado, isso aqui não deu certo. E aí a gente pode, e a gente pode fazer isso de diversas formas. Pode ser via eles, ele mesmo fazendo, pode ser um arqu. E aí, e aí seguindo essa linha, como a gente tá fazendo como a gente tá usando completamente chat, a gente pode colocar pra gente utilizar o ZOD e externalizar esses esquem os esquemas de atributos para ele, para que a IA faça a inferência do que o faça a validação do esquema justamente para dizer, ó, isso daqui você não pode, aquilo dali você não pode.  
   
 

### 00:18:10

   
**Manoel Jose De Freitas Neto:** E ela vai se autocorrigindo, sabe? que é uma foi duas foi as duas principais coisas que eu pensei ali quando a gente tava falando de hardness pra gente ensinar esse design para para sabe?  
**Karoline Benatti:** Boa. Sobre esse ponto, eu tenho três coisas encaminhadas aqui. Eu vou mostrar para vocês. coisas encaminhadas aqui. Eu vou mostrar para vocês. Eh, tem esse esse esse comando aqui de 5DS semanal, onde realmente é o que vai servir pra gente manter o código sempre atualizado com Figma, né? Então esse esse comando aqui ele tem toda tem as instruções aqui, eu posso passar para vocês depois certinho, mas a ideia é que com um comando de tipo des S5, a gente consiga fazer com que aí a lei ali, o Figma atualize os componentes ali no código, dê os difs pra gente, né? Ele vai dar um relatório ali de tudo o que mudou, o que que aconteceu e atualiza no storybook. Outro sync que vai acontecer também é o syc com o shedn, porque se o shedcn, por exemplo, trouxer algum update de componente, o componente novo ou alguma coisa nova que aconteça ali na biblioteca, ele espelha aqui pro nosso código e não muda na nossa customização.  
   
 

### 00:19:19

   
**Karoline Benatti:** Então ele só vai mudar a estrutura ali do componente no código, mas tudo que a gente aplicou de token, espaçamento, tudo o que a gente eh levou ali para cada componente, ele vai manter a nossa customização também. E a ideia é transformar isso em plugins, né? Então, por exemplo, eu tenho plugin aqui, Creditas DS, que ele já tem uma série de skills aqui, onde essas skills que vão ensinar e aar como que usa o nosso design system, né? Além de ter eh os plugins que fazem ela poder utilizar ali o Figma, poder eh mexer ali na nossa nas nossas estruturas, é aqui que vai ter todos esses eh aprendizados assim, né, que a IA vai ter para ela conseguir utilizar da melhor forma eh os nossos componentes e os nossos tokens, né? Então essa é meio a ideia. Ainda não tá 100% pronto, mas a gente também pode ter um, eu acho que deveríamos, né, ter um papo técnico aqui para olhar e falar: "Putz, tá fazendo sentido?" Não tá. Que nem eh você tinha até olhado, né, mano? Uma da das skills ali que eu que eu te mandei, ela tava muito comprida. Então acho que a gente precisa separar isso em em tarefas menores assim, né?  
   
 

### 00:20:22

   
**Karoline Benatti:** pra gente ter skills mais robustas e específicas para cada tipo de tarefa que a IA faz aqui.  
**Aurelio Saraiva:** Nossa,  
**Manoel Jose De Freitas Neto:** Tu tá no mudo agora. Yeah.  
**Aurelio Saraiva:** falando sozinho aqui. Eh, eu ia comentar ali, né, que assim para uma para uma para uma vez zero, né, eu acho que tá no no cloud cork, é OK assim, né, mas eu acho que talvez a gente precisa dar um passo além aqui, que é isso precisa estar talvez em processos automatizado, né, e não depender, né, eh, da Carol ir lá e apertar o botão na máquina dela, né, eh, algum processo automatizado, né, que aí aí que tá, a gente pode criar com no GitHub mesmo esse processo todo, tá? E e só vem a parte de code review para eh acho que ele fazer o merge,  
**Evandro Chimatti de Camargo:** Да.  
**Aurelio Saraiva:** né? Então acho que esse é um ponto. Ah, o outro eh eu ia perguntar do dos próximos passos, né? Tipo onde que a gente tem us para testar isso, né? Dado dado cenários que a gente não tem nada muito novo ou saindo, né?  
   
 

### 00:21:33

   
**Carolina Gancev:** você diz eh case real em produção.  
**Aurelio Saraiva:** Sim. Ou a gente tá pensando em fazer só testes  
**Carolina Gancev:** É isso, ó. A gente tem o cartão que tá saindo eh ali.  
**Aurelio Saraiva:** ainda.  
**Carolina Gancev:** Ele já tá inclusive no novo CMS ali do time do appisa nova saindo e vai sair com certeza porque agora depois que a gente cons agora a gente semana passada a gente conseguiu pôr eh alguns testes de introdução, em breve a gente vai começar a evoluir as features que tem lá. Eh,  
**Aurelio Saraiva:** Mhm.  
**Carolina Gancev:** o novo auto equity que tá saindo também. A hub vai ser codada em  
**Aurelio Saraiva:** É, mas aí aí é uma uma dúvida.  
**Carolina Gancev:** breve.  
**Aurelio Saraiva:** Eh, a Rubicada com o novo design, isso vai ser diferente com em termos de layout com restante dos componentes visualmente?  
**Carolina Gancev:** Mais ou menos. É médio.  
**Aurelio Saraiva:** Porque a minha preocupação é a gente ter uma uma eh discrepância de layout.  
**Carolina Gancev:** É.  
**Aurelio Saraiva:** Aí, por exemplo, eu tô navegando com uma uma certo estilo, aí de repente cai numa tela que tem um estilo diferente e aí pulo para uma outra tela que volta por estilo, né?  
   
 

### 00:22:34

   
**Carolina Gancev:** Eh, eu acho, Auréli, que aqui a gente, o próximo passo imediato é review. Então, code review, design critique. A gente vai andar em paralelo.  
**Aurelio Saraiva:** M.  
**Carolina Gancev:** Uma vez que a gente chegar nesse ponto de com convergência de, beleza, revisamos o código, tá OK? Revisamos os componentes, tá OK? Aí a gente começa a falar sobre como eh fazer as transições em produção.  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** E aí eu acho que a gente tem que pegar um user case realmente para fazer um primeiro teste e talvez o novo Autoex seja ele, não só a hub, mas todo. Aí a gente precisa pensar aqui, tá? Porque é um é um lugar que tá em constante evolução. Então talvez o novo AutoC seja o nosso piloto ou não. Ah, o novo Autoect é muito estratégico, não vamos usar isso para piloto. Vamos pegar uma coisa menor. Vamos ver. home não tá tendo nenhum desenvolvimento de de coisa nova em home e e a originação tá  
**Aurelio Saraiva:** Ja.  
**Carolina Gancev:** andando bem, pô. E se a gente pegar e transformar a jornada inteira de home pro novo DS,  
   
 

### 00:23:28

   
**Evandro Chimatti de Camargo:** О.  
**Carolina Gancev:** já que a gente não tá evoluindo nada lá, né? Mas aí eu acho que é um trabalho mais meu e seu paraa gente entender capaste e entender também essa  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** estratégia com os líderes de comunidade, se faz sentido entrar lá, porque talvez tenha que tirar a atenção de uma ou duas pessoas para focar nessa migração. Eh, de qualquer forma, a gente vai ter que fazer a migração até o final do ano. Acho que todas as as interfaces introdução, pelo menos, vão precisar migrar ou as principais interfaces para que a gente possa usar o cloud design, usar o cloud code, senão a gente vai ficar só MCP, Figma e e não vai pôr nada em tradução, entendeu?  
**Aurelio Saraiva:** Não, legal.  
**Carolina Gancev:** Mas eu acho que esse é um próximo passo.  
**Aurelio Saraiva:** É, não,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** legal.  
**Carolina Gancev:** vamos primeiro fazer a review, garantir que tá tudo certo e aí eu e você a gente e de repente leva ali no comitê de ProTEC  
**Aurelio Saraiva:** Vamos,  
**Carolina Gancev:** Leadership com as outras lideranças para entender com eles também a melhor forma da gente fazer essa esses testes e a a migração.  
   
 

### 00:24:22

   
**Carolina Gancev:** No.  
**Aurelio Saraiva:** tá legal. Eu acho que aí também um pouco uma etapa antes da gente avançar até no comitê, Carol, talvez no comitê a gente pode até comentar com o pessoal, mas a gente tem que ver alguma pessoa de de frontend para já fazer um teste e pegar alguma dessas aplicações e ver como que a gente faz a migração, porque a gente precisa analisar o esforço, né? Porque assim, o o design da acredita tá usando acredit, né? Que é um padrão totalmente desconexo da da comunidade praticamente, né? E eu preciso, a gente vai precisar criar uma skill, né, alguma, algum processo, né, que converta aquilo, né, para um padrão novo. Eu praticamente eu vou reescrever a tela inteira, né, e precisa ser revisada bastante coisa, tá? Então, a gente precisa fazer alguns testes em stage para entender qual o tamanho de impacto, né, da do do processo, né, e até eh da viabilidade, tá? Por eh em alguns testes que eu tava fazendo aqui assim, dependendo da como o código tá, nem a Ia salva, sabe? Nem aí se resolve. Por quê? Porque precisa de muita documentação, muito mapeamento, né?  
   
 

### 00:25:27

   
**Aurelio Saraiva:** Então a gente precisa entender alguns usades. Então o legal a gente pegar algumas pessoas aí de ambiente de de stage, tá? Pra gente fazer uns testes também e a gente refinando as skill, né? Eh, antes de avançar, talvez com um ponto de vamos priorizar, né? Mas dá um trabalho nosso aí depois,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** tá?  
**Carolina Gancev:** é, vamos, vamos fazer assim, então, vamos seguir com a review. Aí o, o meu ponto é aqui no time de design, como vai funcionar a nossa review? A gente vai puxar um critique com o time em que o time inteiro vai ser um préwork de olhar os componentes e trazer ali pontos de melhoria. E aqui é muito do lado do design, da usabilidade no Figma, de como estão as variáveis, etc. Eu acho que tem que ter esse trabalho do lado de vocês. Aí eu não sei com quem quem que pode coordenar isso de puxar talvez a guilda de fronte para fazer esse esse code review. E aí a gente combina, sei lá, os próximos 15 dias a gente fazer isso e na semana do Inperson a gente se reúne de novo para fazer essa convergência.  
   
 

### 00:26:22

   
**Carolina Gancev:** Yeah.  
**Aurelio Saraiva:** Tá, eu posso puxar esse ponto aí de de ver alguém de de fronte, tá? Pra gente avançar n aí, tá? E aí, só mais um outro ponto rapidinho, passar para para Carol eh sobre o o repositório ali,  
**Evandro Chimatti de Camargo:** Угу.  
**Aurelio Saraiva:** né, onde vai ficar o design system, tá? Eu acho que a gente precisa eh coordenar de uma certa forma eh tecnicamente ali que a gente entregue autonomia 100% para design com IA, sabe? Que a gente não dependa de de alguém de eh de devia p da manutenção, ou assim, como é que a gente estrutura esse repositório com guard reios, né, correto? Dali para que a gente entregue autonomia para vocês com o uso de IA, com uso de prompt ali, né? vocês consigam atualizar e manter essa design, porque eh esse é o maior desafio que a gente teve nos últimos tempos, né? Ou seja, eu posso a gente pode colocar um dev agora para ser responsável, mas daqui a seis meses esse dev vai sair, não vai não tem ninguém e vai ficar largado lá mais um ano, né? Sair da manutenção, né?  
   
 

### 00:27:19

   
**Aurelio Saraiva:** Então como é que a gente deixa esse processo automatizado, né? Entrega essa autonomia para vocês que estão muito mais eh imersos nesse tema,  
**Evandro Chimatti de Camargo:** Давай.  
**Carolina Gancev:** Concordo.  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** Concordo.  
**Karoline Benatti:** Amen.  
**Carolina Gancev:** Só eu só colocaria um dev pelo menos responsável para acompanhar a gente. Eh, mas não full time do tipo assim, a gente fez uma atualização, a gente avisa esse devo, avisam esse time de devá no que a gente fez, tá? Porque acho que é arriscado a gente só atualizar.  
**Aurelio Saraiva:** Ah, não, não, mas aí pode ter o code review, né? Como tem um PR lá, né? Por exemplo, ele a PR, o time de fronte revisa, sabe? Mas eh, eu não tenho ninguém do time de fronte sendo responsável e lá atualiza o token, gera uma release, né? Eh, então assim, vocês geram a um PR com as alterações, né, e o time de fronte revisa, eh, e mergeia padrão como qualquer um,  
**Karoline Benatti:** Era isso que eu ia,  
**Aurelio Saraiva:** né?  
**Karoline Benatti:** é sobre isso que eu ia falar também, porque a gente precisa, eh, desenhar um processo eh para que isso aconteça e talvez tem um canal ali no Slack, onde a gente consiga automatizar as mensagens ali de putz, alterou alguma coisa aqui,  
   
 

### 00:28:23

   
**Karoline Benatti:** tem um PR novo para alguém ficar sabendo. que já que a gente não tem um time dedicado para isso, eh, sempre pelo menos vai ter alguém ali olhando e pensando ali o que que tá acontecendo, o que que precisa ser feito. Outra coisa, esse repositório que tá no GitHub, ele tá na minha conta eh pessoal, não tá na organização Créditas porque eu não tenho nem acesso à organização Creditas lá no GitHub. Então eu fiz numa num repositório na minha conta privada ali, né? também porque eu fiquei com medo de pedir alguma coisa ali da Credit dar uma cagada nos códigos. Então falei, deixa eu fazer separado aqui para não ter erro, né? Então eu precisaria também de de uma ajuda de vocês aí pra gente saber como que faz, como que eu faço para poder eh que todo mundo consiga acessar ali, né? Porque eu não sei se consegue com a com a conta privada,  
**Evandro Chimatti de Camargo:** Dá para transferir o rappel pra  
**Karoline Benatti:** dá?  
**Evandro Chimatti de Camargo:** organização?  
**Karoline Benatti:** Ah, então ótimo. Então você se a gente conseguir fazer isso depois,  
**Carolina Gancev:** Aí você acessa a organização,  
**Karoline Benatti:** a gente Não,  
**Carolina Gancev:** Carol?  
   
 

### 00:29:19

   
**Carolina Gancev:** A sua conta já acessa a organização ou  
**Karoline Benatti:** eu não tenho acesso.  
**Carolina Gancev:** não?  
**Karoline Benatti:** Eu vou vou pedir lá no IAM. Eu acho que eu já pedi uma vez, mas não rolou.  
**Aurelio Saraiva:** Isso.  
**Carolina Gancev:** É, é.  
**Aurelio Saraiva:** Você tem que pedir pro IAM acesso à orgitas, tá?  
**Karoline Benatti:** Uhum.  
**Aurelio Saraiva:** Eh,  
**Evandro Chimatti de Camargo:** No formulário vai tá fintec,  
**Aurelio Saraiva:** isso, Ftecch.  
**Evandro Chimatti de Camargo:** tá?  
**Aurelio Saraiva:** Ah, boa. E aí não eh não é um blocker, tá? Mas você já consegue ir lá na nas na parte de configurações desse repositório, tá? E deve ter uma um botão lá embaixo lá chamado transfer, né? Então você pode clicar ali, né?  
**Karoline Benatti:** Ah.  
**Aurelio Saraiva:** E aí você consegue transferir para Creditas, tá? Você pode digitar Creditas ali, só o nome, se não me engano, não sei exatamente agora como é que tá. Eh, aí eu recebo uma notificação aqui para aceitar essa transferência, né? Aí eu consigo já aprovar ela aqui, né?  
   
 

### 00:30:09

   
**Aurelio Saraiva:** Mas eh eu acho que eu só vou só só vale a pena fazer a transferência, tá? A hora que liberar o teu GitHub, tá? Só para você não ficar bloqueado.  
**Karoline Benatti:** Tá.  
**Carolina Gancev:** E eu acho que vai eh eh é isso. Você fizer a transferência, aí a gente começa os reviews. E aí um outro ponto depois a gente pensa porque a Carol já desenhou esses processos, como dentro do time de design a gente atualiza os componentes, porque assim, todo o time eh mexe, né? Mas a gente talvez precisa centralizar essa atualização em uma ou duas pessoas. O problema disso é que se a pessoa sai a gente perde o processo. Mas daí a gente tem que pensar como escalar esse processo. Então a Carol já tem desenhado. Sei se se der tempo, Carol, talvez vai se passar aqueles aquele fluxo que você fez. Eh, pra gente também controlar isso do nosso lado. Hí acho que só em termos práticos aqui, só depois que a Carol fizer a migração do recuionar os prontos para review, certo, Auréliia?  
**Aurelio Saraiva:** Sim, até então eles não tem acesso a esse código, né?  
**Karoline Benatti:** Beleza, vou pedir agora já e aí eu vou avisando vocês.  
   
 

### 00:31:12

   
**Karoline Benatti:** Eh, outra coisa que também me preocupa é porque a gente tem eh o Greenstone, né? Então a gente tem que planejar essa essa migração de do Green Stone para esse novo design system. Mas a gente também tem muito componente local, né? Em cada uma da das telinhas ali, em cada um dos fluxos, a gente tem muita coisa local. Então pensar também como que a gente vai fazer esse esse processo assim, né? Porque provavelmente vai ficar o Frankstein, provavelmente vai ficar eh no começo, né? Quando a gente vai mudando, vai ficar uma telinha ali, um fluxo de um pouco diferente do outro até a gente conseguir completar essa migração, né? Então a gente também pensar nisso pro para desenhar esse processo, né? Eu posso mostrar aqui? Ai, pera aí, estragou aqui. Eu posso mostrar, mas ele tá meio desatualizado porque eu tinha pensado nele antes da IA, né? Então agora eu vou ter que entender como que ele vai funcionar com a IA. Eh, mas eu mostro para você. Não tá funcionando o meu aqui. Eu posso mandar para vocês no nosso grupinho lá e aí a gente pode também eh entender ali como que vão ser esses próximos passos ali, né?  
   
 

### 00:32:24

   
**Karoline Benatti:** O que que cada um vai ter que fazer para também colocar ali no nosso gira e deixar mais organizadinho assim, né? Os próximos passos. Como que a gente faz?  
**Carolina Gancev:** Boa noite. Coloquei no nosso canal, a gente tinha criado no passado o Design System Factor, eh, que foi quando a gente tentou fazer essas mudanças antes do Cloud. Então, eu te adicionei lá, tá? Acho que vamos, vamos centralizar nesse canal as comunicações sobre esses reviews todos e aí depois a gente pensa se renomeia esse canal. Quando a gente fizer o lançamento do do novo Design System, a gente renomeia, tá? M.  
**Evandro Chimatti de Camargo:** Так.  
**Karoline Benatti:** Bom, é isso então, gente. Acabamos  
**Carolina Gancev:** Você vai atualizar o fluxo, Carol, agora com a chegada das IAS. Aí, então compartilha lá no canal também,  
**Karoline Benatti:** isso.  
**Carolina Gancev:** por favor. Então, só fechando aqui próximo espaço,  
**Karoline Benatti:** О.  
**Carolina Gancev:** a Carol vai pegar o acesso do Git, fazer a migração do R, Aurélio autorizando. A gente começa a mobilizar aí aí, Aurélio, com você, mobilizar alguns front a revisão dos códigos.  
   
 

### 00:33:58

   
**Carolina Gancev:** do nosso lado.  
**Evandro Chimatti de Camargo:** He.  
**Carolina Gancev:** Carol, já pode puxar o design critique. Lembra que a gente tem que pedir o préwork pra galera porque é grande nosso nosso nosso nosso biblioteca de componentes. E aí a gente vamos tentar fazer isso até a semana do inurso, então a gente tem duas semanas. E aí lá eu vou marcar um papo entre nós aqui de novo lá no InPerson pra gente poder convergir e falar do que que precisa ser ajustado ou não. No paralelo, Aurélio, aí eu e você vamos pensando eh algum caso para fazer um primeiro teste de migração, que eu acho que vai precisar. E aí pensando também esse a gente vai ter que ter um cronograma de migração e acionando as BUUS, mas para isso a gente acho que vai precisar de mais lideranças aqui, de bin de mais lideranças,  
**Aurelio Saraiva:** Gente, vocês vou rapidinho tocando interfone,  
**Carolina Gancev:** tá? Não,  
**Aurelio Saraiva:** tá?  
**Carolina Gancev:** a gente já já encerrou aqui.  
**Aurelio Saraiva:** M.  
**Carolina Gancev:** Pode ir lá. Beleza, então fechou.  
**Manoel Jose De Freitas Neto:** Sei  
**Carolina Gancev:** Vamos comunicando ali no canal,  
**Manoel Jose De Freitas Neto:** lá.  
**Carolina Gancev:** Carol. Aí você comunica lá quando tiver liberado o rep, aí o pessoal começa a fazer a revisão.  
**Karoline Benatti:** Tá bem, combinado, gente.  
**Carolina Gancev:** Muito obrigada, pessoal.  
**Karoline Benatti:** Valeu, gente.  
**Manoel Jose De Freitas Neto:** Valeu,  
**Evandro Chimatti de Camargo:** Ciao.  
**Manoel Jose De Freitas Neto:** gente. Tchau.  
   
 

### A transcrição foi encerrada após 00:39:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
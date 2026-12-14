# **ð Observações**  

 out. 26, 2026

## **Ajuda agente produto**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Ajuda agente produto](https://calendar.google.com/calendar/event?eid=NThoZjhuMHE1Mjh0NmlyOXMxNWZ1NDZodHIgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?usp=drive_web&tab=t.3fzn9ojy421e) 

  
  

### **Resumo**

Demonstração de agente autônomo com debates sobre segurança e padronização e arquitetura.  
  
**Demonstração e riscos de segurança**  
Ferramenta de inteligência artificial gerou código automatizado. Riscos em staging exigiram exclusão de backups.  
  
**Produtividade e nomenclatura**  
Gargalo cognitivo humano discutido com IA. Termo harness substituído por plugin.  
  
**Integração do agente Zelador**  
Fluxo integrado ao repositório do Zelador. Evolução focada em tarefas simples.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção do termo plugin em vez de harness** O time alinhou a interrupção do uso do nome "Harness" para se referir às ferramentas, adotando oficialmente o termo "plugin".
  - **Utilização do repositório existente para agente autônomo** Ficou acordado que o novo fluxo do agente de desenvolvimento autônomo será construído utilizando o mesmo repositório e infraestrutura do "zelador" existente.
  - **Escopo inicial simplificado do agente autônomo** O grupo alinhou que a primeira versão do fluxo do agente autônomo iniciará sem as integrações com Redshift e Jira para simplificar a complexidade inicial.

  
  

### **Próximas etapas**

  - \[Marcos Masuchi\] Excluir Backups: Excluir backups de ambientes de teste (Staging) das estruturas de dados. Realizar esta limpeza após a migração bem-sucedida para o ambiente de produção para garantir que informações sensíveis não permaneçam em backups automáticos.
  - \[Marcos Masuchi\] Enviar Links GitHub: Enviar o link do GitHub referente ao projeto atual para revisão. Compartilhar também as informações sobre o Flagmit para análise do status do desenvolvimento.
  - \[Aurelio Saraiva\] Revisar Código: Revisar o código e as implementações enviadas via GitHub após o envio dos links. Avaliar o conteúdo das pull requests para garantir a integridade do fluxo do zelador.
  - \[Marcos Masuchi\] Integrar Repositório: Integrar o fluxo de descoberta e hipóteses de IA diretamente no repositório do zelador existente. Utilizar a arquitetura e os padrões atuais para evitar duplicação de infraestrutura.
  - \[Marcos Masuchi\] Solicitar Acesso Red Shift: Solicitar autorização de segurança para o acesso aos dados do Red Shift a partir da infraestrutura do GitHub. Prosseguir com o desenvolvimento paralelo usando as integrações de Data Dog já disponíveis.
  - \[Marcos Masuchi\] Enviar GitHub: Encaminhar o link do repositório para consulta.
  - \[Aurelio Saraiva\] Enviar informações: Compartilhar links com dados relevantes para o projeto.

  
  

### **Detalhes**

**Demonstração do Fluxo de Agente Autônomo**: Marcos Masuchi demonstrou uma ferramenta de inteligência artificial que avalia hipóteses e gera código para melhorias, utilizando como exemplo a filtragem de 11 dígitos de CPF em 36 cliques ([00:00:29](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.n7j9ubi40r2q)). O sistema verifica se a demanda está mapeada no Jira e solicita aprovação humana antes de gerar propostas de código e pacotes de Pull Request. Aurelio Saraiva acompanhou a demonstração, combinando que a Pull Request gerada ao final seria rejeitada por se tratar de um teste ([00:02:30](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.xt60lxwk52kv)).

-----

**Riscos de Segurança e Dados Sensíveis em Staging**: Aurelio Saraiva alertou que testes e ontologias realizados no ambiente de Staging expõem dados sensíveis e informações a qualquer desenvolvedor, e que backups automáticos impedem a remoção completa dos dados. Marcos Masuchi argumentou que seguiu o fluxo de migração de Leandro e Evandro, mas reconheceu que o ideal seria iniciar diretamente em produção ([00:04:48](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.yvktnd2coqwz)). Ficou acordado que Marcos Masuchi solicitará à equipe de Fation a exclusão dos backups estruturais assim que Evandro realizar a migração oficial para produção ([00:07:33](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.wmi3k3ue66et)).

-----

**Impacto da Inteligência Artificial na Produtividade e Gargalo Cognitivo**: Marcos Masuchi comparou a própria experiência utilizando Claude a um desenvolvedor júnior acelerado por inteligência artificial ([00:08:28](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.a2dlbn3oyi6f)). Aurelio Saraiva citou um artigo da Anthropic apontando que o limite cognitivo humano tornou-se o maior gargalo atual, pois a capacidade de gerar textos e documentos em massa supera a habilidade humana de absorver e aprofundar esse conhecimento rapidamente ([00:11:02](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.xiu8zhs0jn6z)).

-----

**Aprendizagem por Fricção e Responsabilidade na IA**: Marcos Masuchi relatou ter utilizado inteligência artificial para acelerar discussões de governança regulatória com a ABCD, mas ponderou sobre a perda de atrito no aprendizado ([00:13:03](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.em9e47rjrray)). Aurelio Saraiva destacou que participantes mais juniores ou intermediários sem contexto anterior esquecem rapidamente o conteúdo gerado por inteligência artificial porque não passam pela fricção necessária para sedimentar o conhecimento ([00:14:16](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.odepjtk0th96)). Além disso, Marcos Masuchi enfatizou a necessidade de cautela e guardrails para evitar erros em produção ([00:15:12](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.5bhwztll0n00)).

-----

**Padronização de Nomenclatura e Rejeição ao Termo Harness**: Aurelio Saraiva expressou o desejo de eliminar o termo "harness" ao escrever um artigo sobre o uso de inteligência artificial na Creditas, argumentando que o nome correto para a ferramenta interna estruturada com guardrails é "plugin", visto que ferramentas como Open Hands e Claude Code representam verdadeiros harnesses. Marcos Masuchi e Daniel apoiaram a mudança de nomenclatura para evitar confusão no mercado e alinhamento com o senso comum ([00:18:04](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.j52257z57tmx)). Aurelio Saraiva solicitou que Marcos Masuchi enviasse os links do GitHub para análise posterior ([00:19:48](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.cwl5pjbp4xe9)).

-----

**Arquitetura do Agente e Integração com o Repositório do Zelador**: Aurelio Saraiva explicou que criar um repositório ou fluxo separado para os testes de Marcos Masuchi geraria duplicação desnecessária de infraestrutura e problemas de acesso ao GitHub App ([00:20:43](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.rya5p426gtl7)) ([00:24:24](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.gx1s15xlz8ln)). A decisão tomada foi integrar o fluxo de descobrimento diretamente no repositório existente do agente "Zelador", aproveitando os guardrails nativos implementados para evitar que o agente execute ações destrutivas ([00:21:49](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.9er7ismglpd)) ([00:24:24](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.gx1s15xlz8ln)). Marcos Masuchi concordou em seguir essa diretriz sob a supervisão de Aurelio Saraiva ([00:25:54](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.ev37ahb8ra4g)).

-----

**Evolução do Zelador para Agente Completo de Desenvolvimento e Produto**: Marcos Masuchi detalhou a visão do Zelador promovido a um agente autônomo completo, capaz de analisar Datadog e Redshift, levantar hipóteses, abrir issues, desenvolver Pull Requests, subir para produção e fechar o ciclo reavaliando métricas ([00:27:20](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.5n54lzytjix7)). Aurelio Saraiva recomendou iniciar o fluxo de forma simplificada, sem as integrações com Redshift e Jira, para evitar burocracias complexas de VPN e permissões de segurança de rede ([00:28:59](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.92z7ldy5e035)). Ficou acordado focar em tarefas simples de conversão e conversar sobre integrações complexas (como Figma com a colaboração de Carol e Manu) apenas em fases futuras ([00:31:14](https://docs.google.com/document/d/1_y6CMc2S6G8Cr3HtwZrgX_8K5Oj6z_EjXu0u0kQJ6nQ/edit?ouid=108913238464406425154#heading=h.t63ujb9u6ffa)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=DDFvTiGzxb5vIMSgOJP2DxIQOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **Ajuda agente produto - Transcrição**

### **00:00:29**

  

**Marcos Masuchi:** Eurâ,

**Aurelio Saraiva:** E aí, mas vamos lá.

**Marcos Masuchi:** beleza, vamos retomar então. Não era isso aqui não. Isso aqui. Você tá 4 horas na frente.

**Aurelio Saraiva:** Agora é quatro. Sim. Antes tava cinco.

**Marcos Masuchi:** 6:20.

**Aurelio Saraiva:** Deu uma deu uma alterada aí. Acabou horão. Beleza. Eh, você chegou a ver ali onde que parou aquela hora. Ah, tá. Você vai dar continuar novamente,

**Marcos Masuchi:** É, eu dei continuar. Ele tá continuando aí.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Deixa eu só gravar isso aqui, cara. Não tá aparecendo aqui. Deixa eu dei new

**Aurelio Saraiva:** É que não vejo continuar, tá? Não sei se você tá em outra tela, né?

**Marcos Masuchi:** note. Sim. Pera aí, deixa eu deixa só só lar um negócio aqui rapidinho. Ah, então tá vendo aí? Ele tá pediu a a aprovação humana da hipótese.

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Vamos ver o que que Ah,

**Aurelio Saraiva:** eu só tô vendo uma tela parada.

**Marcos Masuchi:** tá bom, foi mal.

  
  

### **00:02:30**

  

**Marcos Masuchi:** Não tá na não tá na sala certa. Não é isso não. Tava no outro terminal. Agora você tá vendo aí.

**Aurelio Saraiva:** Ah, agora sim. T

**Marcos Masuchi:** que colocou aqui. Colocou aqui. Aqui pode ser de solução tela tal 36 clicks. Reclick em buscar CPF. Na tela inicial 23 de 36 clic ocorre porque o campo buscar CPF que a filtragem filtragens de 11 dígitos do CPF para disparar on fio velho de CPF. orientação sobre preenchimento completo, alimentou atrito. Então, alguma coisa de melhoria de para explicar pro cliente ali, né? Aí, OK. Mecanismo. Vou passar meio rápido porque a gente não precisa aprovar essa PR no final,

**Aurelio Saraiva:** Claro,

**Marcos Masuchi:** tá, Aurélio? Só para,

**Aurelio Saraiva:** não precisa esse não precisa.

**Marcos Masuchi:** é, só para você ver, tá?

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** Só para você ver. Aí ele traz o ele traz aqui a evidência do código, tudo. Ele trouxe evidência porque isso é um isso é um ponto que o agente crítico pede, evidência no código.

  
  

### **00:03:49**

  

**Marcos Masuchi:** Aí ele vai ver se tá no gira. Aí ele fala: "Ó, não tá mapeado no gira". Aí beleza, aprovada pelo aparecer do crítico, do agente crítico. Aí eu vou aprovar aqui, tá? Porque ele não vai aprovar PR aqui. Ele só vai, ele vai depois gerar a flag, uma proposta de código e um pacote de PR. rode o comando abaixo em terminar um botão separado, tal, tal. Beleza,

**Aurelio Saraiva:** Tá,

**Marcos Masuchi:** pegar aqui,

**Aurelio Saraiva:** ele vai aprovar a hipótese e aí vai fazer o quê? Eu não entendi. Direita. Aí ele vai,

**Marcos Masuchi:** ele vai para ele abre uma

**Aurelio Saraiva:** aí ele aí ele vai aí ele vai começar eh codificar agora.

**Marcos Masuchi:** flag e ele começa a escrever o código. Aí no final ele vai mostrar uma PR gente, aí ali a gente nega essa PR no final,

**Aurelio Saraiva:** Ah, tá, entendi.

**Marcos Masuchi:** entendeu? Só que ele pede para eu para eu aprovar isso em outro terminal. Você não deve tá vendo, né?

  
  

### **00:04:48**

  

**Aurelio Saraiva:** Eh, não, não tô vendo, mas tudo bem.

**Marcos Masuchi:** Porque que funcionou aqui?

**Aurelio Saraiva:** Você pode sair com entrar depois.

**Marcos Masuchi:** Acho que eu tenho que estabelecer o o environments ali também, senão ele não tá Pera aí. Eu abri o beta do World Model. Depois quando você puder testar

**Aurelio Saraiva:** Tá beleza. É, eu vi ali assim, eu vi que você colocou em stage, tá? Assim, o ponto Masuchié que eh uma vez que esses negócios estão em stage, você não consegue mais remover de lá, tá?

**Marcos Masuchi:** não. O Leandro falou que sim,

**Aurelio Saraiva:** Então assim,

**Marcos Masuchi:** que quando o Evandro migrar ele migra também.

**Aurelio Saraiva:** você não é assim,

**Marcos Masuchi:** Mas se você preferir que não, eu abordo isso.

**Aurelio Saraiva:** não é que assim é que assim migrar,

**Marcos Masuchi:** Isso.

**Aurelio Saraiva:** migrar você migra, apagar é outra história. É, é isso que eu fo.

**Marcos Masuchi:** Mas já tava em stage. Já tava. Eu já tinha colocado tudo em stage.

**Aurelio Saraiva:** Já tá já se já tinha copiado todo já.

  
  

### **00:06:06**

  

**Marcos Masuchi:** Já, já, já. Tudo. O que não tava em stage era a liberação do seu plugin, do Ricardo, do Sérgio, do Thiago.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Mas a gente é um público confiável.

**Aurelio Saraiva:** É sim. A questão é que você tá em stage, tá?

**Marcos Masuchi:** Eu já tava

**Aurelio Saraiva:** E qualquer deve tem acesso, tá? Eh, qualquer dev consegue lá e acessar muito dados,

**Marcos Masuchi:** sim,

**Aurelio Saraiva:** acessar de informações.

**Marcos Masuchi:** eu já tava todo o teste que eu tinha feito lá de ontologia já tava tudo lá todo tudo no

**Aurelio Saraiva:** Ah, ah, tá, né?

**Marcos Masuchi:** stage.

**Aurelio Saraiva:** Isso já deveria ter sido feito desde de de projers direto já.

**Marcos Masuchi:** É, entendi o que você falou. Tipo assim, a gente não deveria nem ter iniciado esse teste em staging ali. A gente deveria ter já feito em produção.

**Aurelio Saraiva:** Sim, isso, isso, isso.

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Porque certa forma informação sensível que vai ficar ali, né? Eh, varredura,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** né? Eh, acha, né?

  
  

### **00:06:48**

  

**Marcos Masuchi:** Mas eu não posso apagar depois o que tá em stage.

**Aurelio Saraiva:** Ah, nosso sistema não tem modelos de apagar completamente, né? A gente nunca apaga nada. Nosso mecanismo de segurança, a gente dificulta o acesso, não apaga.

**Marcos Masuchi:** Não, mas não dá para apagar no eu entrar lá e mandar apagar em stand. Depois quando mudar mudar pra produção eu vou lá e eu mando apagar do inora.

**Aurelio Saraiva:** Não. Sim, mas você manda pagar ali. É, mas os backup já rolaram já, né?

**Marcos Masuchi:** Ah, entendi. Sim, sim.

**Aurelio Saraiva:** Sabe,

**Marcos Masuchi:** É boa.

**Aurelio Saraiva:** os processos de backup já são automático.

**Marcos Masuchi:** Não, mas bom saber,

**Aurelio Saraiva:** É isso que eu é isso que eu digo,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** sabe?

**Marcos Masuchi:** Não, bom saber. O primeiro teste que eu fiz ali para entender se funcionava, para criar plugin para mim, foi tudo em stage.

**Aurelio Saraiva:** Uhum. Isso. Isso. Não, eu acho que vale vale só atento depois,

**Marcos Masuchi:** Uma falha nossa em geral,

**Aurelio Saraiva:** tá?

  
  

### **00:07:33**

  

**Marcos Masuchi:** assim. É,

**Aurelio Saraiva:** É assim, vale, vale só esse atento depois aí, tá? Para pagar para eh falar com Fation para apagar backups dessas estruturas, sabe?

**Marcos Masuchi:** então aí deixa eu anotar aqui.

**Aurelio Saraiva:** Assim, tem como apagar, tá? Mas é é trabalhoso, ou seja, vai ter que garantir. Só que a gente tá amarrando todas as contas, né?

**Marcos Masuchi:** Tá,

**Aurelio Saraiva:** Não é um processo que a gente faz normalmente e apagar apagar dados, tá?

**Marcos Masuchi:** deixa só anotar aqui. Beleza, não, assim que o Evandro migrar, mas aquele teste que tá ali é ainda, porque ele não migrou para pra Prod. Quando ele migrar pra Prod, a gente migra todos esses plugins, o end point pra produção e aí os os o teste de vocês também vai est em produção.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí eu peço apagar o do Tá em stage ali,

**Aurelio Saraiva:** Tá bom.

**Marcos Masuchi:** ó. Eh, ah, não, beleza. Calma aí.

**Aurelio Saraiva:** É, eu tô vendo no terminal antigo ainda,

**Marcos Masuchi:** Ah, eu sei, eu sei.

  
  

### **00:08:28**

  

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Eu que tô, eu tô fazendo ainda o negócio aqui. 111 pode ser aprovada. Próximo Python implemente. Acho que agora foi. Pode ser tá aprovada. Aí eu só venho aqui e falo implementes. Que que eu fiz? Eu aprovei a hipótese no outro terminal. Ele pede para fazer isso no outro terminal,

**Aurelio Saraiva:** Tá.

**Marcos Masuchi:** tá? Aí eu eu coloquei um comando aqui da eh deixa eu tal que isso que é o m looper approve hypotesis.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Aí ele pede o código da run no finalzinho. Eu coloquei o código ali e foi. Aí eu tô mandando ele implementar. Vamos ver se ele vai implementar. Na verdade é escrever a por request. Vou ver.

**Aurelio Saraiva:** E aí,

**Marcos Masuchi:** Eu tô, eu tô um bom.

**Aurelio Saraiva:** isso aí ele já vai ter gerar a flag do Flagmit já.

**Marcos Masuchi:** É, eu tô um bom Dev Júnior vibe ceruria.

**Aurelio Saraiva:** É, tá funciona.

**Marcos Masuchi:** Mais ou menos.

  
  

### **00:10:03**

  

**Aurelio Saraiva:** É, funciona.

**Marcos Masuchi:** Você vai indo e vai fazendo umas m\*\*\*\*\*

**Aurelio Saraiva:** Não, não tá funcionando assim, assim. É, cara,

**Marcos Masuchi:** no meio do caminho,

**Aurelio Saraiva:** é o Não,

**Marcos Masuchi:** mas vai

**Aurelio Saraiva:** assim, eh, o que você fez aí é um negócio inimaginável até eh se meses atrás,

**Marcos Masuchi:** dezembro. É,

**Aurelio Saraiva:** sabe?

**Marcos Masuchi:** não, totalmente. Sim,

**Aurelio Saraiva:** Sabe,

**Marcos Masuchi:** mas não só aqui.

**Aurelio Saraiva:** dá dá dá para dá para ir paraa produção ou não? Não dá para ir paraa produção. Precisa de vários refinamentos.

**Marcos Masuchi:** Uma supervisão.

**Aurelio Saraiva:** Mas assim,

**Marcos Masuchi:** Isso

**Aurelio Saraiva:** mas mas assim, é bastante coisa já.

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Não. E cara, e todo aquele negócio que o Evandro pediu para eu criar lá, cara, eu fui fazendo com o Cloud, criei MCP Gateway, óbvio que junto com o time de AM, né? Mas toda, cara, toda a parte técnica, mandar para eles, criar o plugin. É impressionante isso, né, cara? Isso muda muitoas o mindset,

  
  

### **00:11:02**

  

**Aurelio Saraiva:** Não vai mudar muito mais 7, né?

**Marcos Masuchi:** a produtividade. p\*\*\*, imagina você rodando 30 gentes aí, cara, em paralelo. É louco.

**Aurelio Saraiva:** Ah, tem 30 aí, mano. A minha cabeça vai fritando assim já. Eu tenho um artigo ali que eu mandei, né? Quer ver? O lá no canal de inteligência artificial. Acho que eu mandei um artigo final de semana, né? É um artigo, é uma matéria, né? sobre um estudo que tão fazendo que a antrópica tá chegando à conclusão do que assim o gargalo humano é tá é o maior é o maior é o maior desafio agora,

**Marcos Masuchi:** Não tô vendo que é um exército de CL.

**Aurelio Saraiva:** porque assim a gente porque a gente tem eh o ser humano tem limitação cognitiva, qualquer um, sabe,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** ele não consegue absorver tanto conhecimento em tão pouco tempo. Então, a a isso tá sobrecarregando, de certa forma os humanos, né? Eh, com a porrada de informação de que antes antes da gente escrever um documento, tá, pegar um exemplo de um discovery, tá, ou um monográfico, a gente levava várias semanas para escrever um documento.

  
  

### **00:12:08**

  

**Aurelio Saraiva:** Quando você chegava no final de várias interações no documento, né, o documento no final era o menos relevante. O mais importante,

**Marcos Masuchi:** É, era o conhecimento que você absorveu,

**Aurelio Saraiva:** o mais importante era o tudo que você escreveu,

**Marcos Masuchi:** né?

**Aurelio Saraiva:** que você foi absorvendo e aprendendo no caminho.

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Hoje em dia aquele documento se escreve em uma hora, né? Eh, e você lê aquele documento, mesmo que seja em duas horas, você não absorve aquele conhecimento. Você vai para uma uma reunião com eh um conhecimento muito vago sobre o problema. Você não consegue se aprofundar no problema, sabe?

**Marcos Masuchi:** Ne.

**Aurelio Saraiva:** E isso tá acontecendo com bastante frequência eh em vári em várias áreas de acreditas, né? Eh, eh, a gente consegue gerar muito texto, muita informação, mas a gente não tem capacidade de absolver isso. a gente como ser humano.

**Marcos Masuchi:** Sim. Não, total. Eu deixo uma, eu deixo várias coisas na fila aqui, cara. E mas você sabe que eu tenho, eu tenho uma eu, eu, eu, eu não discordo do que você, do que você falou.

  
  

### **00:13:03**

  

**Marcos Masuchi:** E sim, porque eu tava lendo um artigo também sobre isso, porque você tem uma uma fricção, ó, ele terminou aí, ó, para gerar o pacote oficial de PR, ó. Posso gerar o PR? E aí você mata ele na você mata ele na raiz ali.

**Aurelio Saraiva:** Mhm. Угуm.

**Marcos Masuchi:** Pera aí, porque aqui ele ele manda fazer esse negócio, mas eu preciso de uma ajudinha aqui. Então, cara, eu tava lendo um artigo que assim, você cria conhecimento quando você cria fricção também num tema que você tá, você vai volta, não entende, aí você pesquisa mais, aí você que o que você falou, as interações. E aí,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** e aí você vai sedimentando e você vai aprendendo. Mas ao mesmo tempo, cara, o que que eu tô percebendo nessa nessa história toda? Você ganha muita amplitude que antes você não tinha, que demorava para chegar. Eu vou te dar um exemplo. Nada a ver com TEC. Minha vida lá de regulatório com ABCD. Cara, a gente tava entrando numas discussões lá de de reformar a governança da ABCD e eu fiz algumas interações com o Clud para ele avaliar umas propostas que pintaram na mesa.

  
  

### **00:14:16**

  

**Marcos Masuchi:** E, cara, ele trouxe muita coisa que me que me ampliou muito o meu conhecimento sobre, por exemplo, uma formação de um conselho de diretoria, que é o que a gente tava discutindo lá,

**Aurelio Saraiva:** Ага.

**Marcos Masuchi:** que eu que eu ia eu ia chegar nesse conhecimento em algum momento, mas eu ia demorar para chegar. e eu cheguei muito mais rápido. Então tem uma tem esse tem um lado positivo também disso tudo, né, cara, de você ficar abrindo a abrindo a cabeça para um monte de coisa que você demoraria mais tempo.

**Aurelio Saraiva:** Sim, sim. Não, de fato, eh, o ponto é que assim, se se você eh se você tem uma certa sinodidade e você consegue conduzir e estruturar isso aí, é uma uma coisa,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** cara. Quando você pega uma pessoa mais júnior, mais e intermediári assim,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** cara, sem contexto, sem vivência, sabe, de um monte de coisa,

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** cara. Eh, não é não é uma frase ali, não é um parágrafo de 10 linha, né, que vai fazer com que a pessoa entenda o que significa, né?

  
  

### **00:15:12**

  

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** daqui a daqui a a duas semanas, ela não sabe nem o que que ela leu ali naquele ponto. Ela já esqueceu, né? Porque ela não gerou a ficção de aprendizado, né? Então, eh, e é é complexo de entender.

**Marcos Masuchi:** Não. E fora? E fora é responsabilidade, cara. Mesmo eu montando esses negócios aqui, o que que eu fiz? Eu chamei o Vanderson, falei: "Vanderson, eu vou eu vou começar a abrir flag, você me acompanha?" Ele falou: "Não, cara, acompanha. Beleza, fico de olho. E aí eu fui abrindo flag, eu fui me certificando de que eu não ia fazer m\*\*\*\* nenhuma em produção, entendeu? Eh, e aí foi assim, foi uma e na verdade é um é um, como que é? Pecar pelo excesso, porque eu sei que se você abrir uma flags tem um cool request que você não implementa, não funciona, não adianta nada, mas você fica gerando lixo também, né?

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** Não faz sentido isso. E então assim, tem que ter noção também, né, cara, para não para não fazer besteira.

  
  

### **00:16:12**

  

**Aurelio Saraiva:** É, não, a gente tem bastante guardios aí, tá?

**Marcos Masuchi:** Sim, né?

**Aurelio Saraiva:** Você pode tentar fazer bastante besteira aí que se assim,

**Marcos Masuchi:** É que você não consegue. O Z não me falou isso uma vez.

**Aurelio Saraiva:** se você quebrar, cara, se você quebrar alguma coisa em produção, cara, o culpado não foi você, tá? O padre,

**Marcos Masuchi:** É que deixou.

**Aurelio Saraiva:** foi a gente que eh errou alguma coisa no errou alguma coisa no no guard

**Marcos Masuchi:** Exato.

**Aurelio Saraiva:** rei

**Marcos Masuchi:** Não, total. Ah, mesmo assim é bom ter esse cuidado, né, cara? Porque p\*\*\*, vai que tem um buraco aí. Aliás, é, às vezes, às vezes nem sempre, né? Às vezes era melhor pegar o buraco.

**Aurelio Saraiva:** não. Assim, o o mais importante é é pegar o buraco e saber resolver depois, né? Pegar o buraco e não saber que ele quebrou, né? Só descobrir depois com BOPE. Es

**Marcos Masuchi:** Você é louco. Uma coisa que eu tô achando estranho, por que que ele não tá marcando de amarelo aqui do lado?

  
  

### **00:17:06**

  

**Marcos Masuchi:** No fundo, a gente já chegou no gate 2 e ele não tá marcando de amarelo. Ó, ele criou a feature flag,

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** ele abriu por request,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** ó. Ele fez, entendeu? Fez aqui, ó. Eu acho que aí até ele fez, ele fez a flag. A flag obviamente não vai acontecer nada, mas ele já botou a flag lá. Eu vou até avisar o Anderson, o Vanderson depois que a gente fez um testezinho aqui,

**Aurelio Saraiva:** Aham.

**Marcos Masuchi:** só para ele não assustar lá.

**Aurelio Saraiva:** Não. Beleza. Tá beleza.

**Marcos Masuchi:** Ele abre o P request na no formato do Harness.

**Aurelio Saraiva:** Isso na verdade é o formato formato da Credita, né? O R não tem nada a ver com isso.

**Marcos Masuchi:** Formato Acreditas. Isso.

**Aurelio Saraiva:** O R o R que é plugin oficial,

**Marcos Masuchi:** Harness era o plugin. Como é que era? Acreditas. Plugin oficial.

**Aurelio Saraiva:** né? Yeah. Inclusive, cara, eu tô querendo eh eu tô querendo matar esse nome de Harness, tá?

  
  

### **00:18:04**

  

**Marcos Masuchi:** Tudo virou harness.

**Aurelio Saraiva:** Não, eu quero matar esse nome de Harness porque eh eu quero eu quero escrever um artigo sobre como a gente tá usando IA dentro da Credit, né? E se eu falar que a gente tá criando harness ali, eu a gente vai virar piada no no piada na internet, porque o que a gente tá fazendo não é um harness, né, cara? Isso ali é um plugin, né? Isso não é um harness.

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** O open hands é um harness,

**Marcos Masuchi:** buguei.

**Aurelio Saraiva:** o cloud code é um harness, né? Ou seja, é completamente de oposto.

**Marcos Masuchi:** É,

**Aurelio Saraiva:** Assim,

**Marcos Masuchi:** a gente tá falando harness para qualquer coisa.

**Aurelio Saraiva:** a gente tá a gente tá chamando de harness um monte de coisa aleatória que é um plugin e é um plugin muito bem estruturado com um monte de guard rei um monte de informação, mas é um plugin. Então tô pensando como é que eu vou fazer isso aí.

**Marcos Masuchi:** Ah, o Daniel já tá já tá positivamente contaminado para você aí.

  
  

### **00:19:01**

  

**Marcos Masuchi:** Ele já falou outro dia, não, a gente precisa parar de chamar de Harness.

**Aurelio Saraiva:** Sim,

**Marcos Masuchi:** Você já deve ter falado para ele,

**Aurelio Saraiva:** eu já já não,

**Marcos Masuchi:** ele já,

**Aurelio Saraiva:** eu não,

**Marcos Masuchi:** ele já tá pregando.

**Aurelio Saraiva:** já tá já tá pregando já. Tem várias pessoas pregando aí já.

**Marcos Masuchi:** Não, eu também,

**Aurelio Saraiva:** Aí ele foi até aí ele me mandou um,

**Marcos Masuchi:** cara. Eu vou parar de falarness.

**Aurelio Saraiva:** é,

**Marcos Masuchi:** Não vou falar mais hard.

**Aurelio Saraiva:** aí ele me mandou um tempo atrás um artigo, né? eh falando assim, não, que tinha uma pessoa lá que falou que eh que um plugin também pode ser considerado hardness, né? Aí eu falei pro pro Daniel, né, assim, olha, na teoria pode até chamar de harness, né, até pode ser considerado harness, só que se eu divulgar pro mercado e eu tiver que mandar o link do artigo da pessoa explicando de por que eu também eu chamo de harness, para mim a comunicação tá errada,

**Marcos Masuchi:** E já era, já perdeu essa.

  
  

### **00:19:48**

  

**Aurelio Saraiva:** porque aí eu o que eu falei para ele, ó, o que conta na comunicação é é senso comum que conta na na na comunicação é comum.

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** Não adianta você inventar um nome ali que ninguém entende. Ele pode tá certo em alguns cenários, mas se se a grande massa das pessoas não entende, né, eh você vai ficar brigando contra contra a onda, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Então aí aí fica ruim.

**Marcos Masuchi:** Não, total, cara. Olha, olha. É isso, cara.

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Você você apaga lá, como que você faz?

**Aurelio Saraiva:** eu apago.

**Marcos Masuchi:** Você entra aí o E o Flagmit também.

**Aurelio Saraiva:** Você me manda ali o link e eu o Flagmit também, tá?

**Marcos Masuchi:** Eu te mando o link.

**Aurelio Saraiva:** E aí,

**Marcos Masuchi:** O qu do Bit Hub?

**Aurelio Saraiva:** isso me manda o link do GitHub, né? E aí eu dou uma olhada ali, tá? O que que eu posso te adiantar aqui, tá? Mor eh, assim, ele tem muita etapa ainda manual, né,

  
  

### **00:20:43**

  

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** pra gente colocar isso de forma autônoma no GitHub, tá? Eh, em si. O que o que eu eh a gente vai precisar ajustar várias coisas no fluxo aqui, né, para ele funcionar de forma um pouco mais eh mais autônoma, né, que a gente consiga usar pelo menos as flag Go\! do do GitHub, né, ou alguns parâmetros do GitHub para poder iniciar e avançar, tá? Eh, e aí, eh,

**Marcos Masuchi:** Qual que é minha lição aqui?

**Aurelio Saraiva:** eu vou precisar,

**Marcos Masuchi:** Minha lição é fazer isso, então, é melhorar esse fluxo usando o flag do GitHub.

**Aurelio Saraiva:** é, eu acho, cara, não, esse negócio vai ficar vai ficar ficar meio complexo assim, precisa montar uma arquitetura mesmo ali no GitHub inicial, tá, para isso funcionar, tá? Eh, eu acho que assim, dificilmente você vai conseguir fazer com code aqui por causa do dos as limitações de acessos que você vai ter, tá? E até de eh outros conhecimentos de como é que as coisas funcionam, porque eu tenho GitHub App no no fluxo,

**Marcos Masuchi:** S

**Aurelio Saraiva:** tem tenho várias várias camadas aqui, né, que o cloud não vai ter acesso para você conseguir resolver, sabe?

  
  

### **00:21:49**

  

**Aurelio Saraiva:** Eh, e o outro ponto é, ah, eu acho que não vale a pena eu criar um fluxo separado do do agente ali, do zelador para fazer o a parte de desenvolvimento, tá?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Eh, por quê, tá? A parte que tem aqui do desenvolvimento, ou seja, que ele começou a fazer o PR aqui para você, né? No caso, esse ponto que você chamou aí de eh loopers de flag, loop de PR, né, e loop de experimento aí, né, tudo isso aí é o que o isolador já faz,

**Marcos Masuchi:** Beleza,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** ele faz o handoff pro zerador.

**Aurelio Saraiva:** Ele faz ele eh ele faz o handoff pro zelador, tá? Por que que não vale a pena eu criar um um duplicado? Por quê? Eh, o o zelador ele já tem uma série de de guardreios, tá? eh para evitar eh o agente tentar eh tentar ganhar acesso para burlar algumas coisas, tá? Como por exemplo, né, o agente assim, ele possa estar implementando uma feature aqui, né, e o agente pode entrar no loop maluco lá, tá?

  
  

### **00:22:55**

  

**Aurelio Saraiva:** Que ele fala o seguinte: "Olha, a melhor forma de eu resolver o problema é apagar o código que me dá o problema,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** sabe?" E assim, isso acontece com bastante frequência, tá? Eh, então por isso que a gente tem alguns guardios ali, tá? E aí ele já abre os PR, faz todo o processo ali, tá? Eh, o que o que falta ali pro pro zelador fazer o que o que o teu o seu fluxo aqui tá fazendo, tá? Para mim falta só a parte do discovery e das hipóteses ali, todo o resto ali, gerenciamento de iso,

**Marcos Masuchi:** flag também.

**Aurelio Saraiva:** abertura,

**Marcos Masuchi:** E a flag,

**Aurelio Saraiva:** abertura é que é que fleg é uma etapa dentro do do próprio fluxo de desenvolvimento,

**Marcos Masuchi:** né?

**Aurelio Saraiva:** né? Eh, não, eu não precisaria. É, é uma etapa pequeninha, vocês sabem, mas sim,

**Marcos Masuchi:** É,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** é que hoje você não tem só não só para só para hoje você não tem dentro do isolador,

**Aurelio Saraiva:** Isso não, eu não tenho também isso,

  
  

### **00:23:43**

  

**Marcos Masuchi:** você vai ter que colocar dentro dos

**Aurelio Saraiva:** isso, isso. Eu também não tenho acesso ao R shift lá, tá? O R shift também não tem acesso lá. Eh, precisa dar um jeito de liberar

**Marcos Masuchi:** porque você vai porque a gente vai ter que a gente vai ter que eh avaliar as métricas, né? fazer a avaliação dele no final depois que ele colocou. que ele colocou que o zelador imagino que ele faça hoje, mas ele deve fazer em para saber se não quebrou nada. Certo.

**Aurelio Saraiva:** Isso ele analisa a data dog, tá?

**Marcos Masuchi:** El vai

**Aurelio Saraiva:** E assim até o próprio fluxo inteiro da do zelador, inclusive ele já manda um monte de médico pro data do Dog, tá? De monitoramento de custo do agente, tá?

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** Então a gente já tem rastabilidade de de tudo aí já, né?

**Marcos Masuchi:** Não, tranquilo. O cara,

**Aurelio Saraiva:** Tá?

**Marcos Masuchi:** mas o que que eu ia te pedir para você ver se faz sentido eu tentar quebrar as pedras e quando eu encontrar bloqueio, como eu encontrei ontem, eu mandar para você,

  
  

### **00:24:24**

  

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** tipo assim, ó. p\*\*\*, precisa criar um repositório no GitHub, que eu também não tenho acesso a isso. Aí você toma,

**Aurelio Saraiva:** Então é que o o ponto é que não precisa repositório,

**Marcos Masuchi:** aí você toma uma decisão se você faz ou não.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Hã?

**Aurelio Saraiva:** O ponto que é aí que tá o ponto que a gente vai usar o mesmo repositório.

**Marcos Masuchi:** Ah, você vai usar o mesmo do zelador. Não, mas mesmo na fase de discover,

**Aurelio Saraiva:** Hã,

**Marcos Masuchi:** porque você vai ter um randover pro zelador.

**Aurelio Saraiva:** isso não mesmo mesmo na fase de desculpa, porque assim já tem toda mecânica ali funcionando ali dentro, sabe? E a questão, por exemplo,

**Marcos Masuchi:** Presa.

**Aurelio Saraiva:** do a questão, por exemplo, do badrock ele acessar, ele tá exclusivamente para aquele repositório, sabe?

**Marcos Masuchi:** Beleza.

**Aurelio Saraiva:** Então, eh, tem o GitHub App, tem autenticação, tem tudo pronto ali dentro, sabe? O ponto é que assim, eh, o esforço que você vai ter que criar é muito menor se você a partir do partir dali.

  
  

### **00:25:09**

  

**Aurelio Saraiva:** Por quê?

**Marcos Masuchi:** Não, bora.

**Aurelio Saraiva:** Porque você só vai você só vai ter que criar o agente, né? E aí o que acontece aí o seu próprio cloud code aí que você tiver trabalhando aí, né? das instruções, né? Ele vai ler a arquitetura, ele vai ler já a arquitetura do projeto e você fala para ele o seguinte, né? Tipo, cara, eu quero um, eu quero um agente, né, que faça eh análise análise de de hipótese do datadog, né, para gerar essa hipótese aqui, ó.

**Marcos Masuchi:** e do Shift.

**Aurelio Saraiva:** Você vai construir e do Rhift, tá?

**Marcos Masuchi:** Isso.

**Aurelio Saraiva:** E aí ele já vai construir essa etapa do fluxo dentro de todos os padrões que a gente já tem ali já.

**Marcos Masuchi:** Boa.

**Aurelio Saraiva:** Ele já vai seguir, tá?

**Marcos Masuchi:** Mas aí o que Mas aí de o que

**Aurelio Saraiva:** Vai reduzir bastante do do processo que você vai seguir, tá?

**Marcos Masuchi:** que eu ia falar falar, cara, deixa eu fazendo a tua supervisão.

**Aurelio Saraiva:** Não, não sei,

**Marcos Masuchi:** Tipo,

**Aurelio Saraiva:** se aí você aí sim,

  
  

### **00:25:54**

  

**Marcos Masuchi:** eu vou eu vou eu vou fazendo,

**Aurelio Saraiva:** se você chega.

**Marcos Masuchi:** eu vou montando. Aí ele, eu vou falar, vou, vou pegar inclusive essa gravação do que a gente tá falando aqui, vou jogar nele e falar, ó, ele já meio que fez parecido com isso,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** só que ele tava indo por um caminho de de criar um outro repositório que era um que é diferente do que você tá falando aqui. Aí eu vou,

**Aurelio Saraiva:** Isso é o ponto é que aí você vai o ponto é que você aí vai vai reinventar e duplicar um

**Marcos Masuchi:** é, não, já tranquilo.

**Aurelio Saraiva:** monte de infraestrutura, sabe? E aí é o que vai é algo que complica bastante no dia a dia.

**Marcos Masuchi:** Vou eu vou fazer exatamente o que você tá falando. Aí eu vou vou trabalhar dentro desse repositório. E aí, cara, eu vou encontrar bloqueios do tipo, ah, primeiro bloqueio, você não tem acesso a esse repositório, aí eu vouar para você.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí você decide o que que você faz, se você me dá acesso com restrição ou

  
  

### **00:26:35**

  

**Aurelio Saraiva:** Não, você não,

**Marcos Masuchi:** alguma

**Aurelio Saraiva:** você tem acesso direto. A única coisa que eh a única coisa que eu que você não vai conseguir fazer é é fazer merge do PR, né? Ou seja, vou revisar o PR, né, antes de de mandar para master,

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** né? Só isso.

**Marcos Masuchi:** Ó,

**Aurelio Saraiva:** Só para garantir. Olha, p\*\*\*,

**Marcos Masuchi:** então vou boa,

**Aurelio Saraiva:** esse PR que você fez aqui vai quebrar o fluxo do zelador, por exemplo, sabe?

**Marcos Masuchi:** ó.

**Aurelio Saraiva:** Então, ah,

**Marcos Masuchi:** Vou vou fazer fazer vou fazer um recap.

**Aurelio Saraiva:** esse per aqui não não não quebra. Manda, manda.

**Marcos Masuchi:** Então eu vou nós vamos nós Nós nós, na verdade, nós estamos criando um zelador 2.0, um zelador arquiteto,

**Aurelio Saraiva:** Isso. O ponto,

**Marcos Masuchi:** um zelador.

**Aurelio Saraiva:** ó, é vamos voltar o nome do zelador, tá? Zelador foi o nome que o Zéru para aquele momento e eu eu falei várias vezes, o nome do projeto não é zelador, né? Ele é um agente de desenvolvimento autônomo,

  
  

### **00:27:20**

  

**Marcos Masuchi:** Ó,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** então, então nós estamos pegando o o projetão, agente do desenvolv, na verdade assim, a gente tá pegando um zelador que vai virar um agente full de desenvolvimento.

**Aurelio Saraiva:** Ele tá sendo promovido

**Marcos Masuchi:** Ele tá sendo promovido porque ele tá fazendo coisas adicionais ao que ele fazia.

**Aurelio Saraiva:** isso.

**Marcos Masuchi:** E e aí o

**Aurelio Saraiva:** Ou ou ele tá Olha, ó, agora ele tá agora sim ele tá fazendo estágio em produto.

**Marcos Masuchi:** Exatamente. Ele começou com dev, agora ele vai fazer um estágio em produto e design. E aí, cara, assim, no começo o que que ele faz? Então ele olha, ele olha deita dog head shift, ele levanta uma hipótese, tudo tá vai ser dentro do zelador.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí ele traz a hipótese, eu vou ter que construir de alguma forma dentro do repositório do zelador usando a arquitetura do KitHub para que isso seja menos dependente de seres humanos, mais dentro dos guard rails que você já criou.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí quando ele quando a gente aprova esse gate ou quem quer que seja que vai aprovar, ele vira uma flag e ele começa a desenvolver um PR.

  
  

### **00:28:11**

  

**Marcos Masuchi:** Aí depois ele desenvolve CPR,

**Aurelio Saraiva:** Isso aí.

**Marcos Masuchi:** vai subir para alguém aprovar, coloca em produção. Depois que ele entrou em produção, ele checa a métrica de novo de data do Dog, de novo de headshift e ele volta porque ele fecha esse loop. Ele é autore recursivo, ele fecha esse loop no início.

**Aurelio Saraiva:** É isso aí.

**Marcos Masuchi:** Pontos que eu preciso colocar de melhoria também, cara, ele abrir a ISO já do jeito que tem que abrir. Eu imagino que o zelador já tem um padrão,

**Aurelio Saraiva:** Já,

**Marcos Masuchi:** a como ele abre o eixo,

**Aurelio Saraiva:** já tem. Eu já tenho já. Uhum.

**Marcos Masuchi:** ele checa no gira para ver se o time já abriu. O zelador faz isso já.

**Aurelio Saraiva:** Eh, não, o relador não faz não acessa o giro ainda, tá?

**Marcos Masuchi:** Mas faz sentido na sua visão a gente incluir isso.

**Aurelio Saraiva:** Eu não incluiria assim, se você quiser reduzir algum algumas algumas questões de desculpa, tá? Eh, por exemplo, assim, eh, que que que eu eu faria, tá?

  
  

### **00:28:59**

  

**Aurelio Saraiva:** Eu eu começaria, por exemplo, sem o head shift inicialmente, tá? Eh, se você conseguir e sem o e sem o gira, tá? Você pega assim,

**Marcos Masuchi:** Sem a giro.

**Aurelio Saraiva:** ele pega uma hipótese,

**Marcos Masuchi:** Tranquilo. O shift que eu acho acho ruim,

**Aurelio Saraiva:** não é?

**Marcos Masuchi:** cara. Mas por que que você tá falando começar sem?

**Aurelio Saraiva:** Porque é uma integração a mais e você vai ter que pedir acesso pro time de network, o time de data, você vai ter que mover várias áreas porque hã é não é é que

**Marcos Masuchi:** Eu já tenho. Eu já tenho. Ah, é. Não é que sou eu, né? Na verdade é o Creditas e a Agent que vai ter que ter acesso.

**Aurelio Saraiva:** tá sim, é que é que hoje, por exemplo, acesso a headset da VPN, Bap Seguro, né? Aí agora você tá tendo, tá dizendo o seguinte: "Olha, eu quero acesso ao Red Shift de fora do da da rede de acreditas". Eu vou acessar lá do GitHub, lá do do em outra infraestrutura.

  
  

### **00:29:43**

  

**Marcos Masuchi:** É uma,

**Aurelio Saraiva:** Então você vai ter que pedir autorização, né, eh,

**Marcos Masuchi:** mas eu não pedi, cara. Sa sabe por quê?

**Aurelio Saraiva:** de segurança e tudo mais.

**Marcos Masuchi:** Um ponto que eu tava descrevendo pro Sérgio que que a gente tava trabalhando nisso, ele falou: "Cara, mas vocês têm que fechar o loop junto com o negócio, vocês têm que ter métrica de conversão. Não adianta ficar, não adianta não colocar não colocar a visão de negócio dentro. Então eu acho que eu vou pedir autorização e em paralelo vamos evoluindo sem vamos trabalhando em

**Aurelio Saraiva:** Isso. Então aí que tá assim perto atualização,

**Marcos Masuchi:** paralelo,

**Aurelio Saraiva:** sabe?

**Marcos Masuchi:** né,

**Aurelio Saraiva:** Mas eu acho que eu acho que vale a começar assim, Data Dog já tem acesso, tá?

**Marcos Masuchi:** Jodg? Beleza.

**Aurelio Saraiva:** Então eh Data Dog,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** todas as genéricas ali, tá? Então você faz o fluxo ali, porque assim, todo o resto, independente se você tem acesso e o gira ou não, cara, o importante é o fluxo inteiro, que ele tá checando se ele tem um gira ou não.

  
  

### **00:30:25**

  

**Aurelio Saraiva:** É uma etapa muito pequenininha do fluxo ali, que é verificar se já existe alguma coisa ou não.

**Marcos Masuchi:** Não, eu concordo. Isso não.

**Aurelio Saraiva:** Tipo,

**Marcos Masuchi:** Não.

**Aurelio Saraiva:** a a mérc do headshift, é uma coisa, é só um complemento para ele gerar, mas assim, o fluxo dele gerar hipótesees, gerar os perg, gerar aprovação, fazer todo o fluxo ali de flex, né? É, esse é o fluxo mais importante, né?

**Marcos Masuchi:** Não. Sim,

**Aurelio Saraiva:** O resto depois é é refinamento do fluxo,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Total. Aí. Ah, beleza. E ele volta e ele fica se se autoalimentando ali com a métrica e com com experimento. O que que eu te falar, cara? Para futuro, quando tiver algumas coisas um pouco mais complexas, a gente tem que colocar o plugin aqui de design para ele desenhar no Figma. a gente usa o mesmo trabalho que o time lá tá que a Carol com K tá montando lá com Manu,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** porque por aqui eu excluo isso,

  
  

### **00:31:14**

  

**Aurelio Saraiva:** Aí a gente tem que dar acesso ao a gente tem que dar o sigma.

**Marcos Masuchi:** tá? Eu excluí isso do prompt,

**Aurelio Saraiva:** É.

**Marcos Masuchi:** eu falei, ó, coisas muito simples que não envolvam, que não envolvam desenho no Figma. Mas aí a gente a gente faz isso.

**Aurelio Saraiva:** Sim. É, não, essa é uma limitação ainda, né, que a gente tem que dar acesso ao Figma pro zelador, né,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** ele não tem acesso,

**Marcos Masuchi:** sim,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** sim, sim, sim.

**Aurelio Saraiva:** É,

**Marcos Masuchi:** Com certeza.

**Aurelio Saraiva:** é, é o que limita aqui na das estruturas, né? ele acessar as diferentes MCP que a gente tem

**Marcos Masuchi:** Mas aí eu não, mas aí esse, essa parte não precisa agora. Eu não vou é do Figma.

**Aurelio Saraiva:** do

**Marcos Masuchi:** Não, cara, eu tô pegando coisas muito simples. Você vê, ele falou: "p\*\*\*, cara, você pode explicar melhor como é que como é que preenche o CPF, você pode explicar melhor como é que preenche o valor do campo." Tem muita melhoria de de muita melhoria de

  
  

### **00:31:57**

  

**Marcos Masuchi:** base que já gera impacto em conversão. O teste que eu

**Aurelio Saraiva:** também acho, cara. Eh, eu começaria, cara, tarefa quanto mais simples, melhor, sabe?

**Marcos Masuchi:** é

**Aurelio Saraiva:** Porque eh o que você precisa validar no começo, cara, é fluxo, não é não é fat grande. Agora eh você vai aumentando a complexidade à medida que você vai ganhando confiança no no workflow inteiro,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Sim, sim, sim. Boa. Valeu, Aurélio, pela aula aí, cara.

**Aurelio Saraiva:** Fechou

**Marcos Masuchi:** Não, fechou. Eu vou trabalhando isso, te deixando a par. Aí você apaga esses negócios aí que eu fiz. Cara, você precisa do GitHub disso, né? Só do link do Git Hub.

**Aurelio Saraiva:** isso?

**Marcos Masuchi:** Já te passo.

**Aurelio Saraiva:** Depois eu me passa o link.

**Marcos Masuchi:** Tá bom. Eu vou pegar aqui, eu já te passo e eu vou trabalhando e te mandando e você vai falando aí,

**Aurelio Saraiva:** Fechou? Então,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** fechou. Então,

**Marcos Masuchi:** Beleza,

**Aurelio Saraiva:** eu vou te passar alguns links ali de informação ali, tá?

**Marcos Masuchi:** fechou. Valeu, meu. Obrigadão, Aurélio.

**Aurelio Saraiva:** Valeu aí,

**Marcos Masuchi:** Abraço, cara. Ciao

  
  

### **A transcrição foi encerrada após 00:33:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
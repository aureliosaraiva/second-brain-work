# **ð Observações**  

 ago. 12, 2026

## **Gestao de certificados - Mapeamento/Processo**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Wagner Santos](mailto:wagner.santos@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Leandro De Carvalho Rasia](mailto:leandro.rasia@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Joseph Lopes](mailto:joseph.lopes@creditas.com) [Hudson Douglas Pereira](mailto:hudson.pereira@creditas.com) [~~Cleonice Dos Santos Cavalcante~~](mailto:cleonice.cavalcante@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Charley Oliveira~~](mailto:charley.oliveira@creditas.com)

Anexos [Gestao de certificados - Mapeamento/Processo](https://calendar.google.com/calendar/event?eid=NWRlcGI5bWFxYXBoZHQ2a2NwcjUwMmhvMHEgcm9kcmlnby5jYXJ2YWxobzFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?usp=drive_web&tab=t.gw9qgciyvuq5) [Gravação](https://drive.google.com/file/d/1V58BIoaA1VKgLXre-h5meyUZiIGSj18i/view?usp=drive_web) 

  
  

### **Resumo**

Reunião de pós-mortem analisou falhas na gestão de certificados e discutiu estratégias para governança de credenciais.  
  
**Falha e mapeamento inicial**  
Um incidente causado por certificado expirado revelou a falta de um proprietário centralizado para o ciclo de vida dos certificados. Iniciou-se um mapeamento abrangente para identificar validade e processos de renovação.  
  
**Riscos e monitoramento**  
Identificou-se que certificados compartilhados via canais inseguros representam riscos operacionais significativos. Ferramentas de segurança estão sendo avaliadas para monitorar falhas e melhorar a visibilidade desses itens.  
  
**Estratégia de gestão**  
A equipe debateu a viabilidade técnica de proxies de saída versus soluções de armazenamento centralizado de credenciais. Decidiu-se focar na gestão unificada de segredos de aplicação como solução de longo prazo.

  
  

### **Próximas etapas**

  - \[O grupo\] Preencher inventário: Registrar todos os certificados na planilha compartilhada incluindo datas de expiração e processos de renovação.
  - \[Rodrigo Silva De Carvalho\] Engajar times: Compartilhar o link da gravação com os ausentes e solicitar apoio na identificação de certificados.
  - \[Wagner Santos\] Mapear histórico: Levantar incidentes de certificados dos últimos 2 anos e adicionar informações relevantes à planilha de inventário.
  - \[Hudson Douglas Pereira\] Avaliar Datadog: Apresentar a ferramenta de monitoramento de certificados após retorno do time de vendas e realizar uma prova de conceito.
  - \[Alexandre Keller Albalustro\] Auditar certificados: Investigar a existência de certificados no time de Data Platform e reportar ao grupo.
  - \[Alexandre Keller Albalustro\] Realizar benchmarking: Compartilhar contatos ou lista de empresas com ecossistema similar para auxiliar em decisões arquiteturais.
  - \[Ronaldo Dias\] Verificar parceiros: Confirmar com o time de Trust a existência de certificados em integrações com parceiros.
  - \[O grupo\] Revisar Gestão Credenciais: Revisar a estratégia atual de armazenamento de credenciais no AWS Parameter Store e avaliar novos processos de renovação para melhorar a gestão de segredos.
  - \[Matheus Albarello\] Pesquisar Vulnerabilidade Vault: Investigar os detalhes técnicos sobre a vulnerabilidade no HashiCorp Vault mencionada durante a reunião.
  - \[Matheus Albarello\] Mapear Estado Atual: Pesquisar e se apropriar do estado atual da gestão de credenciais das aplicações da companhia.
  - \[Rodrigo Silva De Carvalho\] Detalhar Necessidades Credenciais: Fornecer especificidades sobre as aplicações atuais, incluindo fluxos de SCD e pós-originação, para auxiliar na definição de uma nova estratégia de segurança.
  - \[Rodrigo Silva De Carvalho\] Resumir Discussão: Publicar um resumo da discussão realizada nesta reunião no canal da equipe.
  - \[Rodrigo Silva De Carvalho\] Compartilhar Gravação: Disponibilizar o link da gravação do encontro para os demais integrantes que não puderam participar.

  
  

### **Detalhes**

  - **Acesso ao DataDog**: Hudson Douglas Pereira perguntou a Joseph Lopes sobre o procedimento para incluir um novo integrante do time no DataDog. Joseph Lopes esclareceu que o acesso é automático caso o usuário esteja na lista de Project, Product e Technology, e sugeriu compartilhar o link caso o acesso não esteja disponível ([00:00:04](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.le9g94fnejs7)).
  - **Abertura da reunião e contexto do incidente**: Rodrigo Silva De Carvalho iniciou a reunião explicando que o objetivo era oficializar o pós-mortem de um incidente recente no sistema Crivo, causado por um certificado expirado usado na integração com a B3. O incidente foi identificado após um processo de resolução de problemas, revelando uma falta de clareza sobre quem era o responsável pela gestão e renovação desse certificado ([00:03:04](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.3fnzxo7ve9k4)).
  - **Vulnerabilidade na gestão de certificados**: Rodrigo Silva De Carvalho pontuou que, durante o incidente, ficou evidente a falta de centralização e de um responsável claro (owner) para o ciclo de vida dos certificados. A equipe notou que não existia uma visibilidade centralizada sobre quais certificados existiam, suas datas de expiração e os processos de renovação, envolvendo diversas áreas como Engenharia, Network e outras ([00:05:55](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.u43ahtxb9cxc)).
  - **Proposta de mapeamento de certificados**: Rodrigo Silva De Carvalho sugeriu, como medida inicial, realizar um mapeamento completo de todos os certificados existentes, incluindo aqueles usados para fornecedores e infraestrutura, antes de definir um proprietário final. O foco inicial seria identificar os certificados, datas de expiração e processos de renovação, para depois estabelecer a governança adequada ([00:07:01](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.cf484f752p7e)).
  - **Perspectiva sobre a governança de certificados**: Renato Zannon concordou com a estratégia de separar o mapeamento da definição de responsabilidade, argumentando que é improvável encontrar um único time que gerencie todos os tipos de renovação devido à diversidade tecnológica. Ronaldo Dias reforçou a importância de iniciar o mapeamento sem esperar por uma governança perfeita, ressaltando que a colaboração de áreas como compras pode ajudar a identificar certificados adquiridos recentemente ([00:09:30](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.ns11ggpoagvz)).
  - **Registro de histórico de incidentes**: Wagner Santos disponibilizou uma planilha no chat para o início do mapeamento de certificados e se comprometeu a adicionar informações de incidentes dos últimos dois anos. Renato Zannon sugeriu focar a planilha em certificados que exigem renovação manual, excluindo aqueles que possuem renovação automática, os quais deveriam ser monitorados via infraestrutura ([00:14:42](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.s2reuxvm5wtm)).
  - **Ferramentas de monitoramento**: Hudson Douglas Pereira mencionou que está avaliando duas ferramentas de segurança do DataDog, o TLS Monitor e o SSL, para monitoramento de certificados e detecção de falhas de handshake. Eles aguardam uma resposta da equipe de vendas para agendar uma apresentação e uma prova de conceito ([00:17:38](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.dcss6svcgtbo)).
  - **Categorização dos certificados**: Renato Zannon listou categorias de certificados que precisam ser consideradas no mapeamento, incluindo MTLS (em que a Creditas é cliente ou servidor, como nos casos da BTG, DataPrev e Pomelo), certificados de CNPJ (renovados anualmente), certificados de VPN e certificados de assinatura digital (A1/A3). Rodrigo Silva De Carvalho ressaltou a necessidade de incluir certificados de assinatura usados pela operação em fluxos de sessão ([00:19:10](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.nodwkwlv46og)).
  - **Riscos operacionais e Shadow IT**: Aurelio Saraiva alertou que existem certificados circulando livremente na operação (compartilhados via Slack), o que representa um risco de segurança. Matheus Albarello sugeriu incluir esse inventário de certificados na plataforma de segurança e destacou a necessidade de alinhar com o Jurídico para controlar a emissão desses itens, evitando que fiquem ocultos ([00:24:35](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.652x254navm9)).
  - **Infraestrutura de certificados**: Renato Zannon esclareceu que a Creditas não utiliza uma Autoridade Certificadora interna para tráfego geral de aplicações, optando pelo uso de cadeias públicas como Let's Encrypt para simplicidade. Uma Autoridade Certificadora privada é mantida apenas para casos específicos de MTLS com parceiros ([00:29:49](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.kte90jl3ohjv)).
  - **Próximos passos do mapeamento**: Rodrigo Silva De Carvalho planeja realizar uma nova rodada com os ausentes para socializar o tema, além de envolver as áreas Jurídica e de Compras para completar o inventário. Matheus Albarello sugeriu integrar o registro de certificados e suas alterações no processo padrão de gestão de mudanças ([00:31:34](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.2hyj2xsy1tak)).
  - **Envolvimento da equipe de dados**: Alexandre Keller Albalustro comprometeu-se a verificar com o time de Data Platform se existem certificados utilizados por essa área, garantindo que o mapeamento seja abrangente ([00:34:39](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.7yz6w3r14m72)).
  - **Discussão sobre Proxy de saída**: Rodrigo Silva De Carvalho propôs uma discussão sobre a implementação de um proxy de saída para centralizar a gestão de certificados e credenciais, comparando com modelos onde o proxy gerencia a autenticação e a terminação TLS. Renato Zannon esclareceu que, embora a Creditas possua proxies reversos (como Cloudflare e Kong), a empresa não possui um proxy de saída para gerenciar conexões externas da aplicação ([00:35:34](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.tco7pulk7cqg)).
  - **Complexidade da arquitetura de proxy**: Renato Zannon e Matheus Albarello discutiram os desafios de implementar um proxy de saída, citando a complexidade operacional e o risco de tornar esse componente um ponto único de falha. Matheus Albarello compartilhou experiências anteriores negativas com arquiteturas de Service Mesh, sugerindo que alternativas como o uso do HashiCorp Vault para centralizar a gestão de credenciais seriam mais adequadas que um proxy ([00:38:05](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.82mc14icmu3f)) ([00:42:15](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.90kj527mdzm7)).
  - **Estratégia de gestão de credenciais**: A equipe concordou que o problema atual envolve não apenas a gestão de certificados, mas a gestão de credenciais de aplicação como um todo. Rodrigo Silva De Carvalho destacou o risco de manter chaves de API e certificados sendo compartilhados via canais de mensagens e sugeriu uma revisão no processo de rotação e armazenamento dessas credenciais, envolvendo os times de Segurança e Fundação ([00:49:00](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.4l50myt44xxi)).
  - **Conclusão e continuidade**: Rodrigo Silva De Carvalho encerrou a reunião reforçando o compromisso de compartilhar a gravação com os ausentes e manter o canal de comunicação ativo para o mapeamento dos certificados e a discussão futura sobre a estratégia de gestão de credenciais, contando com o apoio de Matheus Albarello e Renato Zannon para definir os próximos passos técnicos e de processo ([00:53:17](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.188kdn4mekun)) ([00:55:37](https://docs.google.com/document/d/1dxU93I8mkDdq1DOQTtbcFnYzK8CIiWwmpPJVQ-04BXQ/edit?ouid=108913238464406425154#heading=h.k98xq2yuvhvc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ki2teaZjU2AlRltMe4mQDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 12, 2026

## **Gestao de certificados - Mapeamento/Processo - Transcrição**

### **00:00:04**

  

**Hudson Douglas Pereira:** Ô,

**Joseph Lopes:** E

**Hudson Douglas Pereira:** ô, deixa eu aproveitar que você tá aqui tirar uma dúvida antes do pessoal entrar.

**Joseph Lopes:** aí?

**Hudson Douglas Pereira:** Eh, um rapaz que chegou novo no time ali, ele tava no no Alends hoje, ele me procurou para pedir acesso no data doog, perguntar sobre absorvabilidade e tudo mais. Eu falei da guilda para ele, ele pediu para adicionar ele no invite. É automático ou eh eh precisa é só mandar o link para

**Joseph Lopes:** é automático,

**Hudson Douglas Pereira:** ele?

**Joseph Lopes:** ele já deve ter acesso se ele tiver no na lista do Project Product e Technology.

**Hudson Douglas Pereira:** Hum. Tá. Pode ser porque ele não terminou o onboard ainda.

**Joseph Lopes:** E eu acho que ele já tá Uhum.

**Hudson Douglas Pereira:** Eu acho que a agenda, ele só compartilhou a agenda depois que terminou o onard.

**Joseph Lopes:** É, eu acho que sim, mas qualquer coisa só compartilha com ele. Mas eu acho que ele já vai tá sim.

**Hudson Douglas Pereira:** Boa. Beleza.

**Joseph Lopes:** Será que a galera vai entrar?

**Hudson Douglas Pereira:** Não sei. Tem um pessoal que tá confirmado.

**Joseph Lopes:** Devem estar em outra, né, principal.

**Hudson Douglas Pereira:** Uhum.

**Joseph Lopes:** Caramba, é Aurélio, o Edu Costa, o Mateus Albarello, Zannon, o Rodrigo lá, o acho que ele é manager da Tribe de Laz e é esses caras aí.

  
  

### **00:01:40**

  

**Hudson Douglas Pereira:** O, ainda bem que de manhã eu consegui focar e terminar bastante coisa enquanto tava no hands, cara, porque eu não consegui fazer nada agora tarde.

**Joseph Lopes:** É, eu não consegui fazer nada agora à tarde e de manhã eu fui lá no exame.

**Hudson Douglas Pereira:** Put, f\*\*\*, né?

**Joseph Lopes:** Pois

**Hudson Douglas Pereira:** Na de manhã eu foquei aqui,

**Joseph Lopes:** é.

**Hudson Douglas Pereira:** eu consegui terminar tudas aquelas aquelas testes que tava pendente do do PSD que eu tava ajudando a Gila.

**Joseph Lopes:** Ah, boa.

**Hudson Douglas Pereira:** Oba

**Joseph Lopes:** E aí, Zannon?

**Hudson Douglas Pereira:** tarde.

**Alexandre Keller Albalustro:** Boa tarde, pessoal. Tudo

**Hudson Douglas Pereira:** Boa

**Joseph Lopes:** Boa

**Alexandre Keller Albalustro:** bem?

**Hudson Douglas Pereira:** tarde.

**Joseph Lopes:** tarde.

**Rodrigo Silva De Carvalho:** Fala pessoal, boa tarde.

**Joseph Lopes:** Boa tarde,

**Rodrigo Silva De Carvalho:** Desculpem aí delicadeza aí. Marquei a renda e cheguei 5 minutos atrasado.

**Alexandre Keller Albalustro:** Угу.

**Renato Zannon:** Tá tudo bem.

**Rodrigo Silva De Carvalho:** Tava pr É

**Renato Zannon:** Tem bastante gente que não chegou ainda. A regra aqui só chega atrasado quem chega por último.

**Rodrigo Silva De Carvalho:** verdade. Dá mais um minuto aí. Ca. algumas pessoas que me avisaram que não iam conseguir,

  
  

### **00:03:04**

  

**Hudson Douglas Pereira:** Не

**Rodrigo Silva De Carvalho:** mas de qualquer maneira a gente a gente grava aqui se for preciso.

**Hudson Douglas Pereira:** у,

**Rodrigo Silva De Carvalho:** Essa é mais para dar um segundo pontapé, né? tiveram algumas pessoas que já participaram do postmortem ali comigo, mas aqui é mais para oficializar e inclusive pedir ajuda de boa parte do fórum que tá aqui.

**Hudson Douglas Pereira:** eu não sei se ele comentou com você, mas ele tinha uma um conflito de agenda que ele não vai poder participar. О.

**Rodrigo Silva De Carvalho:** Eu acho que a gente pode começar aqui.

**Ronaldo Dias:** Deixa eu só avisar antes,

**Rodrigo Silva De Carvalho:** E aí?

**Ronaldo Dias:** gente,

**Rodrigo Silva De Carvalho:** Ô

**Ronaldo Dias:** eu vou precisar sair na primeira meia hora, tá? Eu só tenho essa questão que eu tenho uma outra agenda na sequência aqui.

**Rodrigo Silva De Carvalho:** boa. Tranquilo, Ronaldo. Bom, coloquei para gravar aí. Eh, primeiro, obrigado pela disponibilidade e eu tentei deixar o máximo de conteúdo ali no invit, eu não sei se vocês conseguiram ler o material, at, enfim, mas só para dar um contexto para quem tá aqui e não participou. Recentemente a gente teve um incidente relacionado a certificado dentro do Crivo em si. Crivo faz uso de um certificado para integração com a B3.

  
  

### **00:04:39**

  

**Rodrigo Silva De Carvalho:** E esse certificado ele tinha inspirado, né? até a gente chegar no diagnóstico de que era o certificado pirado, levou-se um tempo. Isso é um fato, tentando entender se era a fonte que tava fora, se era algum problema internamente, enfim, depois de um trouble shoot, a gente conseguiu identificar que de fato o certificado tava inspirado. Aí com a identificação desse problema, a gente começa uma outra saga, descobrir se existe um processo de gestão de certificado, quem era o, qual era o processo paraa renovação desse certificado e assim por diante, né? envolvendo várias entidades. Ali a gente estava falando de Crivo, então fatalmente tinha TransUnion no meio do caminho, o nosso time aqui do service que estava atuando no incidente, uma galera envolvida, time de motores, time de risk e assim por diante. E aí conversando com algumas pessoas, eu eu particularmente sou novo na na na Creditos, então tem alguns processos que eu ainda tô descobrindo naturalmente. E aí fui acionando algumas pessoas no particular para entender quem era o owner dessa situação. Então, cheguei a falar com o Jefferson para ver se estava com Foundation, cheguei a falar com o Mateus para ver se era um tema que tava em Fossec. E aí nesse momento não me ocorreu de falar com o Vinícius, que acho que é de Telecom, se eu não me engano.

  
  

### **00:05:55**

  

**Rodrigo Silva De Carvalho:** Se tiver falando bobagem aqui, me ajudem. Mas como Vinícius? Enfim, piguei algumas pessoas, mas no paralelo a gente tava tentando resolver como é que a gente aciona o fornecedor, como é que a gente renova e assim por diante. E aí o que ficou claro em todas essas discussões é que não existia uma centralidade do tema, não necessariamente um owner, mas uma centralidade de saber quais são os certificados, data de expiração de todos eles, qual é o processo de renovação de cada um, possível impacto se esse certificado as espirar e assim por diante. E a gente percebeu essa vulnerabilidade nesse processo. E aí a sugestão nesse pósmortem que eu acabei convocando bastante gente é como é que a gente, antes de definir quem é owner disso, como é que a gente faz esse levantamento, mapeia todos eles, porque como eu falei, né, não tá centralizado. Então, alguns certificados estão sob responsabilidade da engenharia, outros de network, como o Zanon colocou aqui, outros aparentemente não tem ninguém. Então o certificado dentro do crio hoje ninguém olha, ou pelo menos agora vai passar a olhar porque a gente sabe que tem esse problema, mas ninguém olhava.

  
  

### **00:07:01**

  

**Rodrigo Silva De Carvalho:** Então, e a gente já vinha de um histórico recente, inclusive de incidentes com certificado. O da renovação do crio, por exemplo, não chegou a ser um incidente, mas eu me lembro quando eu cheguei em janeiro, tava Zanon, Zagueto, uma galera no numa jornada aí para fazer a renovação, inclusive com muita dificuldade com o próprio parceiro. Então, assim, a gente tava correu contra o tempo, né, porque já tava na data de expiração também, tava bem próximo. Então, a sugestão pós mortem foi, vamos fazer o mapeamento inicial e aí com o time de ETOPS aqui também com o time de Foundation, vamos fazer o mapeamento inicial de certificados de diferentes certificados, né, com fornecedor, infraestrutura de aplicação e assim por diante, porque a gente sabe que existem tipos diferentes. Vamos mapear, vamos entender data de inspiração, vamos mapear o processo pra renovação dos certificados e depois a gente determina se vai ter owner ou se vai ter por tipo ou por área e assim por diante. Acho que isso é menos importante nesse primeiro momento, mas surgiram duas dificuldades diante disso, mapear tudo. E aí precisamos de um movimento maior aqui de ajuda de bastante gente. Existe algum processo mais célere pra gente fazer isso?

  
  

### **00:08:15**

  

**Rodrigo Silva De Carvalho:** de repente olhar no Cong, vê o que já tá no cloud fair, enfim, por isso fora aqui pra gente exercitar, ver se existem caminhos mais práticos. Eh, vocês já querem reagir sobre esse tema ou eu fecho aqui? Boa. Beleza. E aí, diante do mapeamento, da escrita, do processo de renovação, a gente fecha essa matriz de responsabilidade. E fundamental, né, conversando com o Jefferson e o time dele tá representado aqui, como é que a gente cria um processo alarmístico para isso, né? ter um conflence mapeado legal ou uma planilha muito bacana também, mas se ninguém olhar, se ninguém tiver monitorando isso, fatalmente vai passar em algum momento,

**Hudson Douglas Pereira:** M.

**Rodrigo Silva De Carvalho:** a gente Right. escorregado. Então, é tentar casar todas essas ações. Não tem a menor pretensão que isso se resolva em uma, duas semanas. Acho que é um trabalho que vai se estender aí, vai precisar de bastante gente, mas como eu sofri com esse tema e acho que outras pessoas também passaram por isso aqui, acabei fazendo a provocação e tô aqui só fazendo o papel de colocar todo mundo na sala, mas entendo que é um tema que é geral que acreditas e que vai precisar do apoio de todo mundo.

  
  

### **00:09:30**

  

**Renato Zannon:** Boa. Perfeito. Eh, eu acho, Rodrigo, gostei muito da forma que você colocou de separar a discussão do mapeamento do certificado do owner sobre eles, porque eu acho que foi justamente nisso que a gente errou até hoje, sabe, de localizar no time que, digamos, tem o conhecimento para fazer aquela renovação, a responsabilidade de saber quando aquela renovação precisa acontecer. Eh, porque aí como a gente tem metodologias diferentes, dependendo do cenário do certificado, acabou que a gente ficou com uma responsabilidade muito difusa em vários times diferentes, né? Dependendo se é algo usado dentro de aplicação, se é usado dentro do crio, se é usado na cloudfare e aí a gente ficou com cenários diferentes pro que é no limite o mesmo problema, né? e aí acabou perdendo a oportunidade de ter uma gestão centralizada disso. Eh, eu vou começar dizendo que eu acho altamente improvável que a gente encontre um único time que vá resolver todo tipo de renovação, porque de novo, a gente tem tecnologias muito diferentes, tem cenários que vai depender de deploy de aplicação, vai ter que coordenar com fornecedor, etc. Mas eu concordo que a gestão como um todo, um ownership de cada caso, faz sentido tá centralizado. Eh, e aí acho que respondendo a sua pergunta anterior, eu não sei se a gente vai ter uma fonte única para isso, eh, porque, enfim, de novo, as tecnologias são muito diferentes, né?

  
  

### **00:11:04**

  

**Renato Zannon:** Depende se é usado para MBTS por aplicação, se é usado, se é um certificado de que um parceiro passou pra gente, como era o caso do que lá no começo do ano. Eh, enfim, acho que vai ter muitos casos desses. Eh, acho que a gente vai ter que coletar com tempo e eventualmente a gente vai lembrar alguns ou descobrir que algum inspirou e aí vamos ter que colocar no controle central. Mas eu não colocaria um um controle exaustivo como um pré-requisito. Acho que a gente pode, vai ter alguns casos que a gente já sabe, já tem como mapear. já iniciaria por ali e aí a gente vai enriquecendo conforme outros surgindo. M.

**Ronaldo Dias:** Acho que o Zanão comentou um pouquinho do que eu ia falar, porque eu tenho receio da gente ter dificuldade de encontrar alguns casos, né? Eh, falando que é uma visão de engenharia, talvez o que eu tenha mapeado mais a nível de código, de aplicação, dos projetos que a gente mexe mais do dia a dia, talvez seja mais simples de mapear, né? Sa. o que a gente tem, mas dentro das BU, os produtos emergem uma série de soluções ali que podem ter algum certificado lá e que talvez a gente como produto, engenharia, tecnologia nem tenha tanta ciência da existência daquilo, né?

  
  

### **00:12:14**

  

**Ronaldo Dias:** Eh, eu que eu ia comentar talvez com um caminho que a gente pode usar, né? Se for certificados que a gente tá adquirindo, talvez compras pode nos ajudar a ter um cheiro de quais certificados foram comprados aí no ou renovado nos últimos anos, mas tem casos de certificado que a gente pode receber de fora, que aí talvez seja um fluxo que a gente não capture dessa forma, mas eu iria na linha do anomo, eu acho que a gente pode começar a levantar alguns e já estruturar essa governança, mas eu não esperaria levantar tudo para estruturar a governança, né? Porque pode ser que a gente vai daqui um ano descobrir algum novo, assim. Acho que é um pouco da natureza da coisa.

**Rodrigo Silva De Carvalho:** Eu

**Ronaldo Dias:** É algo meio que roda meio oculto aqui dentro da acreditas, né? T a gente colocar luz em todos pode ser demorado.

**Rodrigo Silva De Carvalho:** eu eu corroboro, tá? Acho que o que a gente já tiver e conseguir monitorar, maravilha. Isso já nos dá um pouco mais de segurança. E aí entendo sim que tem outras áreas aqui que vão poder poder contribuir compras. Eh, inclusive o Wagner tinha ficado, não sei se deu tempo Wagner de fazer isso, mas de fazer um levantamento dos últimos incidentes que a gente teve relacionado inclusive a a a certificados.

  
  

### **00:13:26**

  

**Rodrigo Silva De Carvalho:** Isso muito provavelmente dar um norte ali pra gente do que era mais crítico, né? Já que já tem um registro de problema, esse cara, esses caras a gente consegue colocar uma lupa em cima. Eh, inclusive o Wagner já tinha criado uma um arquivo ali pra gente começar esse mapeamento. Não sei se você quer apresentar, Wagner, e já dar um contexto aqui pra gente, mas é um é um ponto de partida já. Acho que isso vale a pena. E aí depois eu eu queria trazer um tema aqui, aproveitar que o Aurélio tá aqui, o Zanon também pra gente falar sobre um tema que começou Zanão, lá no MTLS com o BTG, quando a gente tava falando da dificuldade ali de atualização do certificado com eles para entender se em algum momento, em algum espaçotempo aí a gente consegue começar a discutir sobre esses certificados não estarem na aplicação, né? Entendo que é mudança de arquitetura, é uma discussão maior, entre outras coisas, mas talvez seja um pontapé inicial para essa discussão. Diante do cenário que a gente teve, são trabalhos paralelos, eu entendo, são coisas diferentes. Uma coisa é mapear, criar observabilidade aqui, monitorar e ter um processo de renovação. Outra coisa, a gente pensar no modelo diferente de arquitetura que nos proporcione mais celeridade nessas inovações e até atualização.

  
  

### **00:14:42**

  

**Rodrigo Silva De Carvalho:** Mas só queria setar aqui a o ponto pra gente aproveitar o as pessoas e o tempo aqui também. M.

**Wagner Santos:** Boa, Rodrigo. Aqui no chat eu coloquei o link da planilha, né? ali vocês acessando, vocês podem, eu coloquei algumas informações que eu achei válida no preenchimento, mas vocês podem ficar à vontade para editar algum campo lá que for necessário, né, e colocar as informações de cada certificado. E sobre o o histórico de BOP, de fato aqui de certificado, a gente não tinha muitos BOP certificado. Teve esse que o Zannon comentou do início do ano, né, que foi o que apareceu ali para mim nos relatórios, né, que depois eu vou até adicionar ali, não sei se o Zannon também já consegue meio que colocar ali também esse certificado, mas eu vou me aprofundar em mais bopes histórico que eu peguei do desses seis meses, né? Vou ver se eu pego de legado ali uns dois anos para trás e tentar colocar lá também, mas a planilha tá aqui no chat, vocês podem dar uma olhada lá, né? E de fato, eh, se tiver alguma coisa ali que vocês verem que faz sentido colocar, pode criar colunas, podem mexer à vontade lá na planilha.

**Renato Zannon:** Eu eu colocaria uma uma opinião aqui que eu sei que foi só um exemplo da só para só para aproveitar.

  
  

### **00:16:12**

  

**Renato Zannon:** Eh, esse primeiro caso aqui que tá como tinha um certificado do do AC e tal, eh, de renovação automática. Esse tipo de caso eu não colocaria na planilha, tá? Eh, não que a gente não precisa acompanhar esse tipo de certificado, mas eu acho que o nível de monitoramento é essencialmente outro. Aí é mais um monitoramento de infraestrutura para caso a renovação de pau por algum motivo. Eh, porque não é esperado que a gente precisa atuar em casos como esse, né? Diferente dos outros que a gente tava discutindo, que são, cara, renovações manuais ou tem que tomar uma ação, eventualmente tem que fazer uma compra, né? Então, caso que às vezes a gente tem que atuar dois meses antes de inspirar. Então eu acho, eu sugeriria a gente focar nesses casos e aí deixar uso de renovação automática de fora, que inclusive vai ser a grande maioria do certificados da Creditas.

**Hudson Douglas Pereira:** Não seria interessante, talvez até para esses de renovação automática ter uma aba separada ali que ele vai ficar registrado que da existência dele e um ponto de contato, por exemplo, ah, tal tribo é responsável caso a renovação automática de erro para facilitar essa comunicação no futuro. Se se houver um problema.

**Renato Zannon:** Pode ser que 95% vai ser foundation.

  
  

### **00:17:38**

  

**Hudson Douglas Pereira:** Eh, aproveitando que eu já puxei a vez aqui também, eh, na semana passada mesmo eu comecei a olhar para duas ferramentas do DataD ali, eh, TLS Monitor e em SSL, bom que eu vou esquecer o nome bem agora, mas eh são dois produtos de segurança voltado para monitoramento de certificado de segurança que ele que ele possibilita Kom. acompanhar alguns traces ali que indica uma falha de de certificado de handshake ali e criar monitoramento para tempo de inspiração. Então eu acho que vai bem na linha do que a gente precisa aqui. Eu já pedi uma apresentação pro time da de vendas da DataDadog. Eu só tô aguardando uma resposta ali. Assim que eles sinalizarem eh qual a ferramenta mais adequada pro cenário que a gente precisa aqui, eu posso marcar uma apresentação e já começar a fazer uma poque disso. Tô só aguardando a resposta deles ali quanto a esse tema. Eu vou deixar referência aqui no chat dos dois também.

**Renato Zannon:** Bora. Talvez a gente possa aproveitar o tempo aqui, aproveitando, aproveitando fórum pra gente listar essas categorias de certificados que a gente obviamente não vai fazer esse exaustivo aqui, mas pelo menos ajuda a gente a a nossa que preenchendo a planilha, eh, que eu acho que a gente vai ter algumas diferentes aí, ajuda inclusive a lembrar Eh, se ninguém discordar, vou puxar a fila aqui.

  
  

### **00:19:10**

  

**Renato Zannon:** Eh, eu enxergo aqui certificados de MTLS, que acreditas é cliente, como é o caso que o que o Rodrigo deve estar mais na cabeça aí, como o caso da BTG, caso da data prév, eh, caso da, como é que é o caso? Da pomelo, né? Os três casos em que a gente é cliente no MTLS. Tem casos em que a gente é servidor no MTLS e aí tem vários barbooks da Crivo, por exemplo. Esses de regra tão lá na na Cloudf tem bastantes certificados assim da Pomelo também tá nessa lista, né? a gente é tanto cliente quanto servidor no caso da pomelo. Ah, vai ter casos, pegando o exemplo do incidente recente, casos dentro da criados são usados como MTLS dentro da Crivo, né? a Crivo usando, sendo um cliente no TLS, que a gente vai ter que aí, enfim, a gente vai ter que ter alguém com com acesso ali pra gente conseguir listar todos eles. Eh, um desses casos é exatamente acreditas, né? Então, tem o caso lá do início do ano é um caso em que a a Crivo na Creditas. Esse certificado estava respirando. Que mais? Bom, vai ter casos de SNPJ de modo geral, né?

  
  

### **00:20:44**

  

**Renato Zannon:** acaba tendo um pouco de overlap de categoria aqui, mas casos de CNTJ que tem que renovar anualmente, é usado falar para data prévia, por exemplo, que aí tá em aplicação. Eh, vai ter casos que por um motivo ou por outro a gente não usa renovação automática, eh, certificado da VPN, por exemplo, a gente compra e renova e coloca lá no Fortgate anualmente. Eh, se estão lembrando pensando de alguém

**Rodrigo Silva De Carvalho:** Tem os de assinatura pros fluxos de sessão. Não impacta a aplicação, mas não deixam de ser certificados, né? Tanto o A1 quanto o A3. Eu acho que vale a pena se a gente conseguir monitorar de alguma maneira isso. Seria importante

**Renato Zannon:** me parece, mas eles são usados por pelo time de como é que é?

**Rodrigo Silva De Carvalho:** isso pela pela operação paraa assinatura das sessões, resolução e tudo mais.

**Renato Zannon:** Imagino que o time jurídico também deve ter certificados a

**Rodrigo Silva De Carvalho:** Sim, provado. Os que ficam em aplicação aqui são só os víde card Ou, ou, ou tem outros também. Tem os MTS que você já comentou, né?

**Renato Zannon:** aplicação não devem tercard não.

**Rodrigo Silva De Carvalho:** Não, nenhuma.

  
  

### **00:22:35**

  

**Renato Zannon:** Não, porque nossas aplicações não terminam TLS, né? TLS termina na infra.

**Rodrigo Silva De Carvalho:** Entendi.

**Renato Zannon:** Então vai ser sempre na cloud flare, no próprio é só quando acreditas é cliente usando o certifical. Não tá vendo a mente caso.

**Rodrigo Silva De Carvalho:** o as integrações com os parceiros ali, Ronaldo, com o único eh tem alguma distinção de certificado ali?

**Ronaldo Dias:** que eu me lembre, não tá? Eu preciso dar um check com o time de trust para ver se temos alguma coisa, mas que eu me lembre não. Onde eu acho que pode ter alguma coisa e eu não sei se o Toca tá nessa agenda, porque agora o sistema tá com ele. Eu acho que lá em home, eh, na hora de consultar algumas informações, o pessoa talvez não seja nem algo sistêmico. A operação tem alguns uns automações, algumas coisas lá que eles podem usar algum tipo de certificado ou a própria operação trabalhando em si, né? Acho que

**Rodrigo Silva De Carvalho:** Verdade. Acho que o time de BP ali também acabou passando aqui.

**Ronaldo Dias:** é, acho que são os casos que eu vejo, mas eu vou confirmar essa se a gente tem alguma coisa em trust ali com os parceiros. Eh, eu já mapeio na planilha ali, mas que me vem à cabeça, eu não sei exatamente, mas eu chutaria que deve ter algum ali pensando em coisas de BP, home, principalmente, que deve deve ter certificado.

  
  

### **00:24:35**

  

**Aurelio Saraiva:** Não tem sim, tá? Eh, com toda certeza, tá?

**Renato Zannon:** О.

**Aurelio Saraiva:** tem certificado eh circulando livremente

**Ronaldo Dias:** He,

**Aurelio Saraiva:** eh na operação, tá? De um leque pro,

**Ronaldo Dias:** eita

**Aurelio Saraiva:** tá? É, foi faz assim que uma vez eu consegui um certificado aí para fazer um

**Ronaldo Dias:** nós.

**Aurelio Saraiva:** teste perguntando,

**Renato Zannon:** Eu lembro, fiquei bem feliz.

**Aurelio Saraiva:** perguntando que que tem um certificado aí para eu usar.

**Ronaldo Dias:** É, eu imaginei porque, sei lá, algumas plataformas que eu acredito que o pessoal deve consultar informação eh de cartório, coisa do tipo, deve exigir um certificado. Isso esse acesso não é feito sistemicamente, né? Então, deve ter certificado circulando por aí. Apesar de ser manual, é o tipo de coisa que se para operação de qualquer forma também, né?

**Renato Zannon:** E, e aí tem uma frente paralela pra gente eh olhar para para PAN, para esses casos, enfim, tem eh outras coisas aí envolvidas nessa gestão de credencial.

**Aurelio Saraiva:** Sim, eu acho que é um ponto aí pro pro time de Infosco, porque eh circula livremente é a senha do certificado, tá?

  
  

### **00:25:50**

  

**Aurelio Saraiva:** Para abrir ele e tudo é livremente de Slack, tá?

**Matheus Albarello:** Boa, bom ponto. Eh, a gente tava discutindo isso aqui, tava falando com o Jeff também, o Shu antes, que hoje a gente tem muito mais visibilidade dos certificados de infra, né, que estão com a gente, mas a ideia é que justamente a gente consiga ter uma visibilidade maior, né, do todo e também de desses certificados que tão blind aqui, né, enfim, entre Foundation, Infosc e os times de de engenharia. Acho que também uma das ideias do Rodrigo era justamente essa, né? Que a gente também tivesse essa essa visão. Não s não temos ainda definição, acho que a gente discutiu na última agenda exatamente sobre papéis e responsabilidades, quem fica com o quê. Acho que nesse momento a importância maior a gente ter essa visibilidade mesmo, ter esse mapeamento e até sugeriria, eh, apresentei Yeah. hoje ali na noh hands, a plataforma de segurança, daqui a pouco, se a gente não tiver uma solução, como o pessoal comentou aí, eh, data do, enfim, para para fazer esse mapping, eh a gente pelo menos minimamente ir cadastrando, eh, esse inventário, vamos dizer assim, de certificados eh lá na plataforma.

  
  

### **00:27:21**

  

**Matheus Albarello:** facilmente eu consigo criar um módulo ali e a gente vai cadastrando isso. Mas esse ponto aí da geração, eh, provavelmente, Aurélio, eh, enfim, na hora de criar o CT ali, a galera não tem muito esse cuidado, talvez, com a com a secret. E aí a gente também pode pensar aqui em como em como armazenar isso, mas tu diz tipo papo de slack no sentido que a galera compartilha assim numa boa assim no notepad da vida um a circuit do certificado e não tem um cuidado.

**Aurelio Saraiva:** Sim, tipo, pessoa pega direta diretamente o certificado, manda via arquivo no mensagem de Slack e manda qual que é a senha para destravar a senha do certificado, tá? Eh, claro, só acaba não circulando tanto em canal prier público,

**Matheus Albarello:** Okay.

**Aurelio Saraiva:** tá? Mas eh, pessoal circula entre eles, tá? Esses esses certificados aí, tá? Eles geralmente são certificado de SNPJs, tá?

**Matheus Albarello:** Ah,

**Aurelio Saraiva:** Eh, então assim, para gerar eles teria que passar pela área de acho que é jurídico,

**Matheus Albarello:** boa.

**Aurelio Saraiva:** né? Quem que você falou da última vez, ô Zannon, do Foi jurídico, né?

  
  

### **00:28:46**

  

**Aurelio Saraiva:** não teve que porque ele precisa de assinatura de do Rômulo, coisas assim, né? Então assim, talvez dá para eh alinhar com essas áreas aí,

**Renato Zannon:** Sì.

**Aurelio Saraiva:** né? Quando eles forem gerar esses tipo de certificado,

**Matheus Albarello:** M.

**Aurelio Saraiva:** né? Tipo, eh, o time de vocês ser informado sempre que gerar um certificado desse aí. Então, vocês sempre vão saber na fonte quando é um certificado é gerado, em vez de sair caçando, quais são os certificados disponíveis, sabe?

**Matheus Albarello:** Boa.

**Renato Zannon:** Sim, concordo. Controlando a emissão e eventualmente gerenciar a instalação mesmo,

**Matheus Albarello:** Ja.

**Renato Zannon:** né? Porque como são casos para para uso local, para acesso, por exemplo, em cartório, que nem o Ronaldo tinha explicado, é um caso que a pessoa vai instalar no sistema operacional e usar a via navegadora. Não precisa necessariamente tá sabendo essa senha, nem ter acesso diretamente no arquivo para para em lugar nenhum. Então é quanto mais acessível pior esse tipo de secret.

**Matheus Albarello:** E só uma dúvida de de também uma dúvida de Lego aqui. A gente tem uma CA interna aqui para pro certificado de aplicação

  
  

### **00:29:49**

  

**Renato Zannon:** Eh

**Matheus Albarello:** creditas.

**Renato Zannon:** Nós temos uma CA, só que não é usada para isso. Eh, a nossa as nossas aplicações para comunicação TLS interno, ela usa cadeia pública, tá? Let encrypt, eh, então que a gente tem em parte por simplicidade, né, para não ter que ficar em beebrando a CA localmente em todos eh em todos as aplicações, todas as imagens, etc. Eh, a gente tem uma CA privada que é usada para cases bem específicos, eh, do tipo quando a gente tem que gerar um certificado para fechar MTLS com parceiro, né? Aí a gente tem esse MTLS que aí sim de fato é usado para uma aplicação, mas não é o o certificado que é usado para todas as requests daquela aplicação, somente para fazer chamadas eh naquele caso específico de MTLS. Eh, a gente chegou a discutir eh usar essa mesma CA no passado para 802 no Shift,

**Matheus Albarello:** Boa.

**Renato Zannon:** por exemplo, mas isso eh foi uma ideia no passado, mas não alcançou.

**Matheus Albarello:** Nac. É, hoje em dia tem talvez soluções melhores pra gente pensar.

**Renato Zannon:** É, sim, sim. E ainda mais considerando que todo mundo tá tá remoto, a a utilidade diminui, né, de desse tipo de coisa aqui.

  
  

### **00:31:34**

  

**Renato Zannon:** A gente pode falar de WP Enterprise e

**Matheus Albarello:** Uhum. Bem mais

**Renato Zannon:** escritório.

**Matheus Albarello:** simples. Legal. Eh,

**Renato Zannon:** Oh.

**Matheus Albarello:** o Wagner tá tá mandando no chat aí.

**Rodrigo Silva De Carvalho:** Eh, acho que como próximos passos a gente já tinha diante da primeira agenda ali, a gente já tinha criado um canal para Estema até pro Wagner construir a primeira versão do arquivo, compartilhar com a gente. E aí tínhamos esse combinado de trazer esse fórum aqui para compartilhar o tema depois de ter esse arquivo. Entendo que a gente já tem o ponto de partida agora, é mapear esse arquivo. Tem algumas pessoas que não estavam aqui que eu vou vou fazer uma segunda rodada com essa galera para socializar com eles o assunto, pedir ajuda naturalmente. E e aí acho que como próximos passos, além do mapeamento que tá na planilha, que vai pra planilha naturalmente, eh esse processo de monitoria, tem as entidades que eu vou ajudar aqui a a gente aterrizar o tema, né, jurídico, compras, para ver o quanto a gente consegue eh avançar com eles ali, porque eles devem ter um percentual mapeado já bem grande. E aí a gente vai lidando com esse tema no assim que assim, acho que quanto mais a gente evoluir no mapeamento e já começar a monitoração, mais fácil vai ficar depois a gente definir se teremos um ou vários, né, dependendo do tipo de certificado.

  
  

### **00:33:17**

  

**Rodrigo Silva De Carvalho:** E aí se precisar incluir mais gente no canal, enfim, fique à vontade. Foi só um grupo pra gente ir trocando essas informações e e tentar sair do outro lado.

**Matheus Albarello:** Yes. E um caso legal,

**Rodrigo Silva De Carvalho:** Beleza?

**Matheus Albarello:** né, Rodrigo, pra gente daqui a pouco ter o registro de GMO de padrão, né, alteração de certificados,

**Rodrigo Silva De Carvalho:** Exato.

**Matheus Albarello:** já que a gente tá falando em outros fóruns lá sobre gestão de mudanças, acho que esse aqui seria um um cenário legal pra gente ter, porque a gente agora tá tentando catar registro de incidente, request, tickets do passado que tenham qualquer referência certificado para fazer um cross ali. e e alimentar o inventário. Lembro que o Wagner tava olhando alguma coisa nesse sentido, né? Da última vez que nós conversamos que eles iam fazer um cheque ali em todos os tickets de ITOps, mas, né? Agora já pensando daqui paraa frente, isso certamente seria algo legal da gente ter dentro uma mudancinha padrão ali, né? Só uma pré-aprovada, né? Pra gente ter o registro.

**Rodrigo Silva De Carvalho:** Sim. E aí eu reforço com as pessoas que não conseguiram entrar, compartilho o link da gravação no canal e e reforço o pedido de ajuda nesse mapeamento.

  
  

### **00:34:39**

  

**Rodrigo Silva De Carvalho:** Não sei se ali com a com a Daniely Luz Santos tem alguma coisa também. Eu tentei incluir o máximo de pessoas que eu consegui, mas entendo que isso ia gerar bastante conflito e naturalmente nem todo mundo ia conseguir participar, mas em data eu tenho zero visibilidade se existe ou não o certificado do lado de lá também. Então acho que vale o reforço com todo mundo

**Alexandre Keller Albalustro:** Rodrigo, é isso.

**Rodrigo Silva De Carvalho:** lá.

**Alexandre Keller Albalustro:** Até um obrigado por incluir aqui no na na reunião. Vou levar isso pro time de data plataforma e ver o que que a gente tem ali do nosso lado, tá?

**Rodrigo Silva De Carvalho:** Boa. Maravilha, cara. Obrigado. É isso,

**Alexandre Keller Albalustro:** Yeah.

**Rodrigo Silva De Carvalho:** senhores. Acho que ganhamos um bom tempo aqui, quase 20 minutos. Beleza.

**Renato Zannon:** quer quer aproveitar para discutir aquele outro tópico, Rodrigo, ponto do gestão dentro da atração.

**Rodrigo Silva De Carvalho:** Sim. Acho que não sei como é que a gente inicia essa discussão, Zannon, mas acho que você tem boa parte desse contexto, né? A gente vem falando ali por conta do BTG,

**Renato Zannon:** M.

  
  

### **00:35:34**

  

**Rodrigo Silva De Carvalho:** mas é mais pegando o histórico assim de de outras casas eh sobre essa centralidade dos certificados. Isso normalmente ficava no gateway e isso nos ajudava em alguns aspectos na manutenção, na monitoração do tempo de inspiração, até numa renovação diminuir down time, né? Eu me lembro que na ocasião você tinha sinalizado sobre a gente não ter essa estratégia ainda. ainda não ter um proxy reverso. Eh, e eu cheguei a compartilhar isso numa outra tradurlio. E aí, como estão todos aqui, acho que vale a pena a gente entender se isso faz sentido ou se não faz. Talvez não pro momento, mas seria uma boa oportunidade.

**Renato Zannon:** Boa. É só só um detalhe de nomenclatura. Eh, a gente tem um proxy reverso, o que a gente não tem é um proxy. Então, eh, só para só para deixar claro assim, a gente tem camadas eh que antecedem a aplicação em toda a requisição que chega na credência. Então, tanto cloud, flare, cong, load balancers, etc. E tem toda todo acontece antes dessa camada na quando chega na aplicação já tá tudo validado, a gente já sabe a identidade do cliente,

**Rodrigo Silva De Carvalho:** Угуm.

  
  

### **00:36:51**

  

**Renato Zannon:** certo? E todo esse ponto foi resolvido. O que a gente não tem é um proxy de saída, tá? Eh, ou seja, quando a nossa aplicação vai fazer uma requisição externa, ela sai paraa internet por conta própria, certo? eh, usando Natk para infinito WS, etc. Mas a gente não tem um proxy de saída eh que em algumas eh ingress proxy, enfim, eh que tem algumas arquiteturas que faz com que, por exemplo, para chegar na BTG, não é a nossa aplicação que chega na BTG, a nossa aplicação chega num proxy interno e o proxy interno chega na BTG, certo? Eh, nós não temos isso hoje. Se tivéssemos, que é o povo do do Rodrigo, a gente gerenciaria esses eh essas chaves de MTS e você poderia discutir até credenciais de acesso externos de modo geral, né, chaves de API, etc. Você gerenciaria nesse nível desse proxy, né, e não no nível da aplicação. A aplicação ela só faria a chamada interna para chegar lá. Eh, para ser muito honesto, a gente nunca discutiu eh profundamente ter um tipo ter esse tipo de de caso aqui, tá? Eh, em parte, porque eu acho que a necessidade nunca surgiu.

  
  

### **00:38:05**

  

**Matheus Albarello:** Ja.

**Renato Zannon:** Acho que a demanda aqui vem muito de principalmente de visibilidade do ponto de vista de infos tá eh visibilidade de tráfego, por exemplo, né? Hoje só a própria aplicação que faz a requisição que tem visibilidade do que trafega ali. Se você tem esse próximo intermediário, você tem uma camada que pode fazer e pode fazer DP, pode logar, pode fazer o que for, pode registrar. Hoje a gente não tem isso. Eh, por outro lado, é uma camada que operacionalmente ela é complexa, né, porque é um componente crítico que se ele cai, você essencialmente derruba a empresa inteira, né? um análogo do ITG para saída. Eh, fora a quantidade de credenciais, aí se a gente passar gestão de credenciais ali dentro, a quantidade de credenciais concentradas em muito ponto, né, que torna um componente importante do ponto de vista de infoscante disso. Então, acho que assim, não evoluímos nisso, para ser bem honesto, acho que nunca foi algo que a gente conversou realisticamente sobreer. Eh, até algo que e a WS hoje em dia tem algumas soluções, não exatamente para isso, mas tem o o network firewall que faz alguns aspectos de eh de terminação TLS, de de controle de saída mesmo, né?

  
  

### **00:39:34**

  

**Renato Zannon:** De controle de tráfego de saída.

**Matheus Albarello:** Что?

**Renato Zannon:** Mas não há mesma coisa de ter um proxy gerenciado para isso. Eh, enfim, eu acho que a gente teria que talvez discutir com mais calma se teria outros fatores além da questão da dor de gestão e certificado pra gente trazer um componente desse e aí priorizar junto com Fossec Foundation, que não é algo muito trivial de colocar também, tá?

**Rodrigo Silva De Carvalho:** Sim. É o que tem se discutido fortemente e pode ser até que você já tenha participado

**Renato Zannon:** Risco.

**Rodrigo Silva De Carvalho:** dessas discussões, é sobre a gente começar a ter as contingências necessárias. Quando eu digo contingência sobre, por exemplo, BTG hoje é o nosso único parceiro responsável pelo desembolso. BTG tiver fora, a gente simplesmente para de desembolsar aqui. Para de liberar dinheiro na conta do cliente. A gente tem o único fornecedor para fazer o gerenciamento de cobrança também, que é o Cobana. Então já tem uma outra discussão para entender, faz interno, não faz, né? Então são poucos exemplos em que exige vai exigir uma governança, uma governança diferente ali quando a gente tiver falando de autenticação com esses parceiros. Então tem Cobana, tem BTG, eh a gente tá mudando o fluxo lá pós originação, né, falando de funding, a gente já tá saindo de troca de arquivo, Knab, por exemplo, indo paraa API.

  
  

### **00:40:59**

  

**Rodrigo Silva De Carvalho:** Entendo que nesse primeiro momento a gente tá falando só de secret ali de autenticação mesmo, ALF, mas isso pode evoluir para um modelo de autenticação diferente, né, em alguma discussão. Então eu eu concordo com você. Eu não sei se a necessidade ela é ela exige essa eventual robusteza agora, mas eu achei pertinente diante do tema que a gente teve do incidente e tudo mais e dessas discussões sobre contingência, se isso deveria fazer pauta ou não da discussão. Se fizer seria um bom ponto de partida, né? tem cases agora para poder avaliar e entender se faz sentido, se é o momento, se não pacificar, entender que a gente ainda não precisa e que a gestão existente funciona e que dá pra gente sustentar isso por um bom tempo.

**Renato Zannon:** É, aqui eu ia perguntar até a opinião do Mateus disso assim, porque para ser honesto, nunca trabalhei em um lugar que tivesse, apesar de entenderalmente como daria para construir. Tá aí.

**Matheus Albarello:** M.

**Renato Zannon:** Acho que é até legal trazer o o contraponto aqui para ver se talvez esteja herdando o histórico, acreditas, de nunca ter tido. E por isso sou a mais só a mais complexa do que seria na realidade. Aí acho que pode ser legal trazer perspectiva de outros de outras casas também.

  
  

### **00:42:15**

  

**Matheus Albarello:** Boa. Eh, cara, é uma boa discussão. Acho que isso muda bastante ponto de vista de de arquitetura, eh, das soluções. Eh, pensando em casas anteriores, a gente também não tinha por uma questão de performance. Eh, eu vi vim do mundo de adquirência onde milissegundos importavam muito. E aí colocar alguém na frente para isso, eu confesso que eh vi poucas vezes. Eh, mas vamos lá. Acho que é um exercício legal da gente pensar eh o bom e clássico proxy reverso. OK. Mas quando a gente fala do proxy de esse proxy de aplicação que você tá citando, não, eh, vai pedir, é, vai pedir como IP gat, né? Hã, sim. A gente também

**Rodrigo Silva De Carvalho:** usávamos como como os dois lá,

**Matheus Albarello:** utilizar

**Rodrigo Silva De Carvalho:** como IP gato e como proxy

**Matheus Albarello:** toxicação.

**Rodrigo Silva De Carvalho:** também.

**Matheus Albarello:** Boa. Eh, quando você falou prox, eu já já logo liguei no nos usuários, mas tô entendendo aqui que é que é diferente, né?

  
  

### **00:43:40**

  

**Matheus Albarello:** Eh, já vi isso funcionar com um Csul também, até numa ideia muito próxima de um de um serviceh. Eh, a experiência foi ruim, o projeto fracassou, não deu certo e a gente abandonou o Service SMCH eh por uma série de questões de microssegmentação e, enfim, se não tem um mapeamento muito maduro hoje disso, eh, pode ser um problema. Mas realmente minhas experiências anteriores não foram nesse sentido, cara. Então se a gente quisesse criar alguma coisa assim aqui, acho que existem opções assim pra gente discutir, né? Talvez as coisas mais questões mais modernas do que propriamente isso. Ver pedir seria um deles, né? Ou enfim, né? Hoje talvez a gente tenha alguma coisa no Cong também que a gente pudesse explorar. Mas minha, talvez minha experiência aqui não seja tão positiva, não agregue tanto.

**Renato Zannon:** Acho que a gente pode pegar outros casos dentro de de infoc também, pegar pegar você já tiveram exemplos diferentes.

**Matheus Albarello:** Mas você só no viés de security mesmo ou não? Que tu imagina isso? Yeah. essa implementação, o caso de uso

**Renato Zannon:** Cara, eu acho que principal vantagem é do ponto de vista de segurança.

  
  

### **00:45:11**

  

**Alexandre Keller Albalustro:** pessoal, eh, não seria interessante talvez olhar ali para algumas empresas, fazer tentar fazer um benchmark, olhar algumas empresas onde eventualmente que a gente tem aí consiga fazer isso? a gente a gente num algumas poques que a gente rodou com data bricks e enfim outras a gente tem feito alguns benchmark, né, chamando algumas empresas, né, que usaram, por exemplo, implementaram o da BRICKS, Panvel, AGBank e trouxeram bastante informações porque tinha tinha um stack, um ecossistema muito parecido com o nosso. Então assim, para até para tomar algumas decisões mais arquiturais, eles nos ajudaram a a até a antecipar alguns problemas que que eventualmente eles tiveram e que a gente teria seguido por esse caminho. Então, de repente fazer olhar para algum ben marketing combusto aí, acho que seria um caminho

**Renato Zannon:** Eu gosto dela até se puder compartilhar uma lista ou enfim eventualmente contato se se não tem um problema. Eh, acho que acho que do ponto de vista de Infosc de modo geral é legal a gente começar a estabelecer mais contato com outros parceiros.

**Matheus Albarello:** Sim, com certeza. Eh, mas o caso de uso em si, assim, qual qual seria o grande valor que a gente encontraria aqui?

  
  

### **00:46:28**

  

**Matheus Albarello:** Eh, não sei se isso foi algo que o Rodrigo puxou nosso, só porque eu eu me perdi um pouco aqui na discussão.

**Renato Zannon:** Acho que seria primariamente gestão de credenciais. Então, eh, por exemplo, você tirar do responsabilidade de cada aplicação, que hoje é algo bastante difuso, né? A gente tá falando de de certificados, mas acho que se aplica para credenciais como um todo. Eh, eu tirar da responsabilidade da aplicação que se integra com determinado parceiro também gerenciar as credenciais de acesso para aquele parceiro. Então, eu tenho uma camada que faça a gestão dessas credenciais e possa ser gerenciada, por exemplo, pelo time de Infoc, certo? Porque se eu se eu sou mantenedor de uma aplicação que integra com Cobana, eu talvez não precise de acesso na chave de acesso que precisa para integrar com Cobana. Eu poderia falar time de Infossec, eu preciso de algum jeito que você gerenciem isso lá, gerenciem rotação, gerenciem, enfim, eh, dá visibilidade disso num lugar centralizado. Hoje isso é gerenciado por cada

**Matheus Albarello:** Hum,

**Renato Zannon:** aplicação.

**Matheus Albarello:** boa. Então, desculpa, acho que ficou mais claro agora para mim o caso de uso,

  
  

### **00:47:44**

  

**Renato Zannon:** Bom, e assim,

**Rodrigo Silva De Carvalho:** E eus

**Matheus Albarello:** cara.

**Renato Zannon:** sendo justo, eu tenho outras formas de resolver isso, né? falando da gestão especificamente,

**Matheus Albarello:** Uhum.

**Renato Zannon:** você pode até um keyte que aí as aplicações puxam de lá e elas ainda fecham a conexão, né?

**Matheus Albarello:** Uhum.

**Renato Zannon:** Eh,

**Matheus Albarello:** Uhum. Yeah.

**Renato Zannon:** Mas o a estratégia do proxy de saída, ela também é uma ataca de uma forma diferente do produto.

**Rodrigo Silva De Carvalho:** E e existem cenários diversos, né? Recentemente a gente precisou renovar uma dessas credenciais, por exemplo, e o fluxo é esse. O fluxo é receber pelo WhatsApp, é receber acabar trafegando pelo Slack aqui entre os engenheiros, completamente descentralizado assim. Então acho que esses são os principais ganhos mesmo, como usar não trouxe.

**Matheus Albarello:** Boa. Eh, agora entendi o ponto do proxy e sim, especificamente nesse caso de uso, cara, a gente fazia viac Volt, então RCORP era quem gerenciava tudo isso e as aplicações iam até corp para buscar as credenciais e fazer a renovação. Então isso por proxy, eu confesso não tinha visto

  
  

### **00:49:00**

  

**Renato Zannon:** É,

**Matheus Albarello:** ainda.

**Renato Zannon:** a única coisa que tira parcialmente só a dor que o Rodrigo receber teve no caso do MTS, porque a aplicação precisa estar preparada para conseguir fechar uma conexão MTS. Eh,

**Matheus Albarello:** Mhm.

**Renato Zannon:** então em nível de implementação não não simplifica, simplifica na questão da gestão da credencial em si, né? Porque hoje os dois estão lá com a aplicação.

**Matheus Albarello:** Boa. Bom ponto, gente. Acho que dá pra gente puxar algumas discussões sobre isso, né?

**Renato Zannon:** É, eu acho que de todo jeito é um tema para discutir com calma. a gente pode puxar a questão de gestão de credenciais de aplicação junto, né, rever a nossa estratégia hoje que é baseada lá no no parameter store eh da WS, ver como que a gente pode talvez rever processo mesmo paraa renovação dessas credenciais, né? O ponto que o Rodrigo comentou, cara, talvez, talvez o problema aqui não seja só técnico, né? Eh, se a gente tá dependendo de chamar o WhatsApp do do parceiro para receber e não sei o quê. Talvez o time de Infosc poderia apoiar aqui com algum tipo de rotação ou o time de Ops, enfim, eh, e injetar direto na aplicação ao invés do time de engenharia ser responsável por isso.

  
  

### **00:50:30**

  

**Renato Zannon:** Acho que tem soluções técnicas para isso, para facilitar isso, mas tem uma questão grande de processo aqui também.

**Matheus Albarello:** Boa. Não, como eu disse, e eu desconheço, mas pode ser ignorância minha, tá? Então, vou ter que pesquisar mais sobre o tema.

**Renato Zannon:** É chato. M.

**Rodrigo Silva De Carvalho:** Boa. E aí, Zanão? Zanão e Mateus, né? A gente Eh, naturalmente, sem ir muita pressa, mas a gente como é que a gente dá continuidade nesse tema? Como é que vocês preferem fazer? Porque eu eu tenho visto cada vez mais isso. Assim, a gente acabou, por exemplo, eu não sei o quanto vocês têm contato, mas a gente acabou de trocar o a click sign, por exemplo, no fluxo de sessão, porque eles deixaram de fazer um processo, eles descontinuaram um produto deles, que é o de securitização, custódia das dos termos de sessão, entre outras coisas. E a gente precisou integrar com outro parceiro que é IDT. E aí, essa mesma, né, dificuldade que a gente comentou aqui, todas as trocas de credenciais foram ou via WhatsApp ou no próprio canal que a gente tem com eles.

  
  

### **00:51:46**

  

**Rodrigo Silva De Carvalho:** E quem tem acesso a todas essas chaves é o nosso time de engenharia aqui. Então, naturalmente, né, a gente conta com bom senso de todo mundo, mas nada impede do engenheiro ter o acesso. As APIs da IDT, por exemplo, são públicas, não a documentação em ambiente autenticado. Enfim, isso pode ter um desdobramento muito ruim, né? E até o você comentou Zão, sobre o Volt, eh, tiveram episódios recentes, inclusive amigo meu que trabalha em grande locador aí de veículos, de que a galera explorou a vulnerabilidade que tinha no Everquestrando inúmeras chaves de aplicação. Não foi algo que causou um prejuízo financeiro, mas eles, né, no popular eles bagunçaram a casa, assim, deram, passaram, sei lá, acho que 15 dias ininterruptos. para corrigir todo o dano que causaram. Eh, de novo, sem prejuízo financeiro, nem nada de imagem, mas mas deu trabalho, porque eles acabaram tivendo esse acesso por uma vulnerabilidade que era inerente à companhia, né, por usarem um serviço externo. Claro que isso é extremamente eh difícil de acontecer. a gente não prevê isso, talvez nem seja uma discussão tão simples de de exercitar, mas acho que quando a gente começa a pensar numa estratégia nova paraa gestão, acho que esses pontos precisam ser levados em consideração.

  
  

### **00:53:17**

  

**Matheus Albarello:** Вот.

**Renato Zannon:** Eu acho que aqui vale ter uma discussão sobre gestão de credenciais de aplicação como um todo. E aí a o o tema de detalhe de implementação de como a gente resolve.

**Rodrigo Silva De Carvalho:** Ja.

**Renato Zannon:** Aí eu acho que a gente pode discutir inclusive junto com com o time mais técnico de Infosc e e mais gente de Foundation pra gente ver se tem alguma mudança técnica que a gente faz ou até se é só uma mudança de processo, tá? Porque hoje não tem nada que impeça, por exemplo, tecnicamente falando, eh, de tudo isso ser intermediado por um time centralizado. Não, não, não tem nada que exija que o próprio time de engenharia seja envolvido nisso. né?

**Matheus Albarello:** M.

**Renato Zannon:** Mas que a gente nunca combinou de fazer desse jeito. Então,

**Rodrigo Silva De Carvalho:** Sì.

**Renato Zannon:** acho que a gente pode discutir aí se tem uma mudança de processo e, enfim, se tem alguma mudança técnica que a gente precisa fazer para habilitar o processo que a gente imagina como ideal.

**Matheus Albarello:** Isso vale para todo acreditas, não só pro âmbito de SCD ali do Rodrigo, certo? Só uma definição de arquitetura. Acreditos.

**Renato Zannon:** Sim, entendo que sim.

  
  

### **00:54:24**

  

**Renato Zannon:** Por mais que a gente possa também chegar à conclusão que, sei lá, SCB precisa de requisitos mais extingentes, talvez, entendo que se aplica para tudo.

**Matheus Albarello:** Boa, chato. Mas essa falha dos aí que você comentou, Rodrigo. Putz, interessante, cara. Eh, fiquei curioso aqui para saber um pouco mais de como os caras conseguiram obter as, enfim, explorar essa fragilidade no É, é a Jur Volts, né? Você falou do cab interessante, cara. Não tinha visto nenhuma não,

**Renato Zannon:** É, eu vi,

**Rodrigo Silva De Carvalho:** É com potencial os modelos.

**Renato Zannon:** eu vi um post sobre, mas eu não não parei para ler com, com cuidado.

**Matheus Albarello:** mas

**Renato Zannon:** A gente é assim, a gente para para ler o que é AWS hoje em dia, né? Porque já tem coisa demais,

**Rodrigo Silva De Carvalho:** Eh,

**Renato Zannon:** mas eu vi que teve algo sobre mesmo. vulnerabilidade de auto perfil na régio

**Matheus Albarello:** deixou de ser notícia, né? Tipo trânsito em São Paulo, já uma novidade, né?

**Rodrigo Silva De Carvalho:** Eh

**Matheus Albarello:** A galera já sabe que todo dia tem vulnerabilidade saindo aí, mas mas é um bom ponto, cara.

  
  

### **00:55:37**

  

**Matheus Albarello:** Eu também vou tema de casa meu aqui me apropriar um pouco mais eh Zanon, de como a gente tá com relação a isso. Não sei se o Ari ali é a melhor pessoa para para falar sobre ou você mesmo,

**Renato Zannon:** Pode me

**Matheus Albarello:** né? A gente troca uma

**Renato Zannon:** puxar.

**Matheus Albarello:** ideia.

**Rodrigo Silva De Carvalho:** Boa. Então se o tio tio Du é seu, certo, Mateus? Eu eu me coloco aqui à disposição, eh, até porque tem muitas especificidades ali quando a gente fala de scd e quando a gente fala de pós- originação também, tá? Na fintec também tem. Então, se vocês precisarem de mais detalhes, como é que as aplicações estão hoje, o que que a gente tem, o que que não tem, fiquem à vontade para mim incluir, para entenderem que for necessário. E mas entendo que esse é um é um tema que você nos ajuda aí.

**Matheus Albarello:** Boa. É chato só.

**Rodrigo Silva De Carvalho:** Beleza.

**Matheus Albarello:** Só coisa fácil o Rodrigo tem com a gente. Vou criar um time para atender o Rodrigo. Tô brincando. Mas é isso aí,

**Renato Zannon:** Да.

**Matheus Albarello:** cara. Assim que a gente avança.

**Rodrigo Silva De Carvalho:** Boa. Fechado. Mais uma vez, obrigado aí, pessoal. Depois eu coloco um resumo lá no canal.

**Renato Zannon:** Ла.

**Rodrigo Silva De Carvalho:** Vou incluir as pessoas que não conseguiram participar.

**Alexandre Keller Albalustro:** Pessoal,

**Rodrigo Silva De Carvalho:** disponibiliza o link de gravação, enfim, e aí a gente dá continuidade,

**Alexandre Keller Albalustro:** pessoal,

**Matheus Albarello:** Sa de bola.

**Alexandre Keller Albalustro:** boa tarde para vocês, hein? Ciao.

**Rodrigo Silva De Carvalho:** beleza?

**Alexandre Keller Albalustro:** Ciao.

**Rodrigo Silva De Carvalho:** Valeu. Até mais.

**Matheus Albarello:** Valeu, até mais.

**Joseph Lopes:** Valeu, pessoal.

**Hudson Douglas Pereira:** Já M.

**Charley Oliveira:** Да.

  
  

### **A transcrição foi encerrada após 00:57:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
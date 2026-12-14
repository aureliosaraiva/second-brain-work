# **ð Observações**  

 out. 23, 2026

## **MCPs & Auth**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Fonseca](mailto:mateus.fonseca@creditas.com)

Anexos [MCPs & Auth](https://calendar.google.com/calendar/event?eid=YXQzY2FiNDF0NGFwZmk0dWZoM29mN2o1ZWsgdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?usp=drive_web&tab=t.y32m2xoqu6yu) 

  
  

### **Resumo**

Segurança de inteligência artificial debatida com foco em contexto de transações e modelos de permissão.  
  
**Segurança de APIs e Contexto**  
Transaction tokens gerados no Kong foram propostos para propagar obrigatoriamente o contexto de segurança nas requisições.  
  
**Modelo de Permissões e MCP**  
Camadas de Protocolo de Contexto de Modelo foram sugeridas para simplificar a migração e aplicar autorização sem alterar o legado.  
  
**Alinhamento Estratégico e Capacidade**  
Desafios técnicos e de capacidade de desenvolvimento serão levados para a liderança para priorização.

  
  

### **Decisões**

## **Alinhada**

  - **Uso obrigatório de tokens de transação** A plataforma adotará o uso obrigatório de tokens de transação gerados no Kong para propagar de forma consistente a identidade do usuário nas requisições.
  - **Estratégia de migração baseada em MCPs** O novo modelo de permissionamento restritivo será implementado inicialmente na camada de MCPs, mantendo o legado de requisições diretas de API inalterado por padrão.
  - **Atualização antecipada de bibliotecas de autenticação** Todas as aplicações realizarão o upgrade antecipado das bibliotecas de autenticação e propagação, mantendo o código desativado em produção até a ativação dos headers.

  
  

### **Próximas etapas**

  - \[Renato Zannon\] Planejar migração: Definir passos de migração para aplicações e seguir com orientações para o time.
  - \[Thiago Goncalves, Renato Zannon, Mateus\] Definir perfil da equipe: Realizar reunião no início da semana para estruturar o perfil de engenharia necessário para o projeto.
  - \[Renato Zannon\] Compartilhar rascunho: Enviar detalhes do modelo de permissionamento estruturado.
  - \[Felipe Dias\] Compartilhar deck: Disponibilizar material sobre memória transversal para o time.
  - \[Thiago Goncalves, Renato Zannon, Mateus\] Estruturar roadmap: Elaborar plano macro de frentes de trabalho para apresentação à diretoria.
  - \[Renato Zannon\] Contatar interlocutor: Enviar mensagem para o contato mencionado na reunião.
  - \[Renato Zannon\] Elaborar narrativa: Estruturar o argumento sobre o problema e capacidades utilizando a transcrição da reunião.
  - \[Felipe Dias\] Testar políticas: Criar cenários de teste para políticas e identidades visando a validação junto ao IAM.
  - \[Felipe Dias\] Pesquisar Virtual Machine: Investigar a utilidade e as possibilidades de uso das máquinas virtuais mencionadas pelo Ricardo.

  
  

### **Detalhes**

**Visão Geral sobre a Complexidade da Segurança de APIs com Inteligência Artificial**: Renato Zannon iniciou a discussão sobre o estado atual do modelo de segurança para agentes de inteligência artificial, apontando que, embora tenham uma visão mais clara de como prosseguir, a solução é complexa. Renato Zannon destacou que a maioria dos problemas não está relacionada diretamente à inteligência artificial, mas sim a questões preexistentes na plataforma que são maximizadas e potencializadas pelo uso de agentes ([00:04:52](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.1kdhy24vsecu)).

-----

**Propagação Obrigatória de Contexto de Segurança e Transaction Tokens**: Renato Zannon apontou como ponto chave a necessidade de uma forma consistente e obrigatória na plataforma para propagar a informação de qual usuário iniciou uma transação, visto que o atual Request Security Context é opcional e usado por uma minoria de aplicações ([00:05:54](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.8bawjumfgu7u)). Como solução, Renato Zannon propôs estabelecer o uso de transaction tokens gerados no nível do Kong e propagados obrigatoriamente para todas as aplicações da plataforma, rejeitando requisições desprovidas desse token ([00:07:09](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.3mts7nws0usa)).

-----

**Avaliação do Amazon Agent Core para Memória Transversal**: Felipe Dias relatou testes realizados com o Amazon Agent Core memory para gerenciar políticas e identidades na memória transversal, propondo-o como um caminho concreto inicial ([00:08:29](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.5itbxd25h8ap)). Renato Zannon ponderou que, embora o Agent Core resolva o problema da memória pontualmente, ele não soluciona o problema geral de autorização nas APIs da plataforma ([00:10:03](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.9yvznywbtuxn)). Thiago Goncalves e Felipe Dias discutiram se o Agent Core poderia servir como uma solução intermediária para testes, embora reconhecendo que os desafios estruturais das aplicações continuariam existindo ([00:13:31](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.kfxtaldzaswi)) ([00:30:03](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.9n7ov8lu73m2)).

-----

**Relatório de Aplicações e Atualização de Bibliotecas de Propagação**: Aurelio Saraiva sugeriu gerar um relatório para identificar quais aplicações não estão propagando as informações de contexto nas requisições, reconhecendo que exigirá esforço, mas ajudará a mapear o cenário ([00:10:03](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.9yvznywbtuxn)). Aurelio Saraiva apontou que o kit do Kotlin e uma biblioteca Node usada na camada de BFF já propagam o contexto automaticamente em componentes novos ([00:11:31](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.eh54cgrjr8ez)). Renato Zannon estimou que cerca de 25% das requisições internas que passam pelo Kong já possuem o contexto propagado ([00:12:32](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.5ak0cn45ot6j)).

-----

**Estabelecimento de Modelo de Permissionamento Granular**: Renato Zannon introduziu a necessidade de um modelo de permissionamento formalizado que determine se uma requisição possui permissão para ler dados específicos, como leitura de todos os registros, leitura do próprio usuário ou leitura apenas da pessoa associada à transação ([00:14:40](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.472yubywtwuj)). Renato Zannon mencionou que o modelo começará por aplicações críticas como o serviço Persons, definindo permissões granulares para cada tipo de aplicação ([00:15:56](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.owietalyw4g6)).

-----

**Estratégia de Migração Focada em Camadas de Protocolo de Contexto de Modelo (MCP)**: Aurelio Saraiva sugeriu simplificar a migração criando uma nova camada baseada em MCP com um modelo restritivo por padrão, evitando o esforço massivo de reescrever centenas de controladores existentes em Spring Boot ([00:19:34](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.zgsqte106tq4)) ([00:23:00](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.iaxy98z10484)). Thiago Goncalves resumiu a estratégia de padronizar que novos agentes consumam os MCPs das aplicações em vez de acessá-las diretamente, aplicando o novo modelo de autenticação e autorização sem alterar o legado de imediato ([00:24:06](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.mqzp3k1hv1bb)). Renato Zannon concordou que iniciar pelos MCPs facilita a arquitetura, embora seja necessário definir o tratamento para endpoints legados existentes em serviços como Persons ([00:21:57](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.moplqv1h1mqa)).

-----

**Autenticação e Delegação de Acesso para Plataformas Externas**: Thiago Goncalves contextualizou parcerias em andamento com OpenAI e Meta para expor MCPs construídos por Carlos, ressaltando que o uso de dados pessoais exige autenticação OAuth 2.0 exigida por plataformas como Claude e OpenAI ([00:26:21](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.sse8n4jlj0le)). Renato Zannon confirmou que a autenticação de usuários em servidores próprios utilizando fluxos padronizados já possui peças viáveis na infraestrutura ([00:27:44](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.hwbdd8fn6x99)). Adicionalmente, Renato Zannon explicou que para agentes internos agindo em nome de clientes, será necessário construir um mecanismo de delegação de acesso que emita um token delegado com base no contexto de interação, como conversas no WhatsApp ([00:28:54](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.vcc9frkq63eb)).

-----

**Capacidade de Execução e Alinhamento Estratégico com a Liderança**: Renato Zannon informou que o tema está listado nas prioridades de Segurança de Plataforma (PlatSec) para o ano, mas há escassez de capacidade de desenvolvimento dedicado ([00:32:07](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.n0ggrwe18ork)). Thiago Goncalves propôs levar a discussão sobre o desafio técnico e de capacidade para o Ricardo, conectando o tema com iniciativas de identidade e Okta ([00:33:13](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.qw5g4tf7vsaa)). Thiago Goncalves sugeriu avaliar perfis de engenharia internos, como Evandro ou profissionais de Foundation, para apoiar a execução juntamente com o recém-chegado Fonseca ([00:36:33](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.5lhx3y86pnbg)).

-----

**Planejamento de Engenharia Antecipada e Próximos Passos**: Aurelio Saraiva perguntou o que a engenharia pode adiantar com o time de segurança para reduzir fricções futuras antes da implementação completa ([00:39:48](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.j0tpyc84bkfg)). Renato Zannon comprometeu-se a estruturar as peças centrais e alinhar com a equipe de engenharia as tarefas preparatórias, como atualizações da biblioteca de autenticação e o modelo de propagação via toolkit ([00:40:49](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.x1csdhk1pu5k)). Thiago Goncalves e Renato Zannon combinaram alinhar a definição de perfis de engenharia e a estrutura de roadmap macro para apresentar a proposta estratégica ao Ricardo ([00:42:39](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.yhodh0j5rp2s)). Aurelio Saraiva e Thiago Goncalves ressaltaram a importância de enfatizar ao Ricardo que a simples adição de agentes de inteligência artificial não resolve problemas de infraestrutura, sendo essencial apresentar planos intermediários como o uso do Agent Core e a adoção gradual de camadas MCP ([00:44:44](https://docs.google.com/document/d/1k6-xmglR37-6GVF9z_8ljpKHyX5XrQNFSo4vtFNCH1M/edit?ouid=108913238464406425154#heading=h.u4e48znn2eom)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=0-fbZE6b5wdxF_W43pimDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 23, 2026

## **MCPs & Auth - Transcrição**

### **00:01:29**

  

**Thiago Goncalves:** Что? E aí, Zanão, tudo bem? E não tô ouvindo você.

**Renato Zannon:** estranho.

**Thiago Goncalves:** Ah, agora foi. Agora foi.

**Renato Zannon:** Fiz nada.

**Thiago Goncalves:** Relax, cara. tá te perseguindo,

**Renato Zannon:** É, cara, é o agente, cara. Para te falar que eu sonhei com p\*\*\*\* de a agência essa noite, cara. Tá fácil não.

**Thiago Goncalves:** cara. Eu imagino que que que doido. Então aquele rolê não era nada do México, então

**Renato Zannon:** Aparentemente não. Só tudo acontecendo essa semana mesmo.

**Thiago Goncalves:** é. Ah, só vi uma mãozinha assim.

**Felipe Dias:** É, tá aqui comendo. Tá jantando. É hora da janta aqui.

**Thiago Goncalves:** Tu tá só,

**Felipe Dias:** Aí ele tá com meu prato aí.

**Thiago Goncalves:** né?

**Renato Zannon:** Tá certo.

**Felipe Dias:** Tá aqui comendo as batata.

**Renato Zannon:** Ali

**Felipe Dias:** É, tá aqui comendo as batatas. Falou que a batata tava quente e tava me dando para soprar.

**Renato Zannon:** além de tudo, você tem que assoprar a sua comida que você tá dentro dele que ele tá roubando,

  
  

### **00:03:41**

  

**Felipe Dias:** Ele assopra também.

**Renato Zannon:** no caso.

**Felipe Dias:** É, ele assobra também, mas é um açou pro compartilhado aqui. Ele não tá ouvindo, mas ele não sei o que ele quer, mano. Aquele a fase dos dois anos é é muito louca, velho. É muito louca porque é o é o divertidamente em pessoa assim.

**Thiago Goncalves:** né? Sim, sim. Boa. Vamos aí. Ô, Zan. Cara, eu não sei se você tinha comentado de colocar o Will aqui. Eu confesso que eu fiquei na dúvida se ele precisaria tá ou não. Mas vamos ver o que que você avançou. Mateus acho que deve tá voltando aí, não sei se tá fora, mas acho que dá pra gente começar. A não sei que você acha que precisa dar um ping aí em alguém do do time daquilo

**Renato Zannon:** Eu até eu até mandei pro pro Fonseca que é que é de AM, pedi para ele se ele pudesse entrar, mas ele disse que tinha outra. Então acho que não vai rolar, cara.

  
  

### **00:04:52**

  

**Renato Zannon:** Eu acho que a gente consegue dar um um cheiro aqui eh sobre qual que é o estado da discussão. Confesso que eu queria ter preparado um material para compartilhar que essa semana não me permitiu. Eh, eu mandei um textão pro Claudinho, ele me deixou na mão, ele tá 10 minutos aqui processando meu PPT, então pode ser que surja um PPT no meio da conversa aqui.

**Thiago Goncalves:** Ja.

**Renato Zannon:** Eh, mas até lá a gente fica no gogó.

**Thiago Goncalves:** Угу.

**Renato Zannon:** Eh, qual que é a parada? A gente a gente tá com uma visão muito mais assentada já de como que a gente vai prosseguir com isso. Essa é boa notícia. A má notícia é que é complexo. Ainda a gente já tinha uma noção, mas tem várias pedaços diferentes, tá? Que a gente vai precisar evoluir para chegar numa solução legal. A maior parte deles não tem a ver com IA, tá? Eh, são problemas que a gente já tinha. eh, mas que a I meio que maximiza e potencializa.

  
  

### **00:05:54**

  

**Renato Zannon:** Eh, eu acho que a principal chave é, a gente precisa ter um jeito eh consistente e obrigatório na plataforma de propagar a informação de quem que é o usuário que iniciou uma transação. Então, hoje a gente tem algo próximo disso que chama o que é o Request Security Context, só que ele não é obrigatório, ele é opcional, eh, e ele é usado por uma minoria de aplicações para tomada de decisão de autorização, tá? Por que que isso aqui é importante? Isso eu tô pegando muito naquele exemplo lá da memória, mas que se aplica em vários outros casos, tá?

**Thiago Goncalves:** Mhm.

**Renato Zannon:** que é como que um serviço que tá recebendo uma requisição, seja de um agente, seja de outro serviço, ele consegue eh garantir que ele tá lendo somente a informação do usuário relacionado com aquela requisição. Hoje a gente não tem um jeito bem estabelecido de fazer isso. A gente tem formas, que nem eu comentei, opcionais. Eh, mas a ideia é tornar isso não opcional. Eh, tem um padrão parecido com o que a gente usa aqui no nosso secret, chama transaction tokens, eh, que tá sendo adotado muito por conta do modelo de IA.

  
  

### **00:07:09**

  

**Renato Zannon:** E a ideia, um dos vetentes aqui seria evoluir nisso. A gente ter um modelo de transaction tokens estabelecido, eh, que vai ser gerado no nível do Cong, vai ser propagado por todas para todas as aplicações. E a ideia seria a gente tornar isso obrigatório para todas as aplicações propagarem. Então, coisa do nível e você não propagou o transaction token junto com a sua requisição, a sua requisição vai ser rejeitada. Então isso é uma mudança grande que envolve, cara, a maior parte das aplicações da da plataforma, tá? Eh, esse é o nível final, digamos, né? Essa obrigatoriedade. Até lá a gente pensa em caminhos de imigração e passos intermediários. Eh, mas fazendo isso, a gente consegue propagar informação de que o Felipe, porque ele levantou a mão agora, que o Felipe solicitou para um agente que tá na ponta algo e quando essa requisição chega para Persons ou para qualquer outro serviço, Person saber que é o Felipe que iniciou de um jeito que o agente não consiga sair do que foi pedido.

**Felipe Dias:** O qu eu comentar Zão, eu tava até fazendo alguns testes com a com o agent core memory da da Amazon ali.

  
  

### **00:08:29**

  

**Felipe Dias:** E tem essa parte aqui de, cadê? Deixa eu só tem essa par de política e de identidade. E eu tava falando tipo só pela interface aqui, tá muito próximo do que já cuida. Aí eu tava até propondo pro Thiago de talvez começar por aqui paraa memória transversal. a gente testar algumas coisas por aqui. Eu não sei se faz sentido, tipo, pelo menos é um caminho para você,

**Aurelio Saraiva:** Yeah.

**Felipe Dias:** tipo, é um, é mais concreto assim de ser explorado, né? Aqui eu criei uma, depois eu passo o deck para vocês, mas eu criei uma memória, duas memórias aqui, eh, com estratégias diferentes de extração de de contexto e prestamento semântico e compartilhando informações entre si e casos onde a informação só era de um agente. Mas eu não criei nenhuma nenhuma política e nenhuma identidade. foi baseado mais pela segregação eh lógica aqui das memórias, tá? Mas como a gente tem discutido muita coisa abstrata, né, e até e outras coisas que até são concretas, mas tem um impacto muito grande, né, como você como você comentou, eu tava pensando de de que no final a gente vai acabar tendo uma abordagem híbrida sendo o agent core, essa parte de de gestão de noite core e como eh uma das opções, certo?

  
  

### **00:10:03**

  

**Felipe Dias:** Aí eu não sei como que se integraria com o restante, tá? ali como que vocês estão tratando, eh, como que é a gestão de acesso ali no contexto de IAM e de polist, então.

**Renato Zannon:** Pô, só reagir nesse ponto, eh, eu acho que a ponto parte chave é isso, como que a gente integra isso no resto? Porque pode ser que sim a gente consiga resolver pontualmente essa questão da memória dentro do agent core, mas a gente ainda tem um problema de autorização nas APIs como um todo. Eh, e aí eh, como o que a gente tá desenhando tá muito baseado em padrões, eh, padrões, inclusive a WS tá participando também. é bem possível que a gente consiga, por exemplo, fazer um token exchange e manter essa identidade que foi estabelecida ali no agente e propagar para dentro da plataforma, por exemplo, tá? Eh, e aí as coisas se comunicam nesse sentido. Não, não vou dizer que fui super no detalhe no corre especificamente, mas eu esperaria que isso fosse possível. Eu não.

**Aurelio Saraiva:** Eh, se já comentar ali do secreto de context, né, ali assim a gente para começar a propagar essas informações na nas requisições, né, como caminho obrigatório, a gente consegue gerar um relatório de quais são as aplicações que tão não estão propagando, né, essa essa informação prente vale deve levar um uma um trabalho grande aí para conseguir gerar uma um relatório disso aí, né?

  
  

### **00:11:31**

  

**Aurelio Saraiva:** Mas se a gente conseguir seria interessante, né? Porque assim, a gente já tem dois formatos aí Zão, que eh estão funcionando muito bem, tá? O to kit, tá? Do do Cotlin propaga automaticamente todo, ou seja, quase todos os componentes de plataforma ali novo já estão com com isso, né? E quando as pessoas estão atualizando kit, automaticamente já tá propagando, tá? Eh, e a gente tem uma biblioteca do Node também que tá sendo usado também na camada de BFF.

**Thiago Goncalves:** S.

**Aurelio Saraiva:** F e outras assim que tem o mesmo eh um comportamento muito similar, né, para fazer propagação automática do do Sequero Context também, né? Então assim, então a gente já tem alguma algumas formas aí de fazer um um certo enforcement aí de na na nas aplicações, né? Eh, eu acho que se a gente conseguir gerar um relatório, né, de como é que tá isso aí, né, a gente talvez possa gerar um plano rápido de muitas vezes é só trocar a biblioteca, né, de HTP. E outras vezes é só atualizar os o a biblioteca do cot já resolveria isso aí.

  
  

### **00:12:32**

  

**Aurelio Saraiva:** Então, a gente já conseguiria pelo menos resolver uma parte do problema que é uma garantia que todo mundo propague, que eu vou fazer com isso depois é outra história.

**Renato Zannon:** Boa. Perfeito. Eh, eu não tenho relatório aqui, mas eu acho que ele não é tão difícil de produzir, tá? Porque eu eu tenho um número que eu extraí faz um tempo que é cerca de 25% das requisições. Aí não são aplicações, são requisições que passam internamente pelo Congator. Eles já têm o cta propagado.

**Aurelio Saraiva:** Mhm.

**Renato Zannon:** Eh, aí lógico, né? Tem divergência que às vezes você tem uma aplicação tipo Hermes que tem muito volume e não propaga. Aí enfim acaba distorcendo a métrica. Mas isso dá pr extrair sim.

**Aurelio Saraiva:** Tá legal? Porque aí a gente pode meio que eh tentar resolver isso na nas aplicações, né? Não é um não é um é trabalhoso, mas não é difícil.

**Renato Zannon:** Perfecto. Yeah.

**Thiago Goncalves:** É, aí a eu tenho um uma pergunta, uma tava na linha do que o Fe comentou, né?

  
  

### **00:13:31**

  

**Thiago Goncalves:** Tipo, como para talvez alguns uses a gente consiga ir talvez para um caminho alternativo se ele funcionar? do corque é uma das coisas que a gente tá começando a testar aqui. Será que o tem lá a Isão, depois se eu pudesse até dar uma olhadinha, será que o que tem lá poderia resolver pelo menos eh de maneira até intermediária aqui pra gente começar a testar essa questão da memória transversal e afins. Se esse fosse um caminho. Aí pedi para você dar uma avaliada nisso. E o outro é uma dúvida. A a solução é complexa porque é complexo porque a gente vai ter um monte de dependência da galera atualizar, que é talvez o ponto que o Aal trouxe aqui, eh, e começar a propagar isso. Ou também tem uma solução que é complexa do lado aí de Infoset também para desenvolver.

**Renato Zannon:** Eu acho que sim, tem uma solução que é complexa em vocês que desenvolver,

**Thiago Goncalves:** Угу.

**Renato Zannon:** mas não acho que essa é a maior parte do problema, tá? Eh, tem essa questão de atualização que eu concordo com a, talvez esteja até um pouco mais simples do que eu tava imaginando inicialmente.

  
  

### **00:14:40**

  

**Renato Zannon:** Eh, tem um segundo ponto que é complementar a esse, tá? que é, eu mencionei esse ponto da propagação, eh, só que isso se liga a um outro ponto que é outra parte do modelo que é importante, que é o modelo de permissionamento, que hoje a gente não tem. Eh, então Então é fechar o modelo de permissionamento. E aí tem um ponto que é é bastante importante de como a gente liga as coisas, tá? Eh, a gente tem um modelo de permissionamento que associa que aquela requisição ela tem a permissão de ler somente dados da pessoa que iniciou aquela transação. Então, eh, parece similar ao que eu comentei antes, mas é um pouco diferente, que é quando chega uma requisição, por exemplo, eh, vou vou pegar o exemplo de perss, certo? E eu tô querendo, tá pedindo para ler dados da pessoa tal ou então para listar pessoas. Persono suficiente para saber se para quais pessoas aquela requisição tem autorização de acessar, tá? Eu eu sei que tá só acessando determinado ID, mas aquela requisição tem acesso para aquele ID, né?

  
  

### **00:15:56**

  

**Renato Zannon:** O transaction token é parte da resposta. Eh, mas requisições do tipo de listagem e de busca, elas precisam também de uma informação se aquele usuário ele tem permissão de leitura do todo ou leitura de busca eh na base como um todo. Eh, para isso a gente precisa formalizar esse modelo de permissionamento, eh, que diz para cada aplicação e cada tipo de usuário o que que eles podem fazer. Eh, ah, eu tenho um rascunho disso, depois eu eu partilho mais um detalhe, mas a ideia é que primeiro começando com aplicações mais críticas como persons,

**Thiago Goncalves:** Oh.

**Renato Zannon:** a gente estabelecesse essas permissões mais granulares do tipo permissão de ler todas as pessoas, permissão de ler self, né, que seria uma permissão do próprio usuário de ler os dados de si. e permissão de ler dados da pessoa que está na transação, né? Pensar esse tipo de conjunto de de ações e expandir pro todo do que o serviço pode fazer, estabelecer isso nos serviços mais críticos, eh, e passar a determinar para cada aplicação eh quais são dessas as permissões que ela tem, tá?

  
  

### **00:17:08**

  

**Renato Zannon:** Isso a gente resolve no caso da aplicação para aplicação. Eh, e aí tem um outro componente complementar que é a delegação de acesso, que aí eu comento depois que todo mundo quer comentar.

**Thiago Goncalves:** É você, Ah.

**Felipe Dias:** É, é sim. Eu tava compartilhando tela aqui assim, ó. Isso que você tá falando não tá nesse fluxo aqui, ó, que é tipo a gente passando pelo light llm e batendo em em person, por exemplo, aqui querendo acessar um dado desse domínio, né? Eh, é isso que o que você tá falando.

**Renato Zannon:** Exato.

**Felipe Dias:** O teste que a gente fez foi do que tá do lado esquerdo, do lado direito aqui da da tela, que é o agente escrevendo direto lá. Não, a gente corta. Eh,

**Renato Zannon:** Mhm.

**Felipe Dias:** e aí ele fala assim: "Eu quero compartilhar esse dado aqui, essa informação". E eu coloco num num buz ali de que é a memória transversal e o agente que tem acesso consegue ler dessa memória. Eh, e aí não entraria nesse domínio de aplicação.

  
  

### **00:18:18**

  

**Felipe Dias:** É claro que, tipo assim, o agente ele pode, de repente pegar alguma coisa que tá em person e pegar escrever direto aqui na memória, entendeu? Eh, esse fluxo dá para acontecer, mas o que eu tô me questionando é se num primeiro momento o que que a gente conseguiria resolver a nível de política e identidade lá do Gentecore, entendeu? porque simplifica, mas eu ainda não tenho certeza. Eh, eu tenho uma hipótese de que mesmo com o que tá lá poderia ter algum vazamento de contexto, se eh não tendo a propagação, né, que a gente tá discutindo aqui. Só isso que queria comigo.

**Renato Zannon:** Pô, eh, só reagindo rápido, eu acho que vale experimentar assim, F. Eu acho que assim, o Aent vai ter seu próprio modelo de autorização, de políticas. Acho que vale experimentar pra gente, primeiro que pode acelerar pelo já já ter pronto, o segundo pra gente aprender para construir o nosso, mas ele não vai resolver o problema. Se ele pode resolver o problema da memória, não vai, não vai resolver o problema do resto.

**Aurelio Saraiva:** Eh, O el não vai resolver problema do resto porque a galera tá se comunicando hoje de tudo via IPI, tá?

  
  

### **00:19:34**

  

**Aurelio Saraiva:** Tá colocando os agentezinhos ali para fazer chamada de IPI, né, que tem acesso total, né, e aí fazendo representação, já tá com problema aí. Eh, mas assim, eh, eu entendo que tem esse esse ponto aí, ou seja, né, definir talvez arquitetura, definir as configurações, parece uma eh eh assim, é complexo, mas assim, uma vez definido, eh, não resolve o problema, porque cada aplicação vai ter que eh aplicar o seu escopo de permissionamento, né, eh e configuração e tudo mais, né? E aí, só que pedir para todo mundo fazer isso aí vai dar bastante trabalho, né? E aí o que daria pra gente tentar fazer seria eh liberar o MCP, né, a camada de MCP pelo menos eh com um novo modelo de permcionamento, né? Eh, e por padrão nada tem permissão, né? E aí força os times a a ajustar a medida que os agentes vão precisando fazer alguma alguma ação nesse modelo, né? A gente não precisa mexer, por exemplo, no que toca em internal on client, customer e coisas assim inicialmente, sabe? Eh, tô pensando numa maneira de simplificar, sabe, para que não tenha que gerar um Effecto,

  
  

### **00:20:58**

  

**Renato Zannon:** Угуm.

**Aurelio Saraiva:** porque se eu precisar colocar uma eh atribuir uma camada de prevencionamento extra na camada de de internal clite que bate em person, eu vou ter que lidar com os consumidores. Ou seja, eu tenho uma porrada de consumidor que eu tenho que propagar corretamente a informação, né? Eh, agora, se eu tô olhando só paraa camada de MCP inicialmente, né? MCP a gente não tem nada, né? Então, MCP a gente pode estabelecer o padrão de começar já com permissionamento e à medida que o pessoal avança vai vai criando as novas permissionamento enquanto a gente avança com a parte de requisições diretas IPI, né? Não sei. Perceando que alguma forma de a gente separar assim os problemas, né? Que é eh eu tenho um passivo gigante com IPI que assim, esse vai dar muito trabalho resolver, né? Mas eu tenho um outro problema aqui agora que é tentar liberar MCP de forma certa, digamos assim. Угу.

**Renato Zannon:** Sim. É, só nesse ponto de imigração, eh, eu concordo. A gente, acho que a parte difícil é saber o que priorizar, por onde começar.

  
  

### **00:21:57**

  

**Renato Zannon:** Eu gosto da ideia de começar por MCPs. Mas uma coisa que eu tinha considerado também, cara, como estratégia de imigração, a gente fala o seguinte: "Olha, quer saber pegar o exemplo de person, tá? Estabelecemos permissionamento em Persons. Vou pegar todas as aplicações que falam com persons hoje e vou definir que todas tmissões de persons, porque é o que tem hoje na prática, certo? Só que o que nascer a partir dali não vai ter mais isso por default, certo? E eu construo a base para eu poder remover essas permissões conforme eu for refinando. Então isso é uma forma também da gente eh conseguir sair do zero, sabe? Mas eu concordo que também começar pelos MCPs, a a arquitetura nem precisa ser diferente, mas começar pelos MCPs faz facilita.

**Aurelio Saraiva:** É, é o que que eu me pergunto é que me preocupa a vamos supor, cara, perto tem um monte de point, né? Eu tenho que colocar isso aí a nível de de cada indep que eu posso fazer, o que que eu não posso fazer, né? Eh, então assim, existe um processo de reescrita, de parametrização da aplicação que vai ser alto, né?

  
  

### **00:23:00**

  

**Aurelio Saraiva:** Eh, e quando eu tô falando a nível de de MCP, né, eu tô criando uma outra camada que é diferente de IPI, né, ou seja, eu consigo sair do zero, mais fácil, né? Enquanto eh eu tenho um monte de controller no do Spring Boot lá que eu tenho que remapear tudo isso, mesmo que eu dei permissão para todo mundo, né? O esforço ainda é alto, né? Claro, eu posso usar i aí pra gente acelerar bastante coisa, né? Mas eh ainda tem um esforço alto, né?

**Renato Zannon:** Sim. É, e eu concordo. Essa é essa é a parte mais difícil, tá? É pegar as aplicações existentes e mapear o pernicionamento em cima delas.

**Thiago Goncalves:** Tá, só para ver se eu entendi o Racional do Aurélio aqui, mas que me pareceu ser interessante, é, eu esqueço, entre aspas, a a aplicação. Eu padronizo que todos os os agentes que forem criados vão consumir dos MCPs das aplicações e não das aplicações diretas. E aí eu implemento o novo novo sistema de permissionamento e de autenticação e autorização nos MCPs, sem mexer no que tiver por trás da da aplicação.

  
  

### **00:24:06**

  

**Thiago Goncalves:** Esse seria o racional ou

**Aurelio Saraiva:** Eh, sim, só que a IPI ela ela também tem a parte de A diferença que eu que os alunos comentou, por padrão todas as aplicações têm acesso a tudo, né?

**Thiago Goncalves:** perfeito, perfeito.

**Aurelio Saraiva:** Assim, é é isso.

**Thiago Goncalves:** Isso que só atender o passo.

**Aurelio Saraiva:** Ela tá camada. Por exemplo, se eu criar uma aplicação nova hoje, né, ela deveria já nascer com modelo de permissionamento granulares, sabe?

**Thiago Goncalves:** Isso. Reco.

**Aurelio Saraiva:** Mas é o os modelos antigos a gente por padrão tá liberado tudo ainda.

**Thiago Goncalves:** Perfeito. É, me parece ser interessante e plausível, porque inclusive a gente começa a entender quais são a as aplicações de fato que vão ser consumidas. Então, tipo, ao invés de eu sair fazendo para tudo, eu vou vendo por us case e falar: "Cara, não, que eu preciso construir o MCP. Construindo MCP, eu já coloco o padrão correto." Eh, me parece ser uma estratégia interessante pra gente não sair dendo um tiro de canhão e afins. E aí os times também tm mais tempo de fazer essas mudanças que vocês colocaram, que é as mais trabalhosas.

  
  

### **00:25:11**

  

**Aurelio Saraiva:** É,

**Thiago Goncalves:** eu

**Aurelio Saraiva:** fora fora que assim a gente vai ter uma sobrecarga do time de Sequir também aí, tá? Porque assim,

**Thiago Goncalves:** sim.

**Aurelio Saraiva:** cada cada time que táendo uma aplicação vai ter que conversar com o time de sequer para saber como que melhor organiza, né, as permissõamento, né,

**Thiago Goncalves:** Uhum.

**Aurelio Saraiva:** qual que então assim tem uma carga operacional aí.

**Renato Zannon:** S

**Thiago Goncalves:** Sim, sim. Eu só queria mudar um pouquinho de assunto aqui para para um outro tópico que é a ISA não daquela conversa que a gente tava tendo hoje de manhã, né? a gente que que você não conseguiu participar, mas só te passando um pouco do contexto. Eh, a gente tá começando a fechar parcerias com Openai, Neta e afins, pra gente eh expor MCPs aqui, que aí é o que o Carlos tá construindo, pra gente criar new case nessas nessas plataformas. Então, hoje a discussão ali foi pra gente conseguir liberar eh o MCP que o Carlos tá construindo pro para Open AI, para eles fazerem o teste lá que eles precisam testar pra gente conseguir submeter o us que a gente tá construindo junto com eles.

  
  

### **00:26:21**

  

**Thiago Goncalves:** É lá a gente consegue fazer bastante coisa, desde que não tenha a necessidade de ter alguma algum envio de informação sensível pro cliente ou o cliente ter que passar alguma informação pra gente. Se ele tiver que passar alguma informação sobre dados pessoais dele ou algo do tipo que demande da gente devolver essa informação para ele também. Então você é, sei lá, fazer uma simulação mais real que ele informe exatamente qual que é o carro dele, placa, quer enviar algum documento, qualquer coisa do tipo. Esse tipo, a gente precisa de uma autenticação lá, o alf 2, eh, que é exigida a maioria exige o alf 2. Aí a minha dúvida aqui também, vocês também estão considerando isso ali? Será que a gente vai precisar evoluir também para esses usas que vão estar externo? E aí todos eles, eh, Cludop e Afend já pede como para requisito Угуm.

**Renato Zannon:** Boa. Eh, você posso comentar desse ponto software depois você menciona. Eh, cara, sim, tá incluso, tá? Eh, tem duas vertentes aí. Eh, uma coisa é a autenticação do usuário na no nosso server.

  
  

### **00:27:44**

  

**Renato Zannon:** Eh, então isso a gente já tem as peças para fazer isso, inclusive, tá? Eh,

**Thiago Goncalves:** Ah,

**Renato Zannon:** então que é essencialmente o mesmo modelo que a gente faz com eh logar com Google, sabe? Que é quando você vai, aliás, o exemplo mesmo de você faz um MC, o login de MCP, sei lá, MCP do data Dog. Eu habilitei feito Data Dog lá no meu cloud, eu vou ser redirecionado pro Data Dog para fazer uma autorizar, autorizo Data Dog a consultar meus dados, o clitar, acessar meus dados em meu nome, etc. Autorizar isso. A gente já tem as peças para fazer, tá? não tá não tá distante a gente conseguir fazer isso para MCPs especificamente. Eh, isso aí é do usuário, só tem permitindo eh dando autorização pro agente acessar acreditas em nome dele. Eh, tem um outro aspecto que é a gente ter um agente nosso rodando dentro da nossa infraestrutura, fazendo requisições em nome do usuário, que é um pouquinho diferente, porque o agente não tá sob controle do usuário, ele tá sob controle nosso.

  
  

### **00:28:54**

  

**Renato Zannon:** Aí é mais próximo dos cases da da ESI Factories, que eu tenho um agente que tá aqui agindo em nome do cliente na parte como se de certa forma eh similar ao que eu teria se fosse um BFF fazendo requisições em nome do cliente aqui dentro, tá? Isso tem o uma peça que a gente que é a parte de delegação de acesso, tá? eh em que a intenção é a gente criar um mecanismo e de novo existem padrões para isso, né? Para para criar um access token delegado em nome de uma aplicação, né? No caso, a gente modela esse agente como uma aplicação que recebe uma autorização do usuário a agir em nome dele. E aí a gente vai ter que meio que construir o nosso modelo para isso, né? por exemplo, quando você tá falando no WhatsApp, eh, qual que o usuário autorizou aquele agente a agir em nome dele, porque ele tá falando com aquele agente no WhatsApp, né? Enfim, tem que ter esse esse mecanismo, essa política aí de como a gente para pro pra gente não simplesmente falar: "Ah, eu tô do nada, quero agir em nome do Aurélio", né?

  
  

### **00:30:03**

  

**Renato Zannon:** Não, você tem que ter um tá num contexto em que é permitido para você assumir essa identidade. Mas dado isso, eh, a gente poder emitir um token para esse esse agente que é em nome daquele usuário e ele faz requisições dentro dele. Aí as outras peças se encaixam fazendo, usando o transaction token para propagar a interação, é com modelo de permissionamento para que o agente não possa fazer nada além do que aquele usuário pode fazer. Eh, e por aí vai. Aí as coisas se encaixam, tá? Mas o caso de MCP é até mais simples que esse, porque já tem bem estabelecido.

**Felipe Dias:** Não sei comentar que ali o o agent cor a gente consegue passar token para para ele que eu tô vendo aqui. Então, por exemplo, o agente ele poderia ter um token e repassar na hora que fosse escrever na memória.

**Thiago Goncalves:** É, nessa caixinha isolada do agent do do agent cor,

**Renato Zannon:** Угуm.

**Felipe Dias:** Uhum. Tá.

**Thiago Goncalves:** talvez a gente consegue resolver partes da da questão da memória transversal e não ficar preso,

  
  

### **00:31:06**

  

**Felipe Dias:** Uhum.

**Thiago Goncalves:** né? Mas do resto da aplicação ali a gente ainda vai ter esse desafio. Bom, e aí perdão comentar mais alguma coisa?

**Felipe Dias:** Ah, só só tava pensando que, tipo assim, dá para a gente tentar isolar um pouco mais o problema ali para

**Renato Zannon:** Ja.

**Felipe Dias:** eh validar algumas coisas no agente. É, por exemplo, ele ser uma memória só do que o cliente tem informando já para ele, né? Tipo, sem acesso, sem passar pelos nossos MCP e camada de dados, assim. É,

**Thiago Goncalves:** Na verdade,

**Felipe Dias:** é uma opção também.

**Thiago Goncalves:** o acesso o acesso seria depois a gente pode discutir isso,

**Felipe Dias:** Uhum.

**Thiago Goncalves:** mas acho que isso não funciona pro plano que a gente quer,

**Felipe Dias:** Não,

**Thiago Goncalves:** mas é Oi,

**Felipe Dias:** da factory, porque acho que é bem próximo do caso de uso de uma das factories lá que eles estão usando, que eles usam eh extrai ali os fatos da conversa e eles ficam armazenados na memória da aplicação,

**Thiago Goncalves:** Uhum.

**Felipe Dias:** entendeu?

**Thiago Goncalves:** É,

  
  

### **00:32:07**

  

**Felipe Dias:** Então é um caso mais isolado assim.

**Thiago Goncalves:** se for para se for para esses casos isolados até que funciona, mas é para pro que a gente quer mesmo. Eu acho que não vai funcionar 100%.

**Felipe Dias:** Aqui a gente tem muita coisa para validar assim, sabe?

**Thiago Goncalves:** Sim.

**Felipe Dias:** Então só tô tentando tirar um pouquinho de de variável que a gente já conseguiria tirar. Então, tipo, olhar pra latência, ver como que escala ali o a gente corta, esse tipo de coisa que também é importante.

**Thiago Goncalves:** Sim,

**Felipe Dias:** Sim.

**Thiago Goncalves:** nesse nesse caso de uso eu acho que dá pra gente ir testando assim, aí a gente vai aprendendo também. Eh, aon, a parte importante aqui, como que vocês estão vendo o planejamento para para atacar essa frente?

**Renato Zannon:** Cara, eh, foi um ponto que eu falei com o Dani, Monimoto e o e o Mateus concordou que deve C'est uma das principais frentes para

**Aurelio Saraiva:** M.

**Renato Zannon:** InfoSecpro ano de eh a gente tá falando de 2027, tá? Eh, para atacar esse tema. Eh, mas assim, está na lista de prioridades não quer dizer que tem capacity para fazer.

  
  

### **00:33:13**

  

**Renato Zannon:** Eh, e aí uma das dores é a gente tá em não tem deve para fazer isso, tá? Essencialmente eu eu me vejo muito puxando isso no cenário que tá

**Thiago Goncalves:** Uhum.

**Renato Zannon:** agora.

**Thiago Goncalves:** E cara, e como que eu consigo ajudar ali? Porque eu acho que esse é um tema relevante, que vai ficar cada vez mais relevante aí, tipo, como que talvez a gente traz isso também pro Ricardo e tipo, cara, a gente precisa tomar uma decisão. Ou eu vou fazer isso, ou eu vou fazer X, ou vou fazer Y, ou eu vou trazer mais alguma pessoa para reforçar aqui, sabe?

**Renato Zannon:** Uhum. Eu não tenho resposta. Eu acho que o ideal seria ter mais gente ali no contexto de de pletsec, mais uma pessoa pelo menos, eh, para poder reforçar o time e poder, cara, tocar coisas. O o Faker tem ajudado muito, eh, ele tem muito conhecimento, mas ele tá com outras frentes também, que é a parte ali de IDM, parte de de autorização do do dos tripulantes e tal, que é uma p\*\*\* de uma treta que a gente tem que resolver também.

  
  

### **00:34:20**

  

**Thiago Goncalves:** Eh,

**Renato Zannon:** Eh,

**Thiago Goncalves:** e tem um ponto importante esse do IDM, tá bom? que eu não sei se o OCTA também foi vendido um pouco como talvez uma solução por parte disso. Então, sendo bem honesto, eu acho que vale a pena a gente, não sei pro Ricardo quão claro tá eh esse desafio do lado da aplicação dos agentes, que é difícil, né? Difícil a gente entender isso, assim, sendo bem honesto,

**Renato Zannon:** sim.

**Thiago Goncalves:** não é um problema simples de resolver. Eu acho que só daquelas duas últimas conversas nossas ficou muito claro o que o desafio que a gente

**Renato Zannon:** Stop.

**Thiago Goncalves:** realmente tem, porque a gente tem esse desafio, tem o desafio do octa. Então,

**Renato Zannon:** Угуm.

**Thiago Goncalves:** acho que são duas coisas que se complementam em um determinado momento de tipo, pô, temos aqui pros agentes dos usuários que estão acessando, internas que estão acessando, que aí é mais relacionado ao OCT e a Fins. E tem esse todo do cliente final, né? Eh, então eu acho que seria importante talvez a gente bater um papo específico sobre isso no com o Ricardo, sabe?

  
  

### **00:35:33**

  

**Thiago Goncalves:** falando de identidade, porque até num papo que ele puxou comigo para falar de de data bricks, as frentes de ideia, ele colocou a ota e o tema do IAM ali para agentes, porque ele colocou isso dentro dos agentes que vão acessar as bases de dados e afim, sabe? Talvez vale uma exposição dedicada a isso,

**Renato Zannon:** Boa,

**Thiago Goncalves:** cara. Posso posso apoiar você, Mateus, a pensar aí um pouco?

**Renato Zannon:** boa. S.

**Thiago Goncalves:** Угуm.

**Renato Zannon:** só reagir a esse ponto. Eu concordo. Eh, são complementares e se conectam, inclusive, tá? Do tipo, a partir do momento que eu tenho as duas peças funcionando, eu consigo ter um agente gerenciado pelo cão, um agente de um tripulante que tem permissão de ler person, por exemplo, tá? Eu eu consigo conectar as coisas eh a partir a partir do ponto que eu tenho os dois em place. Mas uma coisa é como que a gente gerencia o gerente dos tripulantes e o acesso deles a

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** conectores e coisas mais corporativas, né?

  
  

### **00:36:33**

  

**Renato Zannon:** Headshift, data bricks e Google, seja o que for. Outra coisa é como dentro de casa nas aplicações da Creditas a gente lida com a autorização.

**Thiago Goncalves:** Uhum. E aí, eh, desculpa, Aurélio, perdão aí, tá bom? Aí, só uma dúvida aqui, assim, será que aqui a gente precisa de alguém com conhecimento muito específico? ou tipo o Feca,

**Aurelio Saraiva:** Что?

**Thiago Goncalves:** os papos que eu tive com ele foram muito positivos. Ele parece um cara que manja bastante eh desse tema. Se a gente conseguiria unir forças com outras áreas, tipo, sei lá, a gente meio que tá caçando possíveis projetos pro pro Evandro também, né?

**Renato Zannon:** Угуm.

**Thiago Goncalves:** Não sei se ele o Jeff já definiu e afins também não sei se ele teria o perfil, mas ou alguém ali de foundation que poderia talvez apoiar também, né? Eh, não sei o que que vocês pensam de perfil para isso, se a gente consegue unir forças de outras áreas também para conseguir apoiar nesse sentido, sabe? Eu vejo, acabo vendo ali foundation um pouco mais próximo, né, por causa da frente de platsecas mais de infraestrutura, mas acho que vale a gente até pensar se tem fora dessa fora do time de infosc infraestrutura.

  
  

### **00:37:49**

  

**Renato Zannon:** Eh, eu acho que o conhecimento sobre como fazer agora a gente tem eh muito por

**Thiago Goncalves:** Uhum.

**Renato Zannon:** conta da chegada do Fonseca eh para desenhar todo esse todo esse esse modelo. O que falta é capacidade de execução. E aí eu acho que falta dele.

**Thiago Goncalves:** Uhum. É, minha minha dúvida é se o Evandra não poderia ser um bom dev nesse sentido. Tudo bem que ele é um spack, mas eh ele executa as coisas rápidas quando ele tem uma missão clara também, sabe?

**Renato Zannon:** Pode ser. Eu eu acho que ele chegaria bem de para-quedas em um tema que é bem core do produto,

**Thiago Goncalves:** É.

**Renato Zannon:** mas eu a gente pode conversar.

**Thiago Goncalves:** É, não, eu tô pensando em dev, mas tipo assim, tô pensando que a minha dúvida é se putz, a gente precisa ir para um recrutamento interno. Aí é dev perfil engenharia funcionaria e daria pra gente pensar, sabe? Então, tipo, tu t qual que é o perfil, o que que a gente precisa de perfil, sabe? Talvez talvez um um ponto ali.

  
  

### **00:38:50**

  

**Thiago Goncalves:** Posso puxar você e o Mateus no começo da semana que vem pra gente pensar, pô, qual é o perfil, que que a gente precisa aqui, cara. Para tocar isso daqui, a gente vai precisar de duas, três pessoas dedicadas mais o apoio do Fonseca. Aí a gente faz tipo factor ou a gente shops que são as frentes que a gente tá que não necessariamente são IA factors, mas que a gente tá reorganizando pra gente ver como que a gente consegue se organizar para isso acontecer, sabe?

**Renato Zannon:** Boa. Eh, eu acho que é um perfil deve engenharia.

**Thiago Goncalves:** engenharia.

**Renato Zannon:** Idealmente é idealmente alguém já da Creditas.

**Thiago Goncalves:** Isso é bom. O Auréli,

**Renato Zannon:** A orelha tá com tá com braço cansado já.

**Aurelio Saraiva:** Ó aqui, ó.

**Thiago Goncalves:** os agentes do Aurélio,

**Aurelio Saraiva:** Não, você tava,

**Thiago Goncalves:** os 50 agentes do Aurélio aí,

**Aurelio Saraiva:** cara.

**Thiago Goncalves:** ó.

**Aurelio Saraiva:** Minha minha máquina tá tá lenta assim. Não sei como, cara. Tem 48 GB de memória e tá aí apanhando

**Thiago Goncalves:** 48 GB.

  
  

### **00:39:48**

  

**Thiago Goncalves:** Que que você

**Aurelio Saraiva:** assim. Eu tô com 15 agente rodando.

**Renato Zannon:** c\*\*\*\*\*\*,

**Aurelio Saraiva:** É. Aí chega dar chega em alguns momentos aqui dá uns conflitos de porta do Docker que cada um sobe a sua a sua versão do postg para rodar os testes. Dá mais tretas,

**Felipe Dias:** Tem que dar um cluster,

**Renato Zannon:** incrível.

**Aurelio Saraiva:** mas lá dá um cluster realmente.

**Felipe Dias:** né?

**Aurelio Saraiva:** Eh, o que eu ia perguntar assim, beleza? Eh, eu entendo toda a parte aí, né? Eu queria saber, né? Eh, que o que que eu o que que eu eu posso fazer, tá? junto com o time de security, independente do que a gente vai executar agora a parte da engenharia, que que eu consigo deixar de pronto a nível de engenharia, né, a nível das aplicações que a gente consegue já antecipando já, por exemplo, esse negócio secret, né, cara, independente da solução, vocês têm que desenvolver lá, mas assim, o que que eu consigo já meio que desenhar ou ou trabalhar com os times, né, pra gente ter reduzir a a fricção na hora que a gente começar a implementar, né?

  
  

### **00:40:49**

  

**Aurelio Saraiva:** Então assim, não é para responder agora assim, mas é, não sei se a gente pode trocar uma ideia aí para ver o que que a gente pode já meio que estruturar, né, independente da da gente executar aí, né?

**Renato Zannon:** Vou, eu vou pensar, cara. Eh, eu acho que assim, para mim tá claro que a gente tem três, quatro grandes peças. tá menos claro a ordem que a gente ataca elas, porque tem um tem até várias formas, né, de fazer isso. Eu vou pensar isso do ponto de vista do que que a gente consegue adiantar nas aplicações. E aí eu eu te puxo,

**Aurelio Saraiva:** Tá legal,

**Renato Zannon:** a gente conversa, porque eu acho sim que dá para dá para ir colocando algumas coisas em place, eh, mesmo que não tenha tudo pronto ainda.

**Aurelio Saraiva:** não. Perfeito. Porque eh porque assim a gente ataca praticamente a a volometria toda que é grande mútio de aplicação, né? Então,

**Renato Zannon:** Sim.

**Aurelio Saraiva:** se a gente conseguir fazer isso gradativo e mesmo que não gere resultado imediato, né,

  
  

### **00:41:40**

  

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** eu já tô preparando meio do caminho, né?

**Renato Zannon:** Sim. É, o que dá para fazer, por exemplo, fazer uma tem duas coisas, acho que a gente vai precisar. eh vai necessariamente precisar de um upgrade da LIB de autenticação em todas as aplicações. Eh, e vai precisar de é do modelo de propagação que eu gostei da sua,

**Thiago Goncalves:** بس

**Renato Zannon:** do seu ponto sobre usar o tool kit para isso. Eh, a gente consegue construir essas partes primeiro, por exemplo, mesmo que fica com código desativado em produção, a galera faz tudo upgrade e aí a gente só que deixa pronto que no momento que o header começar a chegar, a aplicação reage corretamente.

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** Olha que coisa do tipo.

**Aurelio Saraiva:** Tá beleza. a gente troca uma ideia depois, então,

**Renato Zannon:** Fechou?

**Aurelio Saraiva:** mas eu acho que funciona.

**Thiago Goncalves:** Legal aí 19. Tô pensando aqui em próximos passos. Cara, que que você acha de você e o Mateus? Mateus tá de volta segunda-feira,

**Renato Zannon:** Não, só na outra semana.

  
  

### **00:42:39**

  

**Thiago Goncalves:** tá na outra semana? Mas dele ficar 100% off. Só dúvida se ele tá.

**Renato Zannon:** Essa semana ele tá trabalhando. A próxima semana ele só vai participar da M.

**Thiago Goncalves:** Ah, tá. Ele só vai participar da MR. Tá. A clienta um pouco rápida com em pensar a formação e afin pra gente a gente levar, mas a gente pensa juntos ali.

**Renato Zannon:** Mas cara, às vezes um papo às vezes um papo sobre isso ele ele to entrar pra gente pra gente discutir assim.

**Thiago Goncalves:** Tá,

**Renato Zannon:** É.

**Thiago Goncalves:** tá legal. Eh, se a gente conseguir bater, conversa com ele, então, vê se vocês conseguem pensar, porque a gente poderia, tipo assim, a hora que o o Clud terminar sua apresentação, né? Aí eu tô pensando a gente pensar nos perfis,

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** pensar o que que tá prioritário, que que tipo, cara, se tem alguma coisa que cairia ou não, né? Um roadmap macro ali. Na verdade, gostei dessa ideia do da paralelização que o Aurélio trouxe também pra gente pensar na perfil estrutura de time que a gente precisaria para isso, eh, pra gente levar pro pro Ricardo, sabe?

  
  

### **00:43:42**

  

**Thiago Goncalves:** Tipo, pra gente discutir, cara, o que que a gente faz aqui? precisa disso. E aí, como que a gente se vira para conseguir movimentar pessoas para para trabalhar nessa frente?

**Renato Zannon:** fechado. Eu vou pingar ele aqui e eu fico de estruturar melhor esse argumento. Vou pegar aqui. Inclusive a apresentação ficou pronta, mas como eu não vi ainda, não vou apresentar, né? Eh,

**Thiago Goncalves:** Mas por que,

**Renato Zannon:** mas faz uns

**Thiago Goncalves:** cara, tem VIP fazendo isso toda hora?

**Renato Zannon:** lendo, né? Lendo. Ah, que que deixa. Is,

**Thiago Goncalves:** Nossa,

**Renato Zannon:** isso aqui não tá certo não.

**Thiago Goncalves:** aquele meio que ficou ruim, né? Essa parte aqui não ficou voando.

**Renato Zannon:** Ah, que coisa, que coisa.

**Thiago Goncalves:** É errado,

**Renato Zannon:** Mas,

**Thiago Goncalves:** mas quase é saza,

**Renato Zannon:** mas eh eu vou pegar vou pegar essa transcrição também aqui, porque acho que já teve uns pontos interessantes e a partir daqui eu eu acho que consigo elaborar melhor uma narrativa do que que a gente tá propondo, qual que é qual que é o problema e o problema de capacite também.

  
  

### **00:44:44**

  

**Thiago Goncalves:** fechou.

**Aurelio Saraiva:** É,

**Thiago Goncalves:** Beleza.

**Aurelio Saraiva:** eu acho que só aluno na hora de narrativa,

**Thiago Goncalves:** F.

**Aurelio Saraiva:** principalmente for levar pro Ricardo, eu acho que é um ponto trazer o nível de complexidade que eh não é colocar 15 agentes que vai resolver Right. o problema, sabe? Tem que falar um pouquinho da compra porque senão a gente acha que é Vamos botar uns agentes aí que ele resolve o problema de

**Thiago Goncalves:** É,

**Aurelio Saraiva:** infraestrutura.

**Thiago Goncalves:** não,

**Renato Zannon:** Sim,

**Thiago Goncalves:** mas aí a gente nesse papo com Ricardo,

**Renato Zannon:** sim.

**Thiago Goncalves:** a gente participa aqui para travei, travei, né? eh falar nesse papo com o Ricardo, como é um tema que nós todos aqui temos envolvido, a gente também entra para apoiar aí o Mateus e o e o Zanão. Então acho que dá pra gente trazer essa visibilidade para ele de complexidade, de como que funciona, mas com certeza vai ser super importante a gente trazer um plano intermediário enquanto o problema não tá 100% resolvido. Então eu acho que vale talvez aí dar uma aprofundada nessa questão do agend para as memórias transversais.

  
  

### **00:45:47**

  

**Thiago Goncalves:** Se pô, talvez aqui na memória transversal isso isso vai bem. Aí você vai alinhando isso com os anães, tipo, cara, vamos testar,

**Felipe Dias:** Ja.

**Thiago Goncalves:** vamos ver como é que é a o plano do a ideia do Aurélio de tipo da camada dos MCPs e a gente vai atacando por MCPs e afins. Isso também é um um ponto interessante. Essa da MCP eu só tenho dúvida do que já precisaria estar pronto antes de de implementar. Talvez tenha aí um esforço antes de Infosect pra gente começar a a rodar. Eu acho que a gente trazendo também essa visão vai ser vai ser bom.

**Felipe Dias:** Ah, o que eu ia comentar aqui que eu mas eu acho que eu consigo testar ali as pólices e identidades, cri uns bagulhos fake ali e depois faz para para IAM ali validar se faz sentido ou não. Então,

**Thiago Goncalves:** Ah,

**Felipe Dias:** acho que isso eu consigo explorar ali.

**Thiago Goncalves:** o Ricardo até perguntou se a gente estaria usando as as VMs lá que ele viu do Agent

**Felipe Dias:** Vai

**Thiago Goncalves:** Core que tem como possibilidade que ele achou que poderia ser interessante.

**Felipe Dias:** que vem, amigo.

**Thiago Goncalves:** Ele falou que tem virtual machine.

**Felipe Dias:** Não entendi.

**Thiago Goncalves:** Eu não sei onde ele é.

**Felipe Dias:** Não, não. A a gente tá usando a componente de memória.

**Thiago Goncalves:** Ah,

**Felipe Dias:** Só

**Thiago Goncalves:** tá bom. Mas ele falou assim: "Pô, o que que é o virtual machine e como que a gente consegue utilizar ela seria relevante ou não?" Depois você puder dar uma pesquisada ali para ver também. Fechou?

**Felipe Dias:** tá beleza. Fecha,

**Thiago Goncalves:** Zão. O meu próximo papo é com você. Vamos, vamos manter fazer 15 minutos ou 10 minutos ou quer

**Aurelio Saraiva:** falou, gente.

**Thiago Goncalves:** K.

**Aurelio Saraiva:** Tchau. Ja.

**Felipe Dias:** valeu.

**Renato Zannon:** Valeu.

**Felipe Dias:** M. Yeah.

**Renato Zannon:** Eu acho que o que eu teria para conversar é desse assunto. A não ser que você queira falar do Deixa eu parar aqui.

  
  

### **A transcrição foi encerrada após 00:47:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
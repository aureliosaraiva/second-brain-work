# **ð Observações**  

 jul. 17, 2026

## **Checkpoint - Ambiente de Testes**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com) [~~Fabricia Doria~~](mailto:fabricia.doria@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Checkpoint - Ambiente de Testes](https://calendar.google.com/calendar/event?eid=NnZrYnNka2xvODdjdnNwZDhsbml2c2twczggYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?usp=drive_web&tab=t.76wio0httj67) 

  
  

### **Resumo**

A reunião abordou padronização de workflows e automação de segurança e infraestrutura para consolidar o ecossistema técnico.  
  
**Padronização de Workflows**  
A unificação de workflows e o uso de modelos para criação de repositórios visam padronizar o deploy e a segurança nas branches.  
  
**Automação e Gestão**  
O grupo definiu manter a gestão de problemas no GitHub Issues para evitar complexidade desnecessária. Ferramentas de governança e segurança foram avaliadas para centralizar a gestão.  
  
**Atualizações de Infraestrutura**  
A atualização do Creditas JWT 2.0 altera o gerenciamento de tráfego para clientes internos. A estruturação do ecossistema via registros de decisão arquitetural foi analisada.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Validar protecao de branch: Verificar mecanismos de protecao de branch e criar tabela de teste com cenarios simulados nas actions.
  - \[Aurelio Saraiva\] Bloquear deploy no Kotlin: Implementar bloqueio de deploy em branches nao protegidas no workflow de Kotlin.
  - \[Rafael Leonardo\] Enviar link de documentacao: Disponibilizar link da documentacao de criacao de novos templates para revisao.
  - \[Aurelio Saraiva\] Revisar documentacao de templates: Analisar a documentacao sobre criacao e publicacao de templates para aprovacao.
  - \[Rafael Leonardo\] Explorar GitHub Enterprise: Analisar configuracoes e restricoes disponiveis no GitHub Enterprise para aplicacao na organizacao.
  - \[Aurelio Saraiva\] Sincronizar propriedades de repositorio: Criar propriedade customizada no GitHub e sincronizar o tier da aplicacao com o catalogo.
  - \[Aurelio Saraiva\] Criar plugins no Safe Settings: Investigar desenvolvimento de plugins customizados para o Safe Settings.
  - \[Renato Zannon\] Ler ADR de ecossistema: Analisar a proposta de arquitetura sobre a organizacao do ecossistema e metadados no catalogo.

  
  

### **Detalhes**

  - **Atualização do Workflow Compartilhado**: Rafael Leonardo comunicou que o \*pull request\* do \*workflow\* compartilhado está pronto para revisão e será integrado ao \*workflow\* de \*Kotlin\* em breve. O objetivo é garantir que todos os repositórios que aderirem ao fluxo adotem o novo modelo de \*deploy\* automaticamente, consolidando a padronização ([00:01:07](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.xdy52o557lju)). Aurelio Saraiva mencionou que já existem mais de 10 repositórios utilizando o \*workflow\* e reforçou a intenção de reutilizar regras existentes em vez de criar novas, facilitando o processo de \*rollout\* ([00:02:15](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.vyzhe8v86qp)).
  - **Restrições de Deploy e Segurança de Branches**: Aurelio Saraiva questionou se o sistema está bloqueando \*deploys\* realizados a partir de \*branches\* que não são protegidas ([00:02:15](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.vyzhe8v86qp)). Embora Rafael Leonardo tenha demonstrado incerteza inicial sobre o comportamento do mecanismo, houve um compromisso de realizar testes adicionais e incluir o bloqueio de \*deploys\* indevidos diretamente no \*workflow\* de \*Kotlin\* para mitigar riscos de segurança ([00:03:21](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.ibj8oomxosm8)).
  - **Padronização de Criação de Repositórios**: Rafael Leonardo informou que a documentação sobre criação de repositórios via \*templates\*, recentemente aprovada por Edu, está pronta para revisão, e planeja divulgar o método para descontinuar a criação direta de repositórios em breve. A meta é padronizar o processo e evitar problemas de nomenclatura, contando com a revisão de Aurelio Saraiva para finalizar o procedimento ([00:04:20](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.8v8xcugwcqe)).
  - **Gestão do GitHub Enterprise**: Aurelio Saraiva destacou a necessidade de explorar as configurações do \*GitHub Enterprise\*, que permite centralizar a gestão de \*Single Sign-On\* (SSO), restrições de \*commits\* e padronização de nomenclatura de \*branches\* em várias organizações simultaneamente ([00:05:31](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.ca6bdo177zaz)). A capacidade de definir regras específicas para diferentes tipos de organizações foi apontada como um ponto positivo por ambos, com Rafael Leonardo planejando avaliar a viabilidade de implementar essas mudanças ([00:07:30](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.cduve0snppsm)).
  - **Customização de Regras via Custom Properties e Safe Settings**: Aurelio Saraiva propôs a criação de \*custom properties\* no \*GitHub\* para sincronizar o nível de criticidade das aplicações com regras específicas, permitindo exigências de \*reviews\* diferenciadas por categoria ([00:08:29](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.r9dsnjw6f8de)). Rafael Leonardo sugeriu utilizar o \*Safe Settings\* e seus \*plugins\* personalizados para aplicar essa lógica de forma mais robusta, em vez de depender apenas de \*webhooks\*, visando substituir o \*GitHub Manager\* e centralizar as padronizações ([00:09:44](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.6pkvh7r2cn8i)).
  - **Automação de Correção de Vulnerabilidades**: Aurelio Saraiva apresentou um processo para automatizar a correção de vulnerabilidades críticas, utilizando o agendamento do \*GitHub\* e o \*Dependabot\* para abrir \*issues\* e realizar refinamento automático. Renato Zannon sugeriu considerar o uso do \*Semgrep Autofix\* em vez do \*Dependabot\*, argumentando que o \*Semgrep\* pode oferecer uma visibilidade superior das fontes de vulnerabilidade, sendo uma alternativa a ser validada com a equipe de Segurança da Informação ([00:12:11](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.ycat1n8ctyu7)).
  - **Integração de Logs e Abertura de Issues**: Aurelio Saraiva discutiu a possibilidade de integrar a API de \*logs\* do \*DataDog\* para agrupar erros recorrentes e abrir \*issues\* automaticamente no \*GitHub\* ([00:14:28](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.bq08sac8aqs7)). Houve consenso entre Renato Zannon e Aurelio Saraiva de manter a gestão de problemas no \*GitHub Issues\* em vez de integrar com o \*Jira\*, para evitar complexidade desnecessária em tarefas que não exigem o rigor de gestão de \*user stories\* ([00:15:31](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.dwlycbwbpb2c)).
  - **Atualização do Creditas JWT 2.0**: Renato Zannon detalhou o lançamento da versão \*beta\* do \*Creditas JWT 2.0\*, que inclui mudanças na gestão de tráfego, restringindo o acesso a \*internal clients\* por padrão e exigindo configuração explícita para \*paths\* que aceitam tráfego externo ([00:16:24](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.1o75dpywm7hb)). A atualização simplifica a configuração de \*ingress\* e remove \*flags\* de \*rejection\* legadas, com a migração prevista para ser testada em \*staging\* sem alterar o comportamento do \*Kong\* antes do retorno das férias de Renato Zannon ([00:17:43](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.f1d2tyc9qwob)).
  - **Acesso e Validação no Ambiente de Preview**: Aurelio Saraiva e Renato Zannon discutiram os desafios de acesso e validação no ambiente de \*preview\*, considerando a necessidade de \*direct validation\* via API de autenticação ou ajuste de variáveis de ambiente ([00:22:05](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.xm3mgdrqqcl9)). Foi identificado que o \*template\* de \*Kotlin\* já define variáveis específicas para \*preview\*, o que facilita a padronização, e a equipe concordou em manter a abordagem atual enquanto a solução do \*ingress\* não é finalizada ([00:24:32](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.to59yhv9e24a)).
  - **Proposta de Organização do Ecossistema via ADR**: Aurelio Saraiva mencionou uma \*Architecture Decision Record\* (ADR) focada na organização do ecossistema, que introduz metadados no \*catalog info\* para mapear domínios e sistemas seguindo o padrão \*Backstage\*. Renato Zannon concordou com a importância dessa iniciativa para a organização de permissões e eventos, comprometendo-se a revisar a proposta ([00:25:27](https://docs.google.com/document/d/1Vu0ypOv6gv32VSPgO2RXQ9TxnboAH_y9FfFBamdO7WU/edit?ouid=108913238464406425154#heading=h.nr0uavnly02l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=f0LtzIUwC7h4nBwblMWRDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 17, 2026

## **Checkpoint - Ambiente de Testes - Transcrição**

### **00:01:07**

  

**Rafael Leonardo:** Iarê e

**Aurelio Saraiva:** E aí? Beleza.

**Rafael Leonardo:** você,

**Aurelio Saraiva:** Tudo ótimo, hein?

**Rafael Leonardo:** pô? E esse picolezinho aí,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** cara,

**Aurelio Saraiva:** dá para ver se dá uma gelada por dentro.

**Rafael Leonardo:** quantos graus hoje na na Espanha?

**Aurelio Saraiva:** Hum. Cara, temperatura média é 33º. Temperatura na rua 40,

**Rafael Leonardo:** p\*\*\*\*,

**Aurelio Saraiva:** sensação térmica 50.

**Rafael Leonardo:** você tá maluco, cara. Eh, pô, Zé não vai atrasar porque ele tá comendo. E eu vim falar a mesma coisa, tipo,

**Aurelio Saraiva:** C.

**Rafael Leonardo:** eu vou comer agora também. Eh, a única coisa que eu tinha de update para compartilhar é que hoje vai paraa review o rap do workflow compartilhado. Eu tava terminando uns testes, tive que mudar um pouco a abordagem, mas deu bom. Eh, e aí eu já ia lançar release dele,

**Aurelio Saraiva:** Aha.

**Rafael Leonardo:** fazer o wiring dele no workflow de cotlin que você subiu.

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** E aí, automaticamente todo mundo que tiver aderindo aquele workflow já vai est compli com um novo fluxo de de deploy.

  
  

### **00:02:15**

  

**Aurelio Saraiva:** Ah, legal. Tem um tem um pouco mais de 10 repositórios já, tá? Usando o work off.

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** Então assim, colocar ali já afeta 10

**Rafael Leonardo:** É porque assim,

**Aurelio Saraiva:** reputado.

**Rafael Leonardo:** essencialmente o o eu consegui garantir que o assume row de uma row só rola via uso daquele workflow compartilhado. E aí ao invés de criar uma nova row,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** eu vou reaproveitar a row que já existe. Eh, vai dar menos trabalho para fazer rollout, mas daí a gente define uma data de corte para, p\*\*\*\*, a partir de quando a o trash relationship dela vai mudar para só confiar naquele workflow. Aí fica 10 de 10.

**Aurelio Saraiva:** Ah, legal. Mas uma dúvida. É, eu não cheguei a olhar ali, mas a e a gente tá bloqueando eh deploy na master para não ser a partir de outra outra branch, por exemplo, né?

**Rafael Leonardo:** Tá,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** tipo, a branch Prod eu dou um channel.

**Aurelio Saraiva:** sim, porque assim na nada de impede de eu criar, por exemplo, uma brand Shablau, configurar o workflow dela para ir pro para prod que que é uma

  
  

### **00:03:21**

  

**Rafael Leonardo:** Não tenho certeza.

**Aurelio Saraiva:** brente que uma br que não é protegida. Eu posso pegar uma branch de esteja e ir para pródia.

**Rafael Leonardo:** Saquei.

**Aurelio Saraiva:** Nada

**Rafael Leonardo:** Saquei. Cara, eu não tenho certeza.

**Aurelio Saraiva:** impede.

**Rafael Leonardo:** Agora, agora só logou um triplex na minha cabeça. Eh,

**Aurelio Saraiva:** Porque a gente tem casos assim, tá? Quer dizer, a gente teve casos assim,

**Rafael Leonardo:** cara,

**Aurelio Saraiva:** tava

**Rafael Leonardo:** eh, quase certeza que não vai funcionar, tá?

**Aurelio Saraiva:** rolando.

**Rafael Leonardo:** Porque é o mesmo mecanismo de staging, mas eu vou fazer um double check. E aí eu subo uma table test lá na action com cenários que eu

**Aurelio Saraiva:** Tá bom.

**Rafael Leonardo:** simulei

**Aurelio Saraiva:** Não, tranquilo. De qualquer forma, eu vou bloquear isso também no no workflow do Cotlin, né?

**Rafael Leonardo:** total. Eh, é que aí eu acabo e eu acabo pegando outros frameworks também, mas mas aí cara, próximo ao hands, então é praticamente monopolizado, né? Porque p\*\*\*\*, com tanto de mudança no ciclo de desenvolvimento que tá rolando com

**Aurelio Saraiva:** Sim, cara. Tem isso aí,

  
  

### **00:04:20**

  

**Rafael Leonardo:** isso,

**Aurelio Saraiva:** tem eh criação de repositórios, cara. Tem vári tem várias coisas aí.

**Rafael Leonardo:** sobre criação de repo. Eh, tem uma doc que eu vi que o Edu acabou de aprovar,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** eu consigo mergear, mergei e sobre repositório template. E aí no developer hub eu ia fazer um merge de como é que você cria um novo template, porque cara a galera de m vai vir correndo aqui e p\*\*\*\* meus neuron e e essas paradas. Então, enfim, eh, esse eu ainda não mergei. Deixa eu ver. É, esse eu ainda não tenho review. Se você quiser revisar, inclusive, eh, mandar o link aqui, mas é basicamente um como é que você cria e publica um novo template. E aí,

**Aurelio Saraiva:** Ah, eu eu li,

**Rafael Leonardo:** tendo isso,

**Aurelio Saraiva:** eu li o Doc.

**Rafael Leonardo:** boa, tendo isso, eu vou eu vou, pô, então deixa um joinha lá, cara. Eh, tendo isso,

**Aurelio Saraiva:** Beleza.

**Rafael Leonardo:** eu mando comunicado, tipo, ó,

**Aurelio Saraiva:** Tá

**Rafael Leonardo:** a gente agora tenho esse método,

**Aurelio Saraiva:** bom.

**Rafael Leonardo:** sei lá, sexta-feira que vem a criação de rap direto vai ser bloqueada.

  
  

### **00:05:31**

  

**Aurelio Saraiva:** Uhum. Hum. Cara, tem uma coisa que que a gente tem que explorar um pouquinho mais é a Enterprise. Cara,

**Rafael Leonardo:** É o quê?

**Aurelio Saraiva:** eu tava revis a a Kit Hub Enterprise, a nossa OG, sabe? Cara,

**Rafael Leonardo:** Tá.

**Aurelio Saraiva:** tem uma porrada de configuração nova lá que o Git Hub lançou assim de police restrição, configuração que afeta todas as org. E e não só isso,

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** cara. Dá para configurar o SSO diretamente por lá. Yeah. as or automaticamente, cara. Não tem que ficar configurando manualmente em cada uma, cara. Tem um monte de coisa lá. Acho que tem que dar uma explorada um pouquinho mais, tá? Vai simplificar bastante gestão de de algumas coisas, tá? E tem configuração lá que não tá disponível na org diretamente,

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** ou seja, eh, só consigo configurar por lá.

**Rafael Leonardo:** Tá. Eu, cara, eu confesso que faz um tempo que eu não olho. Como eu tenho uma, eu não tenho uma enterprise privada porque é caro,

  
  

### **00:06:23**

  

**Aurelio Saraiva:** Você

**Rafael Leonardo:** eh, eu me limito a olhar para funcionalidades que estão disponíveis na ORG. Isso. p\*\*\*\*, você tem um bom ponto.

**Aurelio Saraiva:** tem acesso, né?

**Rafael Leonardo:** Tenho,

**Aurelio Saraiva:** Tá. Porque assim, cara, dá dá para limitar nomenclatura de branch de branch.

**Rafael Leonardo:** tenho.

**Aurelio Saraiva:** Eh, nossa, minha língua tá travando já da branch, né? Eh, cara, dá para eh determinar como que os comits têm que ter, ou seja, todos os comits tem que ser o padrão do comite especificado e dizer que bloqueia isso aí de geral com rejei assim.

**Rafael Leonardo:** Mhm.

**Aurelio Saraiva:** Eh, se tem coautor,

**Rafael Leonardo:** Eu

**Aurelio Saraiva:** se tem aquela padronização lá do trader, cara, tudo isso você dá para botar lá direto.

**Rafael Leonardo:** ia colocar isso nas orgues porque,

**Aurelio Saraiva:** Тали.

**Rafael Leonardo:** sei lá, talvez fosse, talvez fosse invasivo pensando em MNA, tipo, depois que a gente coloca do debaixo do guarda-chuva da Enterprise, a eu automaticamente enforçar padrão Gmail no comit, por exemplo, eh, cara, se o Endbank não vai ter um e-mail @creditas para poder comitar.

  
  

### **00:07:30**

  

**Rafael Leonardo:** Eh, isso aumenta o isso aumenta o boots. Mas enfim,

**Aurelio Saraiva:** Não,

**Rafael Leonardo:** acho que e ao mesmo tempo cria situações tipo gorila Gorila Ventures,

**Aurelio Saraiva:** mas

**Rafael Leonardo:** que tava fazendo deploy até hoje em modo yolo, né?

**Aurelio Saraiva:** não. Sim, mas a questão é que dentro da da Enterprise você cria lá uma rolet,

**Rafael Leonardo:** Угуm.

**Aurelio Saraiva:** tá? Eh, que ela afeta somente a credit ou somente a credita CD. Então você consegue separar as regras. A diferença, cara, é que assim, em vez de você ter ter que abrir quatro orgas ao mesmo tempo, você tem um único local que você vê as configurações de todas as órgãos. Então você consegue especificar,

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** olha,

**Rafael Leonardo:** isso faz ah,

**Aurelio Saraiva:** esse é o padrão para para fintec, esse é o padrão para acredito, ou seja,

**Rafael Leonardo:** isso faz muito sentido,

**Aurelio Saraiva:** mas você consegue centralizar,

**Rafael Leonardo:** tá,

**Aurelio Saraiva:** sabe?

**Rafael Leonardo:** cara? Eh, boa. Eu vou dar uma explorada. Tudo bem que a carga cognitiva de rolloutar isso, mantém isso atualizado, crossorg cai com safe settings, mas mas eu vou dar uma conferida.

  
  

### **00:08:29**

  

**Rafael Leonardo:** Eu vi que inclusive a restrição de criação de brands acabou criando por lá.

**Aurelio Saraiva:** É, eu queria pô, ali. E que que eu ia falar mais, cara?

**Rafael Leonardo:** Então,

**Aurelio Saraiva:** Eh, eu vou eu vou colocar mais um script lá no Git Hubes, tá? para pegar todos os repositórios que são ativos. E eu vou criar uma custom property no eh no GitHub, tá? E eu vou sincronizar o tier da aplicação do catálogo com a custom property do do Git, tá? vantagens disso. Eh,

**Rafael Leonardo:** Não, valeu.

**Aurelio Saraiva:** ah, vou liberar você para para mostrar rapidinho.

**Rafael Leonardo:** Vai

**Aurelio Saraiva:** Eh, criar regras de rolet diferente para aplicações com tias diferentes.

**Rafael Leonardo:** sem

**Aurelio Saraiva:** Hoje a nossa nossa eh nossas roles são tudo padronizad, é a mesma para todo mundo. Só que se eu quiser, por exemplo, forçar dizendo, ó, tier zero é obrigatório ter dois review, eu não consigo fazer isso sem afetar todo mundo. ou tier 3, eu queria liberar, por exemplo, que não precisasse de tantos critérios para fazer merge,

**Rafael Leonardo:** Cara, eu acho que seria mais fácil você faz,

  
  

### **00:09:44**

  

**Aurelio Saraiva:** sabe?

**Rafael Leonardo:** não mais fácil, vai dar mais trabalho, mas seria mais efetivo você fazer isso. Isso via Safe settings, tem um esquema de custom, custom plugin, eh, para você trazer sua própria lógica, como, por exemplo, olhar pro catalog info da branch default e definir ele como custom property.

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** ele dá para ele tem esse recurso aí?

**Rafael Leonardo:** tem, dá para você estender

**Aurelio Saraiva:** Eu não, eu achei que ele só achei que ele só lia os recursos web hook e garantia as

**Rafael Leonardo:** ele,

**Aurelio Saraiva:** confiag.

**Rafael Leonardo:** não. Além de ler o webhook, eh, tem o lance de na Chrom, no esquema de Chrome dele, de agendamento, eh, você pode adicionar plugins adicionais e aí ele não vai est reagindo a evento,

**Aurelio Saraiva:** Aham.

**Rafael Leonardo:** mas ele vai est aplicando o plugin.

**Aurelio Saraiva:** Ah, mas é a mesma coisa que eu faço no Gate Hub Manager. Assim, vou dar uma explorada então ali como é que eu cria esses plugin.

**Rafael Leonardo:** Ó,

**Aurelio Saraiva:** Eu mato o Gate Hub Manager e levo todas essas padronizações que ele não faz, sabe? Para lá.

**Rafael Leonardo:** exatamente.

**Aurelio Saraiva:** Não, não.

  
  

### **00:10:51**

  

**Aurelio Saraiva:** Boa, vou vou. Eu não sabia que ele fazia isso, não tinha explorado isso.

**Rafael Leonardo:** É, dá para dá para fazer.

**Aurelio Saraiva:** M.

**Rafael Leonardo:** Aí, cara, é bem é bem poderoso. Então, só eu tô na dúvida de eu acho que a gente não vai ter que mexer no source code, porque como eu não fiz fork, eu só fiz front da imagem da imagem final que eles disponibilizam. Eh, é, não, deixa eu confirmar aqui. Vai,

**Aurelio Saraiva:** Ó, meu bote lá tá abrindo um monte de

**Rafael Leonardo:** Pois é,

**Aurelio Saraiva:** perin.

**Rafael Leonardo:** cara. até falando pra galera do time procurar porque tem uns us que a gente vai querer colocar lá dentro.

**Aurelio Saraiva:** Eu mergi o eu mergei lá, tá? Já o workflow, tá? Eu testei bastante no p, cara. No p funcionou bem.

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** E agora tô indo para para Cotlin teste em Cotlin.

**Rafael Leonardo:** Boa,

**Aurelio Saraiva:** Cara, ele tá gerando de backlog legal da hora ali

**Rafael Leonardo:** pô.

**Aurelio Saraiva:** assim.

**Rafael Leonardo:** Eh, cara, pra gente vai ser mega útil. Essencialmente para automatizar.

  
  

### **00:12:11**

  

**Rafael Leonardo:** Para automatizar. Eh, pô, eu nem lembro que que era algum rolete do BRE, mas bom. X é, esqueci.

**Renato Zannon:** E aí, Fal?

**Aurelio Saraiva:** É, e ele,

**Rafael Leonardo:** Ja.

**Aurelio Saraiva:** então eu fiz o processo ali de pegar o eh fazer uma inversão, né, do depend, né, dependendo da bots ou abre isto, né, só que são bem meio ruim ainda, né, de de rodar nas aplicações, né? E aí tem um escédalo do do GitHub, né, que ele bate na dependa da bot, pega as principais vulnerabilidade críticas de correções, né, você fazer e e ele cria ele a partir do dos cader ele cria novas issos, já analisando o código, já propondo o processo e aí ele entra no workflow do agente, né? Aí o agente começa a fazer o refinamento, né, de para resolver, ele vai executar, vai rodar os testes e vai abrir o PR, né, tudo dentro dos padrões já.

**Renato Zannon:** Eh, disso daí acho que vale trocar uma ideia lá com o o William de Epsec, porque tem uma fit lá do Semrap que a gente tá testando que é o Autofix deles, que é, enfim, meio que a mesma proposta, só que não vai ser tão dentro do que a gente já tá acostumado quanto que você tá tá montando ou tava experimentando orélio.

  
  

### **00:13:43**

  

**Renato Zannon:** Só que é só a fonte da vulnerabilidade que pode ser legal a gente talvez usar o sem grap ao invés do próprio dependa da bot. O depend ele não vê tudo que o sem

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** Guys, eu vou ir lá comer, tá?

**Aurelio Saraiva:** Vai lá,

**Renato Zannon:** grap não não sabia que ele

**Aurelio Saraiva:** vai lá, moçar.

**Renato Zannon:** não tinha almoçado, senão a gente tinha agendado, sei lá.

**Aurelio Saraiva:** Pois

**Renato Zannon:** Eh, pera, pera que eu mandei mensagem para ele: "Olha, eu não consegui almoçar ainda,

**Aurelio Saraiva:** é.

**Renato Zannon:** vou comer." Eh, avisa lá, por favor. Aí, beleza, veio, avisou, só que ele mesmo não comeu. Pia ter falado, já era dois sem almoço, podia ter reagendado.

**Aurelio Saraiva:** Sim.

**Renato Zannon:** Eh, mas deixa eu te mostrar uma parada rapidão que tem relação com isso

**Aurelio Saraiva:** Legal,

**Renato Zannon:** aqui.

**Aurelio Saraiva:** legal. Mas o DP da B que era mais fácil, né?

**Renato Zannon:** Justo,

**Aurelio Saraiva:** ali.

**Renato Zannon:** porque já tá na pay do GitHub,

**Aurelio Saraiva:** Eh, é,

  
  

### **00:14:28**

  

**Renato Zannon:** né?

**Aurelio Saraiva:** e eu tava eu tava querendo fazer uma, um outro teste, cara, também era ver como é que eu acessava a IPI do do datad próprio Gitor, né, a parte de log, eh, tentar trazer, por exemplo, agrupamento dos principais erros que estão rolando no log e a partir dos principais erros ele abrir eixos, né, que entra no processo de refinamento e proposta de resolução já.

**Renato Zannon:** Boa. É isso.

**Aurelio Saraiva:** automaticamente.

**Renato Zannon:** Isso dá para fazer pelo próprio Data Dog. M. Eh, tem umas workflows dentro da dele que você consegue abrir iso no gitubim dá até para jogar pro gira,

**Aurelio Saraiva:** Ele joga,

**Renato Zannon:** mas acho que para pro S

**Aurelio Saraiva:** ele joga sozinho isso. Se, se ele abrir uma iso no, se ele abrir uma no repositório, né? Eh, e ele, se ele conseguir atribuir uma uma label específica lá, né? Eh, aí claro, a le dá para configurar, né? Aí eu aí o próprio agente já vai já vai entrar no processo de refinamento de como resolver aquele aquele processo

**Renato Zannon:** Isso é f\*\*\*. É o gira,

  
  

### **00:15:31**

  

**Aurelio Saraiva:** ali.

**Renato Zannon:** eu tenho certeza. GitHub Issos? Eu imagino que sim, mas eu nunca testei. Gira, eu tenho certeza.

**Aurelio Saraiva:** Tá.

**Renato Zannon:** É até mais fácil, né,

**Aurelio Saraiva:** É.

**Renato Zannon:** GitHub, então imagino por Mas eu nunca

**Aurelio Saraiva:** Ah, é. Eu também.

**Renato Zannon:** ti.

**Aurelio Saraiva:** Eu prefir e eu eu prefiro não integrar nada com o gira. Deixar tudo no kit rub ali por enquanto.

**Renato Zannon:** Ah, ainda mais para,

**Aurelio Saraiva:** Para menos parece as coisas aqui.

**Renato Zannon:** é, ainda mais para esse nível de coisa, né? não tá falando de user story nem nada do

**Aurelio Saraiva:** É,

**Renato Zannon:** tipo.

**Aurelio Saraiva:** vou aumentar muita complexidade para cadastrar um item.

**Renato Zannon:** Exato. Mas boa, deixa eu te mostrar uma parada rapidão, depois eu eh sobre o Credita JWT 2.0 testando.

**Aurelio Saraiva:** Caramba, chegamos

**Renato Zannon:** Eh, pois é, pois é,

**Aurelio Saraiva:** 2.0.

**Renato Zannon:** pois é. fiz release ontem da beta, mas tem algumas mudanças, tá?

  
  

### **00:16:24**

  

**Renato Zannon:** Mas resumo tá aqui. Eh, primeiro esse aqui você vai gostar.

**Aurelio Saraiva:** A gente vai liberar o tráfego, liberar interranclo, padrão.

**Renato Zannon:** É por padrão só internal

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** clients.

**Aurelio Saraiva:** Tá legal, porque isso facilita também por ingresso, né? Também.

**Renato Zannon:** Exatamente. Exatamente. Porque aí eu eu me peguei pensando, cara, pro ingress interno, o que que a como que a gente vai fazer para permitir configuração de user type? Não, não vai,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** porque vai ser só internal client e acabou. Então, e isso simplifica bastante. Eh, outra coisa, qualquer qualquer PEF que precise de acesso não internal client precisa colocar um user types lá. Então, é decorrência da anterior, né? Mas eh se uma aplicação aceita tráfego que não seja do de internal client, vai tá na configuração explicitamente tem que

**Aurelio Saraiva:** Ah,

**Renato Zannon:** estar. Eh,

**Aurelio Saraiva:** legal.

**Renato Zannon:** se tem algum PEF que aceita request anônima, ele vai tá explícito também usando essa nova flag skip autorization.

**Aurelio Saraiva:** Aham.

  
  

### **00:17:43**

  

**Renato Zannon:** Eh, e aí você não pode combinar isso com mais de uma eh de uma coisa ao mesmo tempo, né? por outra setting que era um negócio que dava para bugar forte eh antes. É, e aquele flag rejection requests caiu porque aquilo ali era legado e tava só mais confundindo do que ajudando. Eh, resumo é isso.

**Aurelio Saraiva:** Legal.

**Renato Zannon:** São mudanças pequenas, mas o DIF é grande,

**Aurelio Saraiva:** Tá? O ali na os que são de affiliates,

**Renato Zannon:** né?

**Aurelio Saraiva:** tá? Tem o token de affiles e o token de consultant, tá? Eh, eu acho que faz sentido não deixar explícito para todo mundo, tá? a gente deveria eh eh a filo, mas assim o de consulta deveria ter um grupo de um grupo do do guielado, sabe? Não vinculado a todo mundo, porque a gente coloca consultant e se cara libera para todo mundo,

**Renato Zannon:** Faz sentido.

**Aurelio Saraiva:** né? Aí de repente e o end point tá sendo usado lá no workflow XPTO de alguém que não deveria estar sendo usado quer escrita no end point de peça.

**Renato Zannon:** Sim. É, eu eu concordo. Eu só não puxei isso agora porque acho que aumentar o escopo mais ainda.

  
  

### **00:19:07**

  

**Renato Zannon:** Eh, e também porque eu já quero levar esse negócio do Google groups para permissões de

**Aurelio Saraiva:** Ah,

**Renato Zannon:** vez, que aí vai simplificar.

**Aurelio Saraiva:** tá.

**Renato Zannon:** Mas tirando isso, eu concordo com com racional e também aquele ponto de mistura, né, de user types diferentes. É outra coisa que eu tentei encaixar agora, falei: "Cara, isso aqui eu vou complicar ainda mais essa release quero sesto louco com lint,

**Aurelio Saraiva:** Essa aí a gente resolve no Congo ali em termos de organização. É porque aí em último caso a gente pode acabar tendo algum cenário,

**Renato Zannon:** né?"

**Aurelio Saraiva:** algum ed case e aí a gente tá bloqueado,

**Renato Zannon:** É.

**Aurelio Saraiva:** né?

**Renato Zannon:** E a tem a de tem migração de serviço legado, enfim, tudo isso é complexo.

**Aurelio Saraiva:** Não, fechou.

**Renato Zannon:** Mas enfim, aí eu quero soltar isso em staging eh hoje. Eh, a princípio, soltando isso aqui não muda nada, porque eu me aproveitei lá do trampo que você, o Edu, o Rafa, já fizeram de mapeamento do tráfego em produção. Mas só transpus paraa stag porque em staging tava tudo liberado ainda e e só fiz essa troca

  
  

### **00:20:09**

  

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** mais mecânica aí das flexí mais tranquilo.

**Aurelio Saraiva:** Tá,

**Renato Zannon:** Então não é para mudar nada.

**Aurelio Saraiva:** mas isso ainda não no isso ainda não cong, né?

**Renato Zannon:** Sim no Kong.

**Aurelio Saraiva:** Tá.

**Renato Zannon:** no congate

**Aurelio Saraiva:** Tá. Sim, no Ingrides.

**Renato Zannon:** aí,

**Aurelio Saraiva:** Eh, você tem expectativa quando a gente consegue liberar

**Renato Zannon:** cara.

**Aurelio Saraiva:** lá?

**Renato Zannon:** Voltando das férias, eu olho isso e vou ficar semana que vem fora. Aí na outra eu consigo olhar isso com mais calma,

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** que eu precisava soltar isso quanto antes. Mas eh isso tendo sido resolvido, fica bem mais fácil olhar pro Ingress diretamente, porque aquilo eu posso assumir que o que passa pelo Ingress é internal client acabou, não tem a única coisa que eu vou ter que permitir é algum tipo de optoutin, porque tem, sei lá, aplicação de data science que, sei lá, tem um painel administrativo, não sei o quê, tudo isso Yeah. vai ter autenticação via acreditant, mas tirando isso, eh, cara, não precisa de

**Aurelio Saraiva:** Tá legal.

  
  

### **00:21:09**

  

**Aurelio Saraiva:** Ah.

**Renato Zannon:** configuração.

**Aurelio Saraiva:** Vai ser ótimo isso. Show. O o workflow compartilhado, cara, tá, a galera tá usando já, já tem um pouco mais de 10 repositórios né e e flui fluiu bem assim, a configuração ficou fácil de de habilitar e e não só isso,

**Renato Zannon:** Угуm.

**Aurelio Saraiva:** né? Eh, eu consigo definir a rol sets para bloquear as etapas obrigatórias do CA e a nível de org e não a nível de repositório. Então, como tá todo mundo no meu repositório,

**Renato Zannon:** Угу.

**Aurelio Saraiva:** eu garanto que todo mundo eh que nenhum projeto tá deixando de eh tá aprovando PR sem passar teste,

**Renato Zannon:** Boa.

**Aurelio Saraiva:** né?

**Renato Zannon:** Isso é muito

**Aurelio Saraiva:** E aí dá para E é e aí dá para padronizar muito mais coisas ali,

**Renato Zannon:** bom.

**Aurelio Saraiva:** né? Em termos de estrutura, tá? por padrão, tá? Todo mundo já mandando para para stage e para preview, né? Eh, mesmo que o preview ainda tá lá,

**Renato Zannon:** Uhum.

  
  

### **00:22:05**

  

**Aurelio Saraiva:** ainda depende do do gate, né, do de aprovação, né, do environment, né, e ele eh já cria, já deixa tudo tudo disponível lá pro pros usuários. Até que tem algumas pessoas até perguntaram como é que eu uso o ambiente de preview que eu não consigo usar aqui a ficação

**Renato Zannon:** Justo, né? A gente a gente resolve isso muito em breve.

**Aurelio Saraiva:** já.

**Renato Zannon:** Eh, cara, tem uma alternativa que eu até esqueci de comentar, mas eh eu eu descartei até porque eu acho que dá mais trabalho a cada projeto individualmente. Tem um modo do authentication spring que ao invés de contar com a o que vem no header, né, o o secret context, ele v ele bate na pay do authentication para validar o token.

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** Isso é uma property que você consegue habilitar, chama direct validation.

**Aurelio Saraiva:** Ah, tá.

**Renato Zannon:** Então, uma coisa que eu já, eu não lembro qual projeto, mas uma coisa que eu já tinha feito no passado era,

**Aurelio Saraiva:** Lembre

**Renato Zannon:** especificamente por ambiente de preview, colocar uma variável de ambiente no Creditas, que aí eu liberava o direct validation só pro ambiente preview e mantinha e estável nos outros. Funciona, só que eu acho que dá mais trabalho de ajustar cada projeto, então acho que é só um plano B, caso a gente encontre algum blocker indo pro Ingrid.

  
  

### **00:23:30**

  

**Aurelio Saraiva:** tá legal. Não, tranquilo. Eu acho que vale por enquanto vale a pena para ele esperar ali. Acho que senão a gente é um processo agora de mudança de workflow e aí pedir para mudança de de preview também. Fora que vários projetos já vão ter que cadastrar o template do credit do preview que a maioria dos

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** projetos não tem. E o workflow defino como obrigatório.

**Renato Zannon:** Ah, você tá usando um manifesto diferente para preview.

**Aurelio Saraiva:** É,

**Renato Zannon:** É isso.

**Aurelio Saraiva:** por padrão a gente todos os projetos já tem, né? M. Eh, quando nasce um template do do Ctin ali, já nasce com um manifesto diferente, né? Principalmente porque eh o worker normalmente eh nem sempre vale a pena mandar pro preview. E o outro é quadro de réplicas que às vezes o ambiente de de este tem pouco mais de duas réplicas, mas de um ambiente preview só precisa de uma, né?

**Renato Zannon:** Вот.

**Aurelio Saraiva:** E aí e aí tem as configurações diferentes lá, cara. Mas assim, padrão são os três ambientes comitado no repositório,

**Renato Zannon:** Uhum.

  
  

### **00:24:32**

  

**Renato Zannon:** Boa. É, isso na verdade deixa um pouco mais fácil aquilo que eu tava essa ideia que eu tava comentando,

**Aurelio Saraiva:** tá?

**Renato Zannon:** tá? Porque se a gente inserta essa variável de ambiente no preview e lá no application a gente usa ela, eh, dá para liberar o direct validation, caso alguém queira muito usar o ambiente preview até a gente

**Aurelio Saraiva:** Mum.

**Renato Zannon:** ajustar.

**Aurelio Saraiva:** Sì. É o o template do Cotlin, o ambiente de preview dele já seta essa variável de preview já.

**Renato Zannon:** Então,

**Aurelio Saraiva:** A regição não tá usando, mas tá lá para só para só para identificar

**Renato Zannon:** cara,

**Aurelio Saraiva:** ela.

**Renato Zannon:** ah, isso é, eu nem tava ligado que a gente tava setando,

**Aurelio Saraiva:** É,

**Renato Zannon:** tava com coisa

**Aurelio Saraiva:** mas foi faz uns meses, faz uns meses só que a gente tá fazendo isso.

**Renato Zannon:** diferente.

**Aurelio Saraiva:** Então são poucos os projetos que tão só os novos.

**Renato Zannon:** Uhum. Só que enforcou recentemente,

**Aurelio Saraiva:** E não tem surgido muita aplicação.

**Renato Zannon:** né? Que bom,

**Aurelio Saraiva:** É.

**Renato Zannon:** né?

  
  

### **00:25:27**

  

**Aurelio Saraiva:** processo de bloqueio tá chateando as

**Renato Zannon:** Eh, eh,

**Aurelio Saraiva:** pessoas.

**Renato Zannon:** então está funcionando como deveria. Pô, beleza, mano. Eh, do meu lado, acho que adiantou,

**Aurelio Saraiva:** Fechou?

**Renato Zannon:** adiantei no ponto mais lateral ali, mas que vai ajudar na hora de levar depois.

**Aurelio Saraiva:** Tá bom. Eh, cara, um outra coisa, se você tiver muito aim de ler, tá? Eh, tem uma DR lá que era sobre organização de um ecossistema, tá?

**Renato Zannon:** M.

**Aurelio Saraiva:** Onde eu tô eh trazendo ali uma algumas metadatados para colocar no catálogo info, tá? A organização de de alguns domínios principais e sistemas em si, tá? tudo no mesmo padrão do do backstage, né? Eh, a ideia é que a gente comece a enforçar também eh todas as aplicações a estar dentro de algum de algum contexto, né?

**Renato Zannon:** Tá,

**Aurelio Saraiva:** Muito bem delimitado,

**Renato Zannon:** entendi. Tá, isso, isso, isso é bom.

**Aurelio Saraiva:** tá?

**Renato Zannon:** Isso ajuda na discussão do permissionamento também, pré-organização das permissões. Eh, e aí a gente poderia usar isso também como input lá para organização de eventos até. Eu gosto,

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** gosto da ideia.

**Aurelio Saraiva:** É, então aí eu tenho uma proposta ali de inicial de domínios, né, domínios e sistemas, né? E aí, se tiver sobrando tempo aí,

**Renato Zannon:** Ah, sim,

**Aurelio Saraiva:** quiser dar uma lida.

**Renato Zannon:** sim. Logo antes, no último dia de sa férias, certeza que vai dar tempo.

**Aurelio Saraiva:** Pode dar certo. Então,

**Renato Zannon:** Boa,

**Aurelio Saraiva:** fechou. Então, vou lá. Deixa horário medir aí para vocês, né?

**Renato Zannon:** boa. Valeu, galera. Até mais.

**Aurelio Saraiva:** Ciao.

  
  

### **A transcrição foi encerrada após 00:27:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
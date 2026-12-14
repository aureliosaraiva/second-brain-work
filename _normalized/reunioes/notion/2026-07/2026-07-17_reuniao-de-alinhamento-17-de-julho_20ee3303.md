---
title: Reunião de Alinhamento - 17 de julho ‣
date: 2026-07-17
datetime_madrid: "2026-07-17 18:02"
datetime_brt: "2026-07-17 13:02"
source: notion-meeting-notes
notion_page_id: 3a0ed3be185b802d9debed7120ee3303
notion_url: "https://app.notion.com/p/3a0ed3be185b802d9debed7120ee3303"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [GitHub & AppSec, InfoSec, Arquitetura]
people: []
has_summary: true
has_transcript: true
transcript_words: 3248
raw: _raw/reunioes/2026-07-17_reuniao-de-alinhamento-17-de-julho/notion-20ee3303.md
raw_id: reu-2026-07-17-reuniao-de-alinhamento-17-de-julho
---

# Reunião de Alinhamento - 17 de julho ‣

## Resumo

### Tarefas
- [ ] Fazer review do repositório de Workflow compartilhado
- [ ] Lançar release do Workflow compartilhado e fazer wiring no Workflow de Kotlin
- [ ] Fazer double check sobre mecanismo de staging e subir teste na Action
- [ ] Mergear documentação sobre repositório template no Developer Hub
- [ ] Enviar comunicado sobre bloqueio de criação direta de repositório (sexta-feira que vem)
- [ ] Explorar GitHub Enterprise Hub para configurações centralizadas
- [ ] Criar script no GitHub Manage para sincronizar tier da aplicação do catálogo com custom property do GitHub
- [ ] Explorar Safe Settings com custom plugins para substituir GitHub Manager
- [ ] Trocar ideia com William de AppSec sobre feature de autofix do SemGrep
- [ ] Soltar JWT 2.0 em staging hoje
- [ ] Olhar configurações de Ingress interno após volta das férias (semana seguinte)
- [ ] Revisar DR sobre organização de large-system com metadatas no catálogo
### Progresso
**Workflow Compartilhado**
- Testes finalizados com mudança de abordagem bem-sucedida
- Workflow garantirá compliance automática com novo fluxo de deploy para todos que aderirem
- Assumir role configurado para funcionar apenas via workflow compartilhado, reaproveitando role existente
- Galera já está usando o workflow compartilhado, configuração ficou fácil de habilitar
- Ruleset definido a nível de org garante que nenhum projeto aprova PR sem passar testes
- Por padrão, todos já estão mandando para stage e preview
**GitHub Enterprise Hub**
- Permite configurar SSL diretamente em todas as orgs automaticamente
- Tem configurações não disponíveis diretamente na org
- Possibilita limitar nomenclatura de branch e padrão de commits de forma centralizada
- Centraliza visualização de configurações de múltiplas orgs
**Automação de Vulnerabilidades**
- Agent/bot em desenvolvimento para automatizar resolução de vulnerabilidades
- Scheduler do GitHub bate no Dependabot, pega vulnerabilidades críticas e cria issues analisando código
- Agente entra no workflow de refinamento, executa, roda testes e abre PR dentro dos padrões
- Possibilidade de usar Datadog workflows para abrir issues no GitHub automaticamente a partir de erros em logs
**JWT 2.0**
- Release beta feita ontem com mudanças importantes
- Por padrão, apenas Internal Client terá acesso ao tráfego
- Qualquer path que precise de acesso não-Internal Client precisa declarar User Types explicitamente
- Flag skip authorization para requests anônimos
- Flag rejection of requests foi removida por ser legado confuso
- Mapeamento de tráfego em produção (feito por Edu e Rafa) foi transposto para staging
- Deploy em staging planejado para hoje não deve mudar nada
**Ingress Interno**
- Com JWT 2.0 resolvido, fica mais fácil trabalhar no Ingress interno
- Pode assumir que o que passa pelo Ingress é internal client
- Necessário permitir opt-out do plugin para aplicações de data science e painéis administrativos
**Ambientes Preview**
- Template de Kotlin e manifest do preview já aceitam variável de ambiente para Direct Validation
- Possibilidade de usar Direct Validation (Authentication Spring) especificamente para preview
**Custom Properties e Tiers**
- Sincronização de tier da aplicação do catálogo com custom property do GitHub permitirá criar regras de ruleset diferentes por tier
- Exemplo: Tier 0 obrigatório ter 2 aprovações, Tier 3 com critérios mais flexíveis
**Organização de Large-System**
- DR em andamento sobre organização de large-system com metadatas no catálogo
- Proposta de domínios principais e sistemas no padrão do Backstage
- Ideia é enforçar todas aplicações a estarem dentro de algum contexto
### Bloqueios
- Dependabot não vê todas as vulnerabilidades, pode ser necessário avaliar SemGrep como alternativa
- Preferência por não integrar com Jira para manter tudo no GitHub Issues e evitar complexidade
- Preocupação com enforcement de padrões via Enterprise Hub em cenários de M&A (ex: Gorilla Ventures em modo YOLO)
- Edge cases e migrações de serviços legados podem complicar rollout de mudanças
- Maioria dos projetos não tem template do manifest de preview ainda
- Dúvida sobre necessidade de mexer no source code do Safe Settings vs usar plugins

## Transcrição

E aí? E aí? E aí? Beleza? Ficou ótimo, hein?
Pô, e esse picolézinho aí, cara? Ah, apagou. Está uma gelada por dentro.
Quantos graus hoje na Espanha?
Cara, temperatura média é 53 graus Temperatura na rua, 40 Sensação térmica, 50 Você tá maluco, cara Pô, já não vai atrasar porque ele tá comendo e eu vim falar a mesma coisa, tipo, eu vou comer agora também. A única coisa que eu tinha de update pra compartilhar...
É que hoje vai pra review o repo do Workflow compartilhado, eu tava terminando uns testes, tive que mudar um pouco a abordagem, mas deu bom E aí eu já ia lançar a release dele e fazer o wiring dele no Workflow de Kotlin que você subiu E aí, automaticamente, todo mundo que estiver aderindo àquele workflow já vai estar compliant com o novo fluxo de deploy.
depositórios, né? Pode. Então, assim, coloca ali e já fecha dez depositórios.
É, porque, assim, essencialmente eu consegui garantir que o assumir role de uma role só rola via uso daquele workflow compartilhado E aí, ao invés de criar uma nova row, eu vou reaproveitar a row que já existe. Vai dar menos trabalho pra fazer rollout. Mas daí a gente define uma data de corte pra, porra, a partir de quando o trust relationship dela vai mudar.
para só confiar naquele Workflow. Aí fica 10 de 10. Ah, legal. Massa.
por exemplo né ok tipo a branche prod e eu dou um channel master sim porque assim nada impede de eu criar por exemplo a brande
configurar o workflow dela pra ir pro... pra Prod. Não com certeza. Tem uma bridge, tem uma bridge que não é protegida. Só tem uma bridge de stage pra Prod, nada impede. Saquei. Cara, eu não tenho certeza. Agora, agora só logou um triplex na minha cabeça. Porque a gente tem casos assim, tá?
A internet teve casos assim.
Cara, é quase certeza que não vai funcionar, tá? Porque é o mesmo mecanismo de staging, mas eu vou fazer um double check E aí eu subo uma table test lá na Action com o cenário que eu simulei. Tá bom. Não, tá tranquilo.
total é que aí eu acabo eu acabo pegando outros frameworks também mas mas boa e aí cara próximo hands então é praticamente monopolisado né porque Porra, com tanto de mudança no ciclo de desenvolvimento que tá rolando com isso.
Sobre criação de Repo, tem uma doc que eu vi que o Edu acabou de aprovar, eu consigo mergear, mergei? sobre repositório template e aí no developer hub eu ia fazer um merge de como é que você cria um novo template porque a galera de GML vai vir correndo aqui
Porra, meus neurônios e essas paradas, então, enfim. Esse eu ainda não mergei, deixa eu ver. Esse eu ainda não tenho review. Se você quiser revisar, inclusive, manda um link aqui. mas é basicamente um... como é que você cria e publica um novo template e aí, tendo isso... Boa. Tendo isso, eu vou...
Eu vou... pô, então deixa um joinha lá, cara. É... tendo isso, eu mando o comunicado. Tipo, ó, a gente... Agora tem esse método, sei lá, sexta-feira que vem, a criação de rap direto vai ser bloqueada.
Pera, tava aí... É o que? Kitchen Hub Enterprise
E não só isso, cara. Dá pra configurar o SSL diretamente por lá em todas as orbs automaticamente, cara. Não tem que ficar configurando manualmente em cada uma.
Cara, tem um monte de coisa lá. Acho que tem que dar uma explorada um pouquinho mais, né? Vai simplificar bastante a gestão de algumas coisas, tá? Boa. E tem configuração lá que não tá disponível na org diretamente. Você só consegue configurar por lá.
Cara, confesso que faz um tempo que eu não olho. Como eu não tenho uma enterprise privada, porque é caro, me limito a olhar para funcionalidades que estão disponíveis na org, mas você tem um bom ponto. Você tem acesso, né? Tenho, tenho. Porque assim, cara, dá pra limitar... Nomeclatura de branch...
depois tá travando a branch, né? Cara, dá pra determinar como que os comítios têm que ter, ou seja, todos os comítios têm que ter o padrão do comítio especificado e dizer que bloqueia isso aí de geral. Eu ia colocar isso nas orgs, porque, sei lá, talvez fosse invasivo pensando em M&A, tipo, depois que a gente coloca debaixo do guarda-chuva da Enterprise.
automaticamente enforçar padrão de e-mail no commit, por exemplo, cara, sei lá, o Andy Bank não vai ter um e-mail arroba acreditas para poder comitar. isso aumenta o... isso aumenta o... enfim, acho que ao mesmo tempo cria situações tipo Gorilla Ventures que estava fazendo deploy até hoje em modo YOLO, né, então...
Não, sim, mas a questão é que dentro da...
ao invés de você ter que abrir 4 orbs ao mesmo tempo, você tem um único local que você vê as configurações de todas as orbs, então você consegue, olha, esse é o padrão para fintech, esse é o padrão para acredito, você não consegue centralizar, sabe? Cara, boa, eu vou dar uma explorada, tudo bem que a carga cognitiva de rolloutar isso, manter isso atualizado no Crossorg cai, com o Save Settings.
Mas eu vou dar uma conferida, eu vi que inclusive a restrição de criação de brands acabou criando por lá, então...
cripulado. E o que eu ia falar mais, cara, é...
Eu vou colocar mais um script lá no GitHub Manage para pegar todos os repositórios que são ativos. E eu vou criar uma custom property no GitHub, e eu vou sincronizar o tier da aplicação do catálogo. com a custom property do GridHab tá? vantagem disso é... eu vou liberar você pra mostrar
é criar regras de roleset diferente para aplicações com tiro diferente hoje nossas roles são tudo padronizadas é a mesma pra todo mundo, só que se eu quiser abusar e forçar a dizer, ó, Tier 0 é obrigatório ter 2 de vil, eu não consigo fazer isso sem afetar todo mundo. Ou Tier 3, eu queria liberar, por exemplo, que não precisasse de...
tantos critérios para fazer merge, sabe? Cara, eu acho que seria mais fácil você fazer... não mais fácil, vai dar mais trabalho mas seria mais efetivo você fazer isso via safe settings Tem um esquema de custom plugin pra você trazer a sua própria lógica, como, por exemplo, olhar pro catálogo de info da branch default.
e defini-lo como Custom Property Ah, ele tem esse recurso aí? Tem, dá pra você estender ele
de configuração da própria org. Além de ler o webhook, tem o lance de, no esquema de cron dele, de agendamento, você pode adicionar plugins adicionais e aí ele não vai estar reagindo a evento mas ele vai estar aplicando o plugin Ah, mas é a mesma coisa que eu faço no Guia de Arranjo do Mundo
vou dar uma explorada, então, de como é que eu criei esses plugins eu mato o GitHub Manager e levo todas essas padronizações que ele não faz para lá Eu não sabia que ele fazia isso, não tinha explorado isso. É, dá pra fazer e, cara, é bem poderoso, então... Só, eu tô na dúvida de...
Eu acho que a gente não vai ter que mexer no source code Porque como eu não fiz fork, eu só fiz Pra um da imagem final que eles disponibilizam É... Não, é tão confirmativo...
Olha, o meu bote lá tá abrindo um monte de perrengue.
Pois é cara, tá falando com a galera do time de procurar porque tem uns use case que a gente vai querer colocar lá dentro
E eu testei bastante com o Python, o Python funcionou bem, agora eu tô indo pra Kotlin.
Boa! Cara, ele tá gerando de backlog legal, da hora ali, assim...
Pô, cara, pra gente vai ser mega útil. Essencialmente, pra automatizar... Pra automatizar... Eu nem lembro o que... Era algum rolê de BRE, mas... Bom, esqueci.
E aí, femoral? E aí?
abrir os PRs ou abrir ishos, só que são meio ruins ainda de rodar nas aplicações, né? E aí tem... tem um scheduler do GitHub, que ele bate no dpndabot, pega as principais vulnerabilidades críticas e correções. fazer e ele cria ele a partir dos que ele cria novas iscas já analisando o código já propondo o processo e aí ele entra no workflow do agente
Aí a gente começa a fazer o refinamento para resolver, ele vai executar, vai rodar os testes, vai abrir o PR, tudo dentro dos padrões.
É disso daí, acho que vale trocar uma ideia lá com o William de AppSec, porque tem uma feature lá do SingRap que a gente tá testando que é o autofix deles que é. Enfim, é meio que a mesma proposta, só que não vai ser tão dentro do que a gente já está acostumado quanto o que você está montando, ou talvez experimentando, Aurélio. Só que é só a fonte da vulnerabilidade que pode ser legal a gente talvez usar o sem-grep em vez do próprio dependabot.
Dependabot ele não vê tudo... Eu vou lá comigo. Vá lá, vá lá, moçada.
Eu não sabia que ele não tinha almoçado, senão a gente ia agendar, sei lá. Eu mandei mensagem pra ele, olha, eu não consegui almoçar ainda, vou comer. É, avisa lá, por favor. Aí, beleza, veio, avisou, só que ele mesmo não comeu. Pô, podia ter falado, já era 2, sem almoço, podia ter reagendado.
É, mas deixa eu te mostrar uma parada rapidão que tem relação com isso aqui Ah, legal. Mas o DP da bot já era o mais fácil, né? Justo, porque tá na play do Github, né? É, e eu tava...
o datadog do próprio GitHub Action, a parte de log, é tentar trazer, por exemplo, agrupamento dos principais erros que estão rolando no log. E a partir dos principais erros ele abre issues, que entra no processo de refinamento e proposta de resolução já, automaticamente. Isso dá pra fazer pelo próprio Datadog, tem os workflows dentro da dele.
que você consegue abrir ish no github, no limite dá até pra jogar pro Gira, mas acho que pra... Gira sozinho? Sim. Isso, se ele abrir uma ish no github... no repositório, né?
E se ele conseguir atribuir uma leiga específica lá, né? É claro, a leiga dá pra configurar, né? Aí o próprio agente já vai... já vai entrar no processo de refinamento, de como resolver aquele processo ali. Isso é foda. É, o... Gira eu tenho certeza. Github Issues eu imagino que sim, mas nunca testei. Gira eu tenho certeza.
É até mais fácil, né? GitHumming, eu imagino, mas eu não consigo. Eu prefiro não integrar nada com gira. Deixar tudo no GitHumming ali por enquanto. É, ainda mais com esse nível de coisa, né? Não estou falando de user-storing e nada do tipo. É, vou aumentar muito a cumplicidade e...
Para cadastrar o MT. Exato. Mas boa, deixa eu te mostrar uma parada rapidão. Depois eu... Sobre o crédito da JWT.
2.0 2.0 É Pois é, pois é, pois é Fiz release ontem da beta Mas tem algumas mudanças, talvez o resumo tá aqui. Primeiro, esse aqui, você vai gostar.
A gente vai liberar o tráfico por liberado interno ao cliente por padrão? É, por padrão, só interno ao cliente acesso. Tá, legal. Porque isso facilita também pro ingresso interno, né? Exatamente. Exatamente. Porque aí... Eu me peguei pensando, cara, pro ingresso interno, como que a gente vai fazer pra permitir configuração de user type, não, não vai.
porque vai ser só Internal Client e acabou, então isso simplifica bastante. Outra coisa, qualquer PATH que precise de acesso não Internal Client precisa colocar um User Types. Então é decorrência do anterior, né? Mas se uma aplicação aceita tráfego que não seja de internal client, vai estar na configuração explicitamente.
Thank you, Star. Se tem algum PES que aceita request anônimo, ele vai estar explícito? também, usando essa nova flag skip authorization.
E aí você não pode combinar isso com mais de uma coisa ao mesmo tempo, né? Tipo, outra setting, que era um negócio que... Dava pra bugar forte antes, e aquele flag rejection of requests caiu, porque aquilo ali era legado e tava só mais confundindo do que ajudando.
É, resumo é isso, são mudanças pequenas, mas o GIF é grande.
de consultante, tá? Eu acho que faz sentido não deixar explícito para todo mundo, tá? A gente deveria...
A Philips talvez não, mas assim, o de consulta deveria ter um grupo de, um grupo do G-Suite arrelado, sabe, não vinculado a todo mundo. porque a gente coloca um content e esse cara simplesmente libera pra todo mundo aí de repente o endpoint está sendo usado lá no workflow xpto de alguém
que não deveria estar sendo usada ou que é escrita no ediput de persa.
Sim. É, eu concordo. Eu só não puxei isso agora porque acho que aumentava o escopo mais ainda e também porque... Eu já quero levar esse negócio do Google Groups para permissões, de vez. Que aí vai simplificar. Mas, tirando isso, eu concordo com o Racional e também aquele ponto de mistura de usertypes diferentes.
É outra coisa que eu tentei encaixar agora e falei, cara, isso aqui eu vou complicar ainda mais essa release até o sucesso logo Essa aí a gente resolve no Congue depois ali em termos de organização
Com o lince, né? Em último caso a gente pode acabar tendo algum cenário, algum edge case, e aí tá bloqueado. É, e tem edge case, tem migração de serviço legado, enfim, tudo isso é complexo.
Mas enfim, aí eu quero soltar isso em staging, hoje, a princípio soltando isso aqui não muda nada porque eu me aproveitei lá do trampo. Que você, o Edu e o Rafa já fizeram de mapeamento do tráfego em produção Aí eu só transpus pra staging, porque em staging tava tudo liberado ainda E só fiz essa troca mais mecânica aí das flags, que saía mais tranquilo
Então não é pra mudar nada.
Sim, no Congue. No Congue e Gay, Caio. Sim. No English, você tem que clicar aqui, quando consegue.
Cara, voltando das férias eu olho isso, eu vou ficar semana que vem fora, aí na outra eu consigo olhar isso, com mais calma que eu precisava soltar isso quanto antes, mas... Isso tendo sido resolvido, fica bem mais fácil olhar para o Ingress diretamente Porque aqui, eu posso assumir que o que passa pelo Ingress é interno client e acabou
não tem... a única coisa que eu vou ter que permitir é algum tipo de opt-out do plugin porque tem, sei lá, aplicação de data science, sei lá, painel administrativo, não sei o que Tudo isso não vai ter autenticação via credito de AT&T, mas tirando isso, cara, não precisa de configuração.
O Workflow compartilhado, a galera tá usando já.
E fluiu bem, a configuração ficou fácil de habilitar, e não é só isso, né? Eu consigo definir a ruleset pra bloquear as etapas obrigatórias do CI a nível de org, e não a nível de repositório. Então, com o controle do meu repositório, eu garanto que todo mundo...
que nenhum projeto tá deixando de... tá aprovando PR sem passar teste. Boa. Isso é muito bom. E aí dá pra padronizar muito mais coisas ali, né? em termos de estrutura, por padrão tá todo mundo já mandando pra stage e pra preview mesmo que o preview ainda tá lá, ainda depende do gate, né, de aprovação
do environs, e ele já cria e já deixa tudo disponível lá para os usuários. Até que tem algumas pessoas que perguntam, como é que eu uso o ambiente de preview que eu não consigo usar aqui? autenticação. Justo, a gente resolve isso muito em breve. Cara, tem uma alternativa, que eu até esqueci de comentar, mas...
Eu descartei até porque eu acho que dá mais trabalho a cada projeto individualmente. Tem um modo do Authentication Spring que ao invés de contar com a... que vem no header, o Secret Context, ele bate na API da Authentication para validar o token. Isso é uma property que você consegue habilitar, chama Direct Validation.
Então, uma coisa que eu já fiz, eu não lembro qual projeto, mas uma coisa que eu já tinha feito no passado Era, especificamente por ambiente de preview Colocar uma variável de ambiente, Nucleo de Dicas, que aí eu liberava o Direct Validation só para o Ambiente Preview E mantinha estável nos outros Funciona, só que eu acho que dá mais trabalho de ajustar cada projeto
Acho que é só um plano B caso a gente encontre algum blocker indo para o inglês. Tá, legal.
de preview também. Fora que vários projetos já vão ter que cadastrar o template do playdata do preview, que a maioria dos projetos não tem. E o workflow eu defino como obrigatório. Ah, você está usando um manifesto diferente para preview? É, o padrão é o que todos os projetos já tem, né? Quando nasce um template do...
do Kotlin ali, já nasce com um manifesto diferente, principalmente porque o worker normalmente nem sempre vale a pena mandar para o preview, e o outro é o coordinado de réplicas, que às vezes o object de stage tem um pouco mais de duas réplicas, mas o object preview só precisa de uma.
E aí tem as configurações diferentes lá, cara, mas, assim, no padrão são principalmente comitadas num repositório, tá? Bom.
É, isso na verdade deixa um pouco mais fácil aquilo que eu tava comentando, porque se a gente inserta essa variável de ambiente no preview e lá no application.yaml a gente... usa ela, dá pra liberar o Direct Validation, caso alguém queira muito usar o Ambient Preview até a gente ajustar.
O template do Kotlin e o Object Preview dele já aceptam essa variável de preview já.
A gestão não está usando, está lá só para identificá-la. Ah, eu nem estava ligado que a gente estava acertando... É, mas faz uns meses, faz uns meses só que a gente tá fazendo isso, então são poucos os projetos que estão, só os novos Só quem focou recentemente, né?
Que boner.
Então está funcionando como deveria.
Beleza, mano. Do meu lado, acho que adiantei meu ponto mais lateral ali, mas que vai ajudar na hora de jogar Splinters depois. Tá bom. Cara, outra coisa, se você tiver muito afim de ler, tá?
é ter uma DR lá que era sobre organização de larga-sistema onde eu tô trazendo ali uma algumas metadatas para colocar no catálogo info, organização de alguns domínios principais e sistemas em si. tudo no mesmo parâmetro do backstage. A ideia é que a gente comece a enforçar também todas as aplicações a estarem dentro de algum contexto.
Tá, entendi. Isso é bom. Isso ajuda na discussão do permissionamento, por organização das permissões. E aí a gente poderia usar isso também como input lá para organização de eventos até, eu gosto, gosto da ideia. É, então, aí eu tenho uma proposta ali de iniciar o de domínio, acho que...
E aí, se tiver sobrando tempo aí, quiser dar uma lida? Ah, sim, sim. Logo antes, no último dia de sede de férias, certamente. Vai dar certo então. Boa. Fechou então. Vamos lá, deixa a hora do mid aí pra vocês. Boa. Valeu galera, até mais. Tchau.

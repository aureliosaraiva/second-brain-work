Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42bed3be185b8149afb9dd0582b29e04 as of 2026-12-03T12:36:44.776Z:
<page url="https://app.notion.com/p/42bed3be185b8149afb9dd0582b29e04" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Aurelio / Eduardo <b><date start=\"2026-12-03\" start-time=\"09:00\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-12-03T12:30:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-03T12:00:00.000Z","url":"https://app.notion.com/p/42bed3be185b8149afb9dd0582b29e04"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/42bed3be185b8149afb9dd0582b29e04">
Aurelio / Eduardo <b><date start="2026-12-03" start-time="09:00" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Mandar mensagem para Ronaldo e Gabi sobre realocação dos devs de Home para Auto Equity (ou Seguros, se possível) [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8039b267dad081c090c1][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80b4b2b4f0c093144d0b]
- [ ] Mandar mensagem para Elis sobre a realocação [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80b4b2b4f0c093144d0b]
- [ ] Cobrar que as aplicações que não subiram corretamente tenham dois tipos de alertas configurados no Datadog: presença exagerada de erros e ausência de logs/requests [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80609946c33f36ed9d5b][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8019b36bcce8f4d9f012]
- [ ] Fazer exercício de headcount versus demandas até sexta-feira [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8042a529e668260e8e83]
- [ ] Fechar agenda técnica pedida por Ricardo até semana que vem [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b801e8e02f7696923c1d5]
- [ ] Tentar fazer brainstorm com os princípios (principles) sobre o que precisa evoluir na plataforma — Nalu já estava escrevendo contribuições [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80b09bdbd7124e8f5059][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8047bcf6c2010fc66dae]

### Progresso

<b>Incidentes de segurança</b>

- A empresa está sofrendo ataques recorrentes; o atacante não parece ser amador — usou quase 100 IPs diferentes, possivelmente via botnet [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b806ba7cee634f1a227a9][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b803cae57d5b200d9e92f]
- O vetor principal é o GraphQL exposto sem controle de autorização adequado, equivalente a uma SQL aberta no banco de dados [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b804caa3fcde27c95faa8][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80708debdc3cf3c05598]
- Discussão sobre migrar de GraphQL para REST: não resolve o problema de segurança, mas traz mais previsibilidade sobre o que foi exposto [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8020a4bac00c2be461d6][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80688231d0505fe4ac8f]
- Sugestão de API Gateway (ex: Kong) como camada intermediária de controle de acesso [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80fc8cedfc4a250692f5][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b803695b9cc6893bcbc96]
- Os serviços já têm autenticação por padrão via templates, mas o controle de autorização dentro da aplicação ainda depende de cada time implementar [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8074abc3e20ce1cb6bc5][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80f09c73edfc1e52fa9c]
- Trabalho em andamento: nova arquitetura nos templates para forçar os times a pensar em autorização [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80869811f045b9461933]

<b>Zelador (agente de PRs automatizado)</b>

- Foram mergeados 1.200 PRs; rollback necessário em apenas 3 casos [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8082992ad7da3c1802a4]
- Incidente em Documents: PR do Zelador corrigindo criptografia foi mergeado sem a variável de ambiente necessária no ambiente de produção — o Zelador não tem acesso para fazer escrita no Vault/PlayDigital [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80e287f7fb20905fe178][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b808ab619ef8bb15c99c7][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80038a30f33a3f6b8860]
- O processo automatizado de revisão (QI) também não pegou o problema [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80b1a2b2f77b7c17aa14]
- Aguardando liberação de "Type Safe" para ajudar na classificação de risco dos PRs [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80cf9f4aff400da84f46]
- Provavelmente na virada do ano o Zelador passará a trabalhar de forma totalmente autônoma (\~200 PRs/dia), sem revisão humana — o processo de monitoramento e rollback precisa estar sólido [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80379322c289c2ef4795][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80aba6bbe5afd3106007]

<b>Exemplo de prompt injection acidental</b>

- Aurelio relatou um caso onde um agente leu uma DR interna dizendo que grupos de GitHub fora do catálogo deveriam ser removidos, e removeu o acesso de todos — não foi malicioso, mas evidencia o risco [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b801f84baf3d6b85771bf][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80379468c54c23534370][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b808e8a5ed047128338c5]

<b>Realocação de times</b>

- Devs que estavam em Home serão movidos para Auto Equity (Orchestration e Portal de Operações / Customer Journey Tools) [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b805f8576ebb6c4386d1a][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b801986e1c92b74f7b513]
- Filipe L. já está 50% dedicado a Autos [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b802b8862e32cfa6d2706]
- Terceira pessoa do time está segurando um incidente em Catalão (Rome), será mantida lá por ora [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b805abd84d3f6f5a51d07]
- Possibilidade futura: mover alguém para IA de Seguros, que está sem ninguém [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80fab880d4e673190503]

<b>Agenda técnica de plataforma</b>

- Único item técnico claro e executável sem discovery de produto: <b>unificação das fontes de dados</b>, que traz ganho significativo de governança [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80d1b367e4b7ec035696][^https://app.notion.com/p/42bed3be185b8149afb9dd0582b29e04#42bed3be185b80d1b367e4b7ec035696]
- Outros itens discutidos (normalização de endereços/ID de imóvel, CAUTE, Astrid, renda familiar) são projetos de longa duração que exigem times dedicados por vários quarters [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8001aa10cb4f8bdbb29c][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80f08dfbc688a52197c1][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80b08f2de0301f601d6c]
- Estratégia acordada: enquanto não há clareza de negócio, fazer sprints "bite-sized" em itens com consumo imediato; pausar agenda técnica assim que clareza de produto chegar [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80af86f6c26cbabd65ff][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b806c821df791d96b6a99]

### Bloqueios

- <b>Zelador não consegue configurar segredos no Vault/ambiente de produção</b> — a correção de criptografia ficou incompleta porque faltou a variável de ambiente que só pode ser adicionada por humanos com acesso ao cluster [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b808ab619ef8bb15c99c7][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80038a30f33a3f6b8860]
- <b>Falta de monitoramento configurado pelos times</b> — o Datadog recebe os dados, mas os alertas precisam ser criados por cada time; a ausência desses alertas fez com que o incidente de Documents só fosse descoberto no dia seguinte [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80a286c5f40530577387][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8006af4fc6b4c74e5950]
- <b>Falta de clareza sobre priorização técnica</b> — há muitos itens mapeados, mas sem solução clara e sem alinhamento com produto; times seriam alocados em coisas que ainda precisam de discovery [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80c48f99f8af115eb0b1][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80109253f20e3fc4649e][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80d9b43ece6696a50685]
- <b>Comunicação de realocações</b> — na movimentação anterior, o time foi comunicado antes das lideranças (Oli, Gabi), gerando atrito; o cuidado agora é comunicar as lideranças primeiro [^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b8039b267dad081c090c1][^https://app.notion.com/p/42bed3be185b807b8595deed8a4a0391#42bed3be185b80adaeaad9a48306583a]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Bom dia.
</line>

<line speaker="B">
E aí, Marta, tudo bom?
</line>

<line speaker="C">
É, cadê, cadê...
</line>

<line speaker="C">
Enxadado é uma minhoca, como dizem por aqui.
</line>

<line speaker="B">
Ah, não me alcançou, né?
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="B">
Aqui é para a família inteira, né?
</line>

<line speaker="C">
Nossa, cara, eu...
</line>

<line speaker="C">
Eu estava... Eu quase atrasei aqui por conta da... Eu estava lendo aqui os resumos do...
</line>

<line speaker="C">
da...
</line>

<line speaker="C">
das movimentações dessa madrugada.
</line>

<line speaker="C">
Eu até estava falando para... quem foi ontem? Ah, para o Ronaldo.
</line>

<line speaker="C">
E ele sabia do que eu estava falando que ele assistiu também, que tinha a refilmagem de uma série que Putz, eu era fanático no começo dos anos 2000, foi Battlestar Galactica.
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
O enredo é o seguinte, eles criam robôs os robôs se revoltam porque são tratados como escravos e aí eles fazem lá um armistício e os robôs vão povoar um outro planeta lá que é distante, não sei o que.
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="C">
E eles ficam anos sem ouvir falar nada dos robôs.
</line>

<line speaker="C">
Aí de repente eles voltam e...
</line>

<line speaker="C">
Começa a detonar tudo, né? Explodem o planeta deles, eles pegam as naves que sobraram, vão pro espaço e os robôs atrás tentando destruir todo mundo.
</line>

<line speaker="C">
Aí o primeiro episódio chama 33 e 1 terço.
</line>

<line speaker="C">
É... eu... Assim, a cada 33 minutos e um terço, os robôs aparecem e começam a atacar os caras. Daí eles...
</line>

<line speaker="C">
saltam pelo espaço para uma coordenada desconhecida E depois de 33 e um terço minutos, exatamente, a frota dos robôs chega e vai...
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="C">
Aí começa a atacar os caras de novo. A gente tá vivendo esse momento. A cada 33 minutos e um terço, um robô vem e ataca a gente.
</line>

<line speaker="B">
E vai diminuir.
</line>

<line speaker="B">
Pode vir o tempo aí.
</line>

<line speaker="C">
Na série...
</line>

<line speaker="C">
Eles descobrem que uma das naves está com um dispositivo, uma...
</line>

<line speaker="C">
Beacon é um...
</line>

<line speaker="C">
manda um sinal lá e aí eles conseguem traçar a posição e ir atrás. Por isso que eles têm essa... E eles são precisos no 33 e 1 terço porque é um processo...
</line>

<line speaker="C">
determinístico ali para eles traçarem para onde eles foram e ir atrás, e eles são máquinas, né?
</line>

<line speaker="C">
Então, é exatamente o que ele fez. Então, eles destroem esse dispositivo e para de acontecer. Agora, esse dispositivo a gente não tem aqui. Aí é só mesmo...
</line>

<line speaker="C">
É o que eu estava falando nesse papo com o Ronaldo.
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="C">
O...
</line>

<line speaker="C">
A gente sabe que a gente sempre negligencia o segurança.
</line>

<line speaker="C">
A gente nunca deu a importância correta para a segurança porque o risco mapeado era baixo.
</line>

<line speaker="C">
Então, a gente sempre foi meio que relapso com coisas como essa do Minuto, como é que tem um negócio, um elemento de infraestrutura, um RabbitMQ com senha padrão exposto para a internet.
</line>

<line speaker="C">
No ambiente de staging.
</line>

<line speaker="C">
Isso é muito garoteada, como diziam no Rio de Janeiro.
</line>

<line speaker="C">
Então assim...
</line>

<line speaker="C">
É o tipo de coisa que, num ambiente mais estruturado em relação ao processo de segurança, etc., não deveria acontecer. Mas tem que lembrar que ele foi construído naquele esquema de startup, que, assim, a segurança em qualquer startup que está tentando ganhar dinheiro É...
</line>

<line speaker="B">
E aí, galera.
</line>

<line speaker="C">
Pecado.
</line>

<line speaker="B">
Minuto de negligência.
</line>

<line speaker="B">
Minuto de grilho.
</line>

<line speaker="A">
Não, é a negligência desde o início do desenvolvimento da piloto.
</line>

<line speaker="B">
Ok, quando a gente comprou a M&A, a epidemia da empresa, a gente já tinha levantado todos os problemas de segurança.
</line>

<line speaker="B">
Todos, todos, todos, no ar não vai dar-se, no ar não vai dar-se.
</line>

<line speaker="A">
Já é?
</line>

<line speaker="A">
Então assim, então...
</line>

<line speaker="A">
Então, eu não diria que foi negligência, foi escolha.
</line>

<line speaker="B">
Então, aí está, a escolha acaba sendo negligência.
</line>

<line speaker="C">
Foi negligente, foi uma escolha negligente.
</line>

<line speaker="C">
Mas foi consciente, falando assim, não, a gente tem isso daqui, vamos comprar mesmo assim.
</line>

<line speaker="B">
Sim, sim, sim, sim, com certeza.
</line>

<line speaker="C">
e não vamos pôr uma força tarefa para fechar esses negócios uma vez que eles estão dentro. Eu lembro que quando eu cheguei, É.
</line>

<line speaker="B">
Pelo contrário, a gente reduziu o time praticamente no começo ainda.
</line>

<line speaker="C">
Pelo que eu me lembro, logo que eu cheguei aqui, a gente tinha uma...
</line>

<line speaker="C">
O isolamento entre os ambientes da Minuto e da... Tanto que as primeiras tentativas de fazer alguma coisa com o Crossel esbarravam no isolamento entre os dois ambientes.
</line>

<line speaker="C">
Tipo, assumimos que aquilo lá é um queijo suíço, vamos proteger a nossa rede interna da rede interna deles.
</line>

<line speaker="C">
E não vamos resolver os buracos do queijo suíço.
</line>

<line speaker="C">
Mas, enfim...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
O efeito positivo desse momento que a gente está vivendo é que todo mundo vai ter que dar um up de dois, três degraus em segurança. O efeito negativo é que até isso acontecer, a gente vai viver um inferno.
</line>

<line speaker="B">
Não, mas você deve ver o inferno e...
</line>

<line speaker="B">
Mas assim, a gente tem mais problema de segurança na credit, tá?
</line>

<line speaker="A">
E aí Ele deve ter contratado uma botinete.
</line>

<line speaker="B">
E assim, a pessoa que atacou dessa vez aí, provavelmente...
</line>

<line speaker="B">
Ele não é um amador.
</line>

<line speaker="B">
Tipo, ele não é um amador. O cara chegou ao ponto de ter quase 100 IP e ficar roteando ataque através de 100 IP diferente. Até.
</line>

<line speaker="B">
Tipo, é hiper-exencial, ou seja, tecnicamente, possivelmente ele invadiu outras máquinas e está fazendo invasão através de outras máquinas em si. Né?
</line>

<line speaker="B">
É, uma botnet, mas ele pode ter invadido outras máquinas, sabe? É aí que está, gerenciar.
</line>

<line speaker="B">
para atacar através de outra.
</line>

<line speaker="A">
É uma rede de práxis Sim?
</line>

<line speaker="B">
Então, assim, o pessoal não parece ser um amador.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
E assim...
</line>

<line speaker="B">
E o mesmo modelo de problema de segurança que ele encontrou aqui, existe em várias outras aplicações. Ele não precisa explorar coisa diferente, ele só precisa Êêêê...
</line>

<line speaker="B">
Tem tempo.
</line>

<line speaker="C">
É.
</line>

<line speaker="B">
Não é o seu gato, né?
</line>

<line speaker="C">
Eu lembro que a gente tinha falado bastante sobre o...
</line>

<line speaker="C">
Sobre os nossos BFFs lá atrás, você tinha comentado comigo que a gente tem problemas É.
</line>

<line speaker="B">
Grafica é algo que é realmente...
</line>

<line speaker="B">
Um parto aí, sabe? Cara, antes da IA, eu já tinha feito uma análise do GraphQL E eu tinha feito uma DR proibindo o GraphQL novos serviços, né? Porque todos eles tinham falha de segurança. Todos.
</line>

<line speaker="B">
E as principais falhas de segurança que o cara está explorando aqui, não só esse, mas o outro cara também, né? Isso se não for o mesmo cara, né?
</line>

<line speaker="B">
Cara, o problema dele é graficar.
</line>

<line speaker="C">
Não.
</line>

<line speaker="B">
Todos.
</line>

<line speaker="C">
Pois é. Ele é inerente.
</line>

<line speaker="C">
Gente, não vou dizer inseguro, mas a filosofia dele é muito propensa a abrir esse tipo de problema, porque...
</line>

<line speaker="C">
Imagina só, você tem todas as suas APIs internas expostas por uma camada que permite de fora escolher o que você quer acessar delas.
</line>

<line speaker="C">
De certa forma é isso, você faz queries para dentro, ele monta ali e te dá um JSON com exatamente aquilo que você quer.
</line>

<line speaker="C">
Se uma coisa desse tipo não for muito bem segmentada e...
</line>

<line speaker="C">
E com autorização, óbvio que vira um queijo suíço. Você bota...
</line>

<line speaker="B">
Sim, não, é assim, o problema não é o GraphQL, o problema é a falta nossa de governança sobre os dados, sabe?
</line>

<line speaker="C">
Está fazendo gráfico e aula?
</line>

<line speaker="B">
Porque meio que a gente vai ali e coloca o data só, coloca todos os dados de peça, o application, o asset, bababá, bababá, Aí, não gerenciei, não tive permissão, e aí a pessoa pode fazer a query que ela quiser no GraphQL, E é como se estivesse fazendo uma SQL aberta no banco de dados, né? Seria o tipo de controle, né? Dá pra gerenciar isso? Cara, dá pra gerenciar.
</line>

<line speaker="B">
Mas a gente não tem expertise, as nossas pessoas, as nossas devs não estão olhando para esse ponto, nesse nível de segurança, sabe? Então...
</line>

<line speaker="B">
É melhor que eu tire o GraphQL e trabalhe com uma API REST, né?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Vai resolver o problema? Não, não vai resolver. Também vai ter falha de segurança. Só que, pelo menos eu sei que o endpoint retorna só o nome CPF, a pessoa só tem acesso ao nome CPF. E não consegue fazer uma query buscando um asterisco tudo que tem na banco de dados.
</line>

<line speaker="B">
Primeiro, eu consigo ter previsibilidade do que foi vazado.
</line>

<line speaker="C">
A gente tem uma certa rigidez de esquema, mas o ganho disso é justamente...
</line>

<line speaker="C">
você saber precisamente o que está sendo exposto. Eu concordo. Acho que, assim, no mínimo...
</line>

<line speaker="C">
Se você usar o pattern de você ter um... Se você não quer ter que ficar fazendo toda a camada de segurança nas APIs, etc., no mínimo um pattern de ter o Kong ou um API Gateway que seja...
</line>

<line speaker="C">
no meio do caminho ali garantindo a segurança e a configuração de acesso às APIs corretas para cada credencial de cliente, enfim...
</line>

<line speaker="C">
Pelo menos isso, né? Ter ali uma camada onde você pode...
</line>

<line speaker="C">
conferia o acesso O que...
</line>

<line speaker="C">
Eu entendo também que ficar implementando camada de autenticação em todo, entre aspas, microserviços que a gente coloca no ar, Também é...
</line>

<line speaker="C">
Sei lá, talvez também soa overkill às vezes, mas se você tiver uma camada bem gerenciada na frente, eu acho que já resolve.
</line>

<line speaker="B">
Mas todo nosso serviço já tem hoje autenticação por padrão, isso ganha automaticamente nossos templates.
</line>

<line speaker="C">
É?
</line>

<line speaker="B">
nossos templates, bibliotecas, então tem uma série de estruturas, o que a gente não controla.
</line>

<line speaker="B">
é o que está dentro da aplicação e aí é o que depende de cada time gerenciar, ou seja, Ah, o maçã só pode consultar a lista de pessoas.
</line>

<line speaker="B">
Mas ele não consegue fazer o update em dados de pessoa.
</line>

<line speaker="B">
Ou seja, eu não tenho uma camada na frente que consiga padronizar isso.
</line>

<line speaker="C">
Sim.
</line>

<line speaker="C">
Deu.
</line>

<line speaker="B">
Isso depende do time implementar. E é nesse problema que a gente está tendo agora.
</line>

<line speaker="B">
É o que eu dependo do time pensar na aplicação.
</line>

<line speaker="A">
E esse...
</line>

<line speaker="B">
E aí o que a gente está tentando bolar agora é uma arquitetura dentro dos templates, que meio que force a galera a pensar um pouco mais sobre isso.
</line>

<line speaker="C">
E esse é o problema dos agentes também, né?
</line>

<line speaker="C">
Tem todo mundo que consegue fazer alguma coisa com o que chama prompt injection lá, Eu exploro esse tipo de...
</line>

<line speaker="C">
Tem mais coisas que as APIs que estão expostas para a gente oferecem do que os prompts padrão dele acessam.
</line>

<line speaker="B">
Sim, com certeza, cara.
</line>

<line speaker="B">
Eu mesmo já fui vítima de prompt ejection de mim mesmo.
</line>

<line speaker="A">
Como assim?
</line>

<line speaker="B">
Hã?
</line>

<line speaker="A">
Como assim?
</line>

<line speaker="B">
Hum...
</line>

<line speaker="B">
Foi quando ele...
</line>

<line speaker="B">
Eu acho que foi no...
</line>

<line speaker="B">
No império de setembro, eu acho.
</line>

<line speaker="B">
Não, de outubro.
</line>

<line speaker="B">
Eu estava fazendo trabalho de reorganização de times no GitHub e catálogo de estrutura de tribos e squads.
</line>

<line speaker="B">
E tinha uma instrução ali, não uma instrução, mas tinha um negócio na DR que falava que qualquer grupo de...
</line>

<line speaker="B">
de GitHub que não estava mapeado no catálogo ia ser removido.
</line>

<line speaker="B">
né Ou seja, a gente ia sempre sincronizar em qualquer conta que fosse criada por fora, ia ser desfeito.
</line>

<line speaker="B">
Ou o Escriptor que...
</line>

<line speaker="B">
O agente leu isso aí, entendeu? Olha, tem um monte de coisa aqui que não está no catálogo. Eu vou lá e remover.
</line>

<line speaker="B">
Ele usou a minha chave de API e conseguiu e removeu o acesso de todo mundo do GitHub.
</line>

<line speaker="A">
Ah, eu lembro que você tinha comentado que você tinha feito isso.
</line>

<line speaker="B">
Então, isso foi um prompt injecto.
</line>

<line speaker="C">
Todo o lembrei.
</line>

<line speaker="B">
Não foi um prompt injecto malicioso. Foi algo que estava planejado dentro de uma DR como instrução de como deveria ser o comportamento.
</line>

<line speaker="B">
E aí eu leio esse negócio e tenho ideia do que eu vou fazer.
</line>

<line speaker="B">
Olha que louco, entendeu? Não é nem um prompt malicioso. Imagina um prompt malicioso.
</line>

<line speaker="C">
Não, pois é.
</line>

<line speaker="C">
E falando em self-inflected damage...
</line>

<line speaker="C">
Tira no pé. Uou!
</line>

<line speaker="C">
Perguntinha, eu fiquei meio invocado com o pessoal lá de documents por conta do incidente que tinha acontecido lá, porque tinha um pull request que tinha ido, faltando uma variável do ambiente de produção lá e o negócio quebrou.
</line>

<line speaker="C">
E aí eles estavam surpresos também, parece... Como é que foi isso? Parece que foi o zelador e a nossa...
</line>

<line speaker="B">
Oi, Zé Lado.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="B">
Foi o velador aí.
</line>

<line speaker="B">
A gente teve...
</line>

<line speaker="B">
Acho que teve uns dois casos similares por isso aí.
</line>

<line speaker="B">
Ele abre um PR corrigindo a criptografia.
</line>

<line speaker="B">
Porque várias aplicações estão usando o modelo de criptografia com chave padrão da biblioteca. E não estão nem definindo qual é o modelo de criptografia na variável de ambiente.
</line>

<line speaker="A">
Errei.
</line>

<line speaker="B">
E aí o zelador corrige né Esse processo, só que a...
</line>

<line speaker="B">
O segredo, né?
</line>

<line speaker="B">
O segredo deveria estar no creditor, uma variável de ambiente. É.
</line>

<line speaker="B">
O acusador não tem acesso ao PlayDigital para fazer escrita. Ele teria que ter acesso ao cluster.
</line>

<line speaker="B">
E aí No PEC tá lá, tá olhando.
</line>

<line speaker="B">
A gente foi mergulhado e Sem essa chave. Aí eu cheguei para a opção e não tem chave de criptografia, quebrava a aplicação. A falha de segurança era legítima, mas a...
</line>

<line speaker="B">
A falta do...
</line>

<line speaker="B">
De alguns casos ali para...
</line>

<line speaker="C">
A configuração ficou incompleta para a solução.
</line>

<line speaker="B">
Sim, e assim, não tem como o zelador resolver esse ponto nesse momento.
</line>

<line speaker="C">
Então, mas teve alguém que revisou isso aí, subiu?
</line>

<line speaker="B">
Ele não tem essa capacidade.
</line>

<line speaker="C">
Parece que a revisão também foi automática pelo nosso...
</line>

<line speaker="B">
Sim, o QI também não pegou, e nem o meu processo.
</line>

<line speaker="C">
É...
</line>

<line speaker="B">
Eu tenho aqui uns 100 e poucos pairs por dia do zelador.
</line>

<line speaker="B">
Eu revi a sua ordem, Ricardo? Não é foda, é?
</line>

<line speaker="B">
O rol do processo automatizado, ele olha a validação, o que aprovou, passou todos os testes, ele faz mais um double check, ele faz uma análise de classificação de risco daquele PR e mesmo assim ele vai lá e aprova. E aí ele aprova e foi mexer.
</line>

<line speaker="A">
É, porque...
</line>

<line speaker="A">
Mas eu entendo que, assim, o...
</line>

<line speaker="C">
Para ele.
</line>

<line speaker="C">
validar isso, ele teria que ter conhecimento do setup do ambiente de produção e entender que aquela variável estaria faltando.
</line>

<line speaker="C">
Incluir isso tanto na análise de risco ou no próprio pull request ali para...
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
como Já é.
</line>

<line speaker="B">
Eu estou esperando o...
</line>

<line speaker="B">
A liberação do Type Safe, né?
</line>

<line speaker="B">
do Deixei?
</line>

<line speaker="B">
Chefe, te amo, é isso aí.
</line>

<line speaker="B">
É, não sei como a galera tá filmando isso.
</line>

<line speaker="A">
Em inglês deve ser Jeff, né?
</line>

<line speaker="B">
Cada um chama de um objeto aí.
</line>

<line speaker="B">
Enxerga, eu acho.
</line>

<line speaker="A">
Mas enfim...
</line>

<line speaker="B">
Para ajudar no processo de classificação de risco.
</line>

<line speaker="B">
Para a gente tentar pegar esses pontos aí.
</line>

<line speaker="B">
Mas assim, a gente teve...
</line>

<line speaker="B">
Olha, a gente emergiu o 1200 PR, até mandei um relatório ali agora no Prato Tech, depois se você quiser ver o comitê.
</line>

<line speaker="A">
É...
</line>

<line speaker="B">
Cara, tem 1200 PR que foram mergeados E a gente precisou fazer rollback de três pés.
</line>

<line speaker="A">
Esse incluindo.
</line>

<line speaker="B">
Esse incluindo, a gente causou também um outro incidente na Loan Application, mas isso foi lá em...
</line>

<line speaker="B">
Falei em agosto, né?
</line>

<line speaker="B">
onde ele fez uma otimização contra SQL Injection na Loan Application, só que o Bunk Data Loan Application não estava otimizado e aí ficou lento.
</line>

<line speaker="B">
Tipo...
</line>

<line speaker="A">
Faltou um índice em algum lugar?
</line>

<line speaker="B">
E aí...
</line>

<line speaker="B">
Hã?
</line>

<line speaker="A">
Faltou um índice em algum lugar?
</line>

<line speaker="B">
Faltou o índice em algum lugar ali, né?
</line>

<line speaker="B">
E aí ele também derrubou a aplicação. E teve um outro caso também...
</line>

<line speaker="A">
Eu tô vendo aqui, tá no...
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Tem o FunWorks também que eu não lembro agora exatamente qual foi a aplicação, não lembro agora, mas a gente teve três casos.
</line>

<line speaker="B">
A taxa certa é que está boa, tá?
</line>

<line speaker="A">
É de 1.200 para 3, né?
</line>

<line speaker="B">
Eu quero primeiro me desligar.
</line>

<line speaker="B">
Hã?
</line>

<line speaker="C">
Tchau.
</line>

<line speaker="C">
O ruim é que esse de documents ali aconteceu no final da tarde, a gente só foi ver mesmo no...
</line>

<line speaker="C">
Outro dia.
</line>

<line speaker="C">
O timing que pegou ali, se tivesse acontecido de manhã, a gente teria revertido, né? Teria...
</line>

<line speaker="C">
Ninguém nem teria percebido o problema.
</line>

<line speaker="B">
Vamos ver.
</line>

<line speaker="B">
É, ou...
</line>

<line speaker="B">
O ponto aí é que...
</line>

<line speaker="B">
Tipo, teve falha do zelador e desse ponto aí, né? Do fluxo, né?
</line>

<line speaker="B">
Mas...
</line>

<line speaker="B">
Isso reforça o quanto eu tiro no meu monitor também, a aplicação.
</line>

<line speaker="A">
Pois é.
</line>

<line speaker="B">
Precisou negócio descobrir que...
</line>

<line speaker="B">
Descobri que estava com problema para o saber que existe um problema.
</line>

<line speaker="A">
Pois é, eu...
</line>

<line speaker="B">
E a aplicação estava lá, gerando erro, né?
</line>

<line speaker="A">
Eu também...
</line>

<line speaker="C">
Eu estava cobrando o...
</line>

<line speaker="C">
O Ronaldo e o Henrique disseram de, assim, ter alguma... Toda vez que a gente tem um problema, a gente tem que ter uma ação...
</line>

<line speaker="C">
É que...
</line>

<line speaker="C">
Agora também o...
</line>

<line speaker="C">
O Henrique acabou indo olhar para coisas desses incidentes de segurança que estavam acontecendo, né? Que teve lá.
</line>

<line speaker="C">
Mas eu vou continuar cobrando ali para a gente colocar algum guardrail extra ali, alguma verificação. Afinal de contas, a gente tem o Datadog lá gravando isso tudo. Deveria ter algum alerta por conta da...
</line>

<line speaker="C">
De erros surgindo nos logs depois...
</line>

<line speaker="C">
Ou falta de logs, se a aplicação não subiu, por exemplo.
</line>

<line speaker="B">
Não é falta de log, é falta do time criar monitoramento.
</line>

<line speaker="A">
Não, então, eu estou dizendo...
</line>

<line speaker="C">
Então, exato, mas eu digo falta de logs, ou tinha erro nos logs, ou alguma aplicação que não subiu deixou de fazer logs.
</line>

<line speaker="B">
Tipo, o Datalog recebe os dados, mas o time tem que configurar os monitoramentos.
</line>

<line speaker="C">
Essas duas coisas têm que ser monitoradas.
</line>

<line speaker="C">
tipo, uma presença exagerada de erros ou uma ausência de logs normais acontecendo, então Tchau.
</line>

<line speaker="B">
Isso, e ambos dá para fazer no Datalog, dá para fazer, a ausência de request, Outras transações nesse período geram alerta também.
</line>

<line speaker="C">
Então eu vou...
</line>

<line speaker="C">
Eu vou cobrar que essas aplicações que não subiram tenham esses dois tipos de alertas deles configurados.
</line>

<line speaker="B">
E aí é assim o time precisa começar a olhar mas os monitoramento tem assim cara a gente vai expandir o uso do zelador que ela fez mais né E...
</line>

<line speaker="B">
E assim, tem que ter controle, por enquanto A gente está fazendo um certo acompanhamento de algumas coisas ainda, né? Mas assim, cara... Muito provavelmente na virada do ano ali, o zelador está trabalhando sozinho.
</line>

<line speaker="A">
É...
</line>

<line speaker="B">
Ele vai trabalhar sozinho, não tem como, porque a gente está falando que é 200 pés por dia.
</line>

<line speaker="B">
Até lá, amigos.
</line>

<line speaker="B">
Humanamente é possível alguém ir lá e revisar aí. Então a gente precisa só confiar no...
</line>

<line speaker="B">
no processo e garantir que o nosso processo de monitoramento e rollback funcione.
</line>

<line speaker="A">
Sim.
</line>

<line speaker="B">
Um problema para ajudar o time a se conscientizar mais.
</line>

<line speaker="A">
Bom, então...
</line>

<line speaker="B">
Hum!
</line>

<line speaker="C">
É.
</line>

<line speaker="C">
E aí, sobre...
</line>

<line speaker="C">
Tem duas coisas aqui que o Ricardo estava puxando ali. Uma, eu já... Deixa eu mandar uma mensagem para o...
</line>

<line speaker="C">
Ronaldo...
</line>

<line speaker="C">
E para mandar para o Ronaldo e para a Gabi também, porque eu já falei para o...
</line>

<line speaker="C">
É isso aí.
</line>

<line speaker="C">
Deixa eu... Para não esquecer e para ela poder ver assim que ela se logar aqui.
</line>

<line speaker="C">
Ontem o...
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
pediu para a gente alocar os devs que estavam em Mas...
</line>

<line speaker="C">
Aqui, de novo.
</line>

<line speaker="C">
...
</line>

<line speaker="C">
Dentro de...
</line>

<line speaker="C">
Autoequity.
</line>

<line speaker="C">
Ou seguro, se for possível.
</line>

<line speaker="C">
Eu pedi para o Ronaldo falar com a...
</line>

<line speaker="C">
Olha e já fazer esses movimentos.
</line>

<line speaker="C">
Só para não ser pego de surpresa que da outra vez...
</line>

<line speaker="C">
Teve um certo desconforto ali que acho que eu...
</line>

<line speaker="C">
O Ronaldo acabou, por conta do timing das coisas, como as coisas aconteceram, falando com o time antes de falar com a Oli e eu também esqueci de falar com a Gabi.
</line>

<line speaker="C">
dessa primeira realocação ali, primeiro vamos parar, vamos rever.
</line>

<line speaker="C">
E aí deu um certo atrito. Eu tava esquecendo de mandar uma mensagem pra Elis aqui. Vou mandar um quanto antes.
</line>

<line speaker="B">
Ah, olha, não sabia que a gente tinha parado o home action ainda.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Então, o Ricardo falou num dia, a gente foi fazer o movimento, tipo, ele falou na quinta-feira antes do feriado.
</line>

<line speaker="C">
Eu pedi pro Ronaldo, falei: "Olha, Ronaldo, vai acontecer tal coisa e tal coisa, a gente conversa segunda-feira, se alinha e...
</line>

<line speaker="C">
E aí por alguma razão, eu acho que chegou ao time lá, por conta das conversas que eles estavam tendo ali, Antes da Oli ficar sabendo, a Gabi também não tinha falado com ela.
</line>

<line speaker="C">
ou o Ronaldo falou com a Oli, com o time junto da Oli, e a Oli ficou surpresa, e a Gabi... Sabe, rolou uma dessas, né? Então eu estou evitando esse tipo de...
</line>

<line speaker="C">
de...
</line>

<line speaker="C">
Telefone sem fio, quebrado aqui, hein?
</line>

<line speaker="C">
Mas...
</line>

<line speaker="C">
Enfim, isso é uma coisa, a gente fazer esse planejamento. Eu concordo com você, eu fiquei um pouco inseguro da gente fazer alguma coisa, uma proposta de evolução de plataforma sem ter um consumo imediato.
</line>

<line speaker="B">
Não, tem que ter o consumo imediato.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
A gente não tem... A gente tem um monte de coisa, que é puramente técnica.
</line>

<line speaker="B">
Sabe...
</line>

<line speaker="B">
Mas assim, isso é uma coisa que não vai agregar muita coisa para o negócio, vai resolver algumas coisas para a gente, mas assim, tudo que é realmente importante depende de descobrir, não é engenharia sozinha, não pode engenharia, simplesmente fazer o negócio. Então, e precisa ter um encaixe em algum momento. É.
</line>

<line speaker="C">
É, mas algumas coisas, Eu acho que daria...
</line>

<line speaker="C">
A gente, óbvio, fazia junto de produto e tal, mas...
</line>

<line speaker="C">
Estava conversando com o Ronaldo que a gente, por exemplo, não tem uma normalização de endereço, para a gente poder ter, de repente, uma...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
O reconhecimento, pelo menos, me parece que no legado não tem...
</line>

<line speaker="C">
para a gente poder criar uma identificação única dos imóveis.
</line>

<line speaker="C">
Para você ter ali um...
</line>

<line speaker="C">
Como é que a gente cria um ID do imóvel apesar dele não sair mudando de endereço toda hora?
</line>

<line speaker="C">
A maneira como a gente recebe esses endereços de diferentes fontes É bem diferente em termos de estruturação, uns vêm lá com...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
só com o CEP, porque ele está na cidade de São Paulo. Aliás, esse é um problema que a gente está tendo em AutoECD também.
</line>

<line speaker="C">
Às vezes a gente recebe...
</line>

<line speaker="B">
Esse app é genérico de bloqueamento, que não foi ainda...
</line>

<line speaker="B">
Definitivamente.
</line>

<line speaker="C">
Não, às vezes a gente recebe, sei lá, o...
</line>

<line speaker="C">
Endereço do proponente.
</line>

<line speaker="C">
sem o número, sem complementos, só o nome da rua. Eu falo: "Pô, isso tem cara de ser algum parceiro de B2B".
</line>

<line speaker="C">
Isso tem cara de ser algum parceiro que no sistema dele bota o CEP e o negócio preenche só com a rua.
</line>

<line speaker="C">
E vem sim os complementos aqui. Aí a gente estava discutindo que isso tem uma quebra na nossa conversão, Porque a gente hoje, quer dizer, não é uma quebra, mas a gente acaba forçando esses casos a irem para uma intervenção manual de operador.
</line>

<line speaker="C">
Muitas vezes o cliente poderia até ser isento da verificação de residência, mas aí por conta da gente não ter os dados completos, a gente acaba forçando um operador a entrar em contato com o cliente, preencher os dados, para aí sim ter uma validação.
</line>

<line speaker="C">
E muitos desses casos poderiam ser dispensados de validação de residência. Então, a gente estava discutindo alternativas para a gente fazer isso, para a gente tentar melhorar essa jornada, né? Porque quanto mais isenção, mais conversão para a gente, né?
</line>

<line speaker="C">
Então essa coisa do endereço para um imóvel é uma assinatura, a identidade dele é, sei lá, rua...
</line>

<line speaker="C">
Complemento, CEP, enfim. Só que a gente...
</line>

<line speaker="C">
Se a gente quiser ter alguma coisa mais perene, ter uma identificação mais clara e definitiva ao longo do tempo de um imóvel, a gente vai precisar lidar com isso. Acho que a gente não tem ainda nem os campos, pelo que o Ronaldo estava falando em asset, e nenhum processo de validação desses campos. Então, tem coisa que a gente poderia começar a preparar que a gente sabe que o homem vai precisar.
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="C">
É isso que eu estava até então, até ontem, falando para eles se levantarem para a gente seguir com aquela ideia do Forcano de preparar os elementos para a home.
</line>

<line speaker="C">
Então, assim, não tem tanta necessidade de um discovery completo de produto para esse tipo de coisa. Óbvio que a gente faria gente deles, mas...
</line>

<line speaker="B">
E aí E aí E aí E aí E aí Ah, sim, com certeza.
</line>

<line speaker="C">
Era o que eu estava propondo para a gente começar...
</line>

<line speaker="C">
Sabe, dentro desse princípio de... Independente do caminho que o produto vai ter, a gente vai ter que resolver isso.
</line>

<line speaker="B">
Tem algumas coisas assim que a gente pode fazer, sabe? Tem várias, né?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
A gente não tem tudo 100%. Eu tenho um mapeamento de várias coisas que a gente precisa fazer, mas...
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Eu não sei, assim, é que...
</line>

<line speaker="B">
Ainda me parece que o time gastaria bastante tempo pensando em como a gente unificaria isso aí, sabe? A gente não tem solução ainda.
</line>

<line speaker="B">
Sabiê!
</line>

<line speaker="B">
Precisa de uma solução um pouco mais clara ainda e isso para mim é o que está É...
</line>

<line speaker="B">
Me deixando bastante apreensivo, tá?
</line>

<line speaker="B">
O que a gente prioriza, né?
</line>

<line speaker="B">
A gente tem itens que são por amigo técnico, ou isso daí, para poder ser feito, mas a verdade é que a gente também não sabe nem como fazer.
</line>

<line speaker="B">
Quem que vai fazer o descobre isso aí e vai mapear? Não é um negócio que vai fazer em dois, três dias.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
Então, me preocupa esse ponto aí, né?
</line>

<line speaker="B">
Mas assim, eu não sei exatamente o que a gente vai priorizar nesse time. Eu preferia que eles focassem em terminal que já tivesse do que fazer coisas que a gente precisa de discovery para fazer.
</line>

<line speaker="B">
São coisas que não são claras, acredito, do que fazer coisas tão puramente técnicas.
</line>

<line speaker="A">
De qualquer forma...
</line>

<line speaker="B">
É, não sei, mas eu estou preocupado com isso.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Qual que é a situação agora?
</line>

<line speaker="C">
Com esse... O que eu falei para o Ronaldo, de movimentar, ele vai provavelmente movimentar um para a orchestration e outro para o portal de operações.
</line>

<line speaker="C">
Pra atuar ali no...
</line>

<line speaker="C">
Em Customer Journey Tools...
</line>

<line speaker="C">
E aí a terceira pessoa...
</line>

<line speaker="C">
É o Filipe L, que já estava meio a meio lá de volta, os 50% dele em autos exclusivamente.
</line>

<line speaker="C">
E a terceira pessoa do time, ela não tinha vindo ainda.
</line>

<line speaker="C">
Ela estava lá em...
</line>

<line speaker="C">
em até L.O. e ajudando com alguma coisa era da escala 5x2 lá que acho que já foi concluída.
</line>

<line speaker="C">
A gente está tendo lá um incêndio em Catalió agora, então eu vou manter ela lá um tempo para resolver esse problema que surgiu lá em Rome.
</line>

<line speaker="C">
E depois, uma possibilidade que eu estava pensando era a gente fazer umas movimentações e levar alguém para a parte de IA de seguros, que ficou sem ninguém.
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="C">
Então eu tenho caminhos ali No primeiro momento, então, a decisão vai ser que eles vão focar em alto, essas duas pessoas que estavam em home.
</line>

<line speaker="C">
E aí a gente pode ir discutindo isso em paralelo, essa agenda que o...
</line>

<line speaker="C">
que o Ricardo estava pedindo para a gente fechar até semana que vem.
</line>

<line speaker="C">
E agora, assim, Até sexta-feira tem um exercício ali de headcount versus demandas que eu tenho que fazer.
</line>

<line speaker="C">
E aí essas coisas de segurança que estão tomando um pouco mais do tempo.
</line>

<line speaker="C">
Tentava fazer mais um brainstorming dessa... Acho que a Nalu está escrevendo aqui alguma...
</line>

<line speaker="C">
algumas coisas que ela pensou também. Vamos tentar fazer pelo menos um brainstorm com os principles ali do que a gente precisa evoluir Se quiser puxar.
</line>

<line speaker="B">
E aí E aí E aí E aí É...
</line>

<line speaker="B">
Vamos ver, né? Vamos ver se a gente faz algum brainstorm ali, mas... É isso, bom, tá? Eu ainda tô bastante preocupado do que que...
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
O que a gente faz? A gente não tem nada tão imediato para alguém sair fazendo. A única coisa mais clara que a gente tem é a parte de unificação das fontes de dados, de dados que você conspirou. Porque esse é um programa técnico que a gente não precisa alinhar com ninguém. Né?
</line>

<line speaker="A">
Bom, então vamos, o que a gente tiver...
</line>

<line speaker="B">
Esse é o único que a gente tem aí claro que a gente realmente pode seguir e vai trazer um ganho absurdo para a gente em termos de governança.
</line>

<line speaker="C">
O que a gente tiver clareza, enquanto a gente não tem uma clareza de negócio, vamos tentar fazer uns sprints para, se não resolver, pelo menos melhorar.
</line>

<line speaker="B">
É isso.
</line>

<line speaker="C">
Porque é aquilo, assim que chegar a clareza de negócio, a gente para toda e qualquer agenda exclusivamente tech. Então, a gente tem que fazer alguma coisa bite-sized.
</line>

<line speaker="A">
Cabe? É, precisa...
</line>

<line speaker="B">
E aí, esse é o ponto também, né? Tipo, o que a gente tem que fazer em termos de melhoria de negócio que o time consegue fazer e terminar? Porque, assim, por exemplo, a casa, Cara...
</line>

<line speaker="A">
Não, isso não dá, é um trabalho para um time o ano inteiro.
</line>

<line speaker="B">
A CAUTE, o negócio levaria dois quartos de espaço para resolver isso, acredita-se.
</line>

<line speaker="A">
Tá?
</line>

<line speaker="B">
A Astrid é um negócio interminável, para ser de um time dedicado com conhecimento que persista durante vários quarters.
</line>

<line speaker="B">
Então, é...
</line>

<line speaker="B">
Renda, até mesmo o que eu citei ali, renda familiar, cara, é um outro tipo de complexo que a gente precisa.
</line>

<line speaker="B">
Precisa de time dedicado. Cara, mas eu preciso ir pra outra.
</line>

<line speaker="A">
Eu também estou atrasado.
</line>

<line speaker="B">
Alô?
</line>

<line speaker="A">
Valeu.
</line>

<line speaker="A">
Tchau, tchau.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>
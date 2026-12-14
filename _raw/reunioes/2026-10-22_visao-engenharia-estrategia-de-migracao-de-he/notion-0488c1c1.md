Here is the result of "fetch" for the Page with URL https://app.notion.com/p/401ed3be185b811dbbbbeced0488c1c1 as of 2026-10-22T18:04:45.346Z:
<page url="https://app.notion.com/p/401ed3be185b811dbbbbeced0488c1c1">
<ancestor-path></ancestor-path>
<properties>
{"title":"\\[Visão engenharia\\] estrategia de migração de HE"}
</properties>
<content>
<p>
### Tarefas

- [ ] Ronaldo: definir as próximas etapas para colocar o homenfim em produção [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b592f4f32c60bc7897]
- [ ] Definir a data de produção das features pendentes do garantidor [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8078b66ee530831a845e]
- [ ] Remover o fallback para começar a enxergar as dores reais, independente de descobrir mais problemas na esteira [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8061a0f9dc3c4a2a3eb9]
- [ ] Focar em resolver a conversão após remover o fallback [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b800eb477f125d6bb6bdd]
- [ ] Times de Cataleó e Romy: assumir o fine-tuning de conversão e melhorias após a entrega da primeira etapa de proposta [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8075b8acfe484b9e92e4][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803e87f5e93a68a0d329][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80ae9cb4e671df05760f]
- [ ] Considerar desligar a documentação de renda e deixar a tarefa manual por enquanto, delegando para a operação resolver [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8037bb28c4f34e2d74c1]

### Progresso

<b>Decisão sobre a estratégia de migração</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80c2a55ff24ba1346e0e][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80819ac3eb7534e8e539]

- Definida a estratégia macro de migração da esteira de HE
- A primeira entrega inclui a etapa de proposta, sem mexer no leadform [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80899e9fdcddd578e7e4][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b808c8d1bdd84c2d51c28]
- Uma vez criada a proposta, o fluxo continua na esteira antiga inicialmente [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80c3b7e8ff50979cb9a1][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b807babc9f27eeaed06a0]
- Após a primeira entrega, começar a trabalhar com percentual de distribuição entre esteira antiga e nova [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b807da4d6d0173e2044fa][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b801db729f59c7f49b89e]
- Necessário avaliar o percentual de completude da esteira nova (70-80%) antes de começar a transportar leads [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b801db729f59c7f49b89e]

<b>Componentes que não serão tocados inicialmente</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803d9dd5fd838b589a47][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b68a1bfd3dade02ccb][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8061a263e0c509786dca][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8053bf9ef13a3f6276aa][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b805e86c7f15f3501576a]

- Minutador, contrato e Ox continuam iguais no final de ambas as esteiras
- Processos manuais mantidos: onboard manual, desembolso manual, geração de certificado manual
- Abordagem Big Bang será usada para construir ferramentas de back-office e tarefas assistidas [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b808a9434cd698be422e1]

<b>Adaptação do minutador</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80e18cbcfa4a905a3f54][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803ca19ae9c99c3359b0][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80fd9807fd748d6df207]

- Não haverá reescrita completa, apenas transporte da aplicação de desktop para web
- Minutador é Electron com JavaScript e HTML
- Ajustes necessários para rodar no portal de operações via proxy do backoffice
- Mínimo de alteração no contrato para reduzir complexidade

<b>Análise de comportamento da esteira</b> [^https://app.notion.com/p/401ed3be185b80d79699c780d6b75b44#401ed3be185b80ea8657c79cdf7ff88b][^https://app.notion.com/p/401ed3be185b80d79699c780d6b75b44#401ed3be185b80e3997dc12a30c0614c][^https://app.notion.com/p/401ed3be185b80d79699c780d6b75b44#401ed3be185b80599945d15da40175a0]

- Possível analisar comportamentos da esteira, alterações do orquestrador e gargalos apenas observando o histórico de fluxo de steps
- Lead time e alternâncias podem ser identificados entre lápides

### Bloqueios

<b>Sincronização de dados não será realizada</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b801eb9a7eb98857329f6][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8095aa8ac517a0dc2f67][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8014be89f60f5514479c]

- Decisão de não sincronizar dados entre esteira antiga e nova para evitar dependência permanente do analítico
- Sincronização criaria passivo gigante de sistemas conectados ao banco de dados legado
- Migração de dados da esteira antiga para nova é incompatível e não faz sentido [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80459f67dcc524c18d3e]
- Foco atual é fazer a nova esteira bem-feita; histórico será tratado posteriormente [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8014be89f60f5514479c]

<b>Limitações da migração vs. outras abordagens</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803d9dd5fd838b589a47]

- Diferente do produto Alto, não é possível mover leads com poucos recursos na esteira
- Não há como separar perfis ou fazer fallback granular

<b>Problemas de conversão</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80898187eaf5c26b5399]

- Perda de conversão pode estar relacionada a forçar autosserviço quando cliente e experiência não estão preparados
- Mudanças na experiência do cliente estão impactando métricas

<b>Questões técnicas pendentes</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b19766d0ef5d985776][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80fb9e7fe26c4436357d]

- Dexter está em versão antiga (7.1) e não é possível fazer upgrade
- Necessário identificar o que falta para remover o fallback completamente
</p>

<p>
### Tarefas

- [ ] Ronaldo: informar datas de produção para features pendentes (garantidor e outras) [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8078b66ee530831a845e]
- [ ] Remover fallback da esteira, independente de descobrir novos problemas [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8061a0f9dc3c4a2a3eb9]
- [ ] Avaliar percentual de completude necessário da nova esteira antes de começar a mover leads [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b801db729f59c7f49b89e]
- [ ] Times de Cataleó e Romy devem assumir fine-tuning de conversão após primeira entrega [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8075b8acfe484b9e92e4][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803e87f5e93a68a0d329]
- [ ] Realizar conversa com time de Home Equity sobre estágio atual e próximas etapas para produção [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b592f4f32c60bc7897]
- [ ] Considerar desligar documentação de renda e deixar como tarefa manual temporariamente [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8037bb28c4f34e2d74c1]

### Progresso

- <b>Estratégia macro de migração definida:</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80c2a55ff24ba1346e0e][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80819ac3eb7534e8e539]
  - Primeira fase: não tocar no leadform, migrar a partir do ponto onde há uma proposta/oferta [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80899e9fdcddd578e7e4][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b808c8d1bdd84c2d51c28]
  - Nova esteira funcionará inicialmente apenas para esteira antiga [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b5b05ceb6a45def53f]
  - Após primeira entrega, trabalhar com percentuais entre esteira antiga e nova [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b807da4d6d0173e2044fa]
  - Final de ambas esteiras mantém processos atuais: contrato, minutador e processos manuais (onboard, desembolso, certificado) [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8061a263e0c509786dca][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8053bf9ef13a3f6276aa]
- <b>Decisões sobre minutador:</b> [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b68a1bfd3dade02ccb][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80e18cbcfa4a905a3f54]
  - Não reescrever, apenas transportar do desktop para web no portal de operações [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80e18cbcfa4a905a3f54]
  - É Electron (JavaScript e HTML), requer adaptações mínimas para rodar na web [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803ca19ae9c99c3359b0]
  - Baixo esforço nessa frente enquanto time de Contract faz discovery [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b68a1bfd3dade02ccb]
- <b>Análise de comportamento da esteira:</b> possível analisar alterações do orquestrador através do histórico de fluxo de steps (tempo, gargalos) [^https://app.notion.com/p/401ed3be185b80d79699c780d6b75b44#401ed3be185b80e3997dc12a30c0614c][^https://app.notion.com/p/401ed3be185b80d79699c780d6b75b44#401ed3be185b80599945d15da40175a0]

### Bloqueios

- <b>Sincronização de dados rejeitada:</b> sincronizar dados mantém dependência de analítico e impede desligamento do legado, gerando passivo de sistemas conectados ao banco [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b801eb9a7eb98857329f6][^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b8095aa8ac517a0dc2f67]
- <b>Migração de dados incompatível:</b> dados da esteira antiga não podem ser migrados para a nova, estruturas são incompatíveis [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80459f67dcc524c18d3e]
- <b>Perda de conversão:</b> forçar autosserviço quando cliente e experiência não estão preparados está impactando conversão [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80898187eaf5c26b5399]
- <b>Capacidade da nova esteira:</b> não é possível começar a mover leads com pouco recurso na esteira (diferente de auto), pois não há separação de perfis nem fallback [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b803d9dd5fd838b589a47]
- <b>Dexter 7.1:</b> versão antiga sem possibilidade de upgrade [^https://app.notion.com/p/401ed3be185b81118c24fae5309c1fd6#401ed3be185b80b19766d0ef5d985776]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

E aí, Nath?

Descobriram a causa?

O que mais?

Interessante que ele conseguiu chegar a essas conclusões só analisando o fluxo de exentes.

Legal, porque é interessante que dá para a gente analisar comportamentos da esteira, alteração de um orquestrador, só olhando para o histórico de como o fluxo de steppe rodou. Tempo, gargalo, porque teoricamente entre uma lápide e outra da semana passada, a lápide

o denominador comum de lead time, fluxo, alternância e tudo mais.

Obrigado.

Então, vou verificar o que eu já fiz.

Duvido, nessa primeira abordagem que vocês, a primeira parte, ainda assim a gente não vai mexer no leito de fome, correto? Continua fora do SPOC, ou seja, a pessoa segue o LITFORM, aí chega lá no ponto do LITFORM, tipo, no SPOCPQ, daí em diante, eu tô falando que a gente vai migrar desse ponto até o momento que eu tenha uma oferta.

Porque aí ele vai funcionar tanto para a estrela antiga quanto para a estrela nova.

Só que nesse caso, eu só vou funcionar a trasteira antiga inicialmente, né?

O problema pra mim da sincronização de dados é que a gente não tira a dependência do analítico. Cara, essa é a maior dependência, porque se eu sincronizo os dados, eu não gero um atrito com o time de analítica, o time de negócio, que eles têm que reconstruir funil ou reconstruir métricas em cima de uma nova estrutura de dados.

Ou seja, eles vão continuar usando o que eles têm porque tem sincronização. Aí chega no treinando ponto, a gente nunca consegue desligar alguma coisa do legado porque agora tem um passivo gigante de coisas conectadas no banco de dados, no caso do Core, por exemplo. E aí a gente não repensa a estrutura de dados, a gente está sempre fazendo uma cópia.

Que aí já era um problema grande, né?

Mas deixa eu ver se eu entendi bem aqui, tá? Ô, Ronaldo, trouxe um desenho para ajudar a gente aqui. É, o Lide, tá? O Lide vai entrar, ele vai entrar no Lideform, né? O Lideform continua igual? Em algum momento a gente vai trabalhar, por exemplo, nesse pedaço aqui, essa seria a primeira entrega. Certo? Só que, na primeira entrega, eu só vou ter essa parte de cima aqui, ou seja, eu cheguei e ele vai mudar para a esteira antiga.

E aí, uma vez que a gente faz essa entrega, a gente vai, agora sim eu começo a trabalhar com percentual. Agora o percentual vai para a esteira antiga, o percentual vai para a esteira nova, claro, em algum momento que eu tiver capacidade suficiente na esteira.

entrego ela, que não necessariamente é um percentual com 100%, poderia estar com uns 80%, 70% de capacidade. Eu acho que esse é um ponto que a gente precisa avaliar qual que é o percentual de completude aqui para a gente começar a transportar a lígida.

Tipo, diferente de alto, a gente não consegue começar a mover lígida com pouco... com pouco recurso na esteira, né, porque eu não consigo separar os perfis, né, e nem fazer fallback, né. Então aí o que acontece, a esteira antiga, chega a esteira nova, que a gente tá trabalhando, tá, e aí esse ponto ainda continua consenso pra gente, ou seja, no final da duas esteiras, a gente mantém ainda a parte de contrato e, né, minuto, né, é um minuto a dois.

Minutador, como ainda sem tocar nele. Beleza, a gente faz umas melhorias, umas adaptações para tirar ele do desktop, mas a gente colocaria pouco esforço nessa frente aqui. Enquanto o time de Contract está fazendo discovery, está fazendo mapeamento, não é que está parado.

Mas a gente não tem uma referência grande aqui nesse ponto.

É, eu não queria reescrever, tá? Na verdade, eu só queria pegar a aplicação e transportar ela para a web, tá? Ela é um eletro, tá? Eu acho que a gente não tem que fazer muita mudança nessa plataforma, não quero evoluir ela, sabe? O ponto é, eu preciso tirar ela do desktop e fazer com que ela funcione na web lá no portal de operações, tá?

E a gente trabalha com o cilindro Proxy ali, né? Do backoffice, né? Então ela funciona como uma caixinha lá do backoffice, né? E roda ali, tá? O que vai precisar ser modificado dentro do minutador é adaptar ele para rodar na web, e não é um problema porque ele é JavaScript e HTML, provavelmente ele deve ter alguns elementos ali que só funcionam no local, e no máximo eu faria algum ajuste de adapte dentro dele de como ele consome os dados externos para montar o minutador, ou seja, ele está batendo o corpo para pegar os dados da pessoa, por exemplo.

especificamente, sem mudar muito o contrato, para ter o mínimo de alteração. Eu acho que aqui é um cenário complexo, então deixa do jeito que está. A gente vai mexer isso aqui, a gente vai substituir. Mas eu acho que é só para tirar o foco inicial de tempo. Fala aí, Eitor.

Mas a estratégia dele não era tão agressiva quanto a gente está fazendo em modernização. Tipo, ali tinha um momento de centralizar as chamadas para o serviço e tinha um processo ali de sincronização, ou seja, eu vou escrever tanto no corpo quanto no imperso durante um bom tempo.

Era menos agressivo, né? Isso.

É, o Walter e a Turca aqui era uma coisa só.

Aqui a gente tá quebrando.

E ele já vai ter a comunicação com o proposal, então ele vai ter todo o processo aqui, só que ele vai chegar em um momento que ele vai ter a oferta do cliente, ele vai ter o proposal, vai ter o price nas políticas de crédito, vai chegar uma proposta e uma vez que eu tenho uma proposta, só que em vez de eu continuar na esteira, eu só vou continuar na esteira antiga.

Aí o lead é criado lá com essa proposta já criada.

Então seria isso aqui, a gente tem o uniforme, não sei lá no B2B como é que está, a gente ainda manteria a parte rodando ali antiga, que ela vai direto por cima, mas basicamente eu só estou mandando para lá B2B, ou sei lá, outras variações. E aí o web direto, ou seja, quem acessa o Litform diretamente cai nessa nova proposta aqui.

Tchau, tchau.

Não, mas eu acho que são coisas diferentes, tipo, return, lead return é o lead que não fechou com a gente. ainda. Ele é valsa lesteira, sabe, mas assim, quando ele tá em reestruturação é um pouco diferente porque toca top-up que enche a equilíbrio, ou seja, eu tô esquipando, né, então é uma coisa diferente, isso.

Mas aqui, cara, eu não vejo como a gente migrar os dados da esteira antiga para a esteira nova, tá? O que é? É incompatível, sabe? O que dá pra fazer em algum momento é ter algum tipo de estrutura que eu consuma a informação da esteira antiga acelerar alguma coisa, mas sim para um demind. Nada de migração de outros dados, não faz nenhum sentido.

Mas eu não me preocuparia com essa parte dos dados nesse momento, eu acho que é assim, a gente tem que fazer benfeito, entrar ali de novo e fazer para converter benfeito. Uma vez que a gente resolve isso aí, depois eu olho para o passado, e esse olho para o passado ali, aí eu posso resolver de várias formas diferentes, não significa que eu tenho que desligar a esteira do antigo em seguida, por causa disso, mas aí a gente vê como resolve isso aí.

É, mas assim, independente ali, rapidinho, desculpa o Renato, tipo, a parte ali de return é como se fosse a última feature da migração. Sabe, desligar a esteira antiga, né? Enquanto eu ainda estou lidando e identifiquei o cliente, eu vou bifurcar ele, talvez, para a estrutura antiga. Se é cliente novo, eu vou botar para cá.

Só que, em que momento que eu desligo a arquitetura antiga, né? A partir do momento que eu trouxe uma feature para a nova arquitetura aqui, que busca os datos para dar continuidade no processo, né? Aí sim, tem que adaptar o orquestrador e tudo mais para poder começar a fazer bypass em algumas etapas do fluxo, né?

Eu não vejo um problema, me parece bem ok, inclusive não se preocupar com isso nesse momento.

Eu queria aproveitar os 15 minutinhos que a gente tem aí pra ver se a gente bate o martelo, pelo menos na estratégia macro, e aí a gente comunica, porque senão a gente vai ver no finalzinho e não vai sair com percepções e não com decisões. Então, assim, a gente é sempre, sempre confortável, eu diria que é complicado, a gente, todo mundo tá, mas...

Então, seguimos com essa estratégia, aquele desenho que eu comentei, meio que bem alto nível em si. Ou seja, de forma que não tocamos, no momento eu rodo, piquei ou qualquer coisa do gênero, eu tenho uma etapa de proposta, uma vez que eu tenho essa proposta, eu simplesmente continuo na esteira antiga.

Uma vez que eu entreguei isso aqui, eu avanço isso para a esteira nova. nova, a gente faz o processo que a gente fez até agora, que é Big Bang, ou seja, é construir ferramenta de back-office e um monte de tarefas de assistidas ali, porque no final o home é decisões de assistida em quase tudo.

E no final da esteira, continua igual, tanto pra ambos ali, ou seja, não tocamos diminutador, não tocamos em contrato e nem mexemos nada com a... com a... esqueci o nome do fone, esse dolar. É. Oxi, né?

a Ox, né? Então, seguimos com essa estratégia, né? E aí, um outro ponto, só, é que assim, uma vez que a gente entrega essa primeira etapa de proposta, tá? Em si, eu acho que é importante que o time de Cataleó e o time de Romy, que for ficar para fazer, eles assumam essa parte

para ficar fazendo fine-tuning de conversão, de melhorias, porque isso vai acontecer. Uma vez que a gente entregar isso, o time vai ficar querendo otimizar a conversão no dia-a-dia o tempo inteiro. Só que o time de uma organização precisa estar focado naquele outro bloco grande, não ficar preocupado com a conversão ali.

Então acho que a gente só tem que estabelecer que uma vez que a gente entrega, ou seja, entregamos com uma conversão igual ou similar, maior ou similar, o time de Caterior e outros assume a evolução de qualquer tipo de Kikuyin que rola nessa etapa.

Sim, porque senão começa a vir um monte de demanda e aí o time desfoca e não consegue entregar o que é importante para aquele grande bloco que já é trabalhista.

Isso, quando eu falo ali o minutador, o contrato, toda essa parte, tudo que está daquele ponto em diante continua de que está manual, o que está sendo feito, onboard manual, desembolso manual, geração de certificado manual, quero dizer, segue tudo igual ali.

É, já disse o manual, então assim, segue tudo ali, né, por quê? Pra gente não ter que fazer o onboard manualmente em service, contra a gente tem que assumir, só que pra contra que assumir ela tem que adaptar, suportar, suportar a roaming, né. Pra suportar a roaming ela vai ter que suportar o desembolso, vai ter que suportar a assinatura, ou seja, é o grande Big Bang aí também, né.

Então, dali em diante, a gente segue igual, tá? Eu sempre fiquei baixante no minutador ali, tá, Ronaldo? Mas se você sabe as etapas ali um pouco mais claras, né? Pra deixar mais claro pra todo mundo que tudo que a partir dali segue igual, né? Fica melhor, tá?

Preocupações?

Cara, vamos fazer um papo de pontinho de homenfim que tá tocando essa frente aí, tá? Só pra gente ver em que estágio que tá ali, assim, eu tenho pouco contato ali, assim, tá? Então, mas pra mim aproximar. Em que estágio que tá e quais são as próximas etapas pra gente colocar em produção, tá?

só pra gente não ficar... chegar lá, por exemplo, ah, não, tem que botar em produção. Pô, não, amanhã. E aí, não dá certo.

Tá bom.

Dexter, por exemplo. Dexter a gente não consegue fazer upgrade. 7.1 Não, é velho sim, é velho, ele tá nessa versão já faz alguns anos.

É, então, eu mexi com 4, e aí eu fiquei muito feliz que eu... Nossa, saiu pra HP 5, com um monte de estrutura de passos. E eu comprei uma revista na banca com todos os novos features do PHP 5.

Resolve isso, mas a internet roda em cima da paga-papel ainda, gente. Valeu.

Não sei, não...

Muito obrigado.

Uma dúvida, o Ronaldo, aquelas fit lá que a gente tem pendente, tanto do garantidor quanto tal, qual que é a data para a gente estar com isso aí em produção?

Então, teoricamente, o que mais vai faltar para a gente tirar o fallback?

Um beijão e um abraço.

É, mas eu só tomaria cuidado pra não perder o foco com o time, tá? Tipo, cara, tem que liberar o fallback, independente se você vai descobrir mais coisas na estereotipa ou não, de coisinha, cara, arranca esse fallback fora. Não significa que eu vou aumentar o percentual de rollout, significa que eu vou matar esse fallback. E aí, sem o fallback, a gente vai começar a enxergar talvez as dores reais.

Amém.

Sim, o descarta não vai resolver, então vai ficar mais evidente, tá? Mas pra poder a gente ter o foco de legar esse fallback e focar em aumentar o percentual. O que tá faltando agora pra gente resolver a conversão, né? Aí sim o foco vai em cima inteiro da conversão.

É, tem algumas coisas que você pode ter ocultas lá em alto, né, que são umas animações de PH, que são extensões que são instaladas no browser, que automatizam algumas coisas dentro do MDL. Você sai clicando sozinho e preenchendo coisa.

Não, é, eu não sei o quanto se faz diferença, mas eu não estou dizendo para a gente investigar, porque eu meteria o ovo e fecharia os olhos para a existência desse tipo de coisa, mas... É, pode ter.

Tchau, tchau.

Mas essas 3 vezes que a gente manda aí não aparecem nos steps da LAP? Então, dá pra pegar por lá né, essas anomalias.

Mas aí, talvez, melhor desligar a documentação de renda e deixar a tarefa manual por enquanto. Ou caso desliga e delega para a operação resolver, sabe? E aí foca em resolver isso aí depois que eu desligar a externa antiga.

É, eu acho que o fato de a gente estar perdendo conversão é de tentar forçar demais o autosserviço quando o cliente não está preparado e a nossa experiência não está preparada. Porque a gente fez tanta mudança na experiência do cliente que, afinal, ela impacta.

Ah, não é igual, né? Eu acho que não me chamo de fã. Seria pior.

Гетев, азайлы.
</p>
</content>
</page>
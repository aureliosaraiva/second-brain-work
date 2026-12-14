Here is the result of "fetch" for the Page with URL https://app.notion.com/p/406ed3be185b81a3ad72c2913380fa4f as of 2026-10-27T15:03:27.790Z:
<page url="https://app.notion.com/p/406ed3be185b81a3ad72c2913380fa4f">
<ancestor-path></ancestor-path>
<properties>
{"title":"KTLO Agent Platform"}
</properties>
<content>
<p>
### Tarefas

- [ ] Retirar a seção de custos da apresentação atual e preparar uma análise mais apurada para a próxima reunião [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8058ae6bd4eb51d900d6]
- [ ] "Claudinho" atualizar o dashboard; avisar quando estiver pronto [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80468248f4109c93928b]
- [ ] Alinhar com Jeff os números do dashboard (já enviado para Rafael) [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80c0a80af3c7d5f50be2]
- [ ] Envolver o time de FinOps (referido como "faldeixo") para responder pela metodologia de redução de custos, já que eles têm uma frente dedicada à redução de custo de FinOps [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8059ae10d69d34dffdf7]

### Progresso

- <b>Granularidade de agentes:</b> Ficou definido que cada problema específico deve ser um agente separado — ex.: um agente para reenvio de token, outro para "griz e bolsa", ambos dentro do escopo de contracts, mas distintos [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80e7a74adfd6ab92fcb5][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80289d09e3765dd455af]
- <b>Tags de agente/alma:</b> Agentes têm uma tag de "alma" (squad de negócio), mas isso pode mudar — um agente pode migrar para o contexto de outro time [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b807bb089f12b3e870e7d]
- <b>Aprovação via Slack:</b> O fluxo de aprovação de planos ocorre manualmente via Slack (por DEV ou operação); o log de quem aprovou é salvo no banco de dados [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80d2a4f4ef92619fa5c4][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b802aa6d3f88c1785c7a5]
- <b>Controle de aprovação futuro:</b> Hoje qualquer pessoa pode aprovar, mas foi discutida a evolução para permissões específicas por tarefa (ex.: liberar desembolso) e uma tela de back-office tipo "torre de controle" integrada ao Slack para notificações em tempo real [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8094806fe0f64a0a004c][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8043af66f31e079f5697][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80a8b9c3c050191e3956][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80a7a74bc16270174238]
- <b>Desligamento de aplicações:</b> \~25 aplicações de ambiente de stage foram desligadas no domingo; \~100 aplicações serão eliminadas via modernização [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b807e8c14e94c3f272f85][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80ef856cdd556c710e6a]
- <b>Dashboard de custos:</b> Enviado para Rafael e Jeff; outubro ainda não foi incluído pois o mês não havia fechado [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80ce9e72f6b5fadda047][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80c0a80af3c7d5f50be2]

### Bloqueios

- <b>Análise de custos incompleta:</b> Os custos por aplicação não estão disponíveis de forma precisa; há mistura entre ambientes de produção e stage, dificultando a atribuição correta de economia [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b800daa10cf3be61ad382][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80f7a124cc2b22fc64be][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8036a3d4eb83532a4246]
- <b>Prazo apertado:</b> A reunião de referência ("Manfly") é no dia seguinte, sem tempo hábil para finalizar a análise de custos completa [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80c1bb7fc4edd9b3dde6]
- <b>Custos de stage não computados nas métricas:</b> Economias em ambientes não-produtivos (ex.: \~\$1.000/mês das 25 aplicações desligadas) não entram nas métricas atuais, gerando uma visão incompleta [^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b80ef856cdd556c710e6a][^https://app.notion.com/p/406ed3be185b8105b98fe42e889addf9#406ed3be185b8036a3d4eb83532a4246]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Oi!

E aí, gente, saí das 4 tumbas.

Esse é o ponto que a gente precisa estruturar bem e até orientar quem está querendo novos agentes. Vou pegar o time de contract de exemplo, não existe um agente de contract. Não existe agente de contratos. Existe um agente que resolve problema de reenvio de token. Isso é um agente. Ah, eu tenho outro lá que resolve problema de griz e bolsa. Isso é outro agente.

Tá tudo dentro do escopo de contract, mas cada um deles é um agente, tá? Só pra gente... porque é muito fácil, vamos colocar tudo no mesmo bolo, time de contract é um agente, né? Não, né? Ou seja, é um time de contract, tem vários agentes pra cada tarefa pequena, né?

E isso é importante separar, por quê, tá? Porque na hora que a gente estiver analisando os custos ali, a gente vai dizer, cara... Olha, o agente de triagem de contract relacionado a tal coisa, é ele que está gastando token. Mas não é o agente daquele que sai de contract que está comendo token. Então, o importante é só essas separações aí. No começo, precisa de um pouco mais de acompanhamento no dia a dia, para quem está querendo novos agentes ali.

Mas depois que está instrumentalizado dentro da aplicação, depois de sair do meio que natural, né?

Ah tá, mas aí não é os agentes que contratam a time sinceramente, ou seja, tem as tags ali do agente e tem uma tag de alma, aí o alma, ou seja, isso, porque esse agente pode mudar de alma, beleza? Talvez esses dois agentes a gente descubra que é contexto de outro time.

Já provei?

Eu já tinha revisado, tá? Eu só não tinha aprovado ainda.

Eu ia perguntar, como é que a gente resolveu a questão do usuário e do consultor?

Muito obrigado e bom trabalho.

Mas aí a aprovação vem via Slack, manualmente, de algum DEV, ou de alguma pessoa da operação, que vai aprovar a execução do plano. Esse tambor, tá? O login, quem aprovou, isso tá onde?

Ah tá, mas a gente tem no banco o log, ou seja, de quem foi o usuário de Slack que fez o upgrade. Tá, fechou então, se a gente tá aí tá tudo bem, acho que não precisa mais entrar em tantos mecanismos nesse momento.

Bom, aí mais pra frente a gente coloca controles mais específicos, tipo, cara, quem que tá aprovando, cara? Essa pessoa que tá aprovando um fluxo crítico, por exemplo, vou pegar o exemplo do contrato novamente, né? Liberar desembolso, né? Tem uma agência de catedral lá pra liberar o desembolso lá de pagamento, né?

Qualquer um pode aprovar? Não, né? Só algumas pessoas específicas poderiam aprovar essa tarefa do contrato. Não precisa se preocupar agora, mas é algo que dá para evoluir depois, se alguém questionar assim, de que qualquer um pode aprovar, não, teoricamente sim, mas dá para evoluir, sabe?

Eu acho que em algum momento ele deve ter talvez alguma tela de back-office interagindo com a lista de tudo que tá rolando, sabe? E aí sim, né? Tem controle da aprovação, tem valsadas, né? Dá pra acompanhar, tipo, delegar pro mano, ou até escrever alguma coisa pra gente.

trocar o curso do que ele deveria fazer, então dá pra evoluir, tá? Eu acho que dá pra criar um teclófico depois aí, que permita, tipo, você é uma torre de controle, né? Como a gente tem falado bastante aí em algum momento, né? E o Slack pra notificações real-time, né, porque ninguém tá com a tela o tempo todo aberta, né, então o Slack funciona bem pra notificar rápido, né.

E já. Até ao mesmo tempo.

Não, cara. Nem vi, cara.

Então, é isso aí.

E... é... dá...

146 aplicações, né?

Ah, depreciado sai de modernização, na verdade, né?

3? Na verdade não é 3 não, tá? Na verdade a gente tá falando de quase, é, umas 100 aplicações aí, ou seja, né? Então, assim, a gente tem um volume bem alto aí de aplicações que são eliminadas com modernização.

Isso vai ser reduzido pela monetização, isso vai ser reduzido por XPTO aqui, né? A gente consegue dar uma estimada, tá? Mas não é preciso, sabe? Não é preciso, e eu não sei, eu teria que pegar o custo dessas aplicações, eu não tenho o custo delas hoje, por exemplo, se eu desligar 100 aplicações, qual é o custo dela de redução?

Então, eu lembro que eu peguei 150, mas eu acho que foi uma simulação só, bem alto nível, antes de eu ter aqueles números ali mais apurados, eu teria que fazer uma análise um pouco mais apurada para tentar enfrentar. e conferir novamente esses custos aí, como a Manfly é amanhã, eu não sei se eu só consigo rodar, finalizar toda essa análise até amanhã com os custos, tá?

É, poderia ser também, e aí da próxima trazer os custos, sabe, aí, até por quê? Porque assim, tem algumas coisas de custos, tá? que estão meio um pouco nebulosas tá. Quando a gente olha para as aplicações aí tá, esse número isso aí é só aplicações em produção, tá.

só o que está em produção, só que no domingo eu desliguei quase 25 aplicações só do Aumento de Estande que nunca foram para produção. que nunca foi para produção. Só que aí esse custo, o custo dessas aplicações, por exemplo, ela não vai entrar na conta aí, olha, desligamos 25 aplicações, porque aqui a gente já olha só para o número de aplicações de produção, não estou olhando para 20 de stage, só que o custo que eu economizei ali em stage, a gente está falando de mil dólares no mínimo,

por mês, só para essas aplicações, isso por baixo, e aí esse custo ele entra onde, sabe? Como é que entra naquele custo do seu slide? Ele é um custo global? tanto de produção quanto esteja, ou é um custo só de produção, né?

Por isso que é importante a gente ter claro qual é o administramento, porque se eu pego meu catálogo e mando ele tentar inferir qual é o custo de cada aplicação, ele vai fazer isso de produção só. Então, quando você olhar o... só que se você trouxer o custo aqui global, ele vai se misturar, ou seja, aquele ali vai ser... eu vou ter um monte de custos sendo reduzidos em outros ambientes que não vão estar sendo computados nas métricas.

Seguros, a gente tem uma estimativa lá, mas o ambiente de produção e de esteja é misturado. Aí já não consegue... Mas vamos fazer o seguinte, o que eu acho que é melhor fazer, tá? Eu acho que é melhor tirar essa parte de custo, que a gente não sabe responder, tá? E aí a gente leva no próximo, aí o próximo eu pego isso aí...

E a gente tenta meio que bolar ali uma médica de como é que funciona essa redução. Eu acho que essa médica, cara, de custo, quem deveria estar respondendo seria o time de faldeixo. Eles tem uma frente dedicada à redução de custo de finopes.

Porque eles têm um custo preciso, por exemplo, se eu reduzir tantos reais na conta de estêgio ali, isso deveria refletir nos méritos deles, independente deles saberem ou não que eu removi a aplicação.

Não, eu não botei outubro porque não fechou. Eu não botei o mês que não tinha fechado ainda, por isso.

Eu vou colocar o Claudinho para atualizar aqui, eu te aviso ali a hora que estiver pronto.

Fechou, fechou. Eu mandei esse dashboard aí pro Rafael já, que tá junto com o Jeff ali, pra gente comunicar o mesmo número também, tá? A gente já tinha mandado faz um tempo, né? Mas eu acho que faltou uma linha, a gente ia alinhar com o Jeff também. Isso.

A ver sim, valeu.
</p>
</content>
</page>
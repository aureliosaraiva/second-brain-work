---
title: "[User Account] Daily"
date: 2026-05-08
datetime_madrid: "2026-05-08 16:15"
datetime_brt: "2026-05-08 11:15"
source: gemini-meet-notes
drive_id: 1W7dGYskEgUb-CFj7_c_UVSBhdja2cYsoB2L_IAa8VQY
drive_url: "https://docs.google.com/document/d/1W7dGYskEgUb-CFj7_c_UVSBhdja2cYsoB2L_IAa8VQY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-08_user-account-daily/gemini-_IAa8VQY.md
raw_id: reu-2026-05-08-user-account-daily
---

# [User Account] Daily

## Resumo

Reunião abordou automação internacional e desafios técnicos de interface com consenso em manter o método polling.

**Automação e Portal Operacional**
Progresso da automação no México supera o brasileiro. Spike do portal de operação atingiu 95 por cento de conclusão.

**Desafios de Comunicação Técnica**
Uso de Socket IO é a solução de longo prazo, mas restrições atuais exigem a implementação temporária de polling.

**Estratégia da Jornada Vistoria**
Decisão de utilizar polling dentro do iframe garante continuidade da experiência. Equipe priorizará alinhamento com orquestrador sobre status.

## Detalhes

- **Discussão sobre Automação no México vs. Brasil**: Andre Da Silva Cardoso expressou surpresa com o progresso do México em implementar uma esteira de trabalho totalmente automatizada, o que pode ser concluído antes do Brasil, apesar da burocracia mexicana ser historicamente considerada mais complexa. Eles notaram que, embora o Brasil tenha mais opções e seja menos limitado, as empresas de automação no México, como a Planetum, parecem ser mais eficazes que as brasileiras. A discussão sobre política local também ocorreu, focando na percepção de que os eleitores votam frequentemente no "menos pior" dos candidatos.
  - **Atualização do Spike de Componente do Portal de Operação**: Thiago Kido relatou que o \*spike\* do componente do portal de operação está 95% concluído e a definição do que precisa ser feito já está clara. Eles mencionaram a necessidade de testes na Autovist e, após a conversa da tarde com a Planetum, de realizar testes também nesta plataforma para validar o retorno correto do campo de laudo e a abertura do link.
  - **Proposta de Refinamento de Jogos para Segunda-feira**: Thiago Kido sugeriu adiar o refinamento da tarde para a próxima segunda-feira, esperando que isso permita abordar todos os pontos de ação pendentes em uma única reunião.
  - **Discussão sobre Polling e Socket IO para Comunicação Front-end/Back-end**: Andre Da Silva Cardoso e David Alves Pereira conversaram sobre o uso de \*polling\* versus soluções como o Socket IO para a comunicação entre \*front-end\* e \*back-end\*. A visão de futuro é utilizar o Socket IO, mas isso depende da liberação e configuração no lado do servidor pelo time de Infra (Zanon), pois exige comunicação entre \*farms\* ou máquinas que atualmente só permitem requisições \*GET\*. Andre Da Silva Cardoso planeja levantar a necessidade de uma definição sobre isso na reunião de liderança, pois o \*polling\* é oneroso devido ao gasto contínuo de requisições.
  - **Análise da Experiência do Usuário com Iframe vs. Link Externo**: Erika Miwa Takahama expressou preocupação com a experiência atual, onde o uso de um link externo para a vistoria é "terrível", pois tira o cliente da experiência da plataforma e cria um risco de evasão. Eles também discutiram a viabilidade de usar um \*iframe\* para manter o usuário dentro da jornada, apesar de Andre Da Silva Cardoso e David Alves Pereira considerarem o \*iframe\* e o \*polling\* resultante como soluções subótimas e onerosas para a aplicação.
  - **Dificuldade de Saber o Fim da Vistoria e o Risco do Polling**: Os participantes discutiram a dificuldade de saber quando a vistoria externa é concluída, destacando que o uso de \*polling\* é necessário, pois a plataforma precisa receber o \*status\* do fornecedor para fechar a tela e seguir para a próxima etapa. David Alves Pereira notou que o \*polling\* teria que ser executado enquanto o cliente está ativo na tela, e que estimar um tempo limite seria arriscado, pois o cliente poderia estar no meio da vistoria. Erika Miwa Takahama enfatizou que a atualização do \*status\* deve ser automática e não depender da ação do cliente, como um clique.
  - **Alternativas para a Jornada de Vistoria (Nova Aba e Fechamento)**: Erika Miwa Takahama sugeriu que o processo de vistoria fosse aberto em uma nova aba, semelhante ao que pode acontecer hoje, permitindo que o cliente continue a sessão ao retornar ao link na \*hub\*. Andre Da Silva Cardoso propôs um modelo onde, em vez de fazer \*polling\* constante, a aplicação só faria um \*GET\* para verificar a finalização no momento em que a aba da vistoria fosse fechada, embora a viabilidade técnica disso e a garantia de que o fornecedor fecharia a aba automaticamente tenham sido questionadas.
  - **Estratégia de Retorno à Experiência Inicial (Polling)**: David Alves Pereira e Thiago Kido concluíram que, no momento, a melhor abordagem é seguir com o plano inicial de usar o \*polling\* dentro do \*iframe\*, mesmo sendo oneroso, pois é mais simples do que gerenciar cenários complexos de o cliente estar fora da experiência. Eles concordaram que, se o aumento de requisições se tornar problemático, isso será usado como argumento para pressionar a liderança a acelerar a transição para uma solução mais eficiente, como o Socket IO.
  - **Necessidade de Alinhamento sobre o Orquestrador e Status de Step**: Os participantes identificaram a necessidade crítica de alinhar com o time do orquestrador (Renan) sobre como o \*status\* do \*step\* será atualizado na \*Lap\* durante o processo de vistoria. Eles planejam discutir isso no refinamento da segunda-feira para entender como o orquestrador controlará o que está em andamento ou finalizado, especialmente porque o \*hub\* terá que gerenciar várias ações paralelas.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=f_Wjpg_Bu6JgFPmN2mxTDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

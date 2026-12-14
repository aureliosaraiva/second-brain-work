---
title: "[User Account] Daily"
date: 2026-05-06
datetime_madrid: "2026-05-06 16:07"
datetime_brt: "2026-05-06 11:07"
source: gemini-meet-notes
drive_id: 16tQ6m3DLYj0iq9lhSBKRdOrQaMJtHtX5674e8dkmgog
drive_url: "https://docs.google.com/document/d/16tQ6m3DLYj0iq9lhSBKRdOrQaMJtHtX5674e8dkmgog/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-06_user-account-daily/gemini-e8dkmgog.md
raw_id: reu-2026-05-06-user-account-daily
---

# [User Account] Daily

## Resumo

Reunião definiu foco prioritário no portal de visualização e no Assisted Task Portal sem links externos.

**Foco e prioridades definidos**
O grupo priorizou o desenvolvimento do Assisted Task Portal e do portal de visualização. Decidiu-se adiar a implementação da vistoria devido a pendências.

**Estrutura dos portais vistoriados**
Diferenciou-se a visualização de propostas do gerenciador de tarefas. Optou-se por excluir links externos de fornecedores para evitar riscos de acesso não autorizado.

**Desenvolvimento do portal visual**
Excluiu-se a inclusão de imagens no portal por ora. A equipe priorizará o histórico de status da vistoria no back end.

## Detalhes

- **Próximos Passos e Definição de Foco:**:  O grupo discutiu os próximos passos após uma conversa anterior sobre a vistoria, decidindo focar a atenção nos temas do ATP (Assisted Task Portal) e do gerenciador de tarefas para evitar retrabalho enquanto aguardam respostas de Aurélio e Edu no canal. Foi sugerido que a \`inspection\` poderia ser iniciada, mas o consenso foi de adiar até que as dúvidas sobre a vistoria fossem resolvidas.
  - **Gerenciador de Tarefas e ATP:**:  Foram identificadas duas áreas principais de foco: o ATP e o gerenciador de tarefas (também chamado de "decisões assistidas"). Para David Alves Pereira, foi questionado se a estrutura inicial do projeto para o gerenciador de tarefas já estava pronta. O gerenciador de tarefas é um dos dois portais de vistoria, sendo o portal de visualização um ambiente distinto.
  - **Portais de Vistoria (Visualização vs. Gerenciador de Tarefas):**:  Foi esclarecido que existem dois portais: um para visualização de propostas relacionadas à vistoria, que já está funcional e no ar, e o outro é o gerenciador de tarefas (decisões assistidas), no qual o time CJ2 está trabalhando. Foi sugerido que o time pode começar a trabalhar no portal de visualização, definindo sua estrutura, antes de avançar para a frente do gerenciador de tarefas.
  - **Visualização no Figma e Estrutura de Telas:**:  Erika Miwa Takahama apresentou o Figma para organizar a visão de três frentes, incluindo o componente do usuário, decisões assistidas (que ainda não está no ar), e a busca de propostas (visualização). A estrutura da página de visualização é muito parecida com a do portal de decisões assistidas; a diferença principal é que o portal de visualização apenas exibe as informações, enquanto o outro exigirá a tomada de decisão.
  - **Detalhes da Visualização de Vistoria:**:  O objetivo do portal de busca de propostas é manter um histórico, contendo detalhes como status da vistoria, fornecedor, data de criação e laudo. Ao clicar no ícone de laudo, o usuário pode abrir o laudo HTML, e outro ícone abriria o link da vistoria no portal do fornecedor. No entanto, o foco inicial é a visualização, e os detalhes da decisão assistida (como aprovar/reprovar/pendenciar) serão abordados posteriormente.
  - **Discussão sobre o Link do Fornecedor e Permissão:**:  Houve um debate sobre a inclusão do link para o portal do fornecedor dentro do portal de visualização, pois existe o risco de usuários não autorizados realizarem a vistoria ou mexerem em algo que não deveriam. Decidiu-se que, para o portal de visualização, a inclusão do link não é necessária por enquanto, pois o acesso é amplo e sem controle de acesso, o que poderia bagunçar o processo.
  - **Comportamento da Vistoria em Casos de Refluxo:**:  David Alves Pereira questionou se mais de uma vistoria é gerada em caso de refluxo, como quando uma nova foto de chassi é solicitada. O entendimento é que a vistoria não é recriada; o mesmo número e link são mantidos, e o \*status\* da vistoria retorna para "pendente". Foi levantada a necessidade de incluir no histórico da proposta as mudanças de status da vistoria, o que exigiria a implementação de histórico no \*back end\*.
  - **Imagens e Validações de Fraude:**:  A equipe confirmou que a inclusão de imagens no portal foi descartada neste momento, e que apenas o link do laudo será disponibilizado. Surgiu a dúvida se os analistas de formalização de fato utilizam as validações de fraude, já que as fotos e o laudo parecem ser o foco principal do processo atual. David Alves Pereira mencionou que o time de E a Factory pode precisar das imagens para um projeto relacionado a Alofim, mas o time decidiu não se preocupar com isso no momento, pois não é a prioridade.
  - **Análise do Laudo e Próximos Passos:**:  Erika Miwa Takahama tentou compartilhar um print de um laudo, que continha informações básicas como geolocalização, temporização e placa. A conclusão é que o foco para o desenvolvimento imediato é o ATP e a visualização no portal de detalhes da proposta, e que o \*spike\* deve ser usado para entender melhor a relação do histórico de vistoria com a \*Low Application\*.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gEZSA9feYwWYoJ0QdnFaDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

---
title: "[User Account] Daily"
date: 2026-03-06
datetime_madrid: "2026-03-06 14:54"
datetime_brt: "2026-03-06 10:54"
source: gemini-meet-notes
drive_id: 1--WxQPHrwfmexTnHFCpviJLtZFG59ebOcIKQ7_g6mJg
drive_url: "https://docs.google.com/document/d/1--WxQPHrwfmexTnHFCpviJLtZFG59ebOcIKQ7_g6mJg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-06_user-account-daily/gemini-Q7_g6mJg.md
raw_id: reu-2026-03-06-user-account-daily
---

# [User Account] Daily

## Resumo

Andre Da Silva Cardoso deu as boas-vindas a David Alves Pereira, que achou o trabalho desafiador, enquanto Rudolfo Borges Oliveira confirmou que não irá ao evento presencial atual, mas planeja o próximo. Os participantes discutiram as experiências familiares com autismo, com Rudolfo Borges Oliveira mencionando o diagnóstico precoce do filho e David Alves Pereira a regressão da fala do seu filho, e Andre Da Silva Cardoso recomendou que pesquisassem sobre o ácido folínico para apoiar a fala. Andre Da Silva Cardoso também enfatizou a política de não trabalhar em emergências familiares e compartilhou que possui TDAH, enquanto Rudolfo Borges Oliveira relatou a resolução das *tasks* em *code review* e o estudo sobre o ASEX, e David Alves Pereira informou sobre a conclusão das *tasks* de estrutura de IAI e a necessidade de autenticação para requisições no cliente, decidindo enviar o *Pull Request* do cliente para garantir a conexão e validar a regra de primeiro acesso. Rudolfo Borges Oliveira e Lucas Souza discutiram o acompanhamento de inconsistências de *invoice*, sugerindo o encaminhamento para o time de KTLO, e Lucas Souza informou que o mapeamento de eventos Mixpanel/Segment será centralizado por Aurélio, enquanto David Alves Pereira se comprometeu a extrair as *persons* afetadas pela perda de dados na Person V2 para o time de KTLO.

## Detalhes

- **Interação Inicial e Impressões de Trabalho**: Andre Da Silva Cardoso iniciou a reunião dando as boas-vindas a David Alves Pereira, perguntando sobre sua satisfação com a equipe e o trabalho, que David Alves Pereira descreveu como desafiador e legal. Andre Da Silva Cardoso também checou com Rudolfo Borges Oliveira sobre a participação em eventos presenciais, e Rudolfo Borges Oliveira confirmou que não irá neste, mas planeja ir no próximo em abril.
  - **Discussão sobre Autismo e Suporte Familiar**: A conversa se voltou para a experiência dos membros da equipe com o autismo em suas famílias, com Rudolfo Borges Oliveira mencionando que seu filho foi diagnosticado cedo e faz terapia, atualmente se enquadrando em um possível nível um de suporte, mas com muita rigidez cognitiva. David Alves Pereira compartilhou que seu filho também é nível de suporte dois e começou a regredir na fala após atingir cerca de 15 palavras, o que levou à busca por neuro, apesar de já realizar terapias devido à prematuridade.
  - **Identificação Precoce e Terapia**: Os participantes concordaram que a identificação precoce do autismo é benéfica, pois permite um início mais rápido das terapias. David Alves Pereira notou que seu filho sempre fez terapia, inicialmente para questões de alimentação devido à atresia de esôfago, mas a terapia de fala se intensificou após a regressão da linguagem.
  - **Recomendação de Ácido Folínico e Experiências Pessoais**: Andre Da Silva Cardoso mencionou ter amigos cujos filhos são autistas de diferentes níveis, compartilhando uma experiência sobre como ajudaram a acalmar uma criança em um aniversário. Eles recomendaram que David Alves Pereira e Rudolfo Borges Oliveira pesquisassem sobre o ácido folínico e discutissem seu uso com terapeutas, pois o suplemento tem mostrado bons resultados, especialmente na combinação da fala em crianças autistas.
  - **Política de Não Trabalhar em Casos de Emergência Familiar**: Andre Da Silva Cardoso enfatizou a importância de a equipe não trabalhar se estiver enfrentando problemas familiares, como a doença de um filho, para que possam se concentrar totalmente no assunto. Eles afirmaram que é o mínimo que a empresa pode fazer e que a cabeça da pessoa não estaria no lugar, o que prejudicaria o trabalho.
  - **Compartilhamento sobre TDAH**: Andre Da Silva Cardoso compartilhou ser neuroatípico com TDAH e dupla excepcionalidade (altas habilidades), o que mascara o TDAH no trabalho, mas causa problemas na vida pessoal, como esquecimento de informações recentes. Eles mencionaram que o TDAH pode ser desatento, hiperativo, ou uma mistura dos dois, sendo o seu caso um forte déficit de atenção.
  - **Atualizações de Rudolfo Borges Oliveira sobre o Projeto**: Rudolfo Borges Oliveira relatou que as \*tasks\* em \*code review\* foram resolvidas e que começou a estudar sobre o ASEX, que está funcionando como esperado, mas ainda com a necessidade de validar alguns casos de efeito e um terceiro cenário. Eles também começaram a criar as \*tasks\* para o BFF, mas farão uma pausa para concluir a validação do ASEX antes de retomar a criação das \*tasks\* restantes.
  - **Atualizações de David Alves Pereira sobre o Cliente e Autenticação**: David Alves Pereira mencionou ter fechado as \*tasks\* de estrutura de IAI e puxado as do cliente, focando na necessidade de autenticação para as requisições \*in person\*. Eles implementaram um \*get by ID\* da Person no cliente, mas levantaram a questão da falta de nome de usuário e senha da aplicação no \*Zeng\* para conectar ao \*Kong\*.
  - **Rastreamento e Configuração de Autenticação no BFF**: Andre Da Silva Cardoso e Rudolfo Borges Oliveira confirmaram que será necessário o rastreamento das alterações, já que a V2 exige o uso do cliente de aplicação para isso. Rudolfo Borges Oliveira explicou que a configuração de autenticação (como o \*Kong\*) provavelmente ficará no BFF da jornada, que consumirá o componente da equipe, e não no componente deles.
  - **Próximos Passos para o Desenvolvimento do Cliente e Autenticação**: David Alves Pereira discutiu a estrutura de chamadas de rota, concluindo que o front chamará o BFF da equipe, necessitando que a rota esteja cadastrada. Eles decidiram que David Alves Pereira enviará o \*Pull Request\* (PR) do cliente para garantir a conexão e, posteriormente, usará o trabalho de \*controller\* e \*service\* já feito para a \*task\* 24, que envolve consumir \*person\* e validar a regra de primeiro acesso.
  - **Discussão e Acompanhamento de Inconsistências de Invoice**: Rudolfo Borges Oliveira mencionou ter olhado os casos de \*invoice\* e a necessidade de monitorar, com Lucas Souza concordando que a validação de sustentação faz sentido ser feita em KTLO (Keep the Lights On). Como a volumetria está baixa, Lucas Souza sugeriu que, se houver um procedimento definido para a migração ou correção de casos inválidos, isso seja encaminhado para o time de KTLO para execução.
  - **Acompanhamento de Casos Pendentes e Eventos Mixpanel/Segment**: David Alves Pereira lembrou de casos pendentes de migração, como a perda de nome e endereço na Person V2, e se comprometeu a extrair as \*persons\* afetadas e passar o \*query\* para o Samuel ou o time de KTLO para execução. Lucas Souza atualizou que o mapeamento de eventos Mixpanel/Segment será centralizado e gerenciado pelo Aurélio, com o mapeamento inicial já compartilhado.

## Próximos passos

- Rudolfo Borges Oliveira retomará a criação das tesques do resto depois de fechar a task do asset para evitar fazer duas coisas ao mesmo tempo.
  - David Alves Pereira verificará com Alcova sobre o alpha username e password para conectar no Kong e como será a autenticação da aplicação (incluindo rastreamento, o qual será obrigatório).
  - David Alves Pereira mandará o PR do client primeiro e, na sequência, aproveitará o código feito para puxar a task 24 de consumir person e validar a regra de primeiro acesso.
  - Rudolfo Borges Oliveira continuará monitorando o caso do invoice no radar e, junto com Lucas Souza, marcará um papo com Samuel para discutir o procedimento de migração e encaminhar para a turma de KTLO.
  - David Alves Pereira pegará a query de extração e passará para Samuel ou para o time de KTLO para fazer a execução da migração dos casos de perdas de nome/endereço.
  - The group criará uma atividade para incluir o mapeamento dos eventos Mixpanel/Segment nos campos e nos componentes, após a resposta de Aurélio.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=W9ylZl17VxtqsiDlZtheDxITOAIIigIgABgFCA&detailid=standa

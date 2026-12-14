---
title: "[User Account] Daily"
date: 2026-03-10
datetime_madrid: "2026-03-10 15:00"
datetime_brt: "2026-03-10 11:00"
source: gemini-meet-notes
drive_id: 1ouTdNDzMzKlmqjzmu3reUCRiIF3w5jVKcO-jZUYzP5I
drive_url: "https://docs.google.com/document/d/1ouTdNDzMzKlmqjzmu3reUCRiIF3w5jVKcO-jZUYzP5I/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-10_user-account-daily/gemini-jZUYzP5I.md
raw_id: reu-2026-03-10-user-account-daily
---

# [User Account] Daily

## Resumo

O encontro focou em resolver bloqueios técnicos do BFF, discutir a dependência de Aurélio para credenciais e aprovações, e reavaliar o prazo de entrega do projeto de validação.

**Avanço no BFF e Validação**
Foi resolvido um problema de configuração que impedia a inicialização do BFF, e a task de validação de e-mail está prestes a ser concluída. A página de validação de telefone é similar e avançará com o layout enquanto o BFF é implementado.

**Dependências de Autenticação e Rotas**
A implementação do end point de OTP foi combinada, mas o teste em staging depende das credenciais de autenticação que precisam ser obtidas com Aurélio. Foi decidido que a rota para o BFF será configurada diretamente no Kong, exigindo uma nova task.

**Gargalo e Revisão de Prazo**
A equipe identificou Aurélio como um gargalo para pendências de acesso e aprovação, sugerindo a criação de uma API interna para reduzir essa dependência. O prazo de entrega do projeto para o final da semana será mantido para revisão, focando na qualidade da entrega.

## Detalhes

- **Discussão Informal e Clima**: Os participantes iniciaram a reunião com comentários informais sobre o clima, notando que o inverno no Rio de Janeiro é geralmente muito curto ou inexistente, enquanto em outras localidades, como a de Rodolfo Borges Oliveira, é verão o ano todo. Andre Da Silva Cardoso mencionou que o inverno é fraco no Rio, e Rudolfo Borges Oliveira notou que quando a temperatura atinge 19 graus onde eles estão, isso é considerado um "fato histórico".
  - **Atualização sobre o BFF e Validação de E-mail**: Rudolfo Borges Oliveira resolveu um problema no BFF relacionado a um erro de configuração do serviço que impedia a inicialização, o qual se pensava ser um problema de \*pipeline\*. Além disso, Rudolfo Borges Oliveira está trabalhando na página de validação de e-mail, implementando testes e rotas iniciais, e planeja abrir o \*Pull Request\* (PR) para esta \*task\* hoje.
  - **\*\*Progresso em Tarefas de Validação e \*Layout\*\*\***: Rudolfo Borges Oliveira indicou que a página de validação de telefone é muito semelhante à de e-mail e provavelmente será concluída hoje, adiantando o \*layout\* enquanto David Alves Pereira trabalha no BFF. Eles planejam conectar o \*front-end\* e o BFF em um momento posterior, e Rudolfo Borges Oliveira também criou \*tasks\* pendentes, incluindo uma relacionada a ativos para incluir a \*source\* no retorno da API.
  - **Implementação do End Point de OTP e Dependências de Autenticação**: David Alves Pereira comunicou que as duas \*tasks\* de OTP foram combinadas em um único \*end point\* e ele espera enviar o PR hoje, mas observou que o teste em \*staging\* está dependente da obtenção do nome de usuário e senha do cliente para autenticação. Rudolfo Borges Oliveira concordou que as credenciais para \*staging\* podem ser configuradas, mas as de produção exigem a ajuda de Aurélio. Eles decidiram que Rudolfo Borges Oliveira criará um \*card\* para rastrear a atividade de obtenção dessas credenciais.
  - **Gargalo de Dependência com Aurélio**: Andre Da Silva Cardoso levantou a preocupação de que Aurélio está se tornando um "ponto de gargalo" para a equipe, propondo a criação de documentação ou uma reunião dedicada para resolver todas as pendências de uma vez, como o acesso e aprovação de PRs em \*persons\*. Rudolfo Borges Oliveira reconheceu que essa dependência é comum em \*user accounts\*, especialmente para questões como acesso ao banco Mongo de produção, e concordou que listar as dependências seria útil. Eles discutiram a possibilidade de criar uma API interna para buscar informações do banco de dados, como sugerido por Edu, para reduzir a dependência.
  - **Configuração de Rotas no Kong para BFF**: Em resposta a uma dúvida sobre a configuração de rotas, Rudolfo Borges Oliveira explicou que os componentes BFF não deveriam ser expostos externamente, e o orquestrador (\*customer journey web\*) seria o ponto de contato com o Kong. David Alves Pereira conversou com Cova, que confirmou que a rota para o BFF de IDET precisará ser criada diretamente no Kong, de forma semelhante ao \*backoffice platform\*, e que o time está sendo o primeiro a configurar isso neste novo componente. Rudolfo Borges Oliveira aceitou o novo entendimento e criará uma \*task\* para configurar a rota no Kong.
  - **Reavaliação do Prazo de Entrega**: Lucas Souza solicitou um \*check\* sobre as estimativas de prazo, perguntando se o objetivo de terminar até o final da semana ainda era realista ou se era necessário levantar uma "bandeirinha amarela". Andre Da Silva Cardoso sugeriu manter o cronograma de verificação para sexta-feira, observando que o prazo original já estava para a próxima semana e que o foco deve ser em garantir 100% da qualidade, dada a importância do trabalho. David Alves Pereira expressou preocupação com as descobertas de última hora, como a configuração de rotas, que adicionam tempo ao desenvolvimento, mas manteve a esperança de cumprimento do prazo.
  - **\*\*Métricas de \*Front-End\* e Eventos (Segment)\*\***: Erika Miwa Takahama questionou sobre o estado das métricas de \*front-end\* (eventos para o Segment), lembrando que muitos detalhes de propriedades e nomenclatura ainda não foram definidos, na expectativa de clareza vinda de Aurélio. Andre Da Silva Cardoso concordou que essa parte de eventos é essencial, especialmente para o pessoal de \*marketing\*, e sugeriu que a equipe liste todas as dúvidas para Aurélio e que ele as leve diretamente para eles. A sugestão é implementar o básico, como métricas de \*page view\* e botão de conversão, inicialmente.
  - **Disponibilidade do Código OTP para o México**: Andre Da Silva Cardoso perguntou a Rudolfo Borges Oliveira sobre a simplicidade de adaptar o código OTP para ser usado pela equipe do México. Rudolfo Borges Oliveira identificou que a única dificuldade seria o acoplamento com a base de \*person\* e o início do fluxo através da LAP. Andre Da Silva Cardoso planeja agendar uma reunião com Rudolfo Borges Oliveira e os desenvolvedores do México (Ruben e Edu) para discutir a implementação.

## Próximos passos

- Rudolfo Borges Oliveira abrirá um card para rastrear a atividade de autenticação (username/password do client) em stage e produção.
  - Rudolfo Borges Oliveira criará uma task para a configuração de rota do Idet no Kong, para conseguir chamar o BFF.
  - Andre Da Silva Cardoso marcará uma reunião com Rudolfo Borges Oliveira, Ruben e Edu (desenvolvedores do México) para tirar dúvidas sobre a implementação de OTP.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BxHInFDd6CUWQx9h6zKbDxITOAIIigIgABgFCA&detailid=standa

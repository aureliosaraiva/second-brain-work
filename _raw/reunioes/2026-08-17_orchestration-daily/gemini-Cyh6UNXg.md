# **ð Observações**  

 ago. 17, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MTdUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?usp=drive_web&tab=t.iw9fuv2dvysy) 

  
  

### **Resumo**

Discussões sobre fluxos de autenticação, melhorias na plataforma e ajustes operacionais definiram o progresso da equipe.  
  
**Configurações técnicas e monitoramento**  
Implementaram-se melhorias nos monitores com logs diretos, enquanto pipelines de integração e testes de pressão foram ajustados. O acesso ao chat foi discutido como ponto de melhoria transacional.  
  
**Análise de autenticação e fluxos**  
Investigou-se a taxa de abandono na esteira, com a decisão de manter a autenticação vigente para garantir a segurança dos dados. Ajustes técnicos focaram na correção de erros e no tratamento de filas de erro.  
  
**Priorização de tarefas essenciais**  
Formalizou-se o rodízio da função de análise técnica proativa, priorizando ajustes de qualidade sobre novas implementações. O foco foi direcionado exclusivamente para a finalização das demandas em desenvolvimento.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Aprovar Pull Requests: Revisar e aprovar os Pull Requests da Mariana que estao bloqueando o avanco das configuracoes.
  - \[Gustavo Bertolino\] Implantar Etapas: Subir as novas etapas do orquestrador apenas para o ambiente de homologacao sem ativá-las em producao.
  - \[Renato Filippelli\] Atualizar Documentacao: Atualizar o documento do sniper com as informacoes sobre o tratamento de mensagens na fila de espera.
  - \[Mateus Alcova, Gustavo Bertolino\] Realizar Repasse: Realizar a passagem do conhecimento sobre o estado das tarefas e processos de sniper para o novo responsavel.
  - \[Vinicius Rodrigues\] Finalizar Melhorias: Concluir os ajustes no backend e finalizar o componente de edicao de debitos.
  - \[Erika Miwa Takahama\] Analisar Conversao: Investigar os dados do painel relacionados a biometria e documentoscopia para entender a variacao na conversao.
  - \[O grupo\] Investigar Problemas: Analisar as causas do abandono na etapa de escolha da proposta para identificar possiveis erros ou melhorias necessarias.
  - \[Gustavo Bertolino\] Desenvolver Workflows: Ajustar os fluxos de trabalho de reestruturação e topup para garantir a compatibilidade e a correta execução das funções compartilhadas.
  - \[Gustavo Bertolino\] Testar Fluxos: Envolver a equipe de reestruturação nos testes dos novos fluxos de trabalho para garantir a estabilidade e o funcionamento correto.
  - \[Renan Santos\] Cancelar Reunião: Avaliar a necessidade da reunião de refinamento e realizar o cancelamento do agendamento caso não haja temas definidos.
  - \[Gustavo Bertolino\] Alinhar Lógica Contratual: Repassar para Mateus Alcova a lógica de chamada de contrato após a etapa de backoffice para o desenvolvimento do front end.
  - \[Renan Santos\] Discutir Pendência: Agendar uma conversa com Marcelo Rodrigues e Renato Filippelli para tratar de um ponto específico pendente.

  
  

### **Detalhes**

  - **Acesso ao Chat e Régua de Comunicação**: Mateus questiona sobre como o cliente entra no chat via Acreditas. Tatiana e Ronaldo esclarecem que existe uma régua transacional via WhatsApp e, caso o cliente responda, é possível direcionar o atendimento para um agente. Tatiana menciona que falta uma régua específica para estimular esse contato, algo que está planejado para ser entregue na sequência.
  - **Conversa sobre Eventos e Final de Semana**: A equipe conversa informalmente sobre o evento Codec, realizado em dois dias, sexta e sábado, com múltiplas palestras ocorrendo simultaneamente. Os participantes comentam sobre a estrutura do evento e demonstram interesse em participar de uma futura edição com uma caravana da equipe ([00:00:59](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.y304f29bihl3)).
  - **Configuração de Pipeline e Testes em Staging**: Gustavo relata que está configurando novos steps em staging e ajustando a pipeline do Git Actions devido a um erro relacionado ao tamanho do nome da branch. O plano é testar os steps novos sem incluí-los nos change IDs de produção, assegurando que o ambiente de teste não seja impactado enquanto a funcionalidade não estiver aprovada ([00:03:28](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.v1cj8er9yeva)).
  - **Progresso do Teste de Pressão e Orquestração**: Marcelinho informa que o relatório do teste de pressão (pressure test) está pronto e será compartilhado. Ele destaca que o próximo foco será o refluxo automático por mudança de dados, utilizando o asset para validar o orquestrador nesses cenários ([00:04:52](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.hzp67j1x8913)).
  - **Atualização no Formato dos Monitores**: Marcelinho propõe e implementa uma mudança no formato dos monitores, passando para português e incluindo links diretos para logs de erro. Essa alteração visa facilitar a atuação técnica rápida, permitindo que a equipe acesse as informações necessárias sem explorar o gerenciador de tarefas (PM), com a tarefa já movida para a coluna de concluído (done) ([00:05:58](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.lztwjulmczld)).
  - **Gestão de Code Reviews e Dependências**: Mariana solicita a aprovação de tarefas que estão em code review, ressaltando que outras atividades em desenvolvimento dependem da finalização dessas para avançar. Ela planeja iniciar a parte do layout da revisão de proposta assim que essas dependências forem resolvidas ([00:07:01](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.8earo9bg2g43)).
  - **Tarefas do Sniper e Autenticação (Mateus)**: Mateus foca em três tarefas em code review, incluindo a instrumentação do refresh token no frontend. Ele informa que, após a correção de um erro 401, o usuário será redirecionado para a tela de login/CPF para autenticar via OTP ou senha antes de retornar ao fluxo. Além disso, ele menciona a correção de erros de determinismo no orquestrador e a criação de um relatório de sniper no Confluence ([00:07:01](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.8earo9bg2g43)).
  - **Tratamento de Mensagens em Fila de Erro (DLQ)**: Renato comenta sobre a compilação de mensagens nas filas de erro (DLQ) e a atualização da documentação de sniper. Ele destaca a estratégia de tentar recuperar clientes em vez de descartar propostas, investigando falhas específicas no motor de decisão e em APIs de crédito ([00:09:29](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.wo6nn4d8vq7j)).
  - **Investigação de Quedas na Esteira e Autenticação**: A equipe inicia uma longa discussão sobre a taxa de abandono (drop) na esteira. Renato sugere avaliar a remoção da autenticação na etapa de oferta para reduzir o drop, mas outros participantes, incluindo Ronaldo e Marcelo, alertam sobre riscos de segurança e a necessidade de verificar se o problema é realmente a autenticação ou falta de clareza/dados do cliente. O consenso é a necessidade de mais métricas e investigação antes de tomar decisões drásticas no fluxo de autenticação ([00:12:26](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.d40w0uar5uz)).
  - **Implementação do Módulo de Débitos**: Vinicius informa que está trabalhando em melhorias no Backend-for-Frontend (BFF) e na criação de um modal para edição de débitos. Ele ressalta a complexidade de lidar com transações simultâneas de upload de documentos e criação de débitos, buscando validar a solução para evitar inconsistências nos dados ([00:22:17](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.77uy4186ne94)).
  - **Atualização de Dashboards e Conversão**: Ronaldo apresenta atualizações em seu dashboard de métricas, incluindo a conversão segmentada por perfil (ouro e não ouro). Discute-se a hipótese de inverter a biometria e a documentoscopia para melhorar a conversão, mas os dados ainda não são conclusivos, e a equipe planeja um acompanhamento mais aprofundado dos eventos ([00:23:47](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.9pevi72m2mm3)).
  - **Estruturação do Processo de Sniper**: Renan formaliza o processo de rodízio do sniper, definindo que Gustavo assumirá a função na semana atual. As reuniões de repasse ocorrerão às sextas-feiras, às 14:30. A função terá um caráter proativo e investigativo, focada em erros e melhorias na plataforma, e não apenas no fechamento de tickets ([00:28:39](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.di2tcxg77b4e)).
  - **Prioridades e Escopo de Entrega**: Renan e Vinicius definem que o foco imediato é a finalização das tarefas atuais de qualidade (IK) e a edição de dados. A equipe decide não abordar a versão 1 ou 2 do processo de upload de documentos pelo usuário nesta semana, priorizando a entrega das demandas de layout e ajustes no orquestrador ([00:33:40](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.lw038kgc985r)).
  - **Mudanças no Workflow e Impacto na Reestruturação**: Gustavo discute a implementação de novos steps de contrato no workflow. A equipe alinha que essa mudança será aplicada de forma compartilhada para ser utilizada tanto pelo fluxo principal quanto pelo de reestruturação. O cuidado principal é garantir que os deploys não causem bloqueios ou erros entre os fluxos, com a equipe de reestruturação envolvida nos testes para evitar problemas ([00:36:42](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.as4ocmoeiz04)).
  - **Encerramento e Agenda de Refinamento**: A equipe decide cancelar a reunião de refinamento (refim) por falta de temas, optando por focar o tempo no desenvolvimento das tarefas em curso. Renan reserva um momento posterior para discutir um tópico específico apenas com Marcelo e Renato ([00:42:28](https://docs.google.com/document/d/1i3cF_bqbxxmOO1Ka7-cXKFKloD6k3rnuMkkCyh6UNXg/edit?ouid=108913238464406425154#heading=h.98tnsm9esfgx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZWVC8c_5O8OCyplc5vI6DxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Mateus Alcova:** como que o cliente entraria via chat assim para falar? Eh, ele tem que acessar o site de acreditas e em

**Tatiana Nogueira:** Não,

**Ronaldo Dias:** Não,

**Tatiana Nogueira:** ele ele tem a régua transacional.

**Ronaldo Dias:** não.

**Mateus Alcova:** contato.

**Ronaldo Dias:** Ele recebe mensagem no

**Tatiana Nogueira:** Aí se ele responder, tipo,

**Ronaldo Dias:** WhatsApp.

**Tatiana Nogueira:** algumas etapas que ele recebe, daí se ele responder vai poder entrar pro agente que a gente vai,

**Mateus Alcova:** Entendi

**Tatiana Nogueira:** o que faltou é uma régua específica para estimular a pessoa puxar o agente.

**Mateus Alcova:** agora.

**Renan Santos:** Так.

**Tatiana Nogueira:** Isso não tá pronto e vai vir na sequência.

**Mateus Alcova:** Ah, legal. Tipo um drop assim, entra em contato no ATs,

**Renan Santos:** M.

**Mateus Alcova:** né?

**Tatiana Nogueira:** Eh,

**Mateus Alcova:** Da hora.

**Tatiana Nogueira:** Ja.

**Ronaldo Dias:** Boa. Então, responde lá falando que por mim podia ligar. Falei, na verdade, eu falei que conversei com vocês, tá?

**Marcelo Rodrigues (Marcelinho):** Boa.

**Ronaldo Dias:** Podemos ligar.

**Marcelo Rodrigues (Marcelinho):** Uhum. Aí eu tenho aqui acesso. Se eles derem OK, eu posso ligar a chave.

  
  

### **00:00:59**

  

**Ronaldo Dias:** Boa. Passaram me final de semana, galera? Eu cheguei já perguntando de trabalho.

**Tatiana Nogueira:** Não.

**Mateus Alcova:** Foi,

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** foi top.

**Ronaldo Dias:** Aí sim.

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** Fez um clima gostoso aqui final de semana, não sei por aí. Choveu aí onde vocês moram ou não, pessoal?

**Tatiana Nogueira:** Não, aqui não.

**Mateus Alcova:** Renan, Renan sempre chove lá, né?

**Ronaldo Dias:** aqui no sábado de manhã.

**Renan Santos:** Não, tão um tempo bom aqui

**Mateus Alcova:** Não.

**Ronaldo Dias:** Sábado de manhã deu alerta da Defesa Civil e tudo.

**Renan Santos:** agora.

**Ronaldo Dias:** C uma tempestade aqui.

**Mateus Alcova:** Caraca. Caraca.

**Renan Santos:** Aqui tá quente, quente, quente assim na piscina, cara.

**Mateus Alcova:** Ô Renan,

**Renan Santos:** tem bastante eh três dias rolou um

**Mateus Alcova:** rolou um evento. Ah,

**Tatiana Nogueira:** Ah, aquele também.

**Mateus Alcova:** falei.

**Tatiana Nogueira:** M.

**Mateus Alcova:** B.

**Renan Santos:** evento aqui

**Mateus Alcova:** Rolou um evento aí, o Codec lá.

**Ronaldo Dias:** Sì.

**Mateus Alcova:** Queria ter ido,

**Renan Santos:** comom.

  
  

### **00:01:42**

  

**Mateus Alcova:** cara, dia 14:15, só que os caras pegam uma sexta, né? Aí, ó.

**Renan Santos:** Eu queria queria ter ele também,

**Mateus Alcova:** f\*\*\*.

**Renan Santos:** mas eu queria, mas não queria, sabe? Preguiça aqui,

**Tatiana Nogueira:** Mas se é perfeito,

**Mateus Alcova:** Entendi.

**Tatiana Nogueira:** Mati, porque daí você vai,

**Renan Santos:** cara.

**Tatiana Nogueira:** já passa o final de semana,

**Ronaldo Dias:** Semana curte.

**Tatiana Nogueira:** conhece a cidade.

**Mateus Alcova:** Já curte, né, pô? Faz sentido.

**Renan Santos:** É,

**Tatiana Nogueira:** É.

**Mateus Alcova:** Queria ter ido.

**Renan Santos:** vai ficar fica pro próximo ano, hein? Se ele precisar de novo,

**Mateus Alcova:** É legal, cara.

**Renan Santos:** eu vi que ia rolar aqui, mas enrolei, não enrolei. Deu fã tava muito pique.

**Mateus Alcova:** É, entendo.

**Renan Santos:** E é dois dias, né? Ou é só da sexta?

**Mateus Alcova:** É sexto e sábado,

**Renan Santos:** Sexta, sábado,

**Mateus Alcova:** várias palestras.

**Renan Santos:** né? Muito ch.

**Mateus Alcova:** f\*\*\* que você tem que escolher também no mesmo horário tem tipo três palestras rolando ao mesmo tempo.

  
  

### **00:02:18**

  

**Renan Santos:** É,

**Mateus Alcova:** Você tem que ter um plano ali de do que ver. quatro palestras ao mesmo tempo.

**Renan Santos:** mas é bem legal, bem boa a estrutura deles, né? Recomendo no próximo ano quem quiser e aparece vocês vão no parque aí para

**Mateus Alcova:** Bora fazer uma caravana aí, galera. M. M.

**Renan Santos:** vir lá olhar as capivara.

**Ronaldo Dias:** Pô, já passei na frente, hein? Naquele ônibus de dois andares.

**Renan Santos:** Já foi, pegou turismo.

**Ronaldo Dias:** Peguei.

**Renan Santos:** É bom,

**Ronaldo Dias:** Eu fui turistar,

**Renan Santos:** legal.

**Ronaldo Dias:** né? Eu era turista, eu fui turistar.

**Renan Santos:** E aí é bom aqui, cara. O ano de turismo é bem legal. Ele passa para os lugar tem muito parque, né? Certo.

**Ronaldo Dias:** Temp. de parque, pô. Ópera de arame, museu lá dos carnemer. Passa com bastante lugar

**Gustavo Bertolino:** Eu

**Renan Santos:** Boa.

**Ronaldo Dias:** bacana.

**Renan Santos:** Vamos de se alguém além do Vini puder puxar o bord Vini dar uma descansada depois para nós fazer rodí.

**Gustavo Bertolino:** puxo aqui. Boa.

  
  

### **00:03:28**

  

**Gustavo Bertolino:** É, tô colocando em stage ali os a parte dos steps novos ali pra gente testar. Eu tomei um erro aqui do do da pipeline ali do Git Actions. Já tô ajustando ali, acho que é o nome da da branch por ter um tamanho específico lá. Já tô corrigindo, pretendo subir já para pra gente testar esse ah deixar ele disponível, né, os steps novos. H, sem, eh, ainda habilitá-los em pro, tá? Então, o que que eu tô fazendo? Eu tô colocando os steps novos, mas sem colocar eles no na lista de change ids ali. Eh, por mais que eles passem a existir, eu vou só habilitar de fato quando no outro PR eu colocar esses change de ids no na lista de registros. Então essa é a estratégia, fazer isso só em staging. Aí para prod a gente não habilitaria, não colocaria esses change ids no na lista de registro enquanto a gente não tiver OK ali. E aí da minha parte é isso. Vou focar nisso para até porque tem eh isso impacta o ambiente de stage ali, né? Tem que ficar bastante atento ali para avisar o pessoal e não impactar lápis que estão ali rodando testes também.

  
  

### **00:04:52**

  

**Gustavo Bertolino:** Vai lá, Marcelinho. M.

**Marcelo Rodrigues (Marcelinho):** Boa. Teve bastante coisa aí. Ah, vários itens aí. Eh, então a parte ali do do prestador conseguir avançar, já tem o relatório aí. Vou só depois eh te mostrar aí, tá? A gente só fecha os detalhes aí do como é esse formato, se realmente tá ajudando esses dois formatos de relatório ali do pressure test. E aí acho que já dá para finalizar. E aí, essa semana já vou começar a pegar o segundo assunto do PR test, que é a parte de refluxo, né, por mudança de refluxo automático por mudança de dados.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Aí especificamente para reduzir um pouquinho nosso escopo para não ficar muito aberto, a gente vai a gente escolher o asset. Quando mudar um asset na lication vai ter um refluxo automático no orquestrador e é isso que o pressure test vai validar também, tá? Então a gente antecipou essa entrega aí mais para para dar essa tranquilidade pro pessoal. Opa. Para dar essa tranquilidade pro pessoal que funciona o orquestrador nesses cenários também,

  
  

### **00:05:58**

  

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** tá?

**Renan Santos:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Aí do que eu fiz ali também, eu adicionei um teste, eu fiz uma mudança no formato ali do propus uma mudança no formato da dos nossos monitores, tá? Para eles serem em português, ao invés de ser aquele texto em inglês e também carregar links a para uma rápida atuação. Então, se o Sniper recebe esse link lá no canal, já tem os links para olhar, não precisa ficar explorando na PM e tal. Você clica, vai direto lá pro log de erro e já tá tudo na mão. A gente precisa ter essa praticidade na hora de atuação, tá? Eh, que é esse daí do que tá em code review, é o de baixo, mas na verdade já tá como dano, pode até mover o não,

**Gustavo Bertolino:** Esse aqui, né?

**Marcelo Rodrigues (Marcelinho):** o de que tá na coluna de review ali, o 745. Isso,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** esse aí você pode mandar para Dan.

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** Eh, e é isso. Então, acho que só esse daí.

**Gustavo Bertolino:** Beleza.

  
  

### **00:07:01**

  

**Gustavo Bertolino:** Vai lá,

**Mariana Munari:** Bom dia. Essas que estão em COD review, eu perdi o aprove do Mateus corrigindo os conflitos.

**Gustavo Bertolino:** Mário.

**Mariana Munari:** Então, Mateus, se você puder aprovar de novo depois.

**Mateus Alcova:** M.

**Mariana Munari:** E essas que estão em desenvolvimento, elas estão vinculadas também a essas que estão em codiv. Então, elas as que estão em codiva subir primeiro para eu conseguir passar elas paraa frente também. É a parte da configuração é mais simples. E aí eu já passo também e aí já consigo começar a parte da do layout da revisão de proposta. St.

**Gustavo Bertolino:** Boa. Vai lá,

**Mateus Alcova:** Boa, galera. Eh, do meu lado,

**Gustavo Bertolino:** Mat.

**Mateus Alcova:** semana de sniper, aí surgiu três tarefas em code review. Vou quero focar nelas hoje para finalizar, porque eh acabo vendo muita coisa aí, não prioriza nada, né? meio complicado. Eh, mas basicamente o primeiro ali é a gente instrumentar o refresh token, né? Eh, no lado do frontend. Eh, uma notícia para vocês também, o Zanon vai subir aquele ajuste em autenticação.

  
  

### **00:08:12**

  

**Mateus Alcova:** Eh, agora, então o usuário ele vai cair no eh, ele tomou 401 do nosso lado, vai cair na tela de login e vai ser redirecionado pra tela de CPF. Aí ele vai colocar o CPF e logo em seguida vai escolher o que ele quer autenticar. Eh, se é receber um ATP na clain que ele que ele colocou, se é o celular ou criar uma senha e aí depois ele volta pro nosso fluxo. Eh, eles fecharam nessa abordagem. Eh, e aí o de baixo ali é o fall do da tela de introdução que tinha dado erro. Eu fiquei analisando aqui, não teve usuários que deram erro mais. Eh, mas é bom a gente ter um texto padrão e aí por isso que a ideia é focar nessas péss aí hoje e mergear logo. E o de baixo foi algo na na sexta que no do low application orquestrator ali, ah, o Marcelinho tinha me avisado que tinha dado três erros de deterministic e que o temporal não conseguiu processar ali. E aí a gente viu que o monitor não tava bem configurado, né, o pro pros logs ali. E aí essa PR corrige isso.

**Gustavo Bertolino:** M.

**Mateus Alcova:** E aí eu criei também um relatório do que eu fiz como sniper da semana.

  
  

### **00:09:29**

  

**Gustavo Bertolino:** О.

**Mateus Alcova:** Eu criei um relatório, a gente se reuniu na sexta também e eu passei por esse relatório. Tá bom. tá no confluência lá no espaço do sniper.

**Renan Santos:** อ

**Mateus Alcova:** Aí a ideia é quem o próximo sniper ir alimentando também a documentação, tá, galera? que vocês acharem viável aí para tá sempre de olho no que tá ocorrendo na nossa aplicação.

**Gustavo Bertolino:** Boa. Eu não sei se tem alguma coisa, Renato.

**Renato Filippelli:** de board não, mas eh eu compeiei esse final de semana em alguns momentos, né, as DLQs ali. Eu vou atualizar o um documento de sniper que do Mat. Eu brinquei agora a pouco com ele que quem cria as features tem o nome da pessoa, né? Eh, pra gente ter tratativas de quando chega uma mensagem delqu e mensagem delqu deu algum erro ou de resposta do de decision ou algum problema na plataforma? Eh, antes a gente descartava essas propostas, né? Agora a gente tá tá tentando recuperar esses clientes. Na prática, eu abri duas trades que aconteceram no final de semana. Eh, uma por conta do débitos que o Edu já tá corrigindo causa raiz e outra que eu abri para motores decision ali que tem alguma questão de minhas variáveis que não foi aparentemente motores que mexam em alguma coisa, é referente a essa proposta que depende de uma PI de renditas.

  
  

### **00:11:08**

  

**Renato Filippelli:** Então, estamos desdobrando os próximos caminhos

**Gustavo Bertolino:** E essa estrutura de DLQ já vai usar o que você implementou lá,

**Renato Filippelli:** e

**Gustavo Bertolino:** né, no autoactilons e no proposals, né?

**Renato Filippelli:** é DLQ do Auto Lance. É isso mesmo.

**Gustavo Bertolino:** Beleza.

**Renato Filippelli:** da minha parte é

**Gustavo Bertolino:** Sì.

**Ronaldo Dias:** Boa. Deixa eu só aproveitar, gente. Pode ser um pós dele também se o tema for longo. Eh,

**Renato Filippelli:** isso.

**Ronaldo Dias:** acho que o Renato, você abriu uma tradosta e login e eu li meio por cima, a mensagem era grande, eu tava em reunião, mas parece que tem uma oportunidade boa ali, certo? Se eu entendi certo, corretamente ou não, ou eu entendi que acho que falava alguma coisa de autenticação.

**Renan Santos:** Yeah.

**Ronaldo Dias:** Não sei se eu entro no ponto do mate ali de observabilidade pro pro refresh token. É porque lá faz referência até um ticket do Gira que pelo que eu entendi por cima meio que endereçava a questão, mas eu não sei se endereçava ou se adicionava observabilidade.

**Renato Filippelli:** É, na prática a gente tem um drop meio invisível ali, né, pelo menos nos logs e métricas referente a à escolha da proposta.

  
  

### **00:12:26**

  

**Renato Filippelli:** Tem alguns passos que a gente poderia percorrer pela análise do cloud, que é adicionar no segment alguns algumas informações a mais para ter mais subsídios para analisar se de fato temos um problema ou não.

**Ronaldo Dias:** M.

**Renato Filippelli:** Mas o que eu entendo é que a gente tá tendo é a maior janela de drop, né, da esteira, assim, porta de entrada. A minha sugestão ainda continua sendo a gente tentar remover o a autenticação nessa etapa. Eh, eu acho que a gente teria eh indo mais para uma solução sem avaliar muito o que tá acontecendo, tá?

**Ronaldo Dias:** a causa raiz.

**Renato Filippelli:** Mas acho que é um risco que a gente poderia correr em conjunto.

**Ronaldo Dias:** É, mas o que eu a eu acho que tem uma alavanca assim, tá? Mas o que me pareceu mais estranho é que dá entender que o usuário não viu a proposta, né? Então isso é pré-OTP, né? Porque o OTP vem depois da escolha,

**Mateus Alcova:** É,

**Ronaldo Dias:** né?

**Mateus Alcova:** a gente tem eh a tela redirecionamento que precisa de criar a lap ali, né, Ronaldo, com usuário logado. E ela também às vezes, tipo, demora para responder. É até um um dado que na análise do Renato trouxe ali umas informações sobre, né, até tinha criado uma dash sobre isso aí, que o usuário fica guardando em tela e não tem resposta.

  
  

### **00:13:40**

  

**Mateus Alcova:** Isso é muito estranho. Acho que a gente pode investigar esse ponto também. E depois tem a processando dados, né, que aí depende do todos os passos iniciais ali, né, dos nossos steps de automáticos, né, e depois é a proposta. Então, bastante coisa ali, né?

**Renan Santos:** Esse drop que a gente tá pegando é com as steps, né? A partir dessas steps ali, a gente tá dizendo que o cliente foi aprovado em crédito, significa que a step ficou pending e o drop que a gente tá pegando de pending para compliced, né? Não necessariamente o usuário viu a tela nesses casos que acho que a Ronaldo comentou ali, né? A gente pode ter um problema antes que o usuário não está chegando na tela, que aí pode ser, pode ser tempo longo ali de espera, pode ser que a mensagem que ele recebe para voltar depois não tá adequada, não tá chegando é uma uma um ponto e tem erros na tela. Erro de oferta mesmo, foi tentar cair na tela, não veio dados, tá? Acho que tem que só entender que tipo de erro a gente tá falando ali, né,

**Ronaldo Dias:** Ora

**Renan Santos:** para pensar numa solução, porque o drop dessa tela de usuário que viu a tela é comum. é comum porque o usuário não tá convencido de que ele quer seguir isso desde a estra antiga.

  
  

### **00:14:48**

  

**Renan Santos:** Então a tela é visual mesmo, né? Então, eh, faz sentido ela ter um comportamento parecido. Então é um drop comum ali, mas se a gente tá identificando algum drop por erro, aí eu concordo que a gente tem que ver oportunidade agora.

**Renato Filippelli:** Так.

**Ronaldo Dias:** Mas aí

**Renan Santos:** Só que só que de novo daí para para resumir lá, cara, a trad tá muito longa.

**Ronaldo Dias:** É.

**Renan Santos:** O aá fala de muitos assuntos ao mesmo tempo ali. Acho que talvez tem que direcionar melhor pra gente trazerá, tá? Eu cheguei uma hora que eu já não sabia mais que que a tava propondo ali no no conteúdo lá, tá? Eh, então eu não tenho certeza em que pé parou ali. Eh, mas não autenticar para ver a tela de oferta não tem como. Hoje não tem como. A gente não tem como trazer os dados de oferta sem autenticação. Então, no mínimo tem que autenticar OTP. Aí eu não tô falando de OTP, falando de login mesmo, né? Ele tem que ter autenticado.

**Renato Filippelli:** Mas isso com base em quê? Renão desculpa.

**Ronaldo Dias:** Acho que aqui viem um ponto que tinha esquecido.

  
  

### **00:15:42**

  

**Ronaldo Dias:** O Renato comentou que em benefícios a tela de oferta ela é deslogada.

**Renato Filippelli:** Isso.

**Mateus Alcova:** É porque ele vem dos da CTPS, é uma das fontes, né, que ele cai na ele recebe a proposta pelo aplicativo da carteira de trabalho, aí ele clica e já cai na proposta, sabe? Tipo, e aí a gente usa autenticação de de de plataformas mesmo, né, de de serviços para renderizar ali as coisas, né?

**Marcelo Rodrigues (Marcelinho):** É que o problema é que a gente tá no fluxo de acquisition, né? Então é o sistema de acquisition lá,

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** ele já cria esse essa conta escondida. O fato é que assim, ele não desloga agora. Isso é só para cliente que sai fora, fica um tempo lá e volta mais tarde quando o token já venceu.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Acho que isso entender,

**Ronaldo Dias:** Não,

**Renato Filippelli:** É,

**Ronaldo Dias:** mas acho que tem um outro caso,

**Renato Filippelli:** mas

**Ronaldo Dias:** desculpa,

**Mateus Alcova:** Ne.

**Ronaldo Dias:** desculpa colar por cima, gente.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Tem um caso, talvez que seja invisível aqui pra gente,

**Mateus Alcova:** Ja.

  
  

### **00:16:34**

  

**Ronaldo Dias:** mas é um problema, talvez esteira antiga também.

**Renan Santos:** Mais

**Ronaldo Dias:** Eh, o cliente que não é new account, se ele cria o lead e cai no login,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** verdade.

**Ronaldo Dias:** o fluxo por debaixo dos panos tá rodando. Só que se ele nunca passou daquele login,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Ronaldo Dias:** a gente sabe que muita gente não passa, eh, a experiência acaba ali.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Ronaldo Dias:** Então, ele avançou sistemicamente pra gente, só que ele nunca deu um request ali na nas nossas telas, porque ele ele parou antes. Deve ter visto nem a tela. Você não viu nem a tela da BU da da PQ ali, o longe da

**Renan Santos:** É isso, isso pode acontecer, tá?

**Ronaldo Dias:** PQ.

**Renan Santos:** Mas só sobre não poder autenticar, Renato, acho que é porque hoje a gente depende de autenticação. Os points são autenticado, nenhum deles disponibiliza as datas price, a gente não consegue bater lá, precisa dos dados do cliente para saber quem é o cliente, sabe? Tem como eu mostrar a tela para um cliente sem ter nenhuma identificação dele?

**Renato Filippelli:** É, hoje a gente tem a LAP, né? Acho que bom, vamos dar um passo para trás.

  
  

### **00:17:29**

  

**Renato Filippelli:** Eu acho que talvez avaliar se de fato a nível de negócio risco a gente pode remover a autenticação. De fato vai ter alterações se a gente eh seguir por essa estratégia. Mas de não dar, eu não entendi o porquê. Eu acho que a gente precisa levantar esse ponto. Eu ia sugerir de tecnicamente tudo é possível, tá gente? É isso que eu quero dizer. Mas eu ia sugerir do sniper puxar esse tema, porque a gente tem umer e conseguia avalear próximos passos referente ao drop dessa proposal choice.

**Gustavo Bertolino:** M.

**Renan Santos:** É para análise eu concordo ali para fazer fazer uma análise mais aprofundada aqui.

**Ronaldo Dias:** Eh

**Marcelo Rodrigues (Marcelinho):** Então é que é que assim, ó, esse é um assunto meio delicado, tá? Eu acho que assim, sem autenticação nenhuma não dá,

**Ronaldo Dias:** Ne.

**Marcelo Rodrigues (Marcelinho):** porque é uma porta muito grande do exploit. Você vai abrir porque o a L application a gente indiretamente vaza alguns dados lá. Por exemplo, se você fala para ele, ó, tem um limite de crédito aqui, você tá fornecendo para uma pessoa que você não sabe se é ela. Agora, talvez tenha uma alternativa de de repente a gente na experiência colocar algum token de, ah, retém autenticação, entendeu?

  
  

### **00:18:31**

  

**Marcelo Rodrigues (Marcelinho):** Mesmo que eu não validei, sei lá. Mas pelo menos com os dados que eu botei aqui na entrada, sabe?

**Ronaldo Dias:** Magic Token,

**Marcelo Rodrigues (Marcelinho):** e não dados lá.

**Ronaldo Dias:** alguma coisa assim,

**Marcelo Rodrigues (Marcelinho):** Exato. Pelo menos alguma coisa que sobreponha,

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** sei lá, algo. Mas não totalmente solto, porque senão o pessoal fica batendo lá no ind point lá e consegue ficar fazendo teste,

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** mas eh eu acho que talvez para agora me parece que é entender, talvez instrumentar para ver se de fato a gente tem esse problema.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** Eh, porque se o problema for e caiu no login, o usuário não segue, não importa o que a gente mude aqui de experiência, esse usuário vai continuar não seguindo, né? A menos que a gente mande uma mensagem, ele reengae, mas ele vai cair no login de novo, né? Então, acho que talvez a gente precisa de métrica entender um pouco melhor o problema, sabe? Que eu acho que a gente talvez tenha algo que pode ser uma alavanca ou talvez não tenha.

**Renan Santos:** É, eu eu acredito que a IA vai ajudar nesse ponto, tá?

  
  

### **00:19:25**

  

**Renan Santos:** Porque se esse cliente realmente não tá conseguindo seguir, ele vai receber mensagem, ele talvez ele tem em contato.

**Ronaldo Dias:** Eh,

**Renan Santos:** É um problema que o Renato levantou pra gente lá na o VP de negócio que falou que cara eu a gente não sabia responder. Ele perguntou assim: "O que acontece com o cliente que manda mensagem hoje?" Provavelmente a gente só não responde o que é péssimo, realmente ele tá certo. A gente não deveria simplesmente não responder um cliente que manda mensagem no WhatsApp com a IA. Agora pode ser que a gente tem tudo falando, pode ser que a gente tem um limbo de pessoas que estão mandando mensagem e tem esse problema que não consegue logar e a gente não tá vendo. Aí a pode ajudar um pouco, mas eu concordo com a investigação. Você tem que investigar principalmente cenário de erro, cara. Ponta indicação é o que eu falei, não é nem questão de sistema,

**Marcelo Rodrigues (Marcelinho):** Sì.

**Renan Santos:** falou: "Sistema eu consigo, consigo abrir todas as APIs lá e deixar público tudo." Eh, mas provavelmente paraa área de negócio, realmente. Tem dados sensíveis do cliente, tem o nome do cliente que a gente põe na tela, eh, a questão do crédito para aquela pessoa especificamente fica disponível.

  
  

### **00:20:12**

  

**Renan Santos:** Então, é meio ruim. E essa solução de MHCK links a que não a gente não usa tanto hoje em dia, tá? De é que não era o Mic link, né? Era era um problema maior, era um autenticado. Você tinha um link autenticado. Isso teve problema de segurança. No passado, o pessoal eh caiu caiu desuso, tá? Não sei se ainda é usado uso, mas a gente parou de usar em autom,

**Ronaldo Dias:** É, Rome ainda tem,

**Renan Santos:** tá?

**Renato Filippelli:** Boa. Só trazendo o ponto, não vai ficar aberto,

**Ronaldo Dias:** tá?

**Renato Filippelli:** né? Tem que precisa saber da lap certinha do na URL. A estratégia era essa. Mas enfim, de fato, qualquer um que tem o link conseguiria acessar nessa parte, né? pelo menos a de proposta, como é em benefícios hoje. Eu acho que vale a gente de fato fazer as análises e metrificar para para entender se faz sentido essa abordagem ou outras, né? Acho que a métrica vai trazer a métrica. Acho que aqui é um ponto importante. a gente começa a entrar na esteira legada,

  
  

### **00:21:00**

  

**Marcelo Rodrigues (Marcelinho):** Угуm

**Renato Filippelli:** então a gente vai precisar instrumentar alguma coisa lá também, não é só do nosso lado.

**Renan Santos:** Log, é, login não é nem só esteira legada, cara. Eh, outro, fica no escopo de outros times, né? A gente entraria. Então, o pessoal tá até melhorando a parte de login ali, mas a gente tem um problema histórico com um usuário que não vem pelo nosso link. Se o usuário vi pro lad e logar, ele não tem o direcionamento paraa nossa aplicação. Para antiga tem, ele funciona porque ele vai pro dashboard das tem. Eh, quando é só um lead que criou uma ficha na nossa no nosso scopo aqui de nova esteira, o dashboard não tem visão da nova esteira, então ele não direciona o cliente corretamente. É um possível limbo que tem, sabe? Não é que seja impossível do cliente chegar, porque ele recebe a comunicação por WhatsApp e do WhatsApp segue, mas pelo login hoje é mesma problemática.

**Ronaldo Dias:** Bom, mas gente, então acho que é um dos temas pro sniper dar um zoom aqui entre os usuários, mas acho que só para estar no radar, então só pra gente não prolongar muito a dele aqui. Belê?

**Gustavo Bertolino:** Boa. Bom, dando continuidade aqui, eh, vai lá Vin ficou ficou você ainda para passar aí.

  
  

### **00:22:17**

  

**Vinicius Rodrigues:** Boa. Eh, bom dia, pessoal. Então, daí, eh, tô com a press referente a a uma melhoria ali, a uma algumas mudanças no BFF. E essa teste já habilita a próxima que já é criar a tela de edição de débito, na verdade o modalzinho ali do lado direito, né? E essa e logo após a gente já vai paraa última, seria a última tesque registrar esse esse novo componente de débitos ali na aba de decisão assistida e talvez depois que a gente alinhar também ali na nos da proposta. Daí eu tô vendo só enquanto eu já toco essas tarefas, tem algumas melhorias ali que eu preciso fazer em paralelo, como alguns que deixou de sugestão ali no código do fronte, tem um um hook separado, mas o funcional já tá saindo, tá? Então acho que até o fim do dia a gente tem algo funcionando ali. É bom que eu vou validar, porque como envolve muito documento, é documento no create, no update. Eh, já queria ter algo funcionado para poder testar e pegar bugs ali estressando, estressando a solução, tá? Mas é isso.

**Gustavo Bertolino:** Beleza, passamos por tudo aqui, pessoal.

**Ronaldo Dias:** Boa, galerinha, só roubar mais um minutinho de vocês, só para mostrar, caso vocês queiram ter uso.

  
  

### **00:23:47**

  

**Renan Santos:** Sì. Yeah.

**Ronaldo Dias:** Eu fiz uma atualização do do meu daszinho. Vou mandar o link no canal para vocês, tá? Eh, aqui é uma foto da semana passada, tá? Então tem até números legais. Ó, a gente, um dos pontos que eu adicionei, eu coloquei uma métrica de quantos clientes chegaram na escolha da proposta, né, que é o nosso aprovado em crédito, eh, e quantos assinaram, considerando perfil ouro e perfil não ouro. E o legal é que o perfil ouro, a gente chegou bem perto do baseline da esteira antiga, que é perto do 6%. nosso calcanhar de aqui, eles eh como é também na história antiga, tá? Eh, é o perfil não ouro, é o perfil que tem as outras etapas, tá? Aí na média, né, a gente fica bem abaixo porque, eh, o um dos perfis puxa bastante a conversão para baixo, tá? Então, eu adicionei esse bloquinho aqui que mostra a conversão eh segmentado por perfil. E eu acho que talvez o que possa ter uso para vocês eh, sei lá, eu quero saber quantos leads, quais foram as lápis que eh entraram em vistoria de backoffice. Clica aqui. Como ele faz tudo em memória, então demora um pouquinho, tá?

  
  

### **00:25:05**

  

**Ronaldo Dias:** Tem muito almoço grátis, mas ele lista as lápis aqui se o o live der errado, porque acabou o cash. Agora vai dar erro porque meu cash morreu. Eh, mas quando tem cash ele lista aqui as lápis e tem opção de copiar elas, tá? O cash dura 30 minutos. Então eu só tô com a tela aberta agora, provavelmente, porque não carreguei, mas é isso aqui, tá? Eu passo o link para vocês. Essa treta do cash eu não consegui resolver ainda, tá? teria que trocar alguma solução, trocar de alguma coisa que não seja o RID como fonte. É, ele tá mostrando versão anterior. Eh, mas dá para brincar com alguma coisa aqui eventualmente se vocês quiserem fazer alguma análise também. Tá bom? Pode falar,

**Erika Miwa Takahama:** Eh, dúvida.

**Ronaldo Dias:** Érica.

**Erika Miwa Takahama:** Aquele teste que rolou sobre inverter o documentoscopia biometria, trouxe um resultado positivo? que aqui eu não sei se tá refletindo isso.

**Ronaldo Dias:** Eh,

**Erika Miwa Takahama:** Så

**Ronaldo Dias:** no dashzinho aqui ele tá, tá? Eh, então ele já tá considerando que biometria vem antes de documentoscopia. Agora, se trouxe um resultado positivo, aí é relativo, minha opinião aqui, tá? Eu não fui no deep dive para ver, mas eu acho que só mudou o ponto do drop, tá?

  
  

### **00:26:27**

  

**Erika Miwa Takahama:** Tá beleza.

**Ronaldo Dias:** Porque biometria segue bem e documentoscopia caindo,

**Erika Miwa Takahama:** É, então eu acho que tem aquele, talvez seja aquele ponto também que eu a tinha comentado antes,

**Ronaldo Dias:** tá?

**Erika Miwa Takahama:** né, de o próprio documento, né, enviar o documento é um pouco mais complexo e as pessoas acabam mechando para depois.

**Ronaldo Dias:** É, não, pera aí que eu tô falando aqui de a foto do período todo. Quenta um minutinho aqui. Semana única. Semana passada. Não, até que não. cai na biometria também é o

**Erika Miwa Takahama:** Ah, então é real aqui. hipótese do

**Ronaldo Dias:** engajamento mesmo. Não, mas talvez não cai tanto,

**Erika Miwa Takahama:** é

**Ronaldo Dias:** tá? Porque tava 60 e poucos por a documentoscopia.

**Erika Miwa Takahama:** verdade.

**Ronaldo Dias:** Tem essa também.

**Erika Miwa Takahama:** Gente,

**Ronaldo Dias:** Se a gente volta mais, eu não lembro quando a gente virou exatamente aqui. Acho que a gente já tinha virado e eu não tenho certeza se o meu dash tá adaptado para aí, ó. Era 60 e poucos por um período que tava com bug, porque de fato a Serasa dá umas pedalada e

**Erika Miwa Takahama:** Pode ser.

  
  

### **00:27:40**

  

**Ronaldo Dias:** tem que ver se Trust não voltou serasa na biometria também, tá? Tem, eles voltaram algum dia atrás,

**Erika Miwa Takahama:** Uhum.

**Ronaldo Dias:** aí eles voltaram e caiu a conversão.

**Erika Miwa Takahama:** Uhum.

**Ronaldo Dias:** Aí eu não sei se a gente tá 100%

**Erika Miwa Takahama:** Lembra. Acho que foi no final de semana passado que deu,

**Ronaldo Dias:** único.

**Erika Miwa Takahama:** que retornou, né? Acho que segunda-feira, na verdade.

**Ronaldo Dias:** É, acho que algumas análises que acho que a gente tá pendente, tá, Erica? É bom você levantar esse ponto. Por exemplo, a gente tem essa mudança da documentoscopia e biometria. A gente colocou no ar é os refluxos pro cliente, só que eu acho que esse aqui eu não tenho ferramental ainda para acompanhar, então vou ter que ver lá como que eu pego nos eventos para saber, tipo, desses refluxos alguém tá fazendo, quantos a gente teve. Eh, acho que esse aqui é um ponto que a gente precisa acompanhar um pouco. Eu eu estruturo com o Zé ali, porque esse aqui eu não tenho claro como fazer também, tá?

**Erika Miwa Takahama:** Beleza. Vou dar uma olhada também no sudeste aí, qualquer coisa para entender melhor sobre a questão do da biometria e do documentoscopia.

  
  

### **00:28:39**

  

**Ronaldo Dias:** Fechou.

**Erika Miwa Takahama:** Yeah.

**Ronaldo Dias:** Então, valeu, gente. E se alguém tiver alguma outra ideia, eu tentei ligar o RD novo porque falam para mim que falaram para mim que ele é mais estável, só que ele só é acessível via VPN, aí não consegui fazer funcionar. Então, seg esse problema de cash. Tô quase colocando uma opção aqui que eu faço um pelo do CSV. Porque se eu baixar eu consigo, mas uma ferramenta externa, o apps do Google tem dificuldade de acessar. Valeu, turma. Acho que a Tati pediu ajuda na próxima ali. Deixa eu colar lá.

**Renan Santos:** Vou vai lá primeiro que eu depois.

**Ronaldo Dias:** Belê. falou, gente.

**Renan Santos:** Valeu. Eu ia só comentar no C aqui,

**Mateus Alcova:** M.

**Renan Santos:** galera. A gente começou com o processo de sniper, então, na semana retrasada. Retrasada a gente fez bem bem só testando mesmo. Na semana passada a gente fez um pouquinho mais formal, então o Mateus pegou da segunda-feira até sexta ali,

**Gustavo Bertolino:** Так.

**Renan Santos:** focado nisso, tá? eh, montou um processinho ali, fez uma um repasse, a gente tá arrumando as documentações mais ou menos parecido com o que a gente tinha em alto lá e para essa semana daí a gente conversou, já fazer o Gustavo ali, o Gustavo seria o sniper dessa semana, como tem algumas demandas em andamento, tanto pro Mat ali em relação à semana anterior do sniper, quanto pro Gustavo em relação ao que ele já tava tocando, mesmo processo de antes lá,

  
  

### **00:29:56**

  

**Renan Santos:** cara. Nesse primeiro dia ali, a gente só fecha os pontos, né? Eh, e faz um repasse ali, tá? Esse repasse, ma, dá para você fazer de novo com o Gustavo mais específico, porque como ele não tava na agenda semana passada, é legal que você já passa, é mais fácil do que ele assistiu o vídeo do que a gente fez lá, tá? Aí você já deixa mais claro ali,

**Mateus Alcova:** Tá bom. Mais fácil.

**Renan Santos:** mas só para uma mudança,

**Mateus Alcova:** Aham.

**Renan Santos:** tá? Do que a gente fazia em alto ou não sei como é que é nos times. A Tati marcou uma agenda com mais pessoas daí, né? Em alto a gente fazia um repasse só entre os snipers. Eh, aqui a gente vai fazer entre todos nós ali. É uma agenda que tá recorrente na sexta-feira. Eh, deixa eu confirmar o horário aqui. Acho que ela mudou. Eu sugeri o horário ali. Seria na sexta, 2:30, tá? A gente faz no final da semana o repasse. Acho que facilita um pouquinho para começar a semana já certa.

  
  

### **00:30:38**

  

**Renan Santos:** E nesse repasse fica o sniper da semana atual com o da semana seguinte. Então, o dessa semana seria o Gustavo. Na semana seguinte daí, Mari, a gente fica a semana para você ali e daí na outra semana depois da Mari Vinicius. A gente faria esse rodízio entre os quatro ali, tá? E os staffs apoiando em geral, assim, eles não participam do rodío do princípio, mas podem apoiar eh caso seja necessário, tá? Ah, processo inicial, tá? Vamos começar com esse fluxo, com esse com essa ordem para pro rodízio e pensar como é que como é que a gente segue aqui. Diferente de alto, alto a gente tinha tickets, tá? Que era o maior volume da atuação do sniper ali. Aqui a gente não tem. Então uma atuação muito mais proativa, investigativa ali, né? olhar mais ou menos o que o Renato faz ali, que ele comentou mais cedo, que é as tarefas que ele tava, olhar erros que a gente teve, tentar entender, direcionar e puxar eventualmente alguma correção. O Mat fez esse processinho já na semana passada, ele pode dar ali um um repasso, explicar um pouquinho pro Gustavo como é que foi. E acho que o vídeo da do que a gente fez na semana passada ajuda também a entender um pouquinho a estrutura ali, tá?

  
  

### **00:31:37**

  

**Renan Santos:** Eventualmente a gente vai ter tesques pro sniper puxar mais direcionadas, que é o tipo de tesque, putz, não vai conseguir priorizar na semana mesmo, não vai conseguir. E a são tesques que o naquele mod de putz, o sniper nessa semana tá bem tranquilo, não achou nenhum erro, nada para corrigir, tá meio ocioso, vão ter testes direcionados ali, geralmente relacionado a uma melhoria depo técnico de coisa. Então essa essa é a ideia do que a gente quer começar. Já tem uma documentação prévia ali, mas nada nada muito diferente do que a gente já fazia, tá? Então, é mais ou menos essa a ideia e putz, daí a gente vai trazendo aí na nas retros ou em deles, tá? Qual que é a sugestão de melhoria nesse processo, entenderem que alguma coisa não tá indo bem, que tem que se lá melhorar alguma questão de alerta, eh, enfim, mas o foco é o é o de sempre lá. A gente não tem tanto boque, então é mais canal de alerta e eventualmente olhar algum erro que não tá sendo alertado, algum alerta que não tá sendo muito útil. Eh, e coisas que a gente traz no dia a dia, assim, né? Pessoal de design traz algum problema que a gente pegou, eh, coisas que o pessoal levanta aqui e essas investigações, tipo que o Renato deu exemplo, né?

  
  

### **00:32:38**

  

**Renan Santos:** Então, a gente tá com drop muito baixo, algum item que vale uma investigação e não tem necessariamente um erro relacionado, é um tema talvez pro sniper puxar ali para se aprofundar um pouco.

**Gustavo Bertolino:** Boa.

**Renan Santos:** Beleza?

**Gustavo Bertolino:** Vamos fazer um repasse então agora de manhã. Ô, Mat, aí você já me passa ali o estado da arte das coisas.

**Mateus Alcova:** Com certeza. Uhum.

**Gustavo Bertolino:** E aí a tarefa ali do orquestrador, então eu vou colocar ali para eh só rodar em stage e aí eu habilitar mesmo os novos steps que tá num per separado. Aí quem for pegar ali os testes pode habilitar esses esses steps em

**Renan Santos:** M.

**Gustavo Bertolino:** stage, mas sem mergear esse perd e habilitá-los paraa pród, tá?

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** Então já tá no tá no jeito lá. Se vocês puderem fazer um review, pessoal aqui de orquestração, aí eu já deixo pelo menos os novos steps lá no orquestrador sem deixar sem sem sem ativá-los em Prod. Esse PR já dá para já dá já daria para subir. Aí eu já fecho aqui e foco no na atuação do sniper.

**Renan Santos:** Boa aí, prioridade da semana,

  
  

### **00:33:40**

  

**Gustavo Bertolino:** Ja.

**Renan Santos:** tá? Natasha vai mandar daqui a pouco ali. É, e pra gente fechar o processo de IQ.

**Mateus Alcova:** M.

**Renan Santos:** Eh,

**Mateus Alcova:** M.

**Renan Santos:** pelo que eu vi ali, falta pouca tesque, né, Vin? Acho que eu não sei se tem mais para ser criadas, mas são bem poucas ali, né?

**Vinicius Rodrigues:** Não, tá, tá bem, tá bem no fim mesmo.

**Renan Santos:** Boa.

**Vinicius Rodrigues:** Eh, é mais um tempinho ali para terminar de implementar o que já tá sendo implementado e testar

**Mateus Alcova:** Вот.

**Vinicius Rodrigues:** testar bem, né? Eh, tem muita tem muitas nuances ali, cara. Inclusive os comentários que deixou no PR do BFF falam bem sobre isso, né? que é, pô, você são tem muita transação, por exemplo, você pode, você cria um débito ao mesmo tempo que você faz o pillo no documento. Então, pô, se você fazer o pil o o débito e e a e a criação do débito falha, você tem um documento off. Se tu investe, você cria o débito e a e o e o o pilot do documento pode falhar. Então, você também tem um descasamento.

  
  

### **00:34:37**

  

**Vinicius Rodrigues:** Então, vai ter essas nuances que eu vou ter que entender como tratar.

**Mateus Alcova:** Sim.

**Vinicius Rodrigues:** E aí ela se repete até na hora de deletar um arquivo, tem saber bem, tá bem, eu até alinhei esse esses esses essas limitações com a Érica ali, eh, pra gente readequar o design a a essas situações, sabe?

**Renan Santos:** Boom, fechou. É, acho que o o faz sentido, tá? Tem que ficar bem redondinho mesmo ali e é um processinho meio complexo. Eh, a princípio a gente só tem isso de Q mesmo, tá? Existe uma V1 do Q, uma V2 de Q, tá? A gente não vai atacar essa semana nem um nem dois porque a um depende a um seria usuário poder fazer upload. Só que a gente não tem ainda a visão de como que seria feito isso, de qual etapa, se vai ser um componente novo, tem que lear ainda, né? Então, a gente não vai puxar. Eh, por hora seria só entregar esse escopo mesmo, tá? O a questão dos débitos lá, o Edu vai corrigir, então não vai cair nada para nós, mas tem evoluções ali em relação aos débitos, tá? Tem uma lá que o Edu vai seguir, uma V1 também, uma V2 de débitos que daí cai pra gente que é poder subir débitos de forma manual, seria nessa tela nova que foi criada ali, tá?

  
  

### **00:35:41**

  

**Renan Santos:** Só que não tem também nem layout, nem tem nada ainda, mas só vocês terem uma dimensão um pouquinho do que que seriam prioridades para pra sequência aí, tá? Eh, edição de dados, a gente segue com ela tocando normal aqui. Então acho que mate, talvez o Gustavo assumindo como sniper, você pegar algumas das demandas ali dessa desse tema, né,

**Mateus Alcova:** Tá.

**Renan Santos:** para pra gente avançar. Eh, mas ele não é o mais prioritário, tá?

**Mateus Alcova:** Eh

**Renan Santos:** Se a gente vê que Q vai evoluir ou se tát entender que tem alguma outra demanda que a gente precise trazer na frente, eventualmente pode ser que entre alguma coisa. A princípio não tem nada. Então foco ainda ali que lá acho que o Vini tá tocando e faltou poucas coisas. edição de dados ali, a parte do layout, importante por causa do handoff lá, tá? Então a parte do front ali que é onde que o Camaro tá puxando. Eh, e acho que outra coisa que é importante a gente adiantar é aquela questão do orquestrador, né? Porque depende lá do time também, eh, acaba travando o time de ponta, time de top lá e mas enfim, acho que é segue sendo as duas prioridades principais ali, tá?

  
  

### **00:36:42**

  

**Renan Santos:** E é isso, a gente não tem nada nada além ainda para trazer, tá? A gente tá discutindo ali algumas coisas traíem para CJ Tools, tá tentando entender se dá para CJ Tools atacar sozinho uma demanda específica lá. Talvez não dê, talvez a gente tem que trazer uma parte para cá ou alguém apoiar lá, tá? Então ainda tá em discussão isso para ao longo dessa semana, por hora que temos

**Mateus Alcova:** Beleza.

**Renan Santos:** aí.

**Mateus Alcova:** Eu ia comentar se precisar de ajuda no IK externo, dá um toque. V pris de alguma coisa no front end ali

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** também.

**Gustavo Bertolino:** uma dúvida. Eh, na sexta surgiu lá a questão se o se o revisão de proposta e os novos steps de contracts iriam também servir para restructuring. E pelo que o Renato falou, vai ser também aplicado para restructuring. Então, eu tô fazendo eh as coisas aqui dos steps novos seguindo essa premissa, tá, pessoal? Eu tô mudando os dois workflows, inclusive para que

**Renan Santos:** Mas eu tô Tô tô na dúvida dessa questão aí,

**Gustavo Bertolino:** essa

**Renan Santos:** desculpa te cortar, mas o a mudança que a gente tá fazendo é no workflow,

  
  

### **00:37:46**

  

**Gustavo Bertolino:** isso, a mudança que eu peguei agora é para o workflow.

**Renan Santos:** né?

**Gustavo Bertolino:** Então assim, vai ter o step de propôo e vai entrar os os steps novos de

**Renan Santos:** Tá,

**Gustavo Bertolino:** contrato.

**Renan Santos:** mas afeta o que afeta lá o time de restructuring é a mudança do workflow.

**Gustavo Bertolino:** Isso.

**Renan Santos:** Eles eles podem seguir sem mudar workflow,

**Gustavo Bertolino:** Só isso.

**Renan Santos:** por exemplo, continua funcionando normal.

**Gustavo Bertolino:** Eles podem

**Renan Santos:** Não é, meu ponto é,

**Gustavo Bertolino:** eles

**Renan Santos:** não é obrigatório mudar workflow para eles continuarem funcionando a parte de contrato deles lá.

**Gustavo Bertolino:** hum não é obrigatório,

**Renato Filippelli:** A ideia é migrar eles

**Marcelo Rodrigues (Marcelinho):** É, não é obrigatório,

**Gustavo Bertolino:** mas a gente vai migrar.

**Renato Filippelli:** também.

**Marcelo Rodrigues (Marcelinho):** mas

**Gustavo Bertolino:** Pelo que eu entendi, é isso,

**Renan Santos:** Isso.

**Gustavo Bertolino:** é eles seguirem o mesmo.

**Renan Santos:** Mas eu tô eu tô na dúvida se é gente que deveria migrar o workflow deles,

**Marcelo Rodrigues (Marcelinho):** é o mesmo código,

**Gustavo Bertolino:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** É o mesmo código.

**Marcelo Rodrigues (Marcelinho):** Não é outro

  
  

### **00:38:21**

  

**Renan Santos:** tá?

**Gustavo Bertolino:** Então assim, eu eu vou eu vou eu inclusive eu tô fazendo uma eu tô fazendo um de uma maneira

**Marcelo Rodrigues (Marcelinho):** código.

**Gustavo Bertolino:** para deixar no no workflow base para que ambos possam reaproveitar, porque senão eu começo a fazer coisas no workflow nosso sem antecipar essas coisas, né? Aí depois lá na frente vai ficar ruim.

**Renan Santos:** É porque eu que o que que eu entendo, a gente tem dois orfos separados lá,

**Gustavo Bertolino:** Isso.

**Renan Santos:** um de papso.

**Gustavo Bertolino:** Exato.

**Renan Santos:** Se você modificar o nosso, a gente vai subir uma versão do nosso e o nosso não reflete neles.

**Gustavo Bertolino:** e não vai refletir para eles.

**Renan Santos:** Aí usuários antigos do nosso seguem com fluxo antigo.

**Marcelo Rodrigues (Marcelinho):** Então depende.

**Renan Santos:** Usuários na versão nova. Nossa, segue no fluxo novo, então Pap fica só no fluxo antigo. Seria

**Renato Filippelli:** Vamos fazer topup também,

**Marcelo Rodrigues (Marcelinho):** Depende.

**Renato Filippelli:** gente. A gente precisa migrar

**Gustavo Bertolino:** Não vai fazer top também vai seguir a mesma

**Marcelo Rodrigues (Marcelinho):** E isso porque assim, imagina que ele chama a função,

**Renan Santos:** isso.

**Gustavo Bertolino:** estrutura.

  
  

### **00:39:08**

  

**Marcelo Rodrigues (Marcelinho):** entendeu? É basicamente isso. Ele chama uma função, ele vai seguindo aqui,

**Renato Filippelli:** tudo.

**Marcelo Rodrigues (Marcelinho):** são todos separados, mas ele chama uma função, ó, agora faça parte da BSP. Os dois chamam o mesmo mesma função, entendeu? Então você tem as duas opções. Se você quiser fazer fora, você faz antes da função, antes da chamada. Se você quiser fazer pros dois, você faz dentro da compartilhada,

**Renan Santos:** É, o meu ponto é que eu não sei se a gente deveria estar mexendo no workflow de deles também,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** tá, de ruração, porque eles estão subindo agora para testar essa semana eles vão subir agora na segunda, eh, e a gente vai modificar o fluxo ao longo da semana, sabe? Eh,

**Renato Filippelli:** É isso que a gente aliou no aquela reunião da semana

**Renan Santos:** acho que o cuid é o cuidado é mais esse, então a gente pode fazer,

**Renato Filippelli:** passada.

**Renan Santos:** mas para deploy a gente tem que estar bem eh ciente de que se se eles falarem lá, p\*\*\*\*, não pode subir e a gente tiver um deploy junto, o nosso não sobe também.

  
  

### **00:39:53**

  

**Renan Santos:** a gente fica, se a gente fica segurando por conta deles, né? Se não forem independente, tá? Acho que esse que é o ponto. Se eles entenderem lá que não dá para ajustar ainda, fica segurando o nosso.

**Gustavo Bertolino:** Eh,

**Renan Santos:** É mais esse o cuidado.

**Renato Filippelli:** Mas, mas o que que ficou que a gente conversou na agenda,

**Renan Santos:** Al,

**Renato Filippelli:** Renan? Não era para fazer os dois que até o o Felipe

**Renan Santos:** é que então aí tá,

**Renato Filippelli:** participou?

**Renan Santos:** a gente vai fazer, a gente vai fazer uma tela que vai servir pros dois, não necessariamente a gente aplicaria já a mudança pros dois, né? Acho que era bom. Eh, se para top tiver OK a gente aplicar,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** imagino que sim, porque se alguém pudesse fazer para nós também seria bom para nós. É sempre bom alguém diferente fazendo. Eh, não tem problema. O ponto é o deploy só. Se a gente subir e der algum erro para eles, a gente tem que retornar o nosso também, porque tá acoplado da sabe? Acho que esse

**Gustavo Bertolino:** É por isso que no teste eu envolvi eles inclusive na trad lá para já no teste a gente já envolvê-los.

  
  

### **00:40:37**

  

**Renan Santos:** não

**Gustavo Bertolino:** Ó pessoal, vamos testar o fluxo nosso de first low e também o de vocês já para estressar ambos os cenários e garantir que não vai não vai dar nenhum problema.

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** É assim,

**Renan Santos:** Então

**Marcelo Rodrigues (Marcelinho):** não tem como dar erro em um em outro não, porque é tudo igual. Autoe de Lans reage.

**Gustavo Bertolino:** Exato.

**Marcelo Rodrigues (Marcelinho):** São todos os nossos sistemas que reagem pros

**Gustavo Bertolino:** O único único o único detalhe ali é que eles não usam step de crédit análise.

**Renan Santos:** vamos

**Marcelo Rodrigues (Marcelinho):** dois.

**Gustavo Bertolino:** Então esse é o único ponto de de bifurcação. O resto eles vão usar a mesma estrutura.

**Marcelo Rodrigues (Marcelinho):** Так.

**Gustavo Bertolino:** Então assim, numa fase um, a gente vai subir só os steps sem mudar o workflow. Então assim, eh, vai continuar usando a estrutura de BSP como como existe hoje. Aí no na fase dois, a gente habilita lá os change ids, vai passar usar estrutura nova de de de steps de contrato. Vai servir para ambos também, para para pro para nós, first vai ser eh vai passar a usar os novos as novas chamadas lá do AR, eh reestruturação, a mesma coisa, não mudaria nada.

  
  

### **00:41:38**

  

**Renan Santos:** Boa. Vamos seguir assim então. Aí a gente só confirma com eles lá se para deploy algum problema por o fato deles estarem testando essa semana, tá?

**Renato Filippelli:** É,

**Renan Santos:** Imagino que

**Renato Filippelli:** acho que a intenção é a gente vai mudar os dois.

**Renan Santos:** não.

**Renato Filippelli:** Não, não é perguntar não, tipo, a gente vai fazer os dois, eh, qualquer problema procurar a gente. Acho que é

**Renan Santos:** Beleza. Da. personalidade fica com a gente também para testar a

**Renato Filippelli:** isso.

**Renan Santos:** topta.

**Gustavo Bertolino:** Boa.

**Renan Santos:** Fechou? Eu ia para outra agenda lá com a Tatiana, mas parece que já terminar

**Gustavo Bertolino:** No.

**Renato Filippelli:** Aí te lembramos de

**Renan Santos:** só ou não, né? Porque ou eles estão em outro lugar.

**Marcelo Rodrigues (Marcelinho):** com outra,

**Renato Filippelli:** uma

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** É. Ou ou entrou outra no caminho para sair porque resolver em 5 minutos nunca vi

**Marcelo Rodrigues (Marcelinho):** Filho,

**Renan Santos:** acontecer.

**Marcelo Rodrigues (Marcelinho):** ou mas pelo menos, ó, você não saiu, você não levou um tiu aí, né?

  
  

### **00:42:28**

  

**Marcelo Rodrigues (Marcelinho):** Que toda reunião que sai,

**Renato Filippelli:** ainda, né? Vai vir a pauta

**Marcelo Rodrigues (Marcelinho):** cara, é assim que,

**Renato Filippelli:** depois.

**Marcelo Rodrigues (Marcelinho):** né? Chega

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** lá.

**Renan Santos:** pior que tem tem uma conversa aqui em grupo que tá lá o pessoal de deix eu tô eh de reestructuração, eu tô deixando pro final aqui já para não ficar com se tiver um tido meu ali já não chega para mim. Boa. Eh, acho que é só isso. Não sei se tem mais p dele. Não, não fechou. A gente tem refim hoje. O refim não tem um tema específico, tá? Se vocês acharem que tem algo para levar, a gente mantém. Não dá para desmarcar e focar aí no desenvolvimento.

**Gustavo Bertolino:** Ô Mateus, já que você vai pegar aquela parte do fronte lá de proposta de de revisão de proposta junto com a Mariana, acho que dá para ver aquela perninha final lá de como que seria a lógica para chamar contrato depois que ele passou lá pelo backoffice, sabe?

**Mateus Alcova:** Sim,

**Gustavo Bertolino:** Enfim,

  
  

### **00:43:22**

  

**Mateus Alcova:** lembro bem.

**Gustavo Bertolino:** depois a gente pode, eu te passo,

**Mateus Alcova:** Depois é,

**Gustavo Bertolino:** eu te falo, a gente fala disso no, na passagem de de conhecimento ali,

**Mateus Alcova:** tá bom.

**Gustavo Bertolino:** beleza?

**Renato Filippelli:** Valeu,

**Gustavo Bertolino:** Fechou.

**Renato Filippelli:** pessoal.

**Gustavo Bertolino:** Valeu, pessoal.

**Renan Santos:** Não,

**Gustavo Bertolino:** Bom

**Renan Santos:** não, não.

**Mateus Alcova:** Beleza.

**Renan Santos:** Ninguém quer levar nada pro ref já cancelo porque senão fica o 22 e a gente não já cancela a genda as três, tá?

**Gustavo Bertolino:** trabalho.

**Renan Santos:** Não tem nada, né? Porque que tá finalizando, você já tem desenvolvimento,

**Renato Filippelli:** Go\!

**Renan Santos:** a gente não tem nenhum tema novo, então dá para pular. Se precisarem de alguma agenda específica de só avisar,

**Vinicius Rodrigues:** Olha,

**Renan Santos:** se reúne e discute,

**Mateus Alcova:** Tá bom.

**Renan Santos:** tá? Eu tenho um ponto só que eu queria discutir, me Marcelinho e Renato,

**Mateus Alcova:** Beleza.

**Renan Santos:** acho para trazer. Talvez eu pegue um espaço ali da agenda, tá? A gente fala sobre isso depois.

**Marcelo Rodrigues (Marcelinho):** Beleza. Uhum.

**Renato Filippelli:** Beleza,

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Renan Santos:** Alo.

**Gustavo Bertolino:** Beleza. Bom trabalho,

**Renato Filippelli:** valeu.

**Mateus Alcova:** Valeu,

**Gustavo Bertolino:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** gente,

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Mateus Alcova:** valeu,

**Vinicius Rodrigues:** tem Nice.

**Mateus Alcova:** V.

  
  

### **A transcrição foi encerrada após 00:44:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
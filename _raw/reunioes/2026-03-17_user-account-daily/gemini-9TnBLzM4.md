# ð Observações  

 17 de mar. de 2026

## \[User Account\] Daily

Convidados [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[User Account\] Daily](https://www.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjAzMTdUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit) 

  

### Resumo

O fluxo de refinamento foi ajustado para incorporar regras de negócio antecipadamente, com progresso no desenvolvimento do BFF, e novas estratégias de automação usando N8N e integrações de ferramentas sendo debatidas.  
  
**Refinamento e Regras de Negócio**  
Foi adicionado um passo extra ao fluxo de refinamento para discutir regras de negócio antes do início técnico, visando um processo mais estruturado. Consultas com a equipe de fraude foram realizadas para entender a política e os retornos esperados do processo.  
  
**Automação via API Jira**  
A equipe planeja usar o N8N ou o Rovo, uma ferramenta nativa do Jira, para conectar APIs e automatizar o acompanhamento do trabalho no México. O objetivo é interligar Slack, Jira, e-mail e Google Sheets para tarefas automatizadas e lembretes.  
  
**Progresso do BFF e Ajustes**  
O Backend for Frontend (BFF) foi colocado em code review, exigindo o ajuste de autenticação para usar account id no lugar do token JWT para evitar o tráfego de informações sensíveis. Os testes locais estão funcionando e os testes de cobertura estão sendo concluídos.

### Detalhes

  - **Refinamento de Fluxo e Regras de Negócio**: Lucas Souza informou que eles realizaram um passo extra no fluxo de refinamento para apresentar a proposta e discutir quaisquer dúvidas antes de iniciar a parte técnica, evitando problemas de regras de negócio durante o refinamento técnico. Eles definiram bem as regras e consultaram a equipe de fraude para entender a política e os retornos, esperando que o processo chegue mais estruturado.
  - **Conexão de APIs com o Jira**: Andre Da Silva Cardoso perguntou se Lucas Souza já havia feito alguma conexão de API com o Jira, pois eles planejavam tentar fazer isso usando o N8N, que Lucas Souza mencionou ser tranquilo para usar como agente. Andre Da Silva Cardoso expressou que seu objetivo é acompanhar o México, que não possui um Gerente de Produto (PM), e que eles gostariam de usar a conexão para perguntar coisas diretamente ao Jira, como tarefas e pontos concluídos por semana. Eles também consideraram usar o Rovo, a ferramenta nativa do Jira, para tentar obter assistência.
  - **Estratégias de Automação e Integração de Ferramentas**: Andre Da Silva Cardoso detalhou que a intenção é conectar o Slack, Jira, e-mail e Google Sheets para automação, como criar tarefas ou enviar lembretes no Slack. Rudolfo Borges Oliveira sugeriu uma forma de fazer isso usando um plugin do Cloud no Chrome e o Playwright, o que permite que a automação navegue no navegador, embora reconheçam que pode não ser tão intuitivo quanto uma API.
  - **Atualização de Documentação e Revisão de Código ATP**: Andre Da Silva Cardoso mencionou que precisam atualizar a documentação do México, que está atrasada desde abril. Rudolfo Borges Oliveira reportou que houve dois comentários simples do Matheus na tarefa de ATP (para usar o Axios em vez de Fetch), os quais já foram ajustados e aguardam novo \*review\* para que esses casos sejam marcados como \*done\*. A tarefa de cobertura ainda não foi revisada.
  - **Progresso do BFF e Ajuste de Autenticação**: David Alves Pereira relatou que colocou o \*Backend for Frontend\* (BFF) em \*code review\*, mas o Aurélio sugeriu usar o \*token\* JWT em vez do CPF, o que não funcionou no BFF devido à propagação de informação. A equipe encontrou uma alternativa: usar o \*account id\* do CPF para evitar trafegar informações sensíveis, e essa alteração já foi implementada, com os testes locais funcionando bem e a etapa de testes de cobertura em conclusão. Thiago Kido mencionou que deixará o \*username\* e \*password\* de produção abertos para o teste de 24 horas.
  - **Estrutura de Componentes e Discussão sobre Componente Bancário**: Thiago Kido ainda está trabalhando na adaptação da estrutura de benefícios, que precisa ser geral para todos os componentes e evitar especificidades para cada um. Rudolfo Borges Oliveira mencionou que não conseguiu conversar com Aurélio sobre quem deve chamar a decisão (BFF ou \*Go application\*) para o componente bancário e decidiu adotar a estratégia de levantar a discussão no canal para evitar atrasos na atividade.
  - **Reunião de Experiência do Componente Pix**: Erika Miwa Takahama agendou uma reunião para a tarde para discutir a experiência do componente Pix, incluindo a demonstração das telas, para alinhar a equipe e tirar dúvidas. A reunião foi marcada para meia hora devido à disponibilidade de horário.
  - **\*\*Testes em Ambiente de \*Staging\*\*\***: Rudolfo Borges Oliveira conversou com Matheus, que confirmou ser possível começar os testes no ambiente de \*staging\* com um pequeno ajuste no \*redirect\* para o componente da equipe. Ele precisa retomar a conversa com Matheus para evoluir no ajuste de \*redirect\* e começar os testes em \*staging\*.
  - **Ajuste de Informações no Cliente**: David Alves Pereira lembrou a Rudolfo Borges Oliveira que a atividade de atualização da PAL exigirá a passagem do \*account id\*, que deve ser pego do estado. Rudolfo Borges Oliveira confirmou que também precisa remover o CPF dos \*sustents\*.

### Próximas etapas sugeridas

  - Andre Da Silva Cardoso tentará conectar o Jira com o N8N ou outro método e fazer conexões entre Slack, Gira, e-mail e Google Sheets.
  - David Alves Pereira pegará as informações de username e password do ATP para testar o ambiente de stage.
  - Rudolfo Borges Oliveira irá escrever e mandar um texto no canal sobre as dúvidas do componente bancário (quem chama decision).
  - Rudolfo Borges Oliveira puxará novamente o papo com o Mateus para ver se é possível começar a testar em stage, ajustando o redirect.
  - David Alves Pereira passará o body e a resposta para Rudolfo Borges Oliveira fazer a alteração no cliente, que consiste em passar o 'account ad' e remover o CPF dos sustentos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=acV60CpbVvDBx7AV52B3DxIPOAIIigIgABgFCA&detailid=standa
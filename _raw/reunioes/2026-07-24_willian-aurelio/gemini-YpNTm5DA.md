# **ð Observações**  

 jul. 24, 2026

## **Willian / Aurelio**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Willian Dos Reis](mailto:willian.reis@creditas.com)

Anexos [Willian / Aurelio](https://calendar.google.com/calendar/event?eid=MHNxaTd0dHM0Nm5vYmQ4MzJxMDRodjluMDggYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?usp=drive_web&tab=t.eqn1cs8o3v0v) 

  
  

### **Resumo**

Reunião de alinhamento sobre automação de segurança via agentes inteligentes e substituição do Dependabot nos repositórios.  
  
**Automação com agentes inteligentes**  
A equipe avaliou o uso de agentes autônomos para manutenção de código e correções de segurança. O foco é integrar fluxos de trabalho para evitar intervenções manuais.  
  
**Substituição do Dependabot**  
Decidiu-se substituir o Dependabot pelo fluxo integrado do Semgrep e do agente autônomo. A medida visa reduzir ruídos de Pull Requests que quebram testes e poluem repositórios.  
  
**Infraestrutura e governança**  
O agente utilizará AWS Bedrock para otimização de custos e implementará guardrails rígidos. A colaboração para conectar APIs e priorizar correções será retomada em agosto.

  
  

### **Próximas etapas**

  - \[Willian Dos Reis\] Conversar com Braga: Discutir com Braga a proposta de integração entre o agente autônomo e os apontamentos de segurança do projeto.
  - \[Willian Dos Reis\] Preparar proposta: Elaborar a estratégia para conectar os achados de testes de segurança como entrada para o agente de manutenção.
  - \[Aurelio Saraiva\] Compartilhar repositório: Enviar o repositório de testes para que o projeto possa ser avaliado antes do retorno das férias.
  - \[Willian Dos Reis\] Configurar automação: Adicionar o nome do repositório na lista de permissões para iniciar a automação do agente durante os testes.
  - \[A equipe\] Reunião de alinhamento: Realizar reunião na primeira semana de agosto para discutir detalhes técnicos e alinhar a execução do agente.
  - \[Willian Dos Reis\] Tratar ticket Jira: Falar com Ariel sobre o chamado de desabilitacao de validacao de segredos. Esclarecer o erro no preenchimento dos campos obrigatorios do ticket.
  - \[Aurelio Saraiva\] Detalhar falso positivo: Redigir uma descricao detalhada justificando o motivo da vulnerabilidade ser classificada como um falso positivo. Incluir este descritivo no Semgrep para evitar novas ocorrencias.
  - \[Aurelio Saraiva\] Atualizar chamado: Complementar o ticket existente com as informacoes solicitadas por Willian sobre o impacto e o ambiente da falha. Utilizar o campo de comentarios para fornecer os detalhes necessarios.

  
  

### **Detalhes**

  - **Visão Geral do Agente Autônomo**: Aurelio Saraiva apresenta um agente autônomo em operação 24/7 que cria seu próprio backlog, refina tarefas, executa correções e revisa o trabalho, utilizando fontes como Datadog e resultados de segurança para realizar manutenções ([00:01:58](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.9ha7zs3tzxw)).
  - **Status da Equipe de Segurança**: Willian Dos Reis explica que a equipe está focada em testes de segurança ofensiva (HT) após um incidente recente, mantendo em espera a automação de correções via Semgrep, mas reconhece o potencial de integrar esse fluxo com a abordagem agêntica de Aurelio ([00:04:29](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.7cnzj8c09ovj)).
  - **Escopo e Limitações de Lógica**: Os participantes discutem que agentes possuem dificuldades com falhas de lógica de negócio complexas, pois carecem de contexto suficiente; Willian menciona o uso de um projeto open source chamado PSDI que obteve sucesso na identificação de casos de IDOR e vazamento de dados ([00:07:40](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.uaidps1bcwky)).
  - **Integração de Fluxos de Trabalho**: Aurelio Saraiva e Willian Dos Reis debatem a possibilidade de utilizar os apontamentos de segurança de Willian como insumos para o agente de Aurelio, permitindo que o agente crie issues automaticamente e execute correções, evitando intervenção manual excessiva ([00:09:44](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.tn0zci338ijl)).
  - **Crítica ao Dependabot**: Eles analisam a ineficácia do Dependabot, que frequentemente gera Pull Requests (PRs) ruidosos que quebram testes e poluem o repositório, contrastando isso com a solução agêntica que valida alterações e testes antes de submeter o PR ([00:10:47](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.14z26416z1sw)) ([00:14:28](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.59tygpttd512)).
  - **Infraestrutura e Custos**: Aurelio detalha a infraestrutura do agente, baseada em GitLab, OpenHands e AWS Bedrock, mencionando o uso de contêineres com acesso total ao código para execução de testes, além da implementação de travas de segurança para limitar o consumo de orçamento e interações ([00:15:33](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.6kleb6injghz)).
  - **Otimização de Modelos**: Sobre custos operacionais, Aurelio informa que utiliza o AWS Bedrock em vez da API do Claude para reduzir despesas, e que está testando diferentes modelos para manter a eficiência do agente ([00:17:41](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.xws46slgffog)).
  - **Planejamento e Próximos Passos**: Devido às férias de Aurelio, eles planejam retomar a colaboração na primeira semana de agosto, com foco em conectar a API de Willian para que o agente possa filtrar e priorizar correções em repositórios específicos ([00:19:30](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.vu8b8uqhx9ut)) ([00:21:21](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.whpnhd2q5jbd)).
  - **Configuração de Testes em Repositórios**: Aurelio orienta Willian sobre como testar o agente em seus repositórios, utilizando o Terraform para listar os projetos autorizados e o workflow fornecido para sincronizar as configurações ([00:23:56](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.8h6lwo9b44hw)).
  - **Necessidade de Contexto para o Agente**: Aurelio ressalta que, para correções eficazes, o agente precisa de contexto detalhado sobre onde a vulnerabilidade foi encontrada (arquivo e linha), em vez de apenas resumos genéricos fornecidos por algumas ferramentas de segurança ([00:27:30](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.vr4h0uir1dnb)).
  - **Papel do Agente na Manutenção**: Aurelio esclarece que o objetivo principal do agente é atuar como um loop de manutenção (atualizações de bibliotecas, cobertura de testes, refatoração), e não como uma ferramenta para o desenvolvimento de novas funcionalidades ([00:29:22](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.10eni0k348vs)).
  - **Segurança e Guardrails**: Para evitar danos ao código, Aurelio implementou restrições de acesso a caminhos sensíveis dentro do repositório (como arquivos \`.git\`) e limita o escopo dos PRs a um máximo de dois arquivos, garantindo que as alterações sejam pequenas e revisáveis ([00:31:23](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.xpvlhg4vln6n)).
  - **Substituição do Dependabot**: Ambos concordam que a substituição do Dependabot pelo fluxo do Semgrep/Agente é uma medida positiva para reduzir o ruído nos repositórios, visto que a ferramenta atual não tem sido eficaz na adoção pelas equipes ([00:34:09](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.6szzefeqpr1c)).
  - **Métricas de Vulnerabilidade**: Willian compartilha que o Developer Hub já exibe progressão de vulnerabilidades e métricas de correção, embora reconheça que há desafios em consolidar dados retroativos do Semgrep ([00:35:52](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.59ci2ligpma)).
  - **Correção de Falso Positivo**: Eles identificam um comportamento problemático onde o agente tenta remover "secrets" do código como uma falha de segurança, o que causa quebra nos pipelines; Aurelio abriu um chamado para classificar esses casos como falsos positivos ([00:37:29](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.ayep5f2osjat)) ([00:41:19](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.v293d88sz6k5)).
  - **Administração de Tickets**: Willian e Aurelio discutem problemas em um chamado de suporte que estava com campos obrigatórios preenchidos incorretamente; Willian assume a responsabilidade de regularizar a documentação e os metadados do ticket para garantir o rastreio adequado do problema ([00:43:19](https://docs.google.com/document/d/1IaAGBs19f5HMZQGc3B9Aohhu6LJWmD-PmDdYpNTm5DA/edit?ouid=108913238464406425154#heading=h.rxow2ge9gd1j)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ug_a7By30bTOds75Dl-KDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 24, 2026

## **Willian / Aurelio - Transcrição**

### **00:01:58**

  

**Willian Dos Reis:** É,

**Aurelio Saraiva:** E aí, William, tudo bom?

**Willian Dos Reis:** tudo bem, cara? Contigo?

**Aurelio Saraiva:** Ótimo também, só um minutinho. Eh, beleza. Eh, cara, eu chamei para conversar aí o falei com o Mateus, ele sobre o semap ali, né? Aí eu tinha falado uns dias também aí com o ZN, né? E ele tinha comentado que inclusive vocês estavam com uma outra iniciativa aí de eh de automação do semp, não para para bloquear PR, mas para corrigir também, né? E aí eu queria eu queria ver, cara, eh como que tá isso, né? Porque eu acho que tem uma talvez uma sobreposição ou talvez a gente possa juntar esforço aí, tá? que eu tô com eh eu acabei construindo um, tá rodando alguns rep só pequenos, um agente autônomo 24x7, tá? Ele cria seu próprio backlog, né? Ele mesmo refina, ele mesmo executa, ele mesmo revisa, aberre e em alguns casos alta prova, se aprova sozinho.

**Willian Dos Reis:** replace

**Aurelio Saraiva:** Sim, 24 por7, né?

  
  

### **00:03:14**

  

**Aurelio Saraiva:** Tá aí trabalhando, né? E assim, e tem várias fontes de entradas de de dados, né?

**Willian Dos Reis:** Man

**Aurelio Saraiva:** Eh, tipo, ah, eu tenho tenho DP da BT, eu tenho o próprio Code base que eu busco, refector, filhes de segurança, eh, eh, cobertura de testes, né? Tem, eu busco tudo que eu puder ali dentro, ali, ele ele mesmo gera backlog, né, para ele mesmo, né? Data do d que eu vou usar para analisar log, dat dog para gerar iso de correção de problemas também. E sem grap era a minha próximo aí que era eh me conectar ao sem grap, né, por projeto, pegar os principais issos críticas, né, e fazer com que entrasse como backlog do agente, né, para ele refinar, executar e abrir o PR e fazer os processos todo, né, isso para lidar com passivo, né, não com o que entra novo ali no nos perras, né?

**Willian Dos Reis:** Entendi. É, cara,

**Aurelio Saraiva:** E aí eu queria entender como é que tá as coisas assim para ver se se até onde a gente tá se sobrepondo ou

**Willian Dos Reis:** tá.

**Aurelio Saraiva:** até onde a gente consegue se ajudar, onde coisas assim,

  
  

### **00:04:29**

  

**Willian Dos Reis:** A gente antes do incidente,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** a gente tava seguindo bastante o pace ali relacionado aos Security Gate CD, consequentemente eh por requests automáticos pros devits fazerem basicamente uma aprovação, né? Dado o incidente, a gente mudou o tracking, cara. a gente começou a trabalhar muito mais no fluxo de HT a gente então de explorabilidade mesmo. Então, tipo, daí a gente basicamente trocou de caminho, a gente tava indo para esse caminho, a gente trocou e tá bem avançado agora essa parte de testes de segurança ofensiva para se acidd, mas a gente tá cogitando também uma parada mais eh riskore based,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** sabe? Então, eh sob demanda de acordo com algumas variáveis. Eh, essa parte de propósito de correções direto no nos projetos, ela tá um pouco em hold, cara,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** mas ela ia iniciar com análises de code base mesmo. E os insumos principais seriam apontamento de segurança. Eh, a gente tava, até fiquei curioso como tu tá fazendo isso, porque tipo sounds like borning token, sabe? Porque tipo, parece que o fluxo inteiro tá gêntico, né?

  
  

### **00:05:48**

  

**Aurelio Saraiva:** do meu aqui. Sim,

**Willian Dos Reis:** É.

**Aurelio Saraiva:** 100% gênico.

**Willian Dos Reis:** Então, def, man,

**Aurelio Saraiva:** Claro, tem parte tem assim,

**Willian Dos Reis:** é API aqui ou é Uhum.

**Aurelio Saraiva:** tem bastante parte determinística, né? Mas,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** É a parte de gerar as correções é correções, refinamento, é agêntica,

**Willian Dos Reis:** Hum, entendi. Legal. Não, cara, assim, confesso que a gente tá basicamente,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** se a gente fosse ofertar hoje nos projetos dos devs correções, seria seria análises, não são agênticas, são agênticas, mas são do sem grap. a gente deu um hold na nossa atividade.

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** A nossa ideia era de fato começar a analisar o code based colocando várias e n variáveis dentro de cada contexto para daí tipo se determinasse o que trabalhasse,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** né? E então geraria um por request projeto. Mas tá em hold, cara.

  
  

### **00:06:38**

  

**Willian Dos Reis:** Não, a gente não tá avançando muito com essa parte, mas a proposta era que a gente iniciasse o MVP ali com o próprio Srap e depois a gente cogitar como cabe dado análise do code base em si, do projeto mesmo ali, que que poderia ser feito, né? Porque tipo, a gente sabe que o singrap ali no sash eh secreta,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** ele é determinístico e tipo não vai pegar bola business logic flows assim. Então essa aí a gente ia, tipo, a gente ia segregar assim, né, o joio do trigo. Coisas determinísticas seriam eh o próprio Sengrap, coisas mais lógicas de negócio, a gente ia colocar camada de a, mas em resumo, cara, a gente tá um pouco em hold disso, mas era uma coisa que a gente tinha gostado de tocar em algum momento, né? Porque não adianta bloquear a pipe e também não às vezes não trazendo nada de

**Aurelio Saraiva:** Ah.

**Willian Dos Reis:** agilidade pro Deb, tipo aprovar ou não, né? Porque lá no sem grap, uma parada legal é que ele tem eh scores de breakability change. Então, tipo, pô, se eu mexer nessa lib aqui, eu vou quebrar o código ou não vou?

  
  

### **00:07:40**

  

**Willian Dos Reis:** Ele mesmo sabe dizer, né?

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** E mesma coisa para SAS e CCR, cara. Basicamente você tá rodando, lá vai quebrar, né? Mas é isso, é isso que eu consigo te dizer agora.

**Aurelio Saraiva:** Tá legal. Eh, eh, ou assim, o agente aqui, tá, eu acho que mesmo agente, ele também não resolvi, por exemplo, os casos de falha de negócio, tá? Eh, o agente não não tem contexto suficiente para analisar, sabe? Ele vai analisar código em busca de falha de segurança em cima de eh em cima do que ele foi treinado ou para identificado no código, né? Tipo SKL injector, eh, alguma alguma operação que pode gerar alguma algum backdoor da vida, né? Mas ele não consegue determinar que eh tal end point aqui só o usuário X deveria ter acessar. Isso ele não consegue também não consegue fazer, né?

**Willian Dos Reis:** M.

**Aurelio Saraiva:** Acaba entrando numa outra outra vertente também, né? Isso é mais complexo de de analisar mesmo. A gente é eh seria mais complexo porque ele tem querer analisar múltiplas fontes, talvez de formação da CRD para conseguir determinar se aquilo ali é válido ou não, né?

  
  

### **00:08:50**

  

**Aurelio Saraiva:** Aí eu me pergunto até se o custo disso aí valeria a pena, né?

**Willian Dos Reis:** É do nosso lado, cara, a gente na parte de HT,

**Aurelio Saraiva:** Eh.

**Willian Dos Reis:** No. tua fala, mas a gente seguiu tipo 90% para caso de lógica.

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** Então, basicamente a gente,

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** eu encontrei um open search lá chamado PSDI, a gente começou a customizar, editar os agentes, alterar as lógicas de execução dele. E daí eu comecei a testar com IPI aqui e tipo esse agente pegou uns 10 casos de falha de lógica de negócio e de bola, cara. Então a gente pegou Bola, a gente pegou Idor e Massive DataLal,

**Aurelio Saraiva:** Uhhum.

**Willian Dos Reis:** que inclusive é um que eu tenho que apresentar pro Eduardo Costa hoje. Acho que tinha o André Pais, mas saiu e o pessoal me passou o nome dele.

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** Mas do nosso lado a gente tá tipo conseguindo muito mais coisa de de lógica de negócio

**Aurelio Saraiva:** Tá legal.

**Willian Dos Reis:** mesmo.

**Aurelio Saraiva:** Mas e mas aí como é que isso aí roda?

  
  

### **00:09:44**

  

**Aurelio Saraiva:** Roda uma é uma aplicação assim, como é que isso aí deu poderia usar esse eh daria pra gente usar esses inputs aí pra gente gerar

**Willian Dos Reis:** É.

**Aurelio Saraiva:** as eh mandar pro agente corrigir automaticamente?

**Willian Dos Reis:** Cara, eu acho que seria o fluxo ideal, dado que,

**Aurelio Saraiva:** Será?

**Willian Dos Reis:** tipo, palavrinha bonit left é nada de explorável, né? Tipo, é desenho e apontamento, mas é que a gente tá na direita que é tipo, pô, aqui foi testado que é explorável.

**Aurelio Saraiva:** Aham.

**Willian Dos Reis:** Então, sim, cara, eu entendo que sim, seria talvez até uma maneira mais inteligente da gente se incar as atividades, né,

**Aurelio Saraiva:** Tá legal,

**Willian Dos Reis:** ou mais rápida.

**Aurelio Saraiva:** porque tecnicamente, né, eh, o, o que precisaria era tipo, eh, se abrir uma ISO no repositório com uma label específica, o agente do próprio repositório pega aquela isso, ele meseme refina o que tá sendo pedido ali sobre o próprio code base dele, traça a estratégia de execução, executa, abre o PR, valid os testes, né? E e alguns projetos a gente pretende fazer automerge, né?

**Willian Dos Reis:** M.

  
  

### **00:10:47**

  

**Aurelio Saraiva:** Eh, porque são menos críticos, outros projetos com mais críticos. Aí o Dev só precisaria fazer um double check final em si, mas ele não teve que tocar em nada no código, né? Eh, então assim, eu posso eh basicamente seria abertura de uma iso, né? Então, se ach me parece que a gente poderia juntar as frentes aí, que é toda essa análise que vocês fazem, coletam aí, né, isso poderia ser usado para abrir issos, né? Eh, e essas iso auto vão automaticamente vão ser sendo executadas, corrigidas pelo pelos projetos, né? Porque o que me preocupa eh de algumas ferramentas da Brinds, tá? eh, automaticamente, eh, é que muitas vezes elas vão abrir pergas, eh, não vai resolver e vai delegar pro dev resolver, tá? Por exemplo, depende da bot, tá?

**Willian Dos Reis:** M.

**Aurelio Saraiva:** Depende da bot na creditos, tá? Por que que ninguém em mererge isso aí?

**Willian Dos Reis:** Угуm.

**Aurelio Saraiva:** Porque os PR falham, os PR quebram, sabe? Ele tá fora do padrão, quebra teste. O dev precisa pegar aquela brand, subir ali, corrigir, rodar os testes, verificar o que que rodou para então habilizar agora tá OK para eu conseguir fazer o merge e aprovar isso aqui, tá?

  
  

### **00:12:06**

  

**Aurelio Saraiva:** E aí, o que que eu fiz no caso do DP na bot, nos projetos que eu tô testando, eu tô desativando o DP na bot do dos repositório para ele abrir perrs. Eh, e eu deixo o próprio processo do agente eh diariamente, coletando, por exemplo, ah, me dá aí eh cinco issues críticas para resolver. Ele abre essas issos críticas, aí é o mando pra gente ou a gente resolve, entra no loop desenvolvimento e quando ele abre o PR, que era o Depend Bot ali, ele é um PR já foi passado e testado, validado em todos os pontos já, né? E aí me preocupa como que o Sencrep também faria esse processo, sabe? Seria um processo muito igual ao ao DP da B, tipo, ele só vai lá, faz um DIF e te vira aí se o teste funciona depois,

**Willian Dos Reis:** Cara,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** basicamente assim, é tipo, e graças a Deus ele tem algumas condicionais que é melhor do que o dependa da bot, que por exemplo esse breakability,

**Aurelio Saraiva:** Aham.

**Willian Dos Reis:** mas ainda tá nessa ainda tá nesse caminho de execução, né?

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** Eu entendo então que nesse teu fluxo argêntico tu já tem várias baterias de testes de validação, de confidência, de confidence, de breakability.

  
  

### **00:13:22**

  

**Willian Dos Reis:** Eu acho que na tua steck você já colocou eh validações para quando entregar aquele PR pro Dev já tenha mais tipo um um Q de segurança de não vai quebrar,

**Aurelio Saraiva:** Isso assim que já passou os testes,

**Willian Dos Reis:** né?

**Aurelio Saraiva:** passou todas as verificações, ou seja, tecnicamente eh rodou tudo, né? Se o deve quiser testar por conta própria no ambiente de de preview ou de stage, né? Ele pode fazer um teste, né? simp mandar direto ou ele dependendo da situação, ele pode só mergar ao PR e mandar paraa frente,

**Willian Dos Reis:** Cara, e agora falo até ponto de mercado. Eh, o Sengrap não é o primeiro no no mundo no momento tá fazendo isso,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** não é o first place, mas acho que ele tá em terceiro, quarto ali nessas partes de entrega de correção automática, agêntica, de apontamento de segurança. Tem outras que estão melhores,

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** tipo Snick da vida, mas eh nenhuma vai ter esse contexto de testes, de casas de teste, cara. Nenhuma.

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** Então, até falando com amigos meus assim, cara, ninguém tá usando propriamente os autofix, que se chama de ferramenta de segurança direto nos projetos, cara.

  
  

### **00:14:28**

  

**Willian Dos Reis:** Ninguém tá usando assim basicamente, cara. está usando é projeto muito básico ou a pessoa muito

**Aurelio Saraiva:** Aham. É por causa que tipo, eh, é difícil essa esse projeto aí ter que baixar o código fonte,

**Willian Dos Reis:** corajosa?

**Aurelio Saraiva:** entender como executa cada linguagem, cada stack, subir às vezes, porque às vezes precisa subir postgre, você precisa subir mongo, eh, local stack para fazer com que os testes os testes eh executem corretamente, né?

**Willian Dos Reis:** Mhm.

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** é, É complexo, né? Tipo, é por isso que eu eu fui pro caminho de vamos criar um agente no próprio repositório, né? Que autoexecuta, né? E valida isso, porque os o os perros do DP da Bote ao longo do tempo começar a ser inúteis dentro da Acreditas, né? Tá lá, ele só polui, né? O o que eu mais vejo é todo mundo sempre de vez em quando indo lá marcando tudo e arquivando, né? Esse é o comportamento padrão, né?

**Willian Dos Reis:** É um ele sobra runner dentro do próprio projeto assim para executar as alterações.

  
  

### **00:15:33**

  

**Aurelio Saraiva:** Eh, é um git rebel, né?

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** É um,

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** é um git. Então, ele eh ele roda o mesmo processo que rodaria um CI, tá? Só que aí eh dentro dele eu uso o open hands, né? Que é um contêiner de desenvolvimento ali conectado diretamente ao bedrock,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** né? Ele tem acerto ao código fonte e ele tem eh acesso full dentro do dentro desse contêiner para corrigir, editar o que ele quiser, né? Então aí ele edita, abre o PR, né? E dentro do próprio containê ele consegue rodar os testes também e entrar no loop de garantir que ele tá executando, né? Claro. E a eu botei alguma algumas trava aqui assim, né? Para de número de interações e budget, né? ele também não entrar no loop infinito lá de gastar R$ 200,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** 200 € numa eh num no fixer ali que não faz sentido.

**Willian Dos Reis:** É, entendi, cara.

  
  

### **00:16:36**

  

**Willian Dos Reis:** Entendi. E talvez até esses fluxos de HTS,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** open testes, eh, aqui a gente nem precisa se preocupar com o triagem um falso positivo, porque já foi explorado. Então, tipo, acho que você não teria preocupação do tipo, pô, isso aqui é, ah, isso aqui é falso positivo, ah, isso aqui é nuts, sabe? Vale? Eh, eu acho que é legal pensar em integrar. A gente tava com essa ideia, mas a gente queria primeiro entregar steck funcionar em produção,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** né? Ã, mas basicamente vai ser um dockerzinho roubando, rodando também. Então eu tenho local host aqui na minha máquina. O Braga também é offsex senior ali também tá testando. É, a gente tá fazendo alguns ajustes e a gente vai subir um docker, cara. É,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** até até em um mês acho que a gente acabou gastando assim, sei lá, a gente a gente rodou um mês e meio assim a full assim,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** eu acho que a gente gastou 300. Tipo, eu até perguntei, não soube responder, perguntei pro Evandro e pro Mateus, cara, você acha que isso aqui é muito ou pouco?

  
  

### **00:17:41**

  

**Willian Dos Reis:** Daí até falar: "Não, eu acho que é pouco. Dado que a gente acabou de ser de um incidente, qualquer coisa da LGPD, etc. É bem mais caro, né? Mas aí também eu fiz uma parada,

**Aurelio Saraiva:** Se

**Willian Dos Reis:** não sei se é muito certo, eu fiz o eu fiz o cloud Cli trabalhar como um proxy, daí eu consegui colocar na aplicação como se fosse S. de requisições API. E daí eu consegui colocar paralelismo. Daí eu não sei como que tu tá usando. Tu tá colocando, tá usando API, API King mesmo ou tipo, tá usando o cloud Cli?

**Aurelio Saraiva:** E não,

**Willian Dos Reis:** Como que é?

**Aurelio Saraiva:** eu uso o badrock WS diretamente,

**Willian Dos Reis:** Ah, tá, entendi, cara.

**Aurelio Saraiva:** tá? Eu tô é assim, eu tô usando outro modelo,

**Willian Dos Reis:** Entendi.

**Aurelio Saraiva:** não tô usando o cloud. O cloud tem limitação de IP aqui. Sai muito caro, né? O uso do IP aqui, né? O Bedrock com outros modelos.

**Willian Dos Reis:** É.

  
  

### **00:18:27**

  

**Aurelio Saraiva:** Cara, eu tô usando o Sony 4, eh, não 4.5, né, que é o que tá disponível na WS.

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** E os resultados são muito bons. Eu ainda não testei ainda da GLM, né? Eh, e o Caminho também que tá com resultado muito bom,

**Willian Dos Reis:** 5.2.

**Aurelio Saraiva:** mas assim, tá lá disponível, dá para usar, né, com 1 démo do do valor da do cloud, né?

**Willian Dos Reis:** Ja.

**Aurelio Saraiva:** E tá lá assim, eu posso testar inúmeros modelos, né, para cada tarefa diferente, né?

**Willian Dos Reis:** Entendi,

**Aurelio Saraiva:** Então tá rodando ali,

**Willian Dos Reis:** entendi. Tá,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** tá, cara. Eu vejo duas pontas, né? Uma assim, tipo, quanto teu agente pode trabalhar em coisas que talvez ele não deva, né? E essa outra oportunidade também dos pentestes, cara. Eh, se você tiver algum alguma proposta de execução, já posso ajustar o Miro aqui com o Braga pra gente cogitar esse autofix aí e para pente testes. E a gente já tem uma fila,

  
  

### **00:19:30**

  

**Aurelio Saraiva:** Tá.

**Willian Dos Reis:** cara, já tem sei lá, uns 12 que a gente pegou e a gente vai começar a fazer kickof com as áreas para estabelecer o processo em algum

**Aurelio Saraiva:** Tá, mas a gente consegue,

**Willian Dos Reis:** momento projetar

**Aurelio Saraiva:** mas a gente dúvida, a gente consegue ter uma IPI que pelo nome do do

**Willian Dos Reis:** isso.

**Aurelio Saraiva:** repositório me eh eu consiga filtrar. Cara, o que que é o que que é importante eu fazer autofix ali que de informação?

**Willian Dos Reis:** fala do lado da aplicação que a gente tá fazendo.

**Aurelio Saraiva:** Isso do lado do do da aplicação, é tipo algum edu essas informações,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** né, para para ele gerar, por exemplo, gerar backlog pro agente resolver e abrir os per, né?

**Willian Dos Reis:** Tá você chamar IPI,

**Aurelio Saraiva:** É isso que eu digo,

**Willian Dos Reis:** né?

**Aurelio Saraiva:** né?

**Willian Dos Reis:** Tá, cara. A aplicação tem IPI, sim. A gente customizou n coisas.

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** por exemplo, antes não tinha como a gente cadastrar o nome do repositório e eu entendo que é crítico ter o nome do repositório e parece que para você

  
  

### **00:20:25**

  

**Aurelio Saraiva:** Sim, porque eu tô rodando no repositório,

**Willian Dos Reis:** também é pertinente.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** É, e eu nem sabia disso. Então, eh, isso já tá parcialmente pronto.

**Aurelio Saraiva:** É.

**Willian Dos Reis:** Eu preciso ver se a chamada API tá vindo essas informações, tipo, tá vindo o rapponame, eh, porque eu acho que talvez tá vindo os atributos padrão. Eu só preciso ver naquele end point ali de consulta da aplicação,

**Aurelio Saraiva:** Mhm.

**Willian Dos Reis:** eh, se tá vindo todos os valores necessários,

**Aurelio Saraiva:** M.

**Willian Dos Reis:** eu posso compartilhar contigo e talvez até dê um gás aqui com Braga, porque a gente quer subir isso prestage para testar. Yeah. Tá,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** cara. Só que também eu tô bem, eu tô bem recioso de ficar usando a IPI do Cláudio. É tipo muito, é muito caro, cara. E a gente tem mais de 20 agentes trabalhando em paralelismo. Daí eu falei, velho,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** isso aqui vai dar um custo pra gente aqui. Alguém uma hora vai encher o saco, essa parada vai travar aqui e eu tô ferrado, né?

  
  

### **00:21:21**

  

**Willian Dos Reis:** Então eu não sei, cara. Eu vou até pensar até ajustar essa aplicação para talvez usar o bedad rock, cara. E eu queria testar o GLM. Talvez eu teste chame o bad rock. e faça testar o

**Aurelio Saraiva:** Uhum. Tá.

**Willian Dos Reis:** GLM.

**Aurelio Saraiva:** O assim, eh, eu na eu saio de férias hoje, tá?

**Willian Dos Reis:** Ô, junto com o

**Aurelio Saraiva:** Sim. É, é, saiu,

**Willian Dos Reis:** Felipe.

**Aurelio Saraiva:** Felipe hoje, mas eu já volto já na segunda que vem, tá? Eu fico só cinco dias fora, tá? Eh,

**Willian Dos Reis:** Tá, dá tempo da gente pensar aqui,

**Aurelio Saraiva:** eu isso, isso.

**Willian Dos Reis:** cara.

**Aurelio Saraiva:** Eu puxei, puxei você para conversar, mas para compartilhar a ideia, entender o projeto aí, tá? Eh,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** até para para você ficar ciente, por exemplo, né? E e aí a gente vê se o que que a gente consegue juntar esforço aqui, né? E conectar.

  
  

### **00:22:06**

  

**Aurelio Saraiva:** Aí a gente volta depois ali na na primeira semana de agosto, eu já tô de volta, né? E aí a gente conversa com mais detalhes,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** eh, como colocar algumas coisas execução, é mais é para pra gente compartilhar para evitar que eh overhead também,

**Willian Dos Reis:** Overlap, né?

**Aurelio Saraiva:** né, e sobreposição de de atividades aí,

**Willian Dos Reis:** overhead. Tá.

**Aurelio Saraiva:** tipo, e eu tô com esquema aqui, eu tô com esquema que eu validei,

**Willian Dos Reis:** É.

**Aurelio Saraiva:** eh, que eu consigo distribuir esse esse agente, né, em vários repositórios quase que instantaneamente. ente, né,

**Willian Dos Reis:** Hum. Ó, a gente tá rodando pure rap, então.

**Aurelio Saraiva:** por, né, por cada

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** repositório.

**Willian Dos Reis:** Tá. Aí se eu quisesse testar em dois, três appos de segurança, cara, como que eu poderia fazer?

**Aurelio Saraiva:** Eh, daria para testar, tá? Eu vou passar o repositório para você

**Willian Dos Reis:** Boa. Ia pedir isso porque, cara,

**Aurelio Saraiva:** aqui.

  
  

### **00:23:05**

  

**Willian Dos Reis:** a tem as quatro aplicação aqui em segurança, duas do meu time. Talvez a gente já consiga até testar esse fluxo aí parcialmente,

**Aurelio Saraiva:** Deixa eu ver.

**Willian Dos Reis:** que isso resolve um problema sério de tipo o deve nunca aprovar os por requests propostos.

**Aurelio Saraiva:** Sim. Nunca parava

**Willian Dos Reis:** É, então eu também até não acelerei lá o sem grap,

**Aurelio Saraiva:** mesmo.

**Willian Dos Reis:** as outras coisas que eu sabia, cara, eu vou cair numa hora aqui que vão falar que é cultura, daí eu vou ter que treinar cultura, daí eu ten que ficar cobrando para provar.

**Aurelio Saraiva:** Cara,

**Willian Dos Reis:** Eu falei,

**Aurelio Saraiva:** e toda vez que eu tenho que mexer,

**Willian Dos Reis:** eu acho que não é o caminho

**Aurelio Saraiva:** toda vez que eu tenho que alguém fala mexer,

**Willian Dos Reis:** certo.

**Aurelio Saraiva:** tenho que mudar a cultura, cara, eu p\*\*\* esse negócio não vai paraa

**Willian Dos Reis:** Então,

**Aurelio Saraiva:** frente.

**Willian Dos Reis:** eu já sei que já colocou n pessoas, não é mais uma ou duas, já é ní complicou, cara.

**Aurelio Saraiva:** Sim.

**Willian Dos Reis:** Tá,

**Aurelio Saraiva:** Ó,

  
  

### **00:23:56**

  

**Willian Dos Reis:** entendi.

**Aurelio Saraiva:** é esse projeto aí, tá? eh não está tão eh assim, eu tenho uma holles lá da do Bad Rock, tá? Eh, eu ainda não liberei ela para para todos os repositórios ainda, tá? H,

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** deixa eu ver aqui. Só um minutinho. Tô acho.

**Willian Dos Reis:** Tá muito quente aí,

**Aurelio Saraiva:** Ah,

**Willian Dos Reis:** Valência,

**Aurelio Saraiva:** quente é uma palavra forte. Tá bem inferno. É mais pro inferno aqui.

**Willian Dos Reis:** cara. Você acha que Málaga é mais fresco ou mais quente?

**Aurelio Saraiva:** Málaga é mais quente. É mais quente que aqui.

**Willian Dos Reis:** Mais quente.

**Aurelio Saraiva:** Sim.

**Willian Dos Reis:** Ah, que doideira.

**Aurelio Saraiva:** Acho.

**Willian Dos Reis:** Beleza.

**Aurelio Saraiva:** Cadê o meu? Pera aí. Ah, aqui eh nesse terraform aí, tá? do da WS tem a lista de repositório que o badh bedrock do agente tá tá autorizado a a trabalhar, tá?

  
  

### **00:25:19**

  

**Aurelio Saraiva:** Eh, tá com restrição aí, né? Porque eu não queria liberar ele para todos os repositórios, que eu tava ainda testando muita coisa ainda, né? E mas eu pretendo deixar um asterisco ali,

**Willian Dos Reis:** Так.

**Aurelio Saraiva:** né? Na assim que eu voltar de de férias, né? E aí, eh, então assim, se você quiser testar essa semana alguma coisa, você vai precisar um repositório, tem que botar o nome do repositório ali, tá? E aí o link que eu te mandei acima do workflow, tá? Eh, você consegue iniciar o workflow automaticamente ali, né, mandando executar e você consegue digitar o nome do repositório, tá?

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** Que que o workflow vai fazer, tá?

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** ele vai acessar o teu repositório e vai copiar o os workflow do agente eh pro repositório, tá? Ele vai sincronizar, tá, com as configurações e tudo mais, né? E é ali e aí ali nessa segurização, automaticamente ele já começa a rodar a cada 6 horas já, né? Eh, gerando backlog e refinando e e executando, tá?

  
  

### **00:26:25**

  

**Willian Dos Reis:** E esse backlog é consultável ou fica só no contexto dele?

**Aurelio Saraiva:** Eh, fica eh o backlog sempre abre uma iso, então tudo é orquestrado via isso, né? Ele sempre abre isso e aí ele vai gerenciando o estado com labels, né? Então os labels eu vou sabendo, né? E os comentários aí vai tendo comentário pela própria ISO, inclusive do custo que gerou aquele eh aquela ISO. Eu eu eu comento lá na quanto que quanto que gerou de custo,

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** Uma

**Aurelio Saraiva:** Eh, e aí ele vai registrando tudo ali, né?

**Willian Dos Reis:** última ideia, cara, dado que todo o sistema de triagem do SRAP, até algumas correlações se é público ou não, e já tá linkado com os próprios projetos do GitHub, a gente já criou aquelas páginas do Developer Hub. Você acha que o Developer Hub com os apontamentos dele lá já não poderia ser insumo pra gente? Lá já tem o deparo do projeto e todos os apontamentos do Sengrep já

**Aurelio Saraiva:** Uhum. Eh,

**Willian Dos Reis:** triados.

**Aurelio Saraiva:** poderia, tá?

  
  

### **00:27:30**

  

**Aurelio Saraiva:** Eu não cheguei a olhar com tanto detalhe lá no no develop, né, para ver se ele traz insumo suficiente, né, para ele conseguir gerar um discover, né, porque às vezes é eh porque se tiver às vezes só uma uma frase a lib para libha de segurança xpto,

**Willian Dos Reis:** อ

**Aurelio Saraiva:** né, eh talvez não seja eh o insumo suficiente, né? Ah, às vezes eu preciso que ele traga eh, cara, que parte do código você enxergou esse esse problema, sabe? Às vezes a falha, né? Então, talvez às vezes eu preciso de um pouco mais de contexto pro agente conseguir se localizar, né, e resolver, né? Claro,

**Willian Dos Reis:** É

**Aurelio Saraiva:** quando é atualização de biblioteca, né, é mais rápido, né?

**Willian Dos Reis:** aum.

**Aurelio Saraiva:** Eu só coloco lá qual que é o o a criticidade, né? onde que tá listada a falha de segurança, qual que é a correção e ele simplesmente ele executa, né? Mas quando é uma alguma falha no código, às vezes eu preciso trazer contexto de informação,

**Willian Dos Reis:** Tá,

**Aurelio Saraiva:** né, cara?

  
  

### **00:28:31**

  

**Aurelio Saraiva:** Eh, onde que você achou isso no código, né?

**Willian Dos Reis:** tá. Eh,

**Aurelio Saraiva:** O que que significa isso,

**Willian Dos Reis:** acho que o rangm ali não é tão profundo.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** Ele aponta o arquivo, ele fala a linha e ele dá um texto genérico assim. Pode, pode não ser o suficiente pro modelo, cara.

**Aurelio Saraiva:** É, podemos fazer um teste, mas eh quanto mais quanto mais detalhes

**Willian Dos Reis:** Tá. Não, qualquer outra coisa eu compartilho as condicionais. É. Tá.

**Aurelio Saraiva:** eh

**Willian Dos Reis:** Acho que talvez depois até quando você voltar eu compartilho todas as condicionais impostas ali e daí talvez tu pega direto tudo sem grap em si, não daqui.

**Aurelio Saraiva:** tá legal? É porque a hora que eu voltar também eu vou conectar o meu datadog,

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** tá na própria aplicação,

**Willian Dos Reis:** Ver assim.

**Aurelio Saraiva:** que aí eu devo começar a consumir log do datadog, né, em busca de log de erros,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** eh, e em busca de problema de dados PI também para corrigir

  
  

### **00:29:22**

  

**Willian Dos Reis:** Hum. Isso aí é complicado, tá? Eh, uma pergunta, cara, esse seu projeto, a ideia dele é ele ser o padrão de correção automática de PR agêntico ou isso aqui é um foco de segurança ou segurança só é um dos focos

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** dele?

**Aurelio Saraiva:** ele tá, ele tem um objetivo de ser um agente loop eh de

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** manutenção, tá?

**Willian Dos Reis:** Угуm.

**Aurelio Saraiva:** de manutenção, cara, existe um monte de coisa que a gente não consegue priorizar no dia a dia, tá? Cobertura de teste, tá?

**Willian Dos Reis:** Amen.

**Aurelio Saraiva:** Refactor na aplicação com código duplicado, eh, atualização de bibliotecas, falhas de segurança, problema no log, sabe? Às vezes eu tenho point data do retornando quintos lá e o dev,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** se não tiver volumetri, o dev nunca vai saber e vai se preocupar em resolver,

**Willian Dos Reis:** E

**Aurelio Saraiva:** sabe? Então, eh eh eu tô olhando por essa vertente. Eh eu não acho que o agente ele tá preparado para ser um y loop de feature, tá?

  
  

### **00:30:30**

  

**Aurelio Saraiva:** Para features novas assim, sabe? Feature novo. Ah, tem que colocar talvez um botão na tela, criar um end point novo, pode evoluir, tá? Mas eu não acho que tá nesse nível ainda, porque eu acho que precisa de muito mais coisas ali para eh mais camadas, né? Até porque eu não consigo usar o Harl ali, né, para ter uma ideia, né, o Harl pessoal, porque o Harl também por duas razões,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** né? O Harl foi feito exclusivamente por Cloud, né? E cara, não funciona badrock, né? E o outro é que o HN tem um monte de trava e bloqueio pro desenvolvedor, né? Para e assim aí aqui eu tô rodando,

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** o cara faz tudo que você puder para resolver. Você tá dentro de um ambiente com acesso root, né? E você tem acesso para fazer o que o que você quiser dentro desse

**Willian Dos Reis:** Entendi, cara. Entendi.

**Aurelio Saraiva:** contêiner.

**Willian Dos Reis:** E por exemplo, quest, deu tempo.

  
  

### **00:31:23**

  

**Willian Dos Reis:** Eh, se cara e se ele faz alguma coisa que ele não deveria ou ele luc demais assim, tu tem alguma condicional para pegar nesse contêiner

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** isolado?

**Aurelio Saraiva:** assim, tem testes, tá? Os testes que em si ele vão acabar passando. O dev ainda tá no no caminho crídico de fazer o merge, tá? Eh, e eu coloquei alguma algumas travas de segurança para alguns repositórios, algumas PEF crítico dentro do repositório, tá? Eu não deixo a gente editar nada no ponto Git,

**Willian Dos Reis:** M.

**Aurelio Saraiva:** no GitHub Codeer, tá? Eh, e eu poderia colocar outros PEFs que dentro da que são padrões de aplicações que eu consideraria que o agente não deveria editar, tá? Porque assim, se eu permite editar code o GitHub,

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** eu permito com que ele faça bypass em configurações, em regras, né?

**Willian Dos Reis:** Roube teu

**Aurelio Saraiva:** Mais então rouba o repositório,

**Willian Dos Reis:** repositório,

**Aurelio Saraiva:** faz alguma coisa. Então tem alguma tem algumas restrições ali, tá?

  
  

### **00:32:21**

  

**Aurelio Saraiva:** dentro de alguns limites. Mas assim,

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** se ele viajar no código, né, e sei lá, escrever uma lógica aleatória lá, né, eh, ainda não tenho 100% de garantia que ele não vai conseguir fazer isso, né? O que eu tenho feito é, cara, queria eh abra eixos,

**Willian Dos Reis:** Так.

**Aurelio Saraiva:** né, de resoluções pequenas, muito pequenas. Então os códigos que geralmente ele tá abrindo PR, cara, são eh são pouquíssimos arquivos sendo editado, né? Não é um PR com 10 arquivos, cara. É um PR que no máximo dois arquivos. Yeah.

**Willian Dos Reis:** Legal. Yeah. Isso é bom.

**Aurelio Saraiva:** muitas vezes,

**Willian Dos Reis:** Vai

**Aurelio Saraiva:** né, para poder ser rápido para revisar,

**Willian Dos Reis:** facilitar.

**Aurelio Saraiva:** né, e ter um contexto muito delimitado e isolado, né, para ele não para ele não viajar muito, né?

**Willian Dos Reis:** É massa. Massa. E uma camada do Code Rabbit analisando ele já tá, né? Acho que já tá no GitHub.

  
  

### **00:33:14**

  

**Willian Dos Reis:** Code Rabit já tá olhando,

**Aurelio Saraiva:** Não,

**Willian Dos Reis:** né?

**Aurelio Saraiva:** eu tava querendo usar, mas a gente não contratou o C R ainda,

**Willian Dos Reis:** Não. Beleza, cara. Eu entendi.

**Aurelio Saraiva:** mas eu tô esperando,

**Willian Dos Reis:** É um agente loop de manutenção,

**Aurelio Saraiva:** mas eu tô esperando o Cold Rapt.

**Willian Dos Reis:** tá? É, não acho que vai ser bom isso aí. Aa mais você falou que é pequeno. Tá bom, beleza, cara. Eu anotei aqui,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** eu vou falar com Braga hoje. Eh, mas eu acho que o o melhor ganho aqui é tipo, dado que um Pest HT já é explorável e a gente tem informação mínima para preencher, eu acho que já é o suficiente para compartilhar com o agente que tu desenvolveu. E daí cai no fluxo seu de correção do código paraa proposta lá. Legal.

**Aurelio Saraiva:** Tá.

**Willian Dos Reis:** Eu vou vou trabalhar nessa proposta,

**Aurelio Saraiva:** E uma outra dúvida, eh, e outra coisa,

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** o o os alunos tinha comentado que provavelmente o sem grap seria uma, uma alternativa melhor que o dependa da bot.

  
  

### **00:34:09**

  

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** Ah, sem dúvidas,

**Aurelio Saraiva:** isso isso confirma confirma esse esse pronto aí

**Willian Dos Reis:** cara. Sim, cara. Assim,

**Aurelio Saraiva:** assim.

**Willian Dos Reis:** eh, até na última empresa eu tive que colocar tudo GitHub Advance Security, cara.

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** Só que a gente tinha o Fortify e o Sneak antes e o Sonar Cup também. E tipo assim,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** Fortify é horrível, cara. Mas tipo, Dependot, primeiro assim, cara, eu não tive boas experiências com Depend Boot. Eu não gostei muito de trabalhar com ele, por mais que ele tá tudo na mesma tela lá do do GitHub, etc. E o advisor dele da do do gás é incrível, mas assim, eu não gostava de trabalhar com ele, cara. E aqui aqui formalmente ele não é o nosso nosso padrão, né? O padrão ali de fato ali para SA é o sem grap. E tem trabalhado muito bem,

**Aurelio Saraiva:** Tá legal.

**Willian Dos Reis:** cara. Tem trabalhado muito bem,

**Aurelio Saraiva:** Tá legal.

  
  

### **00:34:57**

  

**Willian Dos Reis:** velho.

**Aurelio Saraiva:** Eu acho que na no volta então aí a gente pode ver de eu substituir o Depend Bot ali, tá?

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** Pelo pelo Srap para gerar os update de segurança também ali de de bibliotecas, tá? para ele manter isso atualizado também,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** tá? Aí sim, se a gente chega no padrão que faz sentido, tá? A gente consegue instalar o agente em vários repositório, a gente pode desligar o DP da BO bot para não ficar gerando ruídos, né? Eh,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** e colocar o sem grap como ali, porque hoje o P na bot tá gerando ruído demais na no na lista de porrecast,

**Willian Dos Reis:** É,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** e eu acho que basicamente não tá desligado porque o pessoal falou, algumas pessoas me falaram que o pessoal gostava de usar, só que eu também falava, cara, isso aqui vai dar overlap com sem grap e,

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** tipo, as pessoas vão estar olhando fontes distintas. Daí eu falei: "Ah, beleza, mas já é pago, já tá no contrato".

  
  

### **00:35:52**

  

**Willian Dos Reis:** Enfim, cara, talvez aqui até a gente tem até uma parada legal para analisar aqui, ó. Deixa eu te mostrar. A gente vai postar só segunda-feira. Isso aqui, cara, a gente já consegue dizer a quantidade de aqui mesmo no Developer Hub, a gente criou progressão de vulnerabilidades, cara. Então, tempo de exposição,

**Aurelio Saraiva:** Угу.

**Willian Dos Reis:** sei lá, qual que é um projeto que você já trabalhou com esse agente?

**Aurelio Saraiva:** Bo per eh

**Willian Dos Reis:** Pero, ô,

**Aurelio Saraiva:** persona.

**Willian Dos Reis:** Perso é, é bom. É esse aqui, né? Tá. Então,

**Aurelio Saraiva:** Aí ó,

**Willian Dos Reis:** não sei porque não trouxe aí,

**Aurelio Saraiva:** tem nada aí,

**Willian Dos Reis:** ó. Tá vendo?

**Aurelio Saraiva:** ó.

**Willian Dos Reis:** Calma. Então, aqui talvez a gente consiga, a gente já vai ter as métricas, cara. de correção, né? Então, acho que a gente já tem como até mostrar isso. É porque esse aqui começou a contar 24 de julho, o pessoal não conseguiu fazer um retroativo do do dos valores do Sengrap.

  
  

### **00:36:39**

  

**Aurelio Saraiva:** Aham.

**Willian Dos Reis:** E, por mais que a gente tá tentando ver, mas tipo, de agora paraa frente a gente já vai conseguir dizer se os gráficos estão subindo ou descendo. Cara,

**Aurelio Saraiva:** Mas esse número ali lateral que é 12 vulnerabilidade que tava

**Willian Dos Reis:** deixa eu voltar aqui, cara.

**Aurelio Saraiva:** ali,

**Willian Dos Reis:** Person. Lembrando que esse aqui começou a contar ontem, tá? Personou, que a gente quer esperar

**Aurelio Saraiva:** mas esse essa linha vermelha aí é 11xos abertos de

**Willian Dos Reis:** 11.

**Aurelio Saraiva:** problemas.

**Willian Dos Reis:** 11 no pur. Daí se a gente pular aqui, ó, deixa eu ver aqui. Pures. Ah, tá. Nossa, agora que eu vi que tá sem. Você sabe qual que é a tribo?

**Aurelio Saraiva:** Ah, tribo agora, cara.

**Willian Dos Reis:** Não, car,

**Aurelio Saraiva:** Cara,

**Willian Dos Reis:** esquece,

**Aurelio Saraiva:** nem sei que tribo, mas tá.

**Willian Dos Reis:** esquece. É,

**Aurelio Saraiva:** Esse negócio tá desatualizado.

  
  

### **00:37:29**

  

**Willian Dos Reis:** o person eu já vi que é complicado, né?

**Aurelio Saraiva:** É.

**Willian Dos Reis:** Ué,

**Aurelio Saraiva:** Eh, faltou. Quer ver? Você marcou ali.

**Willian Dos Reis:** person

**Aurelio Saraiva:** Ué,

**Willian Dos Reis:** aqui.

**Aurelio Saraiva:** ali, ó.

**Willian Dos Reis:** É,

**Aurelio Saraiva:** Caramba, ele podia priorizar o nome,

**Willian Dos Reis:** não funcionou muito bem o filtro.

**Aurelio Saraiva:** né, da da app.

**Willian Dos Reis:** É aqui, ó. Daí ele tem as 11 aqui, ó.

**Aurelio Saraiva:** Ah, todos são meu aí.

**Willian Dos Reis:** Tudo alto de SAT.

**Aurelio Saraiva:** Ah, é tudo meu,

**Willian Dos Reis:** É,

**Aurelio Saraiva:** é tudo é tudo falha minha,

**Willian Dos Reis:** então sabe o que seria

**Aurelio Saraiva:** porque eh ó,

**Willian Dos Reis:** legal?

**Aurelio Saraiva:** é tudo meu, isso é tudo agente, tá vendo? O agente de desenvolvimento, agente de fix, agente de discovery, né? Isso eu inclusive abri um ticket, tá? Porque o que acontece?

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** A gente tá classificando o secret escrito dessa forma no Cai como uma falha de segurança, tá?

  
  

### **00:38:25**

  

**Willian Dos Reis:** M.

**Aurelio Saraiva:** E e isso pra gente é comum, tá? A gente fazer esse tipo de coisas, né? Porque eh senão eh a o custo de manutenção, se a gente tiver que passar cada círculo que a gente tá usando no nosso C interno é muito é muito alto o custo de manutenção,

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** É isso

**Aurelio Saraiva:** Sim. Isso aí o que o que que tá dizendo,

**Willian Dos Reis:** aqui.

**Aurelio Saraiva:** né? Eh, ele tem acesso à secret da ORG, tudo que tá disponível no repositório, né?

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** Dentro do dentro do agente, né? Então não preciso especificar. eh variável ou avariável, né?

**Willian Dos Reis:** Tá, ó, aqui ele dá um até um exemplo, tá? É aqui, ó. Seria esse autofix, cara. Cadê? Ó, analyzed fix aqui, ó. Opix PR.

**Aurelio Saraiva:** É, ele não consegue abrir ao fix. Aí ele não teria, ele teria que acessar outro repositório para descobrir as variáveis.

  
  

### **00:39:27**

  

**Willian Dos Reis:** Será?

**Aurelio Saraiva:** Abre aí pra gente

**Willian Dos Reis:** É, ele não vai fazer nada,

**Aurelio Saraiva:** ver.

**Willian Dos Reis:** quer dizer, só vai aparecer lá, tá? Deixar esse link contigo,

**Aurelio Saraiva:** Mas é assim, esse é esse é um tipo de problema, tá? Inclusive a gente tá replicando ele em todos os repositórios, tá? Porque assim, todos modelo de workflow,

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** né, que a gente tá compartilhado, que a gente tá distribuindo na Creditas, tá? Eh, meio que a gente usa esse padrão críticas inteiro, né? Então,

**Willian Dos Reis:** Так.

**Aurelio Saraiva:** eh, qual as padronizações que, por exemplo, o Rafael postou uma padronização de workflow ali do do núcleo, né? Aonte ali. Eu tinha postado no começo da semana a padronização do Cotlin. A gente vai postar também na sequência de Dnet e Typescript e padronização também, né? E todos eles vão receber o mesmo tipo de de estrutura, né? Ou seja, né? Esse problema vai aparecer em todos os repositórios, né?

  
  

### **00:40:28**

  

**Willian Dos Reis:** Hum, entendi, cara. Vai explodir isso aqui,

**Aurelio Saraiva:** Vai explodir,

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** tá?

**Willian Dos Reis:** Tá aí é mezinho ali. Tá, mas assim é como inerit mesmo. Reable iner to know it. Ah, tá beleza. Tá bom, cara. Beleza, mas só mostrar aquela parte do developer hub, porque dali não sei se algum momento você já tá tirando métrica de correção por projeto, já respeitando as triagens e, né, as severidades que a gente tá trabalhando, dá para usar aqueles números lá dos projetos que estão apresentando lá também, tipo, ah, sei lá, corrigir 30,

**Aurelio Saraiva:** Tá legal.

**Willian Dos Reis:** 40, 50, 70%, 1000,

**Aurelio Saraiva:** Uhum. Legal. Legal.

**Willian Dos Reis:** 2000.

**Aurelio Saraiva:** Podemos usar isso aí. E o ele fez o Auto Fix, hein,

**Willian Dos Reis:** Deixa eu ver aqui, cara.

**Aurelio Saraiva:** cara? Se ele conseguir fazer auto fix, negócio é muito mágico.

  
  

### **00:41:19**

  

**Aurelio Saraiva:** Mas assim,

**Willian Dos Reis:** Cara,

**Aurelio Saraiva:** porque assim,

**Willian Dos Reis:** ele tá open autofix.

**Aurelio Saraiva:** eu eu porque eu porque eu queria saber o como que ele vai se descobrir,

**Willian Dos Reis:** Eu vou até no projeto lá direto ver.

**Aurelio Saraiva:** qual que é a as variáveis que ele tá usando aí.

**Willian Dos Reis:** Vamos ver aqui. Eu vou direto no GitHub que às vezes já aparece lá também.

**Aurelio Saraiva:** OK. Se ele resolver isso aí, olha, a esse autofix aí é melhor, é melhor que é melhor usar o autofix aí do que o agente.

**Willian Dos Reis:** Cara, tá lá 877. Não.

**Aurelio Saraiva:** Deixa eu ver aqui. seu PR.

**Willian Dos Reis:** 877 open by sem grab cod creditas bot replace

**Aurelio Saraiva:** Vamos ver aqui. Ou seja,

**Willian Dos Reis:** security

**Aurelio Saraiva:** ele removeu a permissão de secret do workflow.

**Willian Dos Reis:** que remova a o

**Aurelio Saraiva:** A solução dele foi remova ninguém usa mais

**Willian Dos Reis:** secret é então

**Aurelio Saraiva:** nada. Então, se aplicar esse, se aplicar esse autofix aí quebra o pipeline em todo

**Willian Dos Reis:** cara bah que

  
  

### **00:42:24**

  

**Aurelio Saraiva:** mundo,

**Willian Dos Reis:** m\*\*\*\* é tô olhando aqui

**Aurelio Saraiva:** porque eu teria que especificar cada variável uma a um,

**Willian Dos Reis:** replace.

**Aurelio Saraiva:** né?

**Willian Dos Reis:** É, então não deu,

**Aurelio Saraiva:** É, eu tinha até aberto um ticket e aí,

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** tá? Eu não sei se abriu no local certo, tá? Eh,

**Willian Dos Reis:** Uhum.

**Aurelio Saraiva:** pra gente eh marcar esse cara aí como um falso positivo, né, dentro da nossa estrutura,

**Willian Dos Reis:** Ah,

**Aurelio Saraiva:** né?

**Willian Dos Reis:** você abriu um ticket paraa nossa fila aqui de Ah,

**Aurelio Saraiva:** Sim.

**Willian Dos Reis:** tá. Deixa eu eu vou checar então,

**Aurelio Saraiva:** É, eu não sei se era tá em si.

**Willian Dos Reis:** cara.

**Aurelio Saraiva:** Deixa eu ver onde que eu abri, cara. Põe de sec, tá? Mas

**Willian Dos Reis:** Ah, eu achei aqui desabilitar validação de secrets inering.

**Aurelio Saraiva:** Ah, tá. Achou

**Willian Dos Reis:** É o,

**Aurelio Saraiva:** boa?

  
  

### **00:43:19**

  

**Willian Dos Reis:** é aqui, ó. Aurélio Sar request via portal. Meter o none em tudo aqui.

**Aurelio Saraiva:** O none, eu meti o nome é onde

**Willian Dos Reis:** Em tudo aqui. Deixa eu compartilhar a tela.

**Aurelio Saraiva:** mesmo?

**Willian Dos Reis:** Foi nono em tudo do chamado.

**Aurelio Saraiva:** Formado integração, mas eu acho que não tinha essa coisa no chamado no ticket.

**Willian Dos Reis:** É, não tinha.

**Aurelio Saraiva:** Não, acho que não tava nem obrigatório.

**Willian Dos Reis:** Tá

**Aurelio Saraiva:** Talvez, talvez eu não,

**Willian Dos Reis:** calma.

**Aurelio Saraiva:** acho que no ano como o gira preenche, tá? Mas provavelmente eu não,

**Willian Dos Reis:** É.

**Aurelio Saraiva:** ou tava com opcional e eu preenchi só o que era

**Willian Dos Reis:** Ah, então talvez eu tenha que falar com Ah,

**Aurelio Saraiva:** obrigatório,

**Willian Dos Reis:** não, tá com obrigatório mesmo. Eu vou ter que falar com bariel, então. Tá beleza,

**Aurelio Saraiva:** tá?

**Willian Dos Reis:** cara.

**Aurelio Saraiva:** Porque ele pedia,

**Willian Dos Reis:** Deixa que eu pego esse caso aqui,

  
  

### **00:44:17**

  

**Aurelio Saraiva:** ele pedia só para mandar o o ID do,

**Willian Dos Reis:** o bloqueio,

**Aurelio Saraiva:** o ID do fix,

**Willian Dos Reis:** né?

**Aurelio Saraiva:** né? Do fix não, do da falha, né?

**Willian Dos Reis:** Não, beleza. Pode deixar que eu que eu dou uma olhada nesse aqui, tá?

**Aurelio Saraiva:** Isso. Beleza. Vamos dar uma olhada assim, talvez a gente tenha outros aí, tá? Mas eh existe existe alguns problemas, tá? que é eh às vezes a gente precisa classificar ele como eh falso positivo dentro da forma como a gente usa, que é é uma estrutura que a gente acaba aceitando pelo fato de que tá dentro da nossa estrutura, né? não significa que é o melhor modelo, mas eh resolver eles geraria um problema gigantesco pra gente, né, de

**Willian Dos Reis:** Tá, tá bom, Cara,

**Aurelio Saraiva:** manutenção.

**Willian Dos Reis:** talvez eu só vou te dar um Nossa, caiu na fila de IM, cara. Que c\*\*\*\*\*\*.

**Aurelio Saraiva:** Quer

**Willian Dos Reis:** Tem coisa errada não se é tal.

**Aurelio Saraiva:** felir?

  
  

### **00:45:09**

  

**Willian Dos Reis:** E aprovação red metabase. Tá, eu vou falar com Ariel aqui,

**Aurelio Saraiva:** Não,

**Willian Dos Reis:** eh,

**Aurelio Saraiva:** beleza, depois a gente

**Willian Dos Reis:** até porque esse é o segundo chamado que a gente pegou.

**Aurelio Saraiva:** fala.

**Willian Dos Reis:** Talvez eu só vou pedir para ti hoje antes de tu sair aí, só para dar uma descrição do motivo, tá?

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** Para ficar bem salvo aqui e eu até colocar lá nos memories do Srap. lá que eu coloco lá no membro do Srap, eh, o apontamento para de acontecer, mas eu preciso colocar uma descrição, ID e tal do porque que a gente tá catalogando como memories para não acontecer de volta.

**Aurelio Saraiva:** Ah, tá,

**Willian Dos Reis:** Beleza,

**Aurelio Saraiva:** tá beleza.

**Willian Dos Reis:** fechou? Então, mas eu te dou um ping ali daí.

**Aurelio Saraiva:** Ó, então olha só, eu coloquei aqui a vulnerabilidade, eu coloquei o que espera que seja validado e testado, né? Coloquei o link do repositório, informei qual que é o ambiente e coloquei qual que é o impacto e nenhuma dessas informações apareceu para você, tá?

  
  

### **00:46:01**

  

**Aurelio Saraiva:** Eu vou tirar um print aqui,

**Willian Dos Reis:** Ah, é,

**Aurelio Saraiva:** tá?

**Willian Dos Reis:** mas ele ficou em Attached Forms,

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** né?

**Aurelio Saraiva:** eu vou eu vou mandar o print aqui para você porque pode ser que eh, cara, o que eu tô escrevendo aqui não aparece para vocês aí, tá?

**Willian Dos Reis:** Hum.

**Aurelio Saraiva:** Talvez não tá mal mal configurado aí no workflow, tá?

**Willian Dos Reis:** É, cara,

**Aurelio Saraiva:** Já que ele é novo,

**Willian Dos Reis:** tô achando.

**Aurelio Saraiva:** tá?

**Willian Dos Reis:** Tô achando.

**Aurelio Saraiva:** Ó, eu te mandei aí, tá? Qualquer forma,

**Willian Dos Reis:** Tá, tá bom,

**Aurelio Saraiva:** como eu tinha preenchido,

**Willian Dos Reis:** pai.

**Aurelio Saraiva:** mas eu vou complementar ali com o que você pediu, tá?

**Willian Dos Reis:** Tá. Não é só um descritivo, pode ser como comments ali, tá?

**Aurelio Saraiva:** Uhum.

**Willian Dos Reis:** E é isso. E fechou.

**Aurelio Saraiva:** Fechou. Falamos na semana que vem.

**Willian Dos Reis:** Valeu.

**Aurelio Saraiva:** Até a próxima.

**Willian Dos Reis:** Tá bom. Abraço. Boas férias aí.

**Aurelio Saraiva:** Valeu, hein,

**Willian Dos Reis:** Ciao.

  
  

### **A transcrição foi encerrada após 00:46:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
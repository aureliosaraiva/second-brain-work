# **ð Observações**  

 jul. 1, 2026

## **Aurelio / Hugo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Hugo Henrique Parreao Silva](mailto:compass.hsilva@creditas.com)

Anexos [Aurelio / Hugo](https://calendar.google.com/calendar/event?eid=MG1pbm03MmhucjdyNWNkNGw4YzNoaTI5YzMgY29tcGFzcy5oc2lsdmFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?usp=drive_web&tab=t.pmgpndw8yyyy) 

  
  

### **Resumo**

Revisão da arquitetura do projeto de educação financeira visando migração para stack padrão e governança técnica.  
  
**Alinhamento de stack tecnológica**  
A decisão estratégica foi migrar o projeto de Python para Node. A padronização facilita a manutenibilidade pela engenharia e reduz a carga cognitiva operacional.  
  
**Desafios de governança e segurança**  
A implementação via WebView no aplicativo demanda ajustes rigorosos de autenticação e governança. O foco atual reside na estruturação correta dos ambientes de hospedagem.  
  
**Integração do protocolo MCP**  
O uso do Model Context Protocol será consolidado dentro do monorepo da aplicação. Essa estrutura unificada garante coesão entre a API, o front-end e os serviços auxiliares.

  
  

### **Próximas etapas**

  - \[Hugo Henrique Parreao Silva\] Migrar Stack: Realizar a transição da aplicação atual de Python para Node.js utilizando o repositório de template padrão da Creditas para adequação à arquitetura e ADR.
  - \[Hugo Henrique Parreao Silva\] Estruturar MCP: Estruturar o MCP dentro do mesmo repositório da aplicação principal, conforme diretrizes internas e documentação de arquitetura existente.
  - \[Hugo Henrique Parreao Silva\] Documentar Solução: Documentar a aplicação, incluindo prompts e base de conhecimento, para garantir a continuidade e manutenção futura da solução.
  - \[Hugo Henrique Parreao Silva\] Alinhar MCP: Discutir com Evandro o processo de disponibilização do MCP para uso interno organizacional.
  - \[Hugo Henrique Parreao Silva\] Criar Repositório: Criar o novo repositório de trabalho a partir do template padrão da empresa para iniciar a migração.

  
  

### **Detalhes**

  - **Contexto da Contratação e do Projeto**: Hugo Henrique Parreao Silva, atuando como terceiro pela consultoria Compass, ingressou no time de inteligência artificial da Creditas há aproximadamente três meses para desenvolver o agente de educação financeira. O agente foi construído utilizando Python, LangFlow e LangGraph, sem o conhecimento prévio de que tais escolhas tecnológicas divergiam das normas estabelecidas na Arquitetura de Decisão (ADR) da Creditas ([00:00:00](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.8383eepevpnc)).
  - **Alinhamento da Stack Tecnológica**: Aurelio Saraiva esclareceu que a equipe de engenharia da Creditas padroniza o desenvolvimento em Kotlin ou Node, sendo Python uma linguagem restrita aos times de dados e machine learning. Para garantir a manutenibilidade e suporte futuro, foi recomendado que o projeto fosse migrado para Node, aproveitando a compatibilidade superior com bibliotecas como LangGraph e o suporte da equipe de engenharia ([00:06:41](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.n2vbd6o7qlk5)).
  - **Desafios de Manutenção e Prazos**: Hugo Henrique Parreao Silva expressou preocupação com o prazo de encerramento do contrato com a Compass e a necessidade de realizar a transição arquitetural dentro desse período. Ambos discutiram a importância de garantir que, independentemente da renovação do contrato, a aplicação possua um proprietário claro no time de engenharia para evitar que o código fique sem manutenção ([00:11:14](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.p3e1nfpxm62i)) ([00:15:40](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.nsd6twccixwn)).
  - **Integração no Aplicativo Creditas**: A solução foi projetada por Hugo Henrique Parreao Silva para rodar via WebView no aplicativo da Creditas, utilizando injeção de token JWT para autenticação. Aurelio Saraiva apontou que, embora seja viável, existem questões de segurança e governança a serem resolvidas, como o ambiente de hospedagem da WebView e a propagação correta dos tokens ([00:13:32](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.xjsy67nltwon)).
  - **Padronização e Redução da Carga Cognitiva**: Aurelio Saraiva enfatizou que a adoção de um projeto em monorepo (baseado em Node) é essencial para alinhar o projeto aos padrões da Creditas. Essa estrutura permite reutilizar configurações e bibliotecas homologadas, facilitando a revisão da cadeia de desenvolvimento e diminuindo a carga cognitiva necessária para que a equipe de engenharia possa validar e manter a aplicação ([00:19:08](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.q4gq746jrwsb)).
  - **Roadmap de Documentação e Transição**: Hugo Henrique Parreao Silva comprometeu-se a realizar a documentação detalhada de prompts, base de conhecimento e processos da implementação atual em Python para facilitar a migração. O objetivo é assegurar que, ao realizar a transição para a stack padrão (Node), o projeto esteja aderente às normas da ADR e pronto para futuras manutenções ([00:18:04](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.glk0utx9bb9b)) ([00:28:52](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.gmmj2c7i9083)).
  - **Modelos de Uso do Model Context Protocol (MCP)**: O debate sobre o MCP, utilizado para expor conteúdos da base de conhecimento de educação financeira, identificou três cenários na Creditas: ferramentas internas para funcionários, uso externo pelo mercado e integração entre aplicações internas. Hugo Henrique Parreao Silva focou no uso interno para tripulantes e na demanda da AI Factory, enquanto Aurelio Saraiva orientou sobre a necessidade de consultar Evandro para entender os processos de disponibilização organizacional ([00:21:24](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.x9uzc9e6rv4e)) ([00:25:49](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.p8hgiw9sa72q)).
  - **Estratégia de Implementação do MCP**: Aurelio Saraiva esclareceu que não há um template específico para MCP em Node, mas que o MCP deve ser desenvolvido dentro do mesmo monorepo da aplicação principal. A estrutura permite organizar a API, o front-end (WebView) e o MCP como pacotes distintos dentro do mesmo repositório, mantendo a coesão do projeto ([00:27:04](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.fweezrhpmwvg)).
  - **Próximos Passos**: Hugo Henrique Parreao Silva confirmou que criará um novo repositório utilizando o template padrão de monorepo da Creditas para refatorar a aplicação para Node e integrar o MCP. Aurelio Saraiva colocou-se à disposição para dúvidas adicionais e para orientar sobre os contatos necessários dentro da organização ([00:28:52](https://docs.google.com/document/d/1f8HtOZ1r-LgoHwcaVWQn7Qdf0gk3IlXL31QJsRTeZ98/edit?ouid=108913238464406425154#heading=h.gmmj2c7i9083)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OgEJKqupHjixA-I5Fdc9DxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 1, 2026

## **Aurelio / Hugo - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** Tudo bom?

**Hugo Henrique Parreao Silva:** Tudo certo contigo?

**Aurelio Saraiva:** Só só um segundo. Não,

**Hugo Henrique Parreao Silva:** OK.

**Aurelio Saraiva:** beleza. Bora aí. E aí,

**Hugo Henrique Parreao Silva:** E aí, Aurélio,

**Aurelio Saraiva:** tudo bom?

**Hugo Henrique Parreao Silva:** tudo beleza contigo?

**Aurelio Saraiva:** Tudo bem aí?

**Hugo Henrique Parreao Silva:** Eh, Aurélio,

**Aurelio Saraiva:** Diz

**Hugo Henrique Parreao Silva:** eh,

**Aurelio Saraiva:** aí.

**Hugo Henrique Parreao Silva:** eu queria alinhar contigo, acho que é muito importante essa nossa conversa, até para eu te trazer um pouco do contexto. É claro que eu já falei um pouco, a gente já já conversou anteriormente, mas primeiramente eu queria me apresentar, eu sou o Hugo. É, eu cheguei na Acreditas, não é muito recente, assim, é, tem um pouco mais, acho que vai completar três meses, mas eu cheguei num eh numa empreitada de eh entrar no time de AI dentro da Acreditas, eh vindo da Compas como terceiro e ajudar a tirar um do papel o agente educação financeira, que é coordenado pelo Guilherme, o Guilherme Casagrande, que é o o responsável por educação financeira.

  
  

### **00:01:04**

  

**Hugo Henrique Parreao Silva:** A na acreditas e ele já estava com iniciativas de AI relacionada, mas ele não tinha um contexto técnico. Ele por ser uma pessoa de negócios, ele não tinha esse contexto. E é aí que eu entrei no jogo. E eh eu me situando entrando no contexto da Acreditas, eu tive descobri entrando em contato com o time de machine learning que a Stec usada pela parte de agentes era a princípio eh no Python, mas utilizando a framework, o o Lengflow, que é uma plataforma low code que tem, mas que tem tudo padronizado e as e as iniciativas de agentes da Creditos era em cima disso. Como num contexto em que eu estava sem time, assim, eu entrei sem um time definido, eu não fui direcionado especificamente qual time eu estaria inserido, eh, eu entrei em contato com várias pessoas da Acreditas, inclusive o o Lucas Bispo, que eu acredito que seja manager, e eu fiz o questionamento de qual seria a Steck, de qual eh em qual eu poderia trabalhar e se teria uma alternativa ao Linkflow. E aí eu coloquei em pauta utilizar Python usando API Fest API com eh o Leng Graph, que é uma framework que eu tô muito mais acostumado e que eu consigo já coloquei agentes em produção usando ele e ele deu OK que disse que tava tudo certo, que não tinha nenhum problema, portanto que as chamadas dos modelos fosse via light ll tivesse a questão de observabilidade com open fuse e tudo mais.

  
  

### **00:02:42**

  

**Hugo Henrique Parreao Silva:** E com isso eu segui, tive contato com com a Nivia de de machine learning, tive contato com a Ingrid de de infra e a gente conseguiu subir, conseguiu ou conseguir fazer o deploy via eh autônomo, via Cliditas, eh utilizando a o provisionamento da da arquitetura do Redis, do S3 para colocar o agente no Atagen. E eu fiz toda essa forma de de forma autônoma e conversando com com o time de infra. Abrir PR no Cong para liberar o acesso para fazer a injeção do token. E aí quando eu cheguei em você, que acredito que era parte de entrar em produção, pra gente poder passar para esse próxima etapa, é, eu tive conhecimento da ADR. Então assim, todo essa etapa de construção, de desenvolvimento, eu fiz sem conhecimento da ADR. que eu sei que é uma coisa muito importante, eu sei que eh documentação é para ser seguida e eu só tive o contato

**Aurelio Saraiva:** M.

**Hugo Henrique Parreao Silva:** agora recente, nessas últimas semanas, quando você teve a resposta no chamado e posteriormente na PR. Então assim, foi uma decisão que foi três passada e eu não tinha conhecimento. Então, eu queria alinhar contigo eh um possível roadmap da gente fazer uma uma uma transição para a a arquitetura padrão da Acreditas e deixar todosos conformes, porque hoje tudo que tem eh operacional tem muita coisa que a gente consegue passar, mas eh por exemplo, promptes, eh a base de conhecimento que tá na na WS, que são links de conteúdo de educação financeira, que são links oficiais, links de o guard ross também que foi desenvolvido por mim também tá na tá na WS na conta de

  
  

### **00:04:29**

  

**Hugo Henrique Parreao Silva:** staging. Então tudo isso acredito que possa ser passado de forma tranquila, mas eu não tenho essa visibilidade, por exemplo, de onde eu estaria inserido, se tem algum repositório template padrão que eu pudesse trabalhar, que já tivesse, por exemplo, data do, já tivesse, de certa forma meio caminho andado para eu conseguir encurtar essa próxima etapa, porque dentro desse do agente educação financeira surgiu a outra demanda que seria ter o MCP também padrão para outros agentes e e tripulantes. antes da Creditas, eles teriam a a usabilidade dentro do cloud com a base de conhecimento e educação

**Aurelio Saraiva:** Угуm.

**Hugo Henrique Parreao Silva:** financeira que foi eh feita pelo Gui, eh o Guilherme Casagrande. Então assim, tem esse cenário, eu tentei resumir ao máximo, mas assim, eu acredito que você já tenha esse contexto e eu queria assim uma um direcionamento porque acho que ficou faltando essa essa questão e eu entrei em contato com diversas pessoas na acredit esse esse direcionamento agora.

**Aurelio Saraiva:** Ah, não. Beleza. Eh, entendi todo o contexto aí. Eh, o ponto é que eh normalmente as aplicações, ah, os times vão surgindo, as aplicações, elas já vão nascendo dentro do dos processos, né?

  
  

### **00:05:47**

  

**Aurelio Saraiva:** Porque as pessoas estão inseridas dentro da Credita já, né? Eh, mesmo a pessoa nova, né? Geralmente ela entra dentro de um time de engenharia, né? O acho que o ponto aqui é que você não entrou no time de engenharia, né? Você entrou como terceiro, né? Para ajudar em uma frente que não necessamente é de tecnologia, né?

**Hugo Henrique Parreao Silva:** За

**Aurelio Saraiva:** E aí eh, beleza, foi falando com várias pessoas, né? No final, beleza, você falou com o time de dados, o dados falou que é Python, né? Se você tivesse falado com outro time, outro time tinha falado tal coisa, né? Cada um vai jogando sardinha pro seu lado. O time de Fation, né? Em caso, eh, acho que esse é o nome, a menina que você falou ali, eh, então, é,

**Hugo Henrique Parreao Silva:** Ingrid.

**Aurelio Saraiva:** Ingrid, tão eh resolvendo aplicação em produção, mas não eles não aliam exatamente se aquela aplicação pode ou não pode subir, né? Então, eh, teve vários pontos aí, tá?

  
  

### **00:06:41**

  

**Aurelio Saraiva:** Eh, então assim, paraa gente tentar resolver esse ponto aqui, né, ó, o projeto geralmente eh a gente não tem um repositório de template especificamente para aplicações, tá? Porque assim, a gente tem duas alternativas, tá? Ou é cotlin, né, ou é node, tá? Eu acredito que node vai ser melhor pro seu cenário aí por causa que as bibliotecas de Lane graph e tudo mais estão mais compatíveis com tão mais atualizado. O Cotin tá num ecossistema eh um pouco diferente,

**Hugo Henrique Parreao Silva:** Isso.

**Aurelio Saraiva:** né? Então, então o ideal seria usar eh esse projeto aí que eu te passei, tá?

**Hugo Henrique Parreao Silva:** OK.

**Aurelio Saraiva:** Esse ele é um mono de de frontend, tá? Em si, mas eh a estrutura é a mesma, tá? Ou seja, eu tenho uma camada de frontend, uma camada de eh uma camada de backend,

**Hugo Henrique Parreao Silva:** อ

**Aurelio Saraiva:** tipo, a camada de backend era para ser um BFF, né? Eh, e o front end, no caso, pro para para aquele BFF especificamente, tá? Então, a gente acaba subindo essas duas aplicações juntas, né?

  
  

### **00:07:49**

  

**Aurelio Saraiva:** Eh, no teu caso não vai ter o frontend, tá? Então poderia remover essa parte do frontend, mas a parte do backend já tá toda estruturada já e com tudo que precisa relacionado ao eh ao que você precise, tá?

**Hugo Henrique Parreao Silva:** Certo.

**Aurelio Saraiva:** Tudo preparado para subir no Credit, para subir na na infraestrutura, né? Eh, já tá configurado com toda a biblioteca que padrão ali assim já qual que é a versão do gerenciador de pacote, qual que é a versão de de várias bibliotecas em si, tá? Eh, claro, você pode adicionar outras bibliotecas, né? Eh, e aí você pode seguir a partir desse daí, tá? Assim, eh, por que que a gente não vai com Python, tá? Assim, até para deixar um pouquinho mais claro aqui, tá? Eh, Python hoje só quem dá uma, só quem trabalha com Python é o time de dados e o time de MLE, tá? Eh, eu introduzi uma nova aplicação, né, em Python dentro da Credita, significa que o time de engenharia depois vai ter que dar manutenção nisso. E hoje a gente, eh, para não dizer que não tem, a gente tem uma aplicação no ambiente internacional em Python, que é o Hermes.

  
  

### **00:09:03**

  

**Aurelio Saraiva:** É uma aplicação que ela tem aí um 8 anos, tá? Antiga, já antes de ter ADR, antes de ter processo e tudo, tá? Então ela tá lá e assim, cara, e a gente não consegue evoluir a aplicação porque ninguém no time de engenharia consegue dar manutenção, sabe? Todo mundo tem medo de tocar na aplicação, tá? Então assim, por isso que a gente não coloca uma aplicação nova em Python por conta disso, sabe? Por mais por mais pequena que ela seja, toda aplicação pequena ela cresce, né? E toda e toda aplicação que vai paraa produção,

**Hugo Henrique Parreao Silva:** Sim.

**Aurelio Saraiva:** eh, nunca tem nunca existe tempo para refatorar. Uma coisa é refatorar, tipo, vou vou organizar o código internamente. Outra coisa é eu falar: "Não, eu preciso reescrever a tecnologia numa nova numa nova stack".

**Hugo Henrique Parreao Silva:** Sì.

**Aurelio Saraiva:** Então, eh, cara, e tenho que 20 anos de de trabalho nesse mercado já. Eu nunca vi uma empresa priorizar uma pegar uma aplicação e transformar ela de uma stack A para steack B, porque isso não agrega nada, sabe, no dia a dia.

  
  

### **00:10:18**

  

**Aurelio Saraiva:** Então, acaba ficando. Então, por isso que a gente criou os padrões aí para poder estruturar. Então, por isso que tá muito nessa nessa linha, tá? Então, por mais que tenha Python ali, seja l graph, eh, é como eu disse, né? Quem que vai dar manutenção nessa aplicação, sabe? É o time de engenharia ou o time de dados? Se for o time de dados, OK, né? Eles podem assumir ali Python, né? E aí, beleza, a gente aprova, a gente aprova, sobe a aplicação. Mas aí eu preciso que o time de dado desse não, eu sou a dessa aplicação e eu vou dar manutenção. E se der qualquer problema aqui, não, né? Então, só para contexto aí do da situação,

**Hugo Henrique Parreao Silva:** Não, não, super tranquilo.

**Aurelio Saraiva:** né?

**Hugo Henrique Parreao Silva:** É, acho total compreensível assim, eu já já eu, apesar de eu ter pouco tempo no mercado comparado a você, assim, ah, eu já venho de outros contextos, então assim, eu já estive atuando dentro do iFood.

  
  

### **00:11:14**

  

**Hugo Henrique Parreao Silva:** Eu sei que questões de priorizar documentação, eh, ADR, eh, frameworks homologados é muito importante, questão de segurança. Então, assim, na minha visão, é totalmente compreensível. A questão é que eu estive desenvolvendo sem ter o conhecimento dela. Então assim,

**Aurelio Saraiva:** Sì.

**Hugo Henrique Parreao Silva:** foi um uma coisa que eu não tive controle.

**Aurelio Saraiva:** Ah.

**Hugo Henrique Parreao Silva:** Então assim, eh não me estresso com isso. Acho que é uma coisa compreensível. Eh, mas a questão de prazo eu acabou que a gente passou muito do que era previsto, porque eh o Guia ele tem um um VP, um um VP que ele que é chefe dele. E hoje é o agora final da tarde, eu não sei qual fus que você tá, mas hoje final da tarde aqui a gente vai ter uma reunião com o Red que vai ter responsabilidade com essa parceria entre a empresa e a consultoria que eu estou, que é a Compas, com acreditas mais o VP dele e também em outras pessoas.

**Aurelio Saraiva:** Угуm.

**Hugo Henrique Parreao Silva:** E a e o o meu contrato ele vai ser finalizado agora no início desse mês e não se tem eh previsão se existe a possibilidade de renovação.

  
  

### **00:12:23**

  

**Hugo Henrique Parreao Silva:** Então assim, muito disso vai ficar acordado a depender de como que está a aplicação. E tudo o que eu pude fazer dentro do meu alcance de forma autônoma,

**Aurelio Saraiva:** Угуm.

**Hugo Henrique Parreao Silva:** eu eu fiz, que foi colocar a aplicação stage, mesmo que fora do padrão que foi em Python, eu consegui subir eh na no ambiente interno e consegui fazer testes, testes que eu acredito que foram relevantes, apesar de estar fora da arquitetura. E eu acredito que para eh transpor, levar pro pro eh para eh paraa node, eu acredito que não seria um retrabalho tão grande, porque já tem a a biblioteca do Lengraft já para paraa node também.

**Aurelio Saraiva:** Mhm.

**Hugo Henrique Parreao Silva:** Então acredito que isso para mim tá OK. O que eu queria alinhar é que, por exemplo, a intenção era disponibilizar essa aplicação inicialmente dentro do aplicativo Creditas. E aí a gente teve o contexto do pessoal do time de que eu não não tive oportunidade ainda de falar, que foi eles que também apoiaram. Eh, a gente o o o GUI, ele tinha um contexto muito forte com benefícios, com a parte dentro do aplicativo, em que ele disponibiliza conteúdos de educação financeira dentro do do aplicativo.

  
  

### **00:13:32**

  

**Hugo Henrique Parreao Silva:** Para ele, ele acreditava eh que seria uma forma mais simplificada disponibilizar no webview dentro

**Aurelio Saraiva:** Угу.

**Hugo Henrique Parreao Silva:** do aplicativo, na mesma sessão em que ele disponibiliza os conteúdos. E assim a gente conseguia colocar a nossa aplicação e a aplicação ela foi montada em cima disso. Por isso que teve o front end que eu também fiz de forma simples, sem ter conhecimento também da da parte eh padrão. E esse webview ele foi montado e ele foi testado pelo time de app eh com a injeção do tok JWT para ter a a sessão logada do usuário do aplicativo, eh a autenticação também com Cong, tudo isso foi testado, mas eh de forma dentro de do instage no ambiente interno. Você acredita que é possível fazer essa essa aplicação rodar dentro do aplicativo nesses termos, usando toda essa aplicação, esse repositório que você me

**Aurelio Saraiva:** Não. Sim,

**Hugo Henrique Parreao Silva:** passou?

**Aurelio Saraiva:** era eh é possível rodar assim, tá? Dá para rodar 100% ali dentro, tá? Eh, um ponto que não tá claro, tá? Eh, onde que esse webview tá habitando, tá?

  
  

### **00:14:38**

  

**Aurelio Saraiva:** Onde que o conteúdo desse web viw tá habitando, porque isso para mim também gera um outro problema, porque eh como é que a gente vem, quem que tá disponibilizando isso aí? Isso aí a gente tá disponibilizando via cloud eh via cloud flir eh work ou a gente tá fly tá sendo buildado e react tá tá sendo gerenciado, né? Isso é outro outro ponto também aí, né? Tá usando design acreditas, né? Eh, então tem várias várias coisas aí que a gente inclusive a gente precisa ver que esse isso aí não tá não tá mapeado. Por exemplo, a aplicação ela tá lá, beleza? M no Python ali, né? Mas ela o entorno dela não tá inclusive respondido, né? Então por quê? Porque a gente acabou parando, né? Já direto no Python ali. A gente nem avançou nos outros nas outras camadas de onde que essa aplicação funciona, né? Por quê? Porque tem outras outras questões e seguranças aí que é vamos plugar uma aplicação dentro do aplicativo, né? Qual qu são as medidas de segurança que a gente tem dentro do aplicativo?

  
  

### **00:15:40**

  

**Hugo Henrique Parreao Silva:** Sim.

**Aurelio Saraiva:** A gente tá compartilhando o JWT dentro do dentro de uma aplicação que eh que a gente prec viw onde que tá sendo propagado o token, depois isso pro backend, né? Então tem tem várias eh vários outros caminhos aí que a gente inclusive a gente não tem não tem informação, né? E aí, né? Eh, dentro desse ponto que você comentou que talvez não vai ser renovado o contrato, né? Eh, com a Compx, né, compax, né,

**Hugo Henrique Parreao Silva:** Compass.

**Aurelio Saraiva:** compass, né, eh, acende um outro alerta, né, que é quem que faz a manutenção nisso aí no dia seguinte, sabe assim, se não tiver,

**Hugo Henrique Parreao Silva:** Sim,

**Aurelio Saraiva:** se não tiver um time para dar manutenção, a gente não vai subir, mesmo que ela esteja em node, né? Mesmo que ela esteja nde,

**Hugo Henrique Parreao Silva:** sim.

**Aurelio Saraiva:** se a gente não tiver um time de engenharia que assuma, olha, eu sou Al, se isso aqui quebrar vai subir, isso também não vai subir, né? Então, só para eh alinhar aí, né? Isso é um ponto bem importante, sabe?

  
  

### **00:16:46**

  

**Aurelio Saraiva:** Quem que vai ser? O time de bobo vai assumir se cair a aplicação.

**Hugo Henrique Parreao Silva:** Exato. Não,

**Aurelio Saraiva:** Então, eh,

**Hugo Henrique Parreao Silva:** perfeito.

**Aurelio Saraiva:** acende alguns alertas aí de que como é que a gente precisa estruturar, né?

**Hugo Henrique Parreao Silva:** Não é perfeito. Acredito que eh da parte do front end, só para mitigar e esclarecer, é um HTML estático, não é uma não é uma aplicação robusta, eh até porque eu não sou de contexto de front end, eu sou muito direcionado paraa IA mesmo,

**Aurelio Saraiva:** M.

**Hugo Henrique Parreao Silva:** inclusive eu fiz mestrado em a numa instituição portuguesa. Então, assim, muito meu contexto desde que eu entrei eh na na consultoria antes, muito voltado paraa EA e Machine Learning. Então, assim, o que tem eh de eh regularidade em questão e esse toda essa parte de provisionamento foi tudo conversado com o time de plataforma e eh não a nenhum momento teve algum bloqueio sobre essa forma. Então, a parte do Cong também, eu tive uma PR aprovada, eh, tá com a exposição da rota no Cong e eh a tudo o autenticação padrão.

  
  

### **00:18:04**

  

**Hugo Henrique Parreao Silva:** Sim, eu acredito que toda essa parte do da exposição do token JWT deve est sendo eh eh com mitigado da forma que eles fizeram, mas eu não tenho esse contexto porque, por exemplo, eu eu a gente não como a gente não tá na arquitetura padrão, eh não tem como garantir. Então, igual você falou também, essa questão de quem que vai continuar provisionar, o que eu posso fazer, o que eu tenho em mãos e que eu posso garantir pro Gui, que está sendo o meu eh eh meu o meu líder direto, é eu fazer documentação, deixar tudo que tem pronto, os promptes, a base de conhecimento, tudo que é aproveitado paraa Stec, que pode ser reutilizado e e com isso eh conseguir direcionar pra melhor forma,

**Aurelio Saraiva:** M.

**Hugo Henrique Parreao Silva:** todas aquelas outras, aqueles bloqueios que você fez no repositório, eu consegui ajeitar, mas claro, a questão da linguagem não consegue porque tem esse contexto do Python. Então isso eu não eu já eh não não a gente não consegue contornar, isso ficou bem claro para mim.

**Aurelio Saraiva:** Sim, sim. E aí é e aí e até é o outro ponto assim que quando a gente troca a a stack, né, por exemplo,

  
  

### **00:19:08**

  

**Hugo Henrique Parreao Silva:** И

**Aurelio Saraiva:** quando a gente cria cria um template a partir do mono de de node, tá? a que tem aí ou a partir do do template de cotling, né? Eh, a gente sabe que os projetos já t um guideline, né? Já tem mais estrutura, tá usando a biblioteca, biblioteca padrão, já tá numa versão específica, tá numa versão do Java específica, o repositório tá estruturado de uma certa forma que é padronizada, né? Então, eh, quando a gente aprova uma uma aplicação, é muito mais rápido, porque a gente já sabe que elas já estão, por mais que a pessoa, o dev ainda, ainda pode lá ter alterado alguma coisa fora do padrão, só que a probabilidade de isso acontecer é muito baixa, né? Então aí quando eu introduzo uma uma STEC nova,

**Hugo Henrique Parreao Silva:** Sim,

**Aurelio Saraiva:** né, eh com que a gente tem que revisar a cadeia inteira, sabe?

**Hugo Henrique Parreao Silva:** não é isso aí.

**Aurelio Saraiva:** Por quê? Porque a a aplicação não tá padronizada, não tá usando as bibliotecas padrões, não tá usando as dependências padrões, né? Então tem uma série de coisas, né, que propaga aí para aumenta a carga, inclusive a carga cognitiva para conseguir validar todo,

  
  

### **00:20:18**

  

**Hugo Henrique Parreao Silva:** Perfeito. Não,

**Aurelio Saraiva:** né?

**Hugo Henrique Parreao Silva:** isso aí eu eu também já sofri muito com essas questões. Eh, ao longo do tempo da minha carreira já tive muitos problemas com isso aí, com biblioteca fora do padrão. E a acredito que ficou claro essa parte do da do aplicativo. Acredito que pode ser que tenha outras conversas, não sei se será renovado, mas caso seja renovado, eu creio que preciso de um time, eu preciso ter uma direcionamento de qual seria o time que eu estaria atuando pra gente colocar tudo isso em voga. Sobre o MCP, eh, eu queria um direcionamento para eu conseguir agilizar e fazer essa entrega o mais rápido possível até antes do meu contrato acabar.

**Aurelio Saraiva:** O que que é o CP? O que que o MCP vai fazer? Ele vai entregar o

**Hugo Henrique Parreao Silva:** Então, o MCP seria para entregar os conteúdos que tem na base de conhecimento.

**Aurelio Saraiva:** quê?

**Hugo Henrique Parreao Silva:** Então, a base de conhecimento hoje existe já a base de conhecimento são links, conteúdos publicados oficial pela Acredita sobre educação financeira, mas também o o os conteúdos produzidos pelo Guilherme de forma em apresentações.

  
  

### **00:21:24**

  

**Hugo Henrique Parreao Silva:** Ele faz muitas palestras, palestras que são financiadas pelo Acreditas e ele me forneceu os PDFs com os slides e tudo isso foi colocado dentro da base de conhecimento. Eu queria entender o quão eu rápido eu posso agilizar isso para eu conseguir entregar esse MCP eh em uma forma, um estágio que seja eh mínimo para eh direcionar paraa produção, pra gente conseguir disponibilizar para outros tripulantes creditas poder utilizar. Eu acredito que essa ponta ela é muito importante até para o o guia ele conseguir mostrar o valor da pra gente conseguir renovar esse contrato, entendeu? De conseguir eh manter a minha atuação aqui na

**Aurelio Saraiva:** Pronto. Tá. É assim,

**Hugo Henrique Parreao Silva:** Creditas.

**Aurelio Saraiva:** a gente tem hoje pelo menos, eu diria que a gente tem três uso de MCP internamente, tá? Aí tem que ver onde que ele vai vai se enquadrar, tá? A gente tem o MCP que a gente disponibilizando nas ferramentas de ar da dos próprios tripulantes da Creditas, funcionários, tá? E eles podem consultar informação sobre saúde financeira, fase chat, outras coisas assim, tá? Isso é um tipo de MCP.

  
  

### **00:22:33**

  

**Aurelio Saraiva:** A gente tem outro MCP que a gente poderia estar disponibilizando pro mercado externo, tá? Ou seja, eh, a gente poderia disponibilizar o MCP aleatoriamente, sei lá, pro iFood, tá? O iFood quer consultar nosso, a nossa MCP de educação financeira e quer colocar dentro do chat deles, tá? Esse seria o modelo. E aí o terceiro é a gente quer disponibilizar o MCP para outra aplicação interna da Acreditas se comunicar, tá? A gente tem esses três modelos aí, sabe? Então assim, cada uma delas passa por um processo completamente diferente, tá? Vou dizer para vou vou falar mais ou menos como é que é o estágio, tá? De cada uma delas. O MCP externo, tá? Para ser usado, por exemplo, pelo iFood, a gente não tem diretriz nenhuma interna sobre isso aí. Ou seja, se criar o MCP, que a gente vai ter que disponibilizar pro iFood amanhã, significa que esse negócio não vai sair, tá? Então, por quê? Porque a gente não tem diretriz, né? A gente não tem infraestrutura.

  
  

### **00:23:36**

  

**Aurelio Saraiva:** Quer dizer, infraestrutura a gente tem, mas a gente não chegou no num consenso ainda de como é que a gente disponibiliza externamente o MCP, tá? Para ser usado pelo pelo iFood. Eh, a gente pode, a gente tem o outro MCP que é para uso interno, tá? Ou seja, pelos próprios funcionários. Esse daí a gente a gente consegue a gente consegue criar MCP e disponibilizar ele no light ll, tá conectado ali. Eh, porém, né, eh, teria que entender com o Evandro que tá puxando essa frente, como é que a gente disponibilizaria isso aí, tá? Porque hoje a gente tem o Gemini, tá? E a gente tem o cloud code, o cloud code não, o cloud, o cloud desktop, tá, que as pessoas podem fazer chefe.

**Hugo Henrique Parreao Silva:** Sim.

**Aurelio Saraiva:** Então, teria que configurar esse MCP a nível organizacional para poder disponibilizar pro tripulante, tá? Eh, eu te passo o nome da pessoa ali já, se for esse é o caso, tá? E aí tem o de uso interno, tá? Da Creditas, que também é via Light Ll, né?

  
  

### **00:24:42**

  

**Aurelio Saraiva:** Mas eh esse aí seria um pouquinho mais simples hoje de de implementar, tá? Então assim, tem que ver o que que o que que a gente tá falando de de MCP, tá? Assim, no final do dia a aplicação MCP é a mesma, tá? Não é não é que são aplicações diferentes. O problema é como que eu vou distribuir o acesso a esse MCP, tá? Onde que você construiria esse MCP? Dentro da própria aplicação de monorrep, tá? ali você disponibilizaria eh tanto o a aplicação quanto um barra mcp, tá? Tem uma tem uma DR também que explica ali sobre o eh como que a gente disponibiliza os MCP, qual é o tipo de protocolo, né? Eh qual que é o PEF que deveria estar sendo usado, alguma algumas estruturas, inclusive biblioteca de para expor MCP, tá? Estaria já tem uma DR Clar sobre isso aí, tá? Então eu seria a mesma aplicação, tá? O ponto é a aplicação, ela vai expor também, mas também ela pode expor MCP, tá? Não é, a gente não criaria duas aplicações diferentes.

  
  

### **00:25:49**

  

**Hugo Henrique Parreao Silva:** Não, perfeito. Eh, ficou compreensível. Eh, acredito que essa parte do uso externo não é cabível e a mais importante seria mesmo disponibilizar pros tripulantes. Mas eh chegou uma demanda também de o time de AI Factory, que é a Mariane, que eu acredito que é de produto, que ela queria também que o agente orquestrador de AFC tivesse acesso ao agente, o agente educação financeira e foi colocado na mesa a o uso de MCP e aí seria o uso dentro que você colocou o uso interno.

**Aurelio Saraiva:** Угу.

**Hugo Henrique Parreao Silva:** Então seria para essas duas frentes. Eu me adiantei um pouco, eu entrei em contato com Evandro, eh, que é que tá responsável por essa frente. Ele me respondeu qual seria a usabilidade para esse esse MCP. Aí eu coloquei, eu respondi ele, mas ele depois ele não me retornou. acredito que ele esteja muito ocupado em relação a isso. Acredito que precisa, eu não sei se precisa abrir um ticket para isso, mas assim, eh, ficou claro o que que precisa, mas, eh, eu teria algum template também do MCP para eu poder me basear, para eu poder eh distribuir dessas duas formas e implementar na na Steck padrão da Sina na ADR.

  
  

### **00:27:04**

  

**Aurelio Saraiva:** Eh, não, não temos template do MCP. Tá do MCP ainda não tá.

**Hugo Henrique Parreao Silva:** Hum.

**Aurelio Saraiva:** A gente tem do MCP para Cotlin.

**Hugo Henrique Parreao Silva:** Mas teria que ser em

**Aurelio Saraiva:** Isso a gente teria do MCP em Cotlin, tá?

**Hugo Henrique Parreao Silva:** Cotlin.

**Aurelio Saraiva:** Mas assim, você pode entregar o MCP em Node, tá? Porque assim, lembra que assim, se você vai fazer o o tem a aplicação que tá em Python, tá?

**Hugo Henrique Parreao Silva:** Sim.

**Aurelio Saraiva:** Você vai converter essa aplicação em node, tá? Usando esse projeto de monorp.

**Hugo Henrique Parreao Silva:** Exato.

**Aurelio Saraiva:** Esse mesmo projeto de mono você vai colocar o MCP lá dentro.

**Hugo Henrique Parreao Silva:** Perfeito.

**Aurelio Saraiva:** Tipo, é uma é uma aplicação só. Tanto a aplicação que você tava desenvolvendo até agora,

**Hugo Henrique Parreao Silva:** F.

**Aurelio Saraiva:** tá, quanto o MCP, é tudo uma aplicação só, tá? Não é duas aplicação. Claro, lá dentro do projeto Monep, você pode separar ali paraa organização, tipo, isso aqui é uma IPAI, isso aqui é a estrutura de MCP para poder eh separar em pacotes diferentes, né?

  
  

### **00:27:56**

  

**Aurelio Saraiva:** Eh, até mesmo o template lá que você fez lá do Webview, tá? Eh, muito provavelmente deveria estar dentro desse mono também, tá?

**Hugo Henrique Parreao Silva:** Entendi.

**Aurelio Saraiva:** Sendo uma uma exposição de frontend sendo exposta ali, tá? Eu não sei onde que você disponibilizou esse HTML hoje, né? Mas eh o ideal fosse no mesmo repositório, tá?

**Hugo Henrique Parreao Silva:** foi no mesmo repositório e foi o próprio FPI mesmo eh eh provisionando o HTML dentro da da infraestrutura Creditas.

**Aurelio Saraiva:** Não, perfeito. Aí tá tudo dentro do mesmo repositório. Então eu ficaria tudo lá dentro também, tá? MCP, HTML e API, né?

**Hugo Henrique Parreao Silva:** Não,

**Aurelio Saraiva:** Tudo tudo junto, tá? O ponto do Evandro ali, tá?

**Hugo Henrique Parreao Silva:** tranquilo.

**Aurelio Saraiva:** Eu não sei exatamente qual é o processo de da liberação do CP, porque isso tá muito novo dentro da Creditas e a gente não tem processo claro ainda, tá? O ideal é trocar uma ideia com Evandro mesmo, né? Só, só um minutinho.

  
  

### **00:28:52**

  

**Hugo Henrique Parreao Silva:** Tranquilo.

**Aurelio Saraiva:** Pera aí que estão chamando aqui.

**Hugo Henrique Parreao Silva:** Beleza. Beleza. Pode.

**Aurelio Saraiva:** Oi, voltei.

**Hugo Henrique Parreao Silva:** Boa. Não, acredito que ficou bem mais claro agora. esse direcionamento foi muito importante. Eh, eu acredito que nesse tempo agora eu posso fazer um roadmap para dentro dessa desse restante de semana e a outra semana também eu poder tá fazendo essa transição para Node. Então, acredito que o que eu posso fazer da minha parte é estruturar, deixar o MCP o máximo de eh dentro da arquitetura Credditas, claro, ADR, seguindo todos os conformes e eh caso for implementado a solução, colocar em produção, eh, deixar toda documentação necessária para isso. Eh, eu tinha outra pergunta, mas agora acho que eu esqueci. Acho eh não,

**Aurelio Saraiva:** Tranquilo, mandar no SL depois aí

**Hugo Henrique Parreao Silva:** tranquilo, mas eu agradeço muito,

**Aurelio Saraiva:** também.

**Hugo Henrique Parreao Silva:** Aurélio, pela disponibilidade e acredito que foi bem, ah, eu lembrei, eh, agora dentro dessa estrutura, porque quem quem criou o repositório do agente de educação financeira fui eu.

  
  

### **00:30:20**

  

**Hugo Henrique Parreao Silva:** Como que faria essa parte? Por exemplo, owner, eh, quem que criaria esse repositório para mim para eu poder estar desenvolvendo em node? Você teria essa essa essa possibilidade ou teria que ser outra pessoa?

**Aurelio Saraiva:** Ô, não entendi. Você quer você quer criar uma cópia desse desse projeto aqui em node já para você trabalhar?

**Hugo Henrique Parreao Silva:** Isso, isso. Um uma cópia para eu poder trabalhar em cima dele.

**Aurelio Saraiva:** Tá. É, eu acho que você consegue fazer isso,

**Hugo Henrique Parreao Silva:** Eu posso fazer,

**Aurelio Saraiva:** tá?

**Hugo Henrique Parreao Silva:** né? É porque eu tinha essa dúvida.

**Aurelio Saraiva:** Pode, pode fazer.

**Hugo Henrique Parreao Silva:** Eh, porque

**Aurelio Saraiva:** É, do mesmo jeito que você criou o repositório ali,

**Hugo Henrique Parreao Silva:** me

**Aurelio Saraiva:** né? Se você criou, você vai criar o repositório e você vai selecionar esse template aí na lista lá de

**Hugo Henrique Parreao Silva:** certo. Não, tranquilo. Acho que eh era isso mesmo.

**Aurelio Saraiva:** template.

**Hugo Henrique Parreao Silva:** Eh, então eu vou trabalhar agora em cima disso e qualquer outra dúvida que eu tiver eu vou estar te passando, viu?

**Aurelio Saraiva:** Fechou? Então pode mandar mandar ali que eu te ajudo, tá? E aí, cara, qualquer outra dúvida também pode mandar mensagem que eu te direciono também pra área certa pra gente ver isso aí, tá?

**Hugo Henrique Parreao Silva:** Valeu, Aurélio. Ajudou demais. Obrigado.

**Aurelio Saraiva:** Valeu,

**Hugo Henrique Parreao Silva:** Tchau.

  
  

### **A transcrição foi encerrada após 00:31:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
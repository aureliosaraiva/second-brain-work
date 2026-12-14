# **ð Observações**  

 out. 27, 2026

## **Reunião em 27 de out. de 2026 às 15:14 CET**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1B8uQtDuXHy5L4uKmiNtCAmoN28Lz9bl4JD_vn_s4EyE/edit?usp=drive_web&tab=t.obnp2m8c5nbz) 

  
  

### **Resumo**

Desenvolvimento inicial testado e falha de autenticação resolvida via suporte  
  
**Desenvolvimento do Plugin ALF**  
Injeção manual funcionou perfeitamente enquanto modo baseado em navegador apresentou falha de autenticação.  
  
**Restrições de Callback**  
Falha decorreu de restrições nativas do ALF e configuração incorreta associada ao Postman.  
  
**Suporte de Segurança**  
Orientação para solicitar cadastro de aplicação exclusiva garantindo rastreabilidade e evitando conflitos.

  
  

### **Decisões**

## **Alinhada**

  - **Criação de aplicação dedicada no ALF** A equipe estabeleceu que será cadastrada uma aplicação exclusiva no ALF para uso no cloud local, garantindo melhor rastreabilidade e evitando conflitos com o Postman.

  
  

### **Próximas etapas**

  - \[Mateus Teixeira Castro\] Abrir thread seguranca: Abrir uma thread no canal de seguranca de aplicacoes para solicitar a configuracao de callback correta para o plugin ALF.
  - \[Mateus Teixeira Castro\] Contatar especialistas seguranca: Marcar o Ari ou o Nom na thread aberta para solicitar auxilio especializado sobre a criacao de uma aplicacao exclusiva para o desenvolvimento local.

  
  

### **Detalhes**

**Desenvolvimento e Testes do Plugin de Autenticação ALF**: Mateus Teixeira Castro relatou o início do desenvolvimento do plugin de autenticação ALF, responsável por realizar a validação prévia antes da entrada no ambiente de stage. Durante os testes, foram avaliados dois módulos: a injeção manual de credenciais via terminal, que funcionou corretamente e retornou o código de status 200, e o modo baseado em navegador (destinado a ser o método oficial acionado pelo Harness), o qual apresentou uma falha de autenticação devido a uma URL de direcionamento malformada e divergente da configuração do cliente ([00:00:22](https://docs.google.com/document/d/1B8uQtDuXHy5L4uKmiNtCAmoN28Lz9bl4JD_vn_s4EyE/edit?ouid=108913238464406425154#heading=h.kbf6j9lsq17)).

-----

**Resolução de Restrições de Callback e Suporte de Segurança**: Aurelio Saraiva esclareceu que a falha no modo de navegador decorre de restrições nativas do ALF quanto aos endereços de callback autorizados, apontando que Mateus Teixeira Castro utilizava a configuração associada à aplicação do Postman. Como essas configurações ficam armazenadas no banco de dados para cada aplicação individual (como backoffice, Greencare e MDO), Aurelio Saraiva orientou Mateus Teixeira Castro a abrir uma publicação no canal do Tech Application Security marcando as pessoas de referência Ari ou Nom, visando solicitar o cadastro de uma aplicação exclusiva para o ambiente local para garantir rastreabilidade e evitar conflitos ([00:02:36](https://docs.google.com/document/d/1B8uQtDuXHy5L4uKmiNtCAmoN28Lz9bl4JD_vn_s4EyE/edit?ouid=108913238464406425154#heading=h.l1m0f26vw2o)). Mateus Teixeira Castro confirmou a visualização do canal correspondente e concordou em realizar o procedimento ([00:05:45](https://docs.google.com/document/d/1B8uQtDuXHy5L4uKmiNtCAmoN28Lz9bl4JD_vn_s4EyE/edit?ouid=108913238464406425154#heading=h.btoilumexh3b)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Hwvr8d_bvQ6XP4ED-llUDxIYOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 27, 2026

## **Reunião em 27 de out. de 2026 às 15:14 CET - Transcrição**

### **00:00:22**

  

**Mateus Teixeira Castro:** Opa.

**Aurelio Saraiva:** Eh.

**Mateus Teixeira Castro:** E ó, boa tarde, né? Acho que já deve ser de tarde, né?

**Aurelio Saraiva:** Ah, boa tarde. É se aqui

**Mateus Teixeira Castro:** Boa, mano. Eh, seguinte, deixa eu compartilhar a tela aqui. Eu comecei ontem, a gente trocou uma ideia ali, comecei ontem a fazer o plugin de Alf aqui de como vai funcionar aqui o Deixa eu só baixar a música aqui que tá um pouco alto aqui.

**Aurelio Saraiva:** Угуm.

**Mateus Teixeira Castro:** É, eu comecei ontem a mexer aqui no plugin de ALF, que vai ser responsável por fazer a autenticação antes, é o step antes do de realmente entrar ali no ambiente de stage. E aí aconteceu o seguinte, eh, eu testei aqui como eu fiz dois módulos. Eu fiz um modo que ele vai entrar direto via, igual o Postmo faz hoje, que é via browser. E também testei, fiz aqui o modo que você injeta as credenciais de forma manual, né? Então, injetando as credenciais de forma manual, deixa eu tentar aqui rodar ele de novo.

  
  

### **00:01:27**

  

**Mateus Teixeira Castro:** Se vai aqui, tem só aqui fazer o login aqui. Aí eu fiz esse comando, né? B ali login, eh, mode manual injection. Eu venho aqui, pego aqui só o token aqui. Isso aqui tá rodando somente no terminal. não vai não é passado para pros agentes.

**Aurelio Saraiva:** Ага.

**Mateus Teixeira Castro:** E aí quando eu rodo aqui, ele deu OK, ele passou pelo fluxo ali, deu um 200 aqui porque ele pegou o token. Então beleza, por esse modo. Porém, eu tava tentando aqui fazer o modo que vai ser o modo meio que oficial ali do do plugin, que vai ser quando eh o Harness vai chamar e isso vai abrir o browser ali na tela. E aí eu tive esse problema do seguinte, quando eu rodo ele aqui, cadê aqui, deixa eu mudar. Ah, aquele não, aquele não vai dar agora porque eu tenho que rodar os outros comandos para acertar, mas aqui ele dá um problema de autenticação. Então, a URL de direcionamento eh tá dando mal formada ali, não corresponde com a URL configurada no cliente.

  
  

### **00:02:36**

  

**Aurelio Saraiva:** Isso, esse caso aí, tá? Isso você vai ter que eh abrir um uma trad ali com o time de platform security, tá? Porque isso é uma restreção lá do Alf, tá? Lá e existe uma regra que a gente define quais são os callback que são autorizados. Então, se você passar um um endereço que é Cback não autorizado, né, o o próprio sistema do ALF não permite, tá?

**Mateus Teixeira Castro:** Tá, então é o próprio Alfa, então tem que abrir ele o Atlético,

**Aurelio Saraiva:** Isso,

**Mateus Teixeira Castro:** pessoal de de plataforma.

**Aurelio Saraiva:** isso. Incluindo, incluindo qualquer porta que tá que vai escutar tudo, né? Não, não é só local host, né? Ele até aceita local host lá já, né? Só que provavelmente talvez a porta que você tá usando não suporta,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né?

**Mateus Teixeira Castro:** E já tem isso configurado lá, que ele suporta local host.

**Aurelio Saraiva:** Eh, quase certeza que sim, cara. Eu só não sei qual é o qual é a porta, tá?

**Mateus Teixeira Castro:** Tem tem algum lugar que eu consigo ver isso, velho?

  
  

### **00:03:26**

  

**Mateus Teixeira Castro:** ou só o pessoal de plataforma assim que a gente consegue ver isso.

**Aurelio Saraiva:** Não, não, cara. Acho que você consegue ver no próprio repositório, tá? Ah, autentication. Deixa eu ver. Deixa que eu só acho aqui já eu te mando já.

**Mateus Teixeira Castro:** Tá, porque aí eu poderia usar uma porta que já tá, tipo, se se o local estiver utilizado, poderia estar usando alguma porta ali que já tá configurada lá.

**Aurelio Saraiva:** Eita. Tô vendo onde que tá configurando isso aqui, tá? Pera aí. Ah, tá. Não, não é, não é aqui, tá? Não é diretamente no alfa, tá? É na no cadastro pro, é que o que acontece, tá? você tá usando aí é um um aplicativo de de off que tá cadastrado dentro do off, né? E lá dentro lá ele tem umas configurações que esse essa autenticação ela suporta qual que é o

**Mateus Teixeira Castro:** M.

**Aurelio Saraiva:** o endereço dela, né? Eh eh você vai ter que abrir com o a trad lá mesmo, tá?

  
  

### **00:04:54**

  

**Aurelio Saraiva:** Provavelmente provavelmente eh isso tá no banco de dados,

**Mateus Teixeira Castro:** Ah.

**Aurelio Saraiva:** não tá no no código, tá? Porque são várias aplicações, né? Ou seja, tipo, a ferramenta de backoffice tem uma é um app, a ferramenta do Greencare tem outro app, a ferramenta do MDO tem outro app, né? E cada uma tem uma configuração diferente, né? E você provavelmente tá usando a que é configuração do post,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** desculpa, do Postm,

**Mateus Teixeira Castro:** É do PM.

**Aurelio Saraiva:** né? Eh,

**Mateus Teixeira Castro:** É,

**Aurelio Saraiva:** então aí ele tá conferindo uma um callback que o Postman entende,

**Mateus Teixeira Castro:** não entendi.

**Aurelio Saraiva:** tá?

**Mateus Teixeira Castro:** Tá.

**Aurelio Saraiva:** E aí por isso que você tá usando uma um, por exemplo, local host, né? Aí não vai bater porque ele vai dar, ele vai fazer a assinatura da, da URL e vai dizer: "Cara, esse essa URL de registramento que você tá mandando devolver o token, eu não, eu não reconheço, né?" Tá?

**Mateus Teixeira Castro:** Tá, entendi. Teria,

  
  

### **00:05:45**

  

**Aurelio Saraiva:** Então é é isso,

**Mateus Teixeira Castro:** você teria alguém para indicar,

**Aurelio Saraiva:** é isso que tá rolando aí com de problema, tá?

**Mateus Teixeira Castro:** tá? Então aí você teria alguém para indicar que poderia entrar em contato Eu

**Aurelio Saraiva:** pode marcar o Arícara ou se quiser abrir a lá no canal lá do do plataforma security, tá? Eu marco o Ari ali e tudo mais, até os anon também, né?

**Mateus Teixeira Castro:** acho que eu não tô nesse canal. Deixa eu ver. É, não tô nele.

**Aurelio Saraiva:** É, mas vê aqui, né?

**Mateus Teixeira Castro:** Eu não tô nesses plataformas security.

**Aurelio Saraiva:** Deixa eu ver. Ah, deixa eu ver se ele renumera. Eh, Tech application Security.

**Mateus Teixeira Castro:** Ah, tá. Tô sim. Tá beleza. Vou mandar lá então.

**Aurelio Saraiva:** Isso. Manda, manda ali, tá? Se quiser pode marcar o Ari ou Nom para pedir ajuda, tá, cara? Aqueles que são as pessoas de referência ali para pro ALF, tá? Tá,

**Mateus Teixeira Castro:** Tá.

**Aurelio Saraiva:** mas eh eh provavelmente eles vão acabar eh cadastrando, querendo uma aplicação exclusivamente para você usar no no cloud local, tá? Aí a gente cadastra, não é de conflito com mais nada, né? É até melhor pra gente ter rabilidade,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né? Ou seja, se a gente precisar bloquear essa aplicação, né? Eu não bloqueio todo mundo que tá usando postm, né?

**Mateus Teixeira Castro:** Entendi. Tá. Então beleza, então vamos fazer isso aqui então.

**Aurelio Saraiva:** Fechou.

**Mateus Teixeira Castro:** Então obrigadão.

**Aurelio Saraiva:** Fechou aí, então. Valeu, Mateus.

**Mateus Teixeira Castro:** Vale,

  
  

### **A transcrição foi encerrada após 00:07:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
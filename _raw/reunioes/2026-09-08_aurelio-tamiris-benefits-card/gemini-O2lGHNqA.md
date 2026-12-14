# **ð Observações**  

 set. 8, 2026

## **Aurelio / Tamiris - Benefits card**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tamiris Meves](mailto:tamiris.meves@creditas.com)

Anexos [Aurelio / Tamiris - Benefits card](https://calendar.google.com/calendar/event?eid=MWxxNzRmMmRxMjY2cXJlMjlhamJuc2E5NHIgdGFtaXJpcy5tZXZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?usp=drive_web&tab=t.y0gkm7yhugeb) 

  
  

### **Resumo**

Revisão da aplicação Benefits Card via diagnóstico de acessos e segurança  
  
**Análise da aplicação**  
Avaliação de problemas técnicos e interface precária da ferramenta Benefits Card.  
  
**Revisão de acessos**  
Concessão de acesso administrativo para triagem de usuários ativos no sistema.  
  
**Segurança e governança**  
Debate sobre riscos financeiros e necessidade de definir um responsável oficial.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de governança do Benefits Card** A equipe decidiu envolver Ana Lu para identificar a propriedade da aplicação Benefits Card e, posteriormente, propor a migração do sistema para o ambiente de Backoffice, visando a padronização via SSO e a melhoria no controle de acessos.

  
  

### **Próximas etapas**

  - \[Tamiris Meves\] Revisar acessos: Analisar a lista de usuários da plataforma Benefits Card. Identificar e remover acessos de pessoas que não fazem mais parte do time ou que não necessitam da permissão.
  - \[Tamiris Meves\] Contatar Ana Lu: Informar Ana Lu sobre o acesso administrativo atual na ferramenta. Solicitar orientações sobre a responsabilidade de aprovadores e o futuro da aplicação.
  - \[Aurelio Saraiva\] Investigar perfis: Analisar as permissões associadas a cada perfil dentro da plataforma. Documentar as funcionalidades de cada nível de acesso para o time.
  - \[Tamiris Meves\] Criar thread: Iniciar um tópico de comunicação oficial com Ana Lu e Aurelio Saraiva. Organizar as discussões sobre o futuro e a melhoria da aplicação.

  
  

### **Detalhes**

  - **Identificação e contextualização da aplicação Benefits Card**: Tamiris Meves e Aurelio Saraiva discutiram problemas técnicos anteriores relacionados à VPN e à aplicação denominada "Benefits Card", que é utilizada para realizar a carga de créditos no cartão de benefícios da empresa. Ambos concordaram que a interface da ferramenta é arcaica e de qualidade precária, sendo considerada pelos participantes como uma anomalia tecnológica ([00:01:32](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.u5jwdwsr7x0u)).
  - **Concessão de acesso administrativo e revisão de usuários**: Tamiris Meves solicitou acesso administrativo para iniciar uma revisão dos usuários ativos no sistema, observando que o processo envolveria a verificação direta com as lideranças. Aurelio Saraiva concedeu o acesso de administrador, explicando que a senha do sistema é fixa ("Creditas 123") e utilizada pelo perfil de desenvolvedor ([00:03:16](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.6qep2yipbly4)). Durante a análise inicial, foi constatado que diversos usuários ainda possuem acesso, embora muitos já tenham saído da empresa ou não necessitem dessa permissão, o que motivou Tamiris Meves a planejar uma triagem detalhada desses perfis ([00:02:28](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.4i0uvyyrw3wr)) ([00:08:08](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.lf4p00mxaf2v)). Foi notado que a plataforma não permite a alteração direta de níveis de permissão, exigindo a exclusão e a recriação de perfis para gerenciar os acessos ([00:09:00](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.nbh40lfh7qf)) ([00:10:22](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.5eif4glzjetp)).
  - **Riscos de segurança e governança da aplicação**: Foi debatido o risco de segurança inerente à aplicação, visto que ela possui a capacidade de movimentar recursos financeiros e atualmente não conta com uma equipe dedicada para sustentação, sendo operada apenas em casos de incidentes ([00:04:06](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.v3u3z8raouel)). Aurelio Saraiva recomendou envolver Analu, que trabalha com o novo cartão de crédito da Creditas, para ajudar a identificar um responsável oficial pela governança do sistema, uma vez que a equipe de tecnologia não possui um proprietário definido para esta ferramenta ([00:04:51](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.np4w58iyk6bn)).
  - **Propostas de melhoria e modernização do sistema**: Aurelio Saraiva sugeriu que, idealmente, a aplicação deveria ser configurada utilizando o Single Sign-On (SSO) para garantir maior rastreabilidade e segurança aos acessos ([00:06:40](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.f2hqg3aubuya)). Adicionalmente, foi discutida a importância de migrar a aplicação para o ambiente de back-office, o que permitiria a integração automática com o SSO e facilitaria a gestão de acessos por meio de grupos, substituindo o modelo atual de login por e-mail e senha ([00:07:25](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.uy6yuvrzagts)). Embora exista o desejo de unificar os sistemas no futuro, foi ressaltado que essa migração não é uma prioridade imediata da equipe ([00:06:40](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.f2hqg3aubuya)) ([00:09:45](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.8k3r1oz7jf3y)).
  - **Próximos passos e ações futuras**: Tamiris Meves se comprometeu a realizar a revisão dos acessos existentes e reportar à liderança, incluindo Ricardo Gar, para validar a necessidade das contas ativas ([00:08:08](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.lf4p00mxaf2v)) ([00:09:45](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.8k3r1oz7jf3y)). Após essa etapa, Tamiris Meves planeja iniciar uma comunicação conjunta com a participação de Analu para discutir o futuro da plataforma, a definição de um responsável e potenciais melhorias de segurança ([00:05:46](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.e6nbvcpsdfv9)) ([00:11:04](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.srp7ntgjww2f)). Aurelio Saraiva também se dispôs a verificar, via cloud, as permissões específicas de cada perfil dentro da plataforma para auxiliar no processo de auditoria de acessos ([00:10:22](https://docs.google.com/document/d/1Kg7fxo4YRhVxNQJa6AbxU1SeSo-V4wEQKv-O2lGHNqA/edit?ouid=108913238464406425154#heading=h.5eif4glzjetp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vwyn8cPRnuzNaFeoGHzODxIXOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **Aurelio / Tamiris - Benefits card - Transcrição**

### **00:00:00**

  

**Tamiris Meves:** bem, Aurélio?

**Aurelio Saraiva:** tudo ótimo.

**Tamiris Meves:** Que bom, que bom.

**Aurelio Saraiva:** Vamos lá,

**Tamiris Meves:** Bora lá.

**Aurelio Saraiva:** vamos falar de problemas.

**Tamiris Meves:** Ah, não queria, né, mané? Tem que resolver, né? Tá com acesso. Eu lembro que você tava com problema na VPN, né?

**Aurelio Saraiva:** Ah, deixa eu verificar. faz tempo. Ah, sei lá.

**Tamiris Meves:** Boa.

**Aurelio Saraiva:** Tá. Qual que é o endereço aplicação mesmo? Nem lembro mais qual é.

**Tamiris Meves:** Ai, acho que é Benefits Card. Deixa eu pegar aqui Benefits. Eita, escrevi tudo benefits. Deixa eu ver se eu acho aqui. Benefit traço card. Hum. Nham nham nham nham. Deixa eu ver qual a vitória, aquela que tinha acessado. Vamos ver aqui. Xem,

**Aurelio Saraiva:** Так.

  
  

### **00:01:32**

  

**Tamiris Meves:** acho que eu te mandei. Deixa eu ver se eu acho pela nossa conversa.

**Aurelio Saraiva:** Ah, é verdade, né? Deixa eu ver aqui.

**Tamiris Meves:** Benefica parar. Caramba, achei. Vou te mandar aqui na reunião para ficar mais fácil.

**Aurelio Saraiva:** OK.

**Tamiris Meves:** Aí, pelo que você falou, é o time de benefícios que usa, né? Mas o que que tem nessa aplicação? Você sabe dizer o que que ela faz?

**Aurelio Saraiva:** Eh,

**Tamiris Meves:** O que que ela cuida?

**Aurelio Saraiva:** deixa o ponto que essa aplicação ela coloca crédito no no cartão de benefício.

**Tamiris Meves:** Hum. Hum. No nosso verdinho.

**Aurelio Saraiva:** É isso aí. Arbitariamente,

**Tamiris Meves:** Hum.

**Aurelio Saraiva:** só que tá vendo? É isso aí. São bem ruim.

**Tamiris Meves:** Nossa, feinha, né?

**Aurelio Saraiva:** Sim.

**Tamiris Meves:** Foi que isso, Aurélio? Você cuida da forma aí? Não melhorou. Tadinha da b\*\*\*\*\*\*\*.

**Aurelio Saraiva:** E não,

  
  

### **00:02:28**

  

**Tamiris Meves:** Olha, toda feia.

**Aurelio Saraiva:** eu eu não mexo em anomalias não. Isso aqui é uma anomalia.

**Tamiris Meves:** Que isso? Olha, é de outra outra espécie, né? Olha que diferente.

**Aurelio Saraiva:** Sei lá,

**Tamiris Meves:** Nossa,

**Aurelio Saraiva:** sei lá o que que fizeram aqui.

**Tamiris Meves:** tadinha dela.

**Aurelio Saraiva:** Sim, ó.

**Tamiris Meves:** Caraca.

**Aurelio Saraiva:** E aí o que tem aqui é essas opções aqui, tá vendo?

**Tamiris Meves:** Hum.

**Aurelio Saraiva:** Tá vendo? Bem arcaico,

**Tamiris Meves:** Nossa,

**Aurelio Saraiva:** ó.

**Tamiris Meves:** bem mesmo.

**Aurelio Saraiva:** Ó, desativado. Desativado. Eh, até tipo tem uma galera aqui que tem acesso. Eu não sei nem se deveria ter. Não sei nem se ainda tá. Não acreditas.

**Tamiris Meves:** Eh, eu tô vendo já por alguns nomes que eu sei que alguns já saíram,

**Aurelio Saraiva:** Uhum.

**Tamiris Meves:** que eu tenho certeza que já saíram, mas o que que dá pra gente fazer, né?

  
  

### **00:03:16**

  

**Tamiris Meves:** Eh, a gente ganha o acesso admin. Eu não sei como é que funciona, se quando você liberar para mim e eu já estarto aquela revisão de acessos do Slack. Aí a gente já descobre quem precisa ou não.

**Aurelio Saraiva:** Sim.

**Tamiris Meves:** Já vê direto com as lideranças.

**Aurelio Saraiva:** Uhum.

**Tamiris Meves:** Hum.

**Aurelio Saraiva:** Tá.

**Tamiris Meves:** Mais interessante.

**Aurelio Saraiva:** Eu eu achava que eu já tinha dado acesso para vocês já sei aqui.

**Tamiris Meves:** Não, eu lembro uma vez que a gente falou sobre, mas eu acho que na época não chegou a dar.

**Aurelio Saraiva:** Uhum. Tá.

**Tamiris Meves:** Não tem uma rul de mim aí.

**Aurelio Saraiva:** Deixa eu ver. Eu acho,

**Tamiris Meves:** F administrator.

**Aurelio Saraiva:** deixa eu ver, deixa eu ver qual que é a minha roll aqui. Talvez a minha Ah,

**Tamiris Meves:** Boa.

**Aurelio Saraiva:** develop. É isso aí. Deloper tem acesso ao admin.

**Tamiris Meves:** Ah, interessante.

**Aurelio Saraiva:** Eh, eu coloco o seu e-mail.

**Tamiris Meves:** Pode porque não paga por usuário esse, né, Aurélio?

  
  

### **00:04:06**

  

**Aurelio Saraiva:** Não,

**Tamiris Meves:** É nossa interna,

**Aurelio Saraiva:** isso aqui é sistema interno.

**Tamiris Meves:** né?

**Aurelio Saraiva:** É sistema interno. Isso.

**Tamiris Meves:** Não pode liberar para mim e depois eu libero pro time nominal mesmo. Melhor.

**Aurelio Saraiva:** Ó, aí. É que não aparece aqui, tá? Mas eu vou mandar para você, para você a senha te mandei aí, tá? Porque ele criou uma senha chamada Creditas 1 2 3.

**Tamiris Meves:** Ah, será que é aleatório que ele cria?

**Aurelio Saraiva:** Não, aleatório não é fixo,

**Tamiris Meves:** Ah,

**Aurelio Saraiva:** né?

**Tamiris Meves:** é fixa, né?

**Aurelio Saraiva:** Toda vez é assim.

**Tamiris Meves:** Aliás, interessante essas plataform aí, viu?

**Aurelio Saraiva:** Sim.

**Tamiris Meves:** A orelha

**Aurelio Saraiva:** Não, interessante, né? E e não só isso, né? Mais interessante é que ela ela tem poder de movimentar dinheiro.

**Tamiris Meves:** é e tá assim, né? Solta, livre, leve e feliz.

**Aurelio Saraiva:** É, vê, ó.

  
  

### **00:04:51**

  

**Aurelio Saraiva:** Deixa eu ver. Tem, eu não sei como é que opera ela aqui, né? Mas assim, eh, faço nem ideia do que que como é que funciona isso.

**Tamiris Meves:** E só caiu com você, Aurélio. O pessoal foi saindo e ficou com você o acesso.

**Aurelio Saraiva:** Eh, sim, o pessoal foi saindo e aí eh, sobrou eu com acesso a essa ferramenta, né? Só que não existe mais time que cuida dessa ferramenta, não existe mais ninguém, sabe?

**Tamiris Meves:** Caraca. E como é que a gente vai tipo definir aprovadora, essas coisas? Porque ainda existe o verdinho, tem ar que dá sustentação, não tem?

**Aurelio Saraiva:** Hum. Aí que tá. É mais ou menos. Tá lá rodando a sustentação. É quando rola o incidente.

**Tamiris Meves:** Aí o pessoal olha, né? Senão

**Aurelio Saraiva:** É, é a sustentação quando olha o incidente, tá? O que que eu recomendo aqui, Tamiras? Eh, puxar ALALU, tá?

**Tamiris Meves:** analô.

  
  

### **00:05:46**

  

**Aurelio Saraiva:** É,

**Tamiris Meves:** Tá.

**Aurelio Saraiva:** aun não tá responsável diretamente com esse cartão, mas ela tá envolvida com com o cartão de crédito da Creditas novo,

**Tamiris Meves:** Hum.

**Aurelio Saraiva:** tá?

**Tamiris Meves:** E meio que esse é meio é legado, né? Meio que tá ali, né?

**Aurelio Saraiva:** Make que é, talvez esteja junto ali, não sei como é que vai ser a divisão ali, né, desse processo, mas talvez é ela consiga dar um um norte com isso aqui, tá?

**Tamiris Meves:** Nossa, interessante. Tá, eu vou chamar ela sim, vou falar que a gente tá com acesso, né? E se ela tem alguma ideia, né? Se ela vai querer ser aprovadora ANER, como é que vai ser?

**Aurelio Saraiva:** Eita\! O pior que ninguém tecnologia sabe dizer quem que deveria ser o disso aqui, sabe?

**Tamiris Meves:** Sim.

**Aurelio Saraiva:** Mas talvez a Lu consiga encontrar a pessoa que deveria ser ner. Ela pode falar mais alto em alguns lugares aí e achar o um um áudio para isso aí.

**Tamiris Meves:** Boa. E será que com o novo cartão de crédito esse vai ser descontinuado ou não?

  
  

### **00:06:40**

  

**Tamiris Meves:** Você acha que vai manter? Vai ser separado mesmo?

**Aurelio Saraiva:** Hum. A ideia, a ideia é separar no futuro. É separar, não,

**Tamiris Meves:** Hum.

**Aurelio Saraiva:** desculpa, é,

**Tamiris Meves:** Juntar, né? Unificar.

**Aurelio Saraiva:** é juntar, mas isso tá longe de de acontecer,

**Tamiris Meves:** Entendi.

**Aurelio Saraiva:** tá?

**Tamiris Meves:** Ah, é, ainda mais que sistema legado assim demora pra galera mexer.

**Aurelio Saraiva:** É o Sim,

**Tamiris Meves:** Até o medo de cair, né? Ainda mais que cuida do saldo, essas coisas.

**Aurelio Saraiva:** sim. O ideal é que essa aplicação ela fosse configurada debaixo do SSO, né? Pelo menos, né?

**Tamiris Meves:** É,

**Aurelio Saraiva:** Pra gente ter rejabilidade.

**Tamiris Meves:** pelo menos tá com É, tem, já tem a flag da VPN, mas o login tá por e-mail e senha. Será que não dá pra gente colocar login com Google?

**Aurelio Saraiva:** Então é, então provavelmente dá, né? Alguém só tem que priorizar para poder desenvolver, né? tem que rodar, né?

  
  

### **00:07:25**

  

**Aurelio Saraiva:** O ideal, porque assim,

**Tamiris Meves:** Aí Anal vai ter que pedir.

**Aurelio Saraiva:** o ideal é colocar debaixo do backofice, né? É,

**Tamiris Meves:** Ah, verdade, verdade.

**Aurelio Saraiva:** o ideal é,

**Tamiris Meves:** Até achei que ia tá lá.

**Aurelio Saraiva:** então,

**Tamiris Meves:** É.

**Aurelio Saraiva:** era para migrar lá só porque o o time o time que tava tocando isso aí foi acabou sendo disperiorizado e foi tocando outra frente, né?

**Tamiris Meves:** Hum. Entendi.

**Aurelio Saraiva:** Mas eh o ideal é tá lá dentro do backoffice também, né? Como tipo barra, sei lá, benefício Carles ali, né? E o pedido C por lá também,

**Tamiris Meves:** Uhum.

**Aurelio Saraiva:** né?

**Tamiris Meves:** Sim, ser legal.

**Aurelio Saraiva:** Acho que a gente pode colocar colocar isso como meta ali junto com se Ana Lu conseguir delegar isso para alguém, né?

**Tamiris Meves:** Sim, sim. É,

**Aurelio Saraiva:** Sim.

**Tamiris Meves:** eu vou falar para ela falar que tava com vocês, se ela tem alguém que indique, falar da parte de melhoria de senha, né, até colocar no SS ou até mesmo e migrar, né, pro backofice, se ia ser legal.

  
  

### **00:08:08**

  

**Aurelio Saraiva:** É porque backofice ele já pega o SSO já automático,

**Tamiris Meves:** Sim,

**Aurelio Saraiva:** né? Sim.

**Tamiris Meves:** já pega, já pega lá.

**Aurelio Saraiva:** Isso é. E aí a gente coloca um grupo de acesso aqui de e-mail, né? E aí dá para automatizar ela via acessos, né?

**Tamiris Meves:** É, não, fora que até a gestão de acessas fica melhor, né? Tipo, por grupo é bem mais fácil de controlar, né?

**Aurelio Saraiva:** É, inclusive tem um e-mail aqui que é compartilhado, né? E aí ativo.

**Tamiris Meves:** Eh, essa chave existe mesmo, mas eu vou ver com a liderança que é o inclusive o que tá em cima, que é o Ricardo Gar cuida.

**Aurelio Saraiva:** É,

**Tamiris Meves:** É boa.

**Aurelio Saraiva:** então tem, é,

**Tamiris Meves:** Vou,

**Aurelio Saraiva:** tem bastante tem bastante gente aqui, tá? Eu acho que a maioria das pessoas aqui não precisa de acesso, tá?

**Tamiris Meves:** tá,

**Aurelio Saraiva:** Principalmente developer,

**Tamiris Meves:** não vou Oxe.

**Aurelio Saraiva:** tá? assim, se se até hoje os developers daqui não sabem exatamente quem o que que essa ferramenta faz, se ela existe, eh dificilmente eu acredito que elas pessoas precisam do acesso.

  
  

### **00:09:00**

  

**Tamiris Meves:** Sim, mas eu reparei, ele não deixa mudar o perfil, né? É só excluindo e criando de novo.

**Aurelio Saraiva:** Só revogar aí que tá. Ele não exclui, ele só revoga. Aí

**Tamiris Meves:** Aí se eu por exemplo você me deu acesso de developar e dar operations, tipo, ele vai deixar criar de novo com o mesmo e-mail.

**Aurelio Saraiva:** não, ele vai bloquear você uma vez é com aquele com aquela rola e você com

**Tamiris Meves:** Ô, Aurélio, arruma essa plataforma aí.

**Aurelio Saraiva:** assim ninguém ninguém quer ninguém quer resolver.

**Tamiris Meves:** Que feio. Deixa pro próximo, né? Se ninguém pediu até agora, né?

**Aurelio Saraiva:** Deixa pro próximo. Não,

**Tamiris Meves:** Deixar de achar que até então,

**Aurelio Saraiva:** assim, deixar pro próximo ficou para mim, né, na verdade, né? no final do dia,

**Tamiris Meves:** né?

**Aurelio Saraiva:** né?

**Tamiris Meves:** Ã,

**Aurelio Saraiva:** Só que eu tenho outro problema,

**Tamiris Meves:** bonito.

**Aurelio Saraiva:** né? Essa aqui tá longe do da minha prioridade.

  
  

### **00:09:45**

  

**Tamiris Meves:** É, é. Tá, tá bem ali embaixo, né? Vem não, mas fechou.

**Aurelio Saraiva:** Tá bem. A hora que hora que a gente tiver um vazamento de de dinheiro aqui,

**Tamiris Meves:** É sim.

**Aurelio Saraiva:** aí a gente prioriza.

**Tamiris Meves:** O adv consignado foi assim, né? Só arrumar as credenciais, deixaram no essencial bonitinho, depois que vazou, né? Enfim, oremos.

**Aurelio Saraiva:** É estratégia essa.

**Tamiris Meves:** É a estratégia, né? Como faz, né? Como é que a gente agiliza? Não, brincadeira. Bora então. Perfeito. Tô com acesso. Eu vou primeiro fazer a revisão de quem saiu, que eu já tô vendo uma galerinha,

**Aurelio Saraiva:** Uhum.

**Tamiris Meves:** uns nomes. Dá para saber o que cada perfil libera? Não, né? Você também não deve saber,

**Aurelio Saraiva:** Não,

**Tamiris Meves:** né?

**Aurelio Saraiva:** não, não faço ideia de que cada perfil libera assim, tá?

  
  

### **00:10:22**

  

**Aurelio Saraiva:** Eu posso eu posso entrar via cloud depois aqui e pedir para ele investigar o que que cada perfil faz aqui dentro da plataforma para ver se ele consegue dar um cheiro para mim e aí eu te mando ele também, tá?

**Tamiris Meves:** Tá, pode ser. Perfeito. Só paraa gente ter,

**Aurelio Saraiva:** É.

**Tamiris Meves:** porque pelo jeito develop, né? Mas se a galera não tem conhecimento, mas não deixa mudar o perfil. Aí se a pessoa quiser ter, não deixa nem renomear,

**Aurelio Saraiva:** Uhum.

**Tamiris Meves:** né?

**Aurelio Saraiva:** Não,

**Tamiris Meves:** Se deixasse mudar o e-mail.

**Aurelio Saraiva:** deixa.

**Tamiris Meves:** Ah, muito feio. Quero mais. Não pode excluir aí, revoga. Fal,

**Aurelio Saraiva:** Vou vou excluir tudo.

**Tamiris Meves:** eu vou excluir a agenda. Não, excluir tudo. Nunca falamos sobre Não,

**Aurelio Saraiva:** Exclui tudo.

**Tamiris Meves:** brincadeira. Mas eu vou fazer a revisão de acesso de usuário. Depois já mando pra liderança também ver. Que triste, hein?

  
  

### **00:11:04**

  

**Tamiris Meves:** Toda feinha.

**Aurelio Saraiva:** É bom. É bem fininho esse aqui.

**Tamiris Meves:** Mas é isso.

**Aurelio Saraiva:** Bom, aí você me avisa, tá?

**Tamiris Meves:** Uhum.

**Aurelio Saraiva:** E se quiser depois com a Analis abrir uma trad com aô e junto comigo ali, né? Que aí você pode introduzir o tema com ela ali assim,

**Tamiris Meves:** Tá.

**Aurelio Saraiva:** né? E eu posso dar mais contexto para ela também do do do problema da plataforma, o que que ela faz,

**Tamiris Meves:** Vocês

**Aurelio Saraiva:** o que que ela não faz. Talvez Ana Luna muito provmente Ana Luna nem sabe exatamente o que essa plataforma faz e o que que ela

**Tamiris Meves:** não sabem nem da existência mesmo. Acho que a maioria assim, porque até pedido de acesso é raro. Tipo, é só essa menina que mudou de diário e pediu, mas eu nem sei se os outros sabem ou usam de fato, né? Às vezes é só para consulta,

**Aurelio Saraiva:** então

**Tamiris Meves:** enfim. Bom, mas fechou, Aurélio, muito obrigada. Eu vou fazer uma primeira revisãozinha aqui, eu vou fazer a da liderança e depois eu já crio uma tradzinha já pra gente falar com a Anal.

**Aurelio Saraiva:** Fechou, então.

**Tamiris Meves:** Fechou. Tô obrigada,

**Aurelio Saraiva:** Fechou.

**Tamiris Meves:** viu?

**Aurelio Saraiva:** Valeu, Tchau.

  
  

### **A transcrição foi encerrada após 00:12:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
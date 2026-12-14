# **ð Observações**  

 out. 21, 2026

## **Teste anual de acesso direto a AWS**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Foundation Tribe](mailto:foundation-tribe@creditas.com)

Anexos [Teste anual de acesso direto a AWS](https://calendar.google.com/calendar/event?eid=MjE4cHE4cXJzcjRicTZsYjZ0Y2hhZ2dxZmxfMjAyNjEwMTNUMTcwMDAwWiByYWZhZWwubGVvbmFyZG9AY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?usp=drive_web&tab=t.a9x8y3xeaznl) 

  
  

### **Resumo**

Testes de acesso realizados e falhas de autenticação resolvidas com sucesso.  
  
**Testes de acesso e autenticação**  
Verificações de acesso bem-sucedidas. Falha de autenticação resolvida com a remoção do fator desatualizado.  
  
**Configuração e centralização de acessos**  
Novo fator de autenticação cadastrado com sucesso. Discussão sobre acessos de emergência e ferramentas centralizadas.  
  
**Frequência e verificação regulatória**  
Procedimento documentado e testes recorrentes agendados para daqui a 365 dias.

  
  

### **Decisões**

## **Alinhada**

  - **Manutenção da frequência anual de testes** A equipe definiu manter a recorrência dos testes de acesso break-the-glass com frequência anual.

  
  

### **Próximas etapas**

  - \[Renato Zannon\] Revisar MFA: Adicionar chaves de autenticação adicionais para garantir redundância no acesso.
  - \[Renato Zannon\] Configurar PESK: Cadastrar a chave PESK no sistema para o gerenciamento de acesso.
  - \[Aurelio Saraiva\] Verificar acesso: Acessar a conta SCD para confirmar o funcionamento após o cadastro do autenticador multifator.
  - \[Aurelio Saraiva\] Cadastrar MFA: Configurar o autenticador multifator na conta de usuário para garantir a segurança da sessão.
  - \[Rafael Leonardo\] Documentar testes: Registrar as informações do teste anual de acesso no Dev Experiency Foundation.
  - \[Rafael Leonardo\] Compartilhar relatórios: Compartilhar os dados do teste de acesso com os times de processos e de risco e compliance.

  
  

### **Detalhes**

**Testes de Acesso aos Ambientes de Fintech e SCD e Problemas de Autenticação**: Renato Zannon realizou testes de acesso aos ambientes da Fintech e SCD utilizando um token físico, obtendo sucesso em ambas as verificações. Durante o procedimento, Aurelio Saraiva tentou autenticar, mas encontrou falhas devido a um fator de autenticação multifator desatualizado, sem registros de uso há trezentos e setenta dias. Diante do problema, Rafael Leonardo removeu o fator de autenticação multifator do usuário de Aurelio Saraiva para permitir um novo cadastro nos ambientes da Fintech e SCD ([00:01:36](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.ov7cfh7o8be7)).

-----

**Configuração de Novo Fator de Autenticação Multifator e Discussão sobre Centralização de Acessos**: Com o auxílio de Rafael Leonardo, Aurelio Saraiva realizou o cadastro de um novo fator de autenticação multifator no console da Amazon Web Services e confirmou o sucesso na autenticação dos ambientes ([00:03:11](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.k3xk47cm2ypp)). Ingrid Rosselis levantou uma questão sobre a separação dos usuários de emergência ("break the glass") caso a organização migre para o Okta, apontando um potencial ponto de falha se a ferramenta centralizada de autenticação falhar ([00:04:40](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.mzwpk563r9r8)). Rafael Leonardo argumentou que o time de Gestão de Identidade e Acesso ainda não tratou do tema e expressou concordância de que portas de acesso de emergência devem utilizar mecanismos diferentes e nativos, como usuários do Identity and Access Management da Amazon Web Services, em vez de depender da mesma ferramenta utilizada no dia a dia ([00:06:07](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.jf6tmr4vs6rn)).

-----

**Frequência dos Testes de Acesso e Verificação Regulatória com o Banco Central**: Ingrid Rosselis questionou se órgãos reguladores, como o Banco Central, exigem reporte ou possuem conhecimento sobre esses testes periódicos de acesso. Rafael Leonardo respondeu que o assunto não foi reportado ao time de Governança, Risco e Conformidade e que o Banco Central possivelmente desconhece o teste, mas se comprometeu a documentar o procedimento no Experience Foundation e a compartilhar com os times de processos e de Governança, Risco e Conformidade para avaliar a necessidade de reporte regulatório. Ao final, os participantes validaram o sucesso do procedimento com três autenticações bem-sucedidas e acordaram em manter a recorrência dos testes para daqui a um ano, ou trezentos e sessenta e cinco dias ([00:03:11](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.k3xk47cm2ypp)) ([00:08:24](https://docs.google.com/document/d/1AaAW2lNntBEUvZwazU-bT3pTOk72Dx04tCSsqdeFm1c/edit?ouid=108913238464406425154#heading=h.hbnwu8ip4vt0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9jRymEmh1fWrgbj9IU8bDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **Teste anual de acesso direto a AWS - Transcrição**

### **00:00:00**

  

**Renato Zannon:** tá meu MFA aqui.

**Rafael Leonardo:** tinha esquecido de ativar transcrição. Então o Zanon foi o primeiro a puxar fila. Ele já testou acesso na Fintec, deu bom. Eh, e aí?

**Renato Zannon:** Sei.

**Rafael Leonardo:** Putz, pode seguir para CD, mano.

**Renato Zannon:** Vou test eh vou testar esse CD agora. Preencher o password. E foi liso também.

**Rafael Leonardo:** Muito bom.

**Renato Zannon:** Depois eu só vou revisitar aqui os MFS,

**Rafael Leonardo:** Fechou.

**Renato Zannon:** garantir que eu tô com mais de eh mais de uma chave aqui que aqui eu loguei com minha chave do chave física, né? Token físico.

**Rafael Leonardo:** Boa.

**Renato Zannon:** Agora já tem PESK, então vou colocar no PESK depois. Olha gente, vou voltando paraa outra lá.

**Rafael Leonardo:** Valeu,

**Ingrid Rosselis:** Valeu.

**Rafael Leonardo:** mano.

**Ingrid Rosselis:** Tchau. Tchau.

**Rafael Leonardo:** Eh,

**Renato Zannon:** Yeah.

**Rafael Leonardo:** acesso a fintec de 10. Por que que eu preciso dessa volta toda? Ele abriu outra console. Deixa eu compartilhar a tela.

  
  

### **00:01:36**

  

**Rafael Leonardo:** E ficava uma mulher uma mulher achou que era ele disse ou não chama mais. Chama mais, chama mais. Chama scd. Deu bom também. Eh, o autofio do Pass hoje não funcionou tão bem, mas não era isso que a gente tava testando, então deu tudo certo.

**Aurelio Saraiva:** Окей.

**Rafael Leonardo:** Falta só o Aurélio e aí a gente só precisa colar nessa reunião de novo ano que vem.

**Aurelio Saraiva:** Tá. Eh, o meu deu ruim, tá?

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** O meu deu ruim aqui. Eh,

**Rafael Leonardo:** Na onde?

**Aurelio Saraiva:** trocou o factor porque h ano atrás aqui eu não tava

**Rafael Leonardo:** Putz.

**Aurelio Saraiva:** usando ainda, centralizando tudo no password,

**Rafael Leonardo:** Tá. Você quer que eu lime o factor do seu usuário para você poder cadastrar de novo na fintech e na scd,

**Aurelio Saraiva:** por favor.

**Rafael Leonardo:** né?

**Aurelio Saraiva:** Sim,

**Rafael Leonardo:** Olha só, o teste serviu para alguma coisa, cara.

**Aurelio Saraiva:** você reveu, cara.

**Rafael Leonardo:** Já pensou se o Zanão tivesse de férias, eu tivesse de férias e a gente precisasse do break the glass do Aurélio?

  
  

### **00:03:11**

  

**Aurelio Saraiva:** É, a gente dá um jeito, né?

**Rafael Leonardo:** Última atividade há 370 dias atrás.

**Aurelio Saraiva:** Sinal que eu não entrei, viu?

**Rafael Leonardo:** Exatamente, exatamente. Tô dando um remove do seu MFA. Beleza, tenta logar de novo. Fiz na fintech. Agora eu tô indo para CD.

**Aurelio Saraiva:** Okay.

**Rafael Leonardo:** Vocês falam, falo longe. Não, não, não. Daí eu não sou, tem outros que eu vou falar. Não, não, essa não é minha, tá? Então vocês faz favor, faz a chamadinha de casa. Rapaz, tá fazendo muito áudio aí?

**Antonio Gean Rodrigues De Sousa:** Mais ou menos.

**Hudson Douglas Pereira:** Mais

**Antonio Gean Rodrigues De Sousa:** Tem uma conversa lá longe, não dá para entender muito bem.

**Ingrid Rosselis:** Pessoal tá animado, isso que importa. Yeah.

**Aurelio Saraiva:** Deixa eu compartilhar minha tela com vocês aqui para vocês não ficarem.

**Rafael Leonardo:** Boa. Removi o seu MFA da SCD também. Acabei de fazer. Olha só, deu bom na fintech.

**Aurelio Saraiva:** É, eu consegui, né? Farque aqui

  
  

### **00:04:40**

  

**Rafael Leonardo:** Agora você só precisa cadastrar MFA porque enquanto você não cadastrar, você não faz nada.

**Aurelio Saraiva:** é fantástico.

**Rafael Leonardo:** Aí vai em IAM ali

**Aurelio Saraiva:** Cadast mesmo.

**Rafael Leonardo:** no painel de busca. E aí vai ter calho, você tá usando. Ah, boa. Adicionar MFA para você. Clica em adicionar MFA e vai, filhão.

**Aurelio Saraiva:** É, eu tô fazendo já.

**Rafael Leonardo:** A console da Amazon muda mais do que sei lá. Então,

**Ingrid Rosselis:** Posso tirar outra dúvida?

**Rafael Leonardo:** manda

**Ingrid Rosselis:** Eh, esses caras, eu lembro que a gente fez a atualização pelo TFOR Account Organizations, no caso de a gente, por exemplo, ir pro Octa e ter alguma coisa desse tipo, eh, gerenciada em outro local, a gente mantém esses usuários Breaking the Glass separados do jeito que tá hoje, por exemplo, ou a gente moveria isso para uma, possivelmente uma outra ferramenta? perguntando mais, porque aí você gera um ponto de de falha também, né? Tipo, imagina que a outra ferramenta cai ou que a gente precisa, sei lá, tipo, do SSO ou de alguma outro tipo de Google Workspace para entrar nela,

  
  

### **00:06:07**

  

**Rafael Leonardo:** É assim,

**Ingrid Rosselis:** sabe?

**Rafael Leonardo:** acho que idealmente o time de GM ainda não. Ah, boa. Você conseguiu cadastrar, mana?

**Aurelio Saraiva:** Sim, sim. Celastei aqui já.

**Rafael Leonardo:** Já só faz logout,

**Aurelio Saraiva:** Agora só tem essas mensagenzinhas aí fantásticas.

**Rafael Leonardo:** logon, porque você tem que estar numa sessão que foi inicializada com MFA para essas mensagens não aparecerem. Eh, e aí voltando pra pergunta da Ing, o time de Aim ainda essencialmente não procurou a gente para falar sobre isso, mas então e sei lá, talvez a resposta mais direta paraa sua pergunta seja a gente simplesmente não tá considerando isso ainda. Eh,

**Ingrid Rosselis:** Так.

**Rafael Leonardo:** acho que no momento e se essa conversa começar a acontecer, seja de sair do Google Workspensaces e ir pro OTTA ou de e além disso levar o Break the Glass pro Ota, daí eu acho que putz, sua consideração faz total sentido. Assim, eu também sou meio eh sou meio contra se o nosso acesso por trás do se o nossa se a nossa porta dos fundos eh depende da mesma ferramenta que a gente usa na nossa porta da frente.

  
  

### **00:07:06**

  

**Rafael Leonardo:** Então é uma porta dos fundos, brother. Tem que ser um mecanismo diferente. O mais diferente é o nativo da AWSque é IM user. Então, enfim, mas daí de novo, né? Talvez Octa resposta aí. Deu bom, mano. Só ir pra próxima.

**Aurelio Saraiva:** Ja.

**Rafael Leonardo:** Eh, enfim. Mas daí acho que vale vale e levar esses pontos ou esse em consideração se em algum momento a gente de fato for pensar nisso mesmo.

**Ingrid Rosselis:** Tá, valeu.

**Rafael Leonardo:** Mas assim,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** nesse momento eu sei tanto do octa quanto você. Foi mal. Vai lá, Aurélio.

**Aurelio Saraiva:** não me me confirma só o ID da ro da SCD.

**Rafael Leonardo:** Acredita traças CD, traç organization. Dá para logar sem o edit.

**Ingrid Rosselis:** Eu tava mais pensando nisso porque, tipo, a gente esquece que essas coisas existem, aí quando vem a, tipo, o teste anual, aí eu lembrei que tinha esse caso, por exemplo, sabe?

**Rafael Leonardo:** Pois é, é a idade, a idade, a ideia inclusive do do do teste anual e tal para esse tipo de coisa é lembrar a gente que existe assim, a gente no ano passado a gente até tinha discutido sobre periodicidade Eh, enfim, talvez, talvez não, né?

  
  

### **00:08:24**

  

**Rafael Leonardo:** Com se meses a gente teria pegado o o SNC de credencial do Aurélio pendente. Eh, e a gente estaria fazendo um segundo agora que não teria tido problema e tal, mas a gente não tá vendo você logando, tá, Hélio? Então,

**Aurelio Saraiva:** Ah, pera aí que ele abriu

**Rafael Leonardo:** mas você ainda precisa cadastrar MFA, então tá tudo bem. Eh, mas daí vem a vem a minha perguntinha pro ano que vem a gente mantém o encontro daqui a 365 dias ou mais?

**Ingrid Rosselis:** Eu

**Rafael Leonardo:** Eh, eu honestamente, enfim, acho que tá funcionando.

**Antonio Gean Rodrigues De Sousa:** Угуm.

**Ingrid Rosselis:** sou a favor de manter até tirar uma outra dúvida enquanto isso. Eh, questões regulatórias, tipo Bassen, eles influenciam nesse tipo de teste ou eles nem sabem desse tipo de teste? por exemplo,

**Rafael Leonardo:** É, a gente não reportou pro time de JC, então eu diria que que o Bassen nem sabe. Eh, bom ponto, inclusive. Eh, eu vou criar um item de ação no meu Twist. Eh, eu não, né, agora o meu SNC, eh, porque eu falei que eu vou fazer isso na transcrição.

  
  

### **00:09:37**

  

**Rafael Leonardo:** Eh, eu vou criar um item de ação para poder, eh, documentar isso lá no no Dev Experiency Foundation, eh, e aí compartilhar isso depois com o time de processos do time e tal, e aí compartilhar isso depois com o time de RC, né? se a gente precisar reportar pro Bassé, enfim, eh, temos temos registro e o Aurélio autenticou com sucesso na SCD. Eh, então tudo certo, três de três. Eh, próxima recorrência daqui a um ano.

**Aurelio Saraiva:** Aqui é um ano. Eu vou entrar depois aqui.

**Rafael Leonardo:** Fechou.

**Aurelio Saraiva:** Eu vou cadastrar aqui também aqui na

**Rafael Leonardo:** Boa. É, eu tô colocando pesquinha em todo lugar, cara. Então eu vou voltar aqui e colocar PES aqui de novo, mas se eu não voltar ano que vem eu consigo logar de novo. Então tá tudo bem.

**Ingrid Rosselis:** Mas pode ter os dois, né?

**Rafael Leonardo:** Pode, pode,

**Ingrid Rosselis:** Que o ideal seria até os dois até.

**Rafael Leonardo:** pode.

**Aurelio Saraiva:** então eu vou queastrar.

**Rafael Leonardo:** É, é que assim, eu salvo os dois no peor,

**Aurelio Saraiva:** Eu tenho o PS aqui e vou botar o K aqui também.

**Rafael Leonardo:** então tanto faz.

**Ingrid Rosselis:** É.

**Rafael Leonardo:** Mas boa, gente. Muito obrigado. Era, era isso é tudo, pessoal. Eh, até para esse assunto até ano que vem.

**Evandro Chimatti de Camargo:** At

**Antonio Gean Rodrigues De Sousa:** Valeu galerinha.

**Aurelio Saraiva:** Gente,

**Antonio Gean Rodrigues De Sousa:** Yeah.

**Ingrid Rosselis:** Valeu,

**Aurelio Saraiva:** tchau.

**Ingrid Rosselis:** turma.

**Aurelio Saraiva:** Ja.

**Ingrid Rosselis:** Ciao.

**Giovanna Almeida Sousa:** Beleza.

**Ingrid Rosselis:** Ciao.

**Hudson Douglas Pereira:** Vai.

  
  

### **A transcrição foi encerrada após 00:10:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
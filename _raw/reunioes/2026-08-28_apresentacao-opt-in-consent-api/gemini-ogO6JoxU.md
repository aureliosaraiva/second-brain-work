# **ð Observações**  

 ago. 28, 2026

## **Apresentação Opt-in (Consent API)**

convidado [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com)

Anexos [Apresentação Opt-in (Consent API)](https://calendar.google.com/calendar/event?eid=NWM2ZzdoZjk4ZzU2Nmp1NDJhOTlnZjVza2kgY2FybG9zLnNsdXphbGFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?usp=drive_web&tab=t.o6ajpr5nrzah) 

  
  

### **Resumo**

Reunião definiu arquitetura de solução de consentimento LGPD e aprovou exclusão da prova de posse inicial.  
  
**Estrutura da Solução Consentimento**  
A solução gerencia registros de opt-in e opt-out com base na LGPD. A equipe decidiu remover a prova de posse do escopo do produto mínimo viável.  
  
**Regras e Modelagem Dados**  
O sistema utiliza arquitetura de três tabelas para perfis e histórico, incorporando travas para comunicações essenciais. A recomendação técnica inclui o uso de HMAC-SHA-256 para segurança dos dados.  
  
**Integração e Migração Plataformas**  
Discussões sobre a migração para a ferramenta Braze destacaram a necessidade de operar em modo oculto para validar métricas. A lógica de consentimento exige estrita conformidade com opt-in prévio.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Uso do LPID como chave de identificação** A utilização do LPID como chave de identificação para bloqueio de comunicações na plataforma requer mais análise, devido à alta complexidade de implementação e dependência das áreas de negócio.

  

## **Alinhada**

  - **Exclusão da verificação de prova de posse** A verificação de prova de posse foi removida do escopo inicial do MVP, visando evitar fricção e complexidade excessiva para o usuário.
  - **Obrigatoriedade da migração de dados históricos** A migração dos dados de consentimento legados é obrigatória para estabelecer uma base confiável de opt-in e opt-out, evitando a suposição de permissão para todos os contatos.
  - **Comportamento padrão para consentimento sem histórico** O consentimento para casos de execução de contrato sem histórico migrado será considerado positivo por padrão, enquanto outros canais necessitarão de opt-in explícito.

  
  

### **Próximas etapas**

  - \[Carlos\] Implementar HMAC 256: Adicionar ao backlog a implementação de HMAC 256 em vez da concatenação de dados antes da criação de hash.
  - \[O grupo\] Migrar dados legado: Desenvolver estratégia e executar a migração dos dados de consentimento legados para garantir uma base sólida de opt-in no novo sistema.
  - \[Washington\] Ajustar dados campanhas: Colaborar com as unidades de negócio para enriquecer os dados enviados nos webhooks de disparo de campanhas, permitindo uma tomada de decisão mais precisa sobre o envio.
  - \[Washington\] Refinar estrutura opt-in: Aprimorar a estrutura de dados da tabela de registros de consentimento dentro da plataforma Individuals para suportar a nova lógica de verificação.
  - \[Washington Da Silva Florentino\] Elaborar comparativo: Elaborar um comparativo entre a implementação da solução de consentimento na plataforma atual (Customer) e a migração para a Braze, incluindo estimativa de esforço e complexidade.
  - \[Carlos Gabriel Sluzala, Washington Da Silva Florentino\] Alinhar pontos: Realizar uma reunião para alinhar os pontos discutidos e eventuais desalinhamentos sobre a estratégia de implementação.

  
  

### **Detalhes**

  - **Contexto e Motivação da Solução de Consentimento**: Carlos Gabriel Sluzala explicou que o projeto de consentimento foi estruturado com base na LGPD, surgindo primordialmente para atender à necessidade de encerrar comunicações com o PicPay em decorrência de obrigações contratuais. A ferramenta desenvolvida gerencia registros de opt-in e opt-out por canal, finalidade e produto, resolvendo a elegibilidade por meio de consultas que retornam respostas afirmativas ou negativas ([00:01:05](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.n4n07xpjnxb)).
  - **Funcionalidades e Estrutura de Dados do Serviço de Consentimento**: O sistema de consentimento possibilita consultas unitárias ou em lote, gerando trilhas de auditoria com evidências para a LGPD e publicando eventos a cada modificação ([00:02:08](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.gh181qdp01gk)). A entidade estrutural abrange o contato (subject) com tipo e valor (e-mail, telefone ou token de dispositivo), canal (e-mail, SMS, WhatsApp, voz ou push), finalidade (marketing, transacional, onboarding, pesquisa) e base legal (consentimento, interesse legítimo, contrato, obrigação legal), além de status configuráveis ([00:04:14](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.j1msafsozbtn)).
  - **Debate sobre Prova de Posse e Níveis de Confiança**: Durante a análise sobre a elevação do nível de confiança (trust) com base na comprovação de posse de e-mail ou telefone, Renato Zannon argumentou que verificar a posse de um contato não atesta necessariamente a autoria do consentimento original, exemplificando situações em que terceiros inserem e-mails alheios ([00:06:35](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.boeuzg6y2621)). Após ponderar sobre os riscos de assumir identidades e a complexidade de aplicar tal requisito no funil inicial, a equipe concordou em retirar a prova de posse do escopo do MVP ([00:08:50](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.l6e050lqk15d)).
  - **Regras de Decisão de Envio e Exceções de Cobrança**: O mecanismo de decisão verifica se o canal foi revogado pelo titular, permitindo bloqueios gerais de canais ou restrições específicas por propósito e produto ([00:13:58](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.53x9zntrdhua)). Estabeleceu-se uma trava para assegurar que propósitos de cobrança e obrigações legais impeçam o opt-out do canal caso haja um contrato ou cobrança ativa, garantindo que a comunicação essencial não seja bloqueada indevidamente ([00:16:30](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.5ntib1jx4cdu)).
  - **Modelagem de Dados e Recomendações de Segurança para Hash**: A arquitetura de dados apresentada é composta por três tabelas principais: perfis para informações atuais, histórico para auditorias da LGPD e outbox para a fila de eventos externos ([00:18:25](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.oefs8ns4ixw7)). Em relação à segurança, Renato Zannon recomendou evitar a concatenação simples de dados antes de aplicar funções de hash (como SHA-256) devido a vulnerabilidades de extensão de comprimento, sugerindo o uso de HMAC-SHA-256, o que Carlos Gabriel Sluzala registrou no backlog ([00:24:27](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.rgwy5dhsh1c3)).
  - **Arquitetura do Serviço de Comunicação e Integração com Lead ID**: Washington Da Silva Florentino apresentou a proposta para o serviço de comunicação, apontando limitações na ferramenta Customer IO e propondo reutilizar uma tabela de opt-in remodelada na base de individuals. A solução consiste em utilizar o Lead ID (LP ID) como chave para vincular o contato aos produtos e origens, empregando a API de conversações como gateway de decisão e aprimorando os webhooks disparados pelas unidades de negócios (BUs) ([00:25:49](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.dqcw7ui2l1ky)) ([00:29:50](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.qjjdkuib67xm)).
  - **Análise Crítica da Lógica de Opt-In e Desafios de Migração**: Renato Zannon contestou a lógica inicial apresentada por Washington Da Silva Florentino, pontuando que o sistema deve operar sob a premissa de opt-in estrito (bloqueando comunicações por padrão, exceto mediante autorização explícita), o que torna indispensável a execução de uma migração de histórico ([00:39:30](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.wdabbdo5lp5v)). Carlos Gabriel Sluzala acrescentou que canais padrão vinculados à execução de contratos podem retornar verdadeiro na ausência de registro de opt-in, mas concordou que a plataforma de comunicação deve tratar falhas de consentimento como negação ([00:45:51](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.izu09dkcq6e9)).
  - **Impacto da Migração para Braze, Shadow Mode e Próximos Passos**: Cleonice Dos Santos Cavalcante questionou a necessidade de desenvolver uma solução complexa na plataforma de comunicação diante da diretriz corporativa de migrar todas as equipes para a ferramenta Braze ([00:47:07](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.9hglmj47luzp)) ([00:50:02](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.o7r7o39gyf0p)). Diante dos riscos operacionais em campanhas legadas, Renato Zannon sugeriu implementar a solução em "shadow mode" (modo oculto) para gerar métricas e evidenciar o impacto dos bloqueios antes de sua ativação efetiva, encerrando a reunião com o alinhamento de novos encontros técnicos ([00:50:55](https://docs.google.com/document/d/19mVPDDumPaZ1ZjQh3ZfIG_3s8d4TUzzmRV2ogO6JoxU/edit?ouid=108913238464406425154#heading=h.t4tpp3ez6g63)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=cxe_bnx4Cf-oNZRLAsmPDxIOOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 28, 2026

## **Apresentação Opt-in (Consent API) - Transcrição**

### **00:00:00**

  

**Carlos Gabriel Sluzala:** o meu mit? Meu ele para de compartilhar aí eu tenho um tempo limitado aqui.

**Renato Zannon:** Ajuda, ajuda asentações ficarem

**Carlos Gabriel Sluzala:** Meu próprio computador. É.

**Renato Zannon:** curtas.

**Carlos Gabriel Sluzala:** Ã, cadê? Ah, tem que abrir aqui. Pera aí. Tem PDF. Sei que tem como fazer apresentações de slides. Tá beleza. Ah, tá. essa parte de porque existe, vou pular, né, é mais a gente baseou LGPD para fazer e essa questão da principalmente do PicPay, né, foi o o problema maior aí que a gente precisava encerrar a comunicação dado o contrato, né? Então a gente partiu primeiro para, eu acho que nessa época eu não tava de não tenho contexto, mas o Shinon tinha proposto a gente fazer algo dentro depois foi para Persons, aí personiabilizou por causa da questão do vínculo com uma pessoa que às vezes não existiria e daí veio para essa daqui. Eh, então para enviar uma comunicação, eh, são três camadas, né?

  
  

### **00:01:05**

  

**Carlos Gabriel Sluzala:** É a questão do consentimento, se o canal alcançou o contato e regra operacional, né? Eh, o que a gente tá tentando resolver aqui é essa parte só do consentimento. Então, só para deixar claro, eh, então o que faz e o que não faz, ele vai registrar o opt-in optout, então por canal, finalidade e o produto, né? Se houver produto, a gente pode fazer também de uma maneira geral, né? Tem uma umbrella ali para todos, né? No caso de uma newsletterer, por exemplo, não fixada num produto, mas tem essa opção de de atrelar um produto. Eh, resolve elegibilidade, então a decisão é composta pela pergunta, né? Então, você pergunta se pode enviar ou não dado um contato, vai responder sim ou não. Eu falei, né? Aí meu computador trollando, tá? Deixa eu voltar aqui, tá?

**Renato Zannon:** Se quiser manda o arquivo e compartilha,

**Carlos Gabriel Sluzala:** Pode ser, pode ser melhor,

**Renato Zannon:** senão.

**Carlos Gabriel Sluzala:** porque

**Washington Da Silva Florentino:** quer que eu compartilhe? Porque eu vou ter que apresentar logo em

  
  

### **00:02:08**

  

**Renato Zannon:** Ah, beleza. Já já fico o compartilhamento aí.

**Washington Da Silva Florentino:** seguida.

**Carlos Gabriel Sluzala:** pera aí, vou mandar aqui no botão.

**Renato Zannon:** Boa.

**Carlos Gabriel Sluzala:** Eu já reiniciei, eu já vi se tava memória engargal, nada, nada, nada. Não descobrindo porque que tá

**Renato Zannon:** Ah,

**Carlos Gabriel Sluzala:** encerrando.

**Renato Zannon:** é pessoal de tecnologia tem que ver, né, cara? É complicado esse negócio do computador também.

**Carlos Gabriel Sluzala:** É, não é meu forte, né? Não

**Renato Zannon:** Não entendo

**Carlos Gabriel Sluzala:** é.

**Renato Zannon:** não.

**Carlos Gabriel Sluzala:** Mandei no Teslecton.

**Washington Da Silva Florentino:** Táí.

**Carlos Gabriel Sluzala:** Boa, fechou.

**Washington Da Silva Florentino:** Eh, estava em qual slide?

**Carlos Gabriel Sluzala:** Ah, depois desse acho.

**Washington Da Silva Florentino:** Так.

**Carlos Gabriel Sluzala:** Boa. Eh, tá. A gente tava na na questão da do posso enviar ali, né? Então, a gente tem algumas formas consultar, mas a principal é essa, né? A gente verificar elegibilidade. Pode ser em lote, né?

  
  

### **00:03:03**

  

**Carlos Gabriel Sluzala:** A gente tem vários contatos ou um contato específico. Eh, daí a gente tem uma trilha pend, então basicamente para LGPD. Então, todas toda essa alteração da do consentimento a gente vai gravando, né, com com evidências, né? Então, pode ser uma evidência de um de um resto de um termo ou qualquer outra coisa. Eh, a gente vai publicar evento de cada mudança. Então, era uma das coisas que a gente tava tava conversando ali com o Tom de como que a gente podia consumir isso. Eh, aí essa parte do bloqueio de parceira mais voltado pro problema que a CR tá tentando resolver, né? Ã, mas não dá solução em si. Então ele não faz regra de campanha, frequência, quer hours, eh, é resolução de identidade, né? ele não vai fazer hospedar o texto do termo. Então a gente vai, basicamente qualquer evidência a gente vai fazer, vai hospedar uma referência a essa evidência, né? a gente tem que contar que se for um termo que o nosso o

**Renato Zannon:** Ne.

**Carlos Gabriel Sluzala:** nosso CMS, por exemplo, ele tem esse armazenamento de todos os termos que a gente já teve e tal para ter essa essa consulta caso ela seja necessária.

  
  

### **00:04:14**

  

**Carlos Gabriel Sluzala:** E migrar o opt-in legado a gente tem como fazer, mas não é o o foco inicial, né? Se se houver, a gente pode fazer na numa próxima fase. Acho que dá para ir pro próximo.

**Washington Da Silva Florentino:** Вот.

**Carlos Gabriel Sluzala:** Tô aí. Aqui é mais como a gente chama, né, a entidade ali de de como tá tá estruturado. Então a gente tem o subject, que é basicamente o contato. Ele vai gerar um hashzinho ali, né, pra gente sempre ter um um identificador gerado com base na uma chave natural. Mas é é mais isso, né? É o tipo dele e o valor, né? Ele pode ser por enquanto, né? O que a gente fez é a parte de e-mail, telefone ou até um device token por caso de de push notification. O canal dele, então, e-mail, SMS, WhatsApp, voz ou bush. Finalidade e legal. Então, aquele ponto acho que foi a Lu trouxe ali, a gente meio que já atende já, né? Eh, a gente focou muito nessa parte de marketing, talvez, né, como uma solução inicial, mas dado as conversas a gente foi expandindo para ela também atender outros casos, né?

  
  

### **00:05:27**

  

**Carlos Gabriel Sluzala:** Então, eh, ter a a transacional, onboarding, research, a gente consegue configurar isso facilmente, essas regras de como de quando a gente pode comunicar marketing, quando a gente pode comunicar transacional, tudo isso é é configurável e já tá e já tá desenvolvido produto, né, os produtos que a gente tem,

**Washington Da Silva Florentino:** Ah, perdão.

**Carlos Gabriel Sluzala:** imagina, é base legal, né? Então isso daqui é importante pra hora da gente perguntar se pode ou não comunicar, né? Então pode ser consentimento mesmo da pessoa. eh, interesse legítimo, contrato, obrigação legal. A gente tem esse, pode ter outros também, mas esse foram os que a gente mapeou agora. É a questão do status, né? A gente pode estar com ele pendente, a gente pode estar com ele, né? Dado optim, pode ser revogado, ele pode ser bloqueado por alguma causa e un an, enfim, un an, né? A gente algum caso que a gente não cobriu, a gente mantém como un e a o trust e e essa parte de trust, a parte de a gente vai ver ali a questão da posse, a gente escuta eventos, né?

  
  

### **00:06:35**

  

**Carlos Gabriel Sluzala:** Então, a gente pode escutar ALF, a gente pode escutar trust pra gente elevar a o o trust dele, né? Então, se a gente tem um CPF, por exemplo, lado, a gente pode elevar esse trust baseado se ele comprovou, né, que que, né, enviou um documento, a questão da da prova de posse ali de ALF e daí a gente tem um dado cada propósito que você quer comunicar, ele vai exigir um nível de trust diferente para dizer sim ou não. Manda

**Renato Zannon:** Um cuidado aqui, cara.

**Carlos Gabriel Sluzala:** Zanão.

**Renato Zannon:** Eh, o fato de alguém ter verificado aquele e-mail não significa quem deu o consentimento verificou aquele e-mail, tá? Então, por exemplo,

**Carlos Gabriel Sluzala:** Sim.

**Renato Zannon:** imagina que, sei lá, meu e-mail foi inserido na base porá comprar na praça da Cel CD com meu e-mail lá, eh, que entrou sem consentimento. Aí depois eu fui na Acreditas e verifiquei o meu e-mail. Eu não dei aquele consentimento, apesar de eu ter verificado o e-mail.

**Carlos Gabriel Sluzala:** Sim.

**Renato Zannon:** Então, essa essa mecânica do evento, acho que tem que dar um dar um double clique aí, cara.

  
  

### **00:07:43**

  

**Carlos Gabriel Sluzala:** É, é, é complicado que a gente tem regras do do que a gente pode exigir. A gente pode exigir, por exemplo, que ele tenha posse e identidade verificada para ter essa dupla checagem que beleza, a gente sabe que quem confirmou essa posse do e-mail é o detentor, é o dono desse e-mail, mas é algo sensível mesmo. é complicado que essa parte realmente ela dá e e ela ainda me passa a impressão que talvez a gente tenha deixado algum ponto e é mais complexo de resolver, né? A gente justamente ter essa parte de que eu passei e-mail de alguém. Tudo bem que pra questão de marketing, por exemplo, realmente eu posso, na maioria do do dos lugares que tem uma newsletter, eu posso, por exemplo, passar o e-mail do Tom e me inscrever na newsletter.

**Renato Zannon:** Ja.

**Carlos Gabriel Sluzala:** Mas nesse caso meu o aptout ele não pode ser muito restritivo. Se eu for lá, eu sou o dono do e-mail, o Tom passou meu e-mail lá, eu vou dar e dou e eu dou opt out, acabou. Eu não, eu não tenho como negar isso optout, mas num, por exemplo, num contrato eu tenho, né, enfim, meu contrato tá atrelado a a um e-mail que eu recebo cobrança ou telefone, aí é diferente.

  
  

### **00:08:50**

  

**Carlos Gabriel Sluzala:** A Pay já se comporta diferente. Tá? Não vai talvez permitir teu optud porque você tem um contrato vigente e se não for o WhatsApp, a gente tem que ter um canal para comunicar. Você tem essas regras que, igual eu falei, elas são configuráveis, só que daí a gente tem que fazer o ajuste fino ali para entender se atende a maioria dos casos. Mas essa parte é sensível mesmo. A parte de você assumir a identidade de uma pessoa é é perigosa assim, né?

**Renato Zannon:** Eh, eu até, cara, se eu se se eu pudesse opinar assim, eu deixaria isso, pelo menos pela primeira versão, como fora de escopo. É, não que não seja implementável, mas eu acho que o jeito que a gente consegue implementar hoje é pode levar conclusões erradas do tipo você marcar algo como verified,

**Carlos Gabriel Sluzala:** Sì.

**Renato Zannon:** sendo que a gente não tem como diretamente verificar, pode acabar levando a dar impressão de que aquela que aquela informação é mais sólida do que ela é de fato.

**Carlos Gabriel Sluzala:** É,

**Renato Zannon:** Так.

**Carlos Gabriel Sluzala:** é, talvez até é um ponto, Tom, que eh aí a gente tem que talvez conversar, né? Talvez vai ser o que você vai trazer, mas talvez essa prova de posse talvez não tenha que tá aí também, sabe, na parte de consentimento, né?

  
  

### **00:10:04**

  

**Washington Da Silva Florentino:** Sim.

**Carlos Gabriel Sluzala:** E a gente tem um link de com communication, né? por exemplo, usando individualos que vocês vocês têm a a informação da posse daquele contato e a gente de alguma forma se se linca com o que vocês têm de contato para Mas é complicado a a parte de você saber realmente que aquele consentimento é é forte, é é mais chata da foi o maior problema que eu tive quando eu tava estudando,

**Washington Da Silva Florentino:** É, é,

**Carlos Gabriel Sluzala:** sabe?

**Washington Da Silva Florentino:** esse ponto aí é é crítico também, porque aqui em communication a gente tem informação do contato, mas a gente não tem informação de posse. entra muito no que a gente conversou ali de unicidade ali do no outro papo. Eh, aqui a a indivídu ela tá bem reativa ao que a gente tá recebendo ali de cadastro das BEUS. Então, eh, o que acontece muito, eh, é o exemplo clássico de home, que tem mais de um proponente ali dentro do contrato. Eh, pessoal, ele vai cadastrar o o o seu contato e seu e da sua esposa, porque vocês são os dois donos ali do apartamento e só que no momento de cadastrar da sua esposa, para ir rápido, eles colocam só o seu telefone, sabe?

  
  

### **00:11:16**

  

**Washington Da Silva Florentino:** Eh, a gente como que a indivídu tá lidando com isso e é uma de forma bem errada assim que a gente tá precisando remodelar. Eh, a gente trabalha com a agregação de contato. Então, cadastrou o seu contato primeiro, eh, o a individual, ela vai pegar algum dado que é incomum entre sua esposa e você e vai jogar num num individual só. e eh e a gente não consegue gerenciar muito bem isso, justamente porque não tem esse essa gestão de de posse mesmo do contato. É, a gente já tá pensando ali em alternativas ali pra para desmembrar eh isso e permit ficar um pouquinho mais permissivo ali esse compartilhamento de contatos. Eh, porém, eh, tá muito partindo da decisão que não é nossa assim, tipo, falar tipo:"Beleza, esse telefone é do Carlos e esse outro é da é da sua esposa, por exemplo." Então, tipo, esse contato tá relacionado a esse. Eh, e mas quem é o dono realmente é você, sabe? Aí a gente precisa ainda remodelar muito esse ponto.

**Renato Zannon:** É, para ser bem honesto, eu tirar isso, desculpem. Eh,

**Washington Da Silva Florentino:** Uhum.

  
  

### **00:12:37**

  

**Renato Zannon:** eu acho que incluir isso ou pode gerar conclusões erradas ou pode aumentar muito a complexidade de uma implementação. Eu deixaria isso de lado, até porque esse ponto de prova de posse é bastante sensível na acredito, quando a gente coloca isso como requisito de ponto de funil. Então, eh, por exemplo, a gente não verifica a posse do e-mail ou do telefone na hora do cadastro, não é? Em grande parte, porque a gente não quer introduzir essa fricção pro usuário. Eh, então, se a gente considera isso um pré-requisito para OPTIN, por exemplo, não vai funcionar.

**Carlos Gabriel Sluzala:** É, é, ele na nas questões que a gente, por exemplo, para resolver a parte de de parceria, eu acho que é é tranquilo, a gente nem precisa disso para resolver, porque é muito mais voltado para marketing, então a gente não considera prova de posse paraa comunicação de marketing, né, nesse caso. Mas na solução como um todo aí aí sim, porque pra gente comunicar, por exemplo, fazer uma cobrança, alguma coisa, daí talvez a gente tem que ter uma certeza daquele que aquele dado é mais quente do que a gente precisa quando é é marketing, né? Mas eu tô de acordo, eu acho que vale vale tirar do escopo, até porque pensando no MVP, resolver parcerias, a gente já consegue resolver sem isso, né?

  
  

### **00:13:58**

  

**Carlos Gabriel Sluzala:** Então tá tranquilo, porque dá para ir pro próximo tom para acelerar para não tomar seu tempo.

**Renato Zannon:** Так.

**Carlos Gabriel Sluzala:** Eh, então aí é um exemplo de de quem fala com consents, né? Uma P interna, então assim como é persons, assim como a gente tem outros casos aqui, eh a gente emite eventos, a gente também tem os end points para consulta, né? Então se for o caso, por exemplo, communication decide que não vai escutar eventos de de optin, optout, vai consumir diretamente com point de bet. Eh, beleza. A gente tem também. Então, eh, é mais nesse sentido. Dá para p pro próximo. Eh, então daí como é composta a decisão, né, do se pode ou não enviar, né? O canal foi revogado pelo Se o canal foi revogado pelo titular, bloqueia tudo. Eh, tem como bloquear canais também, não só contato, né? Então, eu quero receber comunicação por WhatsApp. Então, você consegue bloquear tudo de uma vez. Eh, Aí ele vai buscar uma entrada baseada em canal, o propósito da comunicação e o produto, né?

  
  

### **00:15:02**

  

**Carlos Gabriel Sluzala:** Se tiver específico ou se não tiver produto específico, né? Igual deu o exemplo Danis Lader. Ah, aí o canal ele exige, se ele exigir, né? Daí a aquelas configurações que eu falei que a gente consegue fazer, o WhatsApp exige que tenha uma um um aptin específico para ele. Aí se não tiver, ele vai negar. E daí essa parte acho que é o que sairia do escopo, que é avaliar trust para tomar uma decisão. Aí a gente pode pode tirar, pode

**Renato Zannon:** Ô, eu tenho dúvida no um,

**Carlos Gabriel Sluzala:** falar.

**Renato Zannon:** tá? Eh, eu concordo olhando do ponto de vista do usuário, mas eu tenho dúvida especificamente falando do caso de cobrança, tá? Se isso se se a gente não vai ter que ter uma exceção aí, porque é é no limite uma comunicação que o cliente não quer receber.

**Carlos Gabriel Sluzala:** É porque pelo que o Aurélio tinha passado pra gente e daí a gente deu uma pesquisada, WhatsApp é um canal revogável, independente do que você tenha, você, pelo que a gente viu, você tem que receber, por exemplo, por SMS tudo, mas esses casos você não consegue revogar, então eu não consigo tirar, por exemplo, o meu e-mail se tá no contrato, mas o WhatsApp, se eu decidir que eu não quero mais receber comunicação, até porque você consegue bloquear o contato, enfim, de outras maneiras no próprio aplicativo, aí beleza, ele é revogável.

  
  

### **00:16:30**

  

**Carlos Gabriel Sluzala:** Mas tem canal que se for o propósito for cobrança, por isso que o propósito é muito importante na hora de você fazer essa pergunta se posso enviar ou não. Ele se você tentar dar um optout, né, se o usuário for fazer um opt e ele tem uma cobrança ativa que precisa daquele contato, ele não vai conseguir fazer esse optout, ele vai conseguir fazer um optout de marketing. Aí tudo bem, isso ele vai conseguir, só que de, no caso de cobrança, ele não vai não vai conseguir. Então tem essa tem essa trava, né? Ele não vai conseguir não receber comunicação se ele se ele tiver uma cobrança ativa ali.

**Renato Zannon:** Что?

**Carlos Gabriel Sluzala:** Aí se ele tem se ele já teve um contrato e daí não tem mais, né? Já já finalizou e tudo mais, daí é um caso que ele conseguiria seguir. Mas a gente já pensou nessa trava. A única coisa que ele consegue bloquear mesmo é marketing. Se ele não quiser mais receber marketing, ele tá no direito dele. De resto ali, né? É obrigação legal, né? Também a gente pode comunicar alguma fraude, alguma coisa.

  
  

### **00:17:27**

  

**Carlos Gabriel Sluzala:** Isso aí a gente tem que sempre ter o canal aberto e a parte também de cobrança tá tá coberta, daí a gente ele não vai conseguir

**Renato Zannon:** Pô, é, não,

**Carlos Gabriel Sluzala:** bloquear.

**Renato Zannon:** eu comentei isso por conta daquela primeiro bullet ali, né, que bloqueia tudo. Acho que na verdade tem mais nuance

**Carlos Gabriel Sluzala:** É, acho que tá tá generalista demais,

**Renato Zannon:** aí.

**Carlos Gabriel Sluzala:** mas assim é boa. Bom ponto.

**Washington Da Silva Florentino:** Boa.

**Carlos Gabriel Sluzala:** Sei se tem mais alum.

**Washington Da Silva Florentino:** Pode passar.

**Carlos Gabriel Sluzala:** Uhum. Eh, daí o modelo de dados, né? a gente tem três tabelas principais, os perfis, né, que seria onde a gente coloca as últimas informações desse desse contato, né, desse subject. Então, eh, é uma informação mais atual. O history é uma trilha para LGPD mesmo, se a gente tiver alguma auditoria, alguma coisa e precisar consultar o histórico de interação desse de desse contato, a gente tem eh só dá para fazer insert, né? A gente não consegue alterar ela por motivos óbvios. e outbox.

  
  

### **00:18:25**

  

**Carlos Gabriel Sluzala:** Daí é a fila que a gente vai, né, vai mandar os eventos aí para para fora. Dá para seguir, Tom. Aí, bom, essa parte é a gente tá seguindo, né? Eh, a arquitetura é bem no que acredita já segue, né? Então, a gente usou o mesmo template, tá seguindo a eh as mesmas coisas que já estão mais atualizadas por ADR e tudo mais. Então, acho que não, não precisa. E tão a fundo aí. Eu acho que é isso, né? Acabou, né? É,

**Washington Da Silva Florentino:** Acho que é onde

**Carlos Gabriel Sluzala:** é isso. É isso. A última é era paraa apresentação lá. É, a gente já tá a gente já estamos mais para frente,

**Washington Da Silva Florentino:** estamos.

**Carlos Gabriel Sluzala:** a gente já essa parte a base a gente já, já finalizou, né? O desenvolvimento. É mais a gente resolver esses pontos de negócio mesmo para para finalizar 100%. É isso. Na minha parte é isso aí.

  
  

### **00:19:20**

  

**Renato Zannon:** Pô, eu tenho uma dúvida aqui na modelagem, é um pouco, eu comentei, acho que por alto lá no caso do eh na na conversa anterior, que assim, eh, a gente não tem nenhuma relação aqui com persons, nem com account, né?

**Carlos Gabriel Sluzala:** temia por link, mas daí fica fora do escopo que você tinha tinha falado. a gente tem os binds.

**Renato Zannon:** Eh,

**Carlos Gabriel Sluzala:** Então, a partir do momento que aí é o furo que você comentou, mas se eu coloquei o meu contato na newsletter e você depois esse contato foi cadastrado em persons, personit um evento, né? Ele já emite um evento dessa adição de contato, dessa alteração da pessoa e a gente faria o binding, dado um contato que a gente tem no consentimento. Então o personal ID dela se atrelaria, mas daí é o furo que você tinha comentado, né? M.

**Renato Zannon:** Boa. É, sim. Acho que fazer essa relação pode ser algo que a gente queira, mesmo que a gente desse de lado a questão do do verificação atrelada a isso. Por que que eu tô comentando? Eh, paraa enumeração pode ser importante, né?

  
  

### **00:20:30**

  

**Renato Zannon:** Por exemplo, pensando no us case do cancelamento de conta, né? Eu quero cancelar minha conta e eu quero que acreditas deixe me enviar qualquer tipo de comunicação, né, dentre as que eu possa fazer optut o ne enviar parte da premissa que são todos os meus contatos, mas onde estão todos os meus contatos, né? E como que a gente vai garantir, por exemplo, que um e-mail que tá saindo da Braze, sem nenhum person ID, sem nada, ele vai ser barrado por esse filtro,

**Washington Da Silva Florentino:** Eu

**Renato Zannon:** sabe? Eh, acho que tem duas formas de pensar que a gente poderia falar:"p\*\*\*, quer saber? Eu vou consultar persos, listar tudo e fazer o optout individualmente de todos eles ou então eu tenho uma enumeração do lado do serviço de consentimento já que

**Washington Da Silva Florentino:** acho

**Renato Zannon:** fala:

**Washington Da Silva Florentino:** Você

**Renato Zannon:** "Você não me viu? Eu acho que eu travei.

**Carlos Gabriel Sluzala:** Voltou, voltou,

**Washington Da Silva Florentino:** deu uma

**Carlos Gabriel Sluzala:** voltou.

**Renato Zannon:** Boa,

**Washington Da Silva Florentino:** travada.

**Renato Zannon:** boa. Não, eh, eu tava comentando que eu poderia ou fazer isso individualmente, vários contatos, né, do tipo, pensa o a person tá fazendo o optout, eh, eu vou enumerar todos os contatos dela em pers e aí individualmente eu vou fazer o optout deles em todos no serviço de consentimento.

  
  

### **00:21:51**

  

**Renato Zannon:** Ou então eu tenho dentro do próprio CG com sentimentos esse índice, né, que é tal personatos e aí no momento que aquela person fizer um optout, eu eu assumo o optout de todos os contatos dela. Eh, eu acho que os dois podem ser possíveis, tá? Eh, talvez até o primeiro que cometer seja mais simples de implementar, mas acho que é uma resposta que a gente vai precisar ter para fazer essa implementação.

**Carlos Gabriel Sluzala:** É,

**Renato Zannon:** Ja.

**Carlos Gabriel Sluzala:** eu eu acho que e é até eu tinha liberado no começo, né, no estudo ali um end point para você procurar por binding. Então você além de vincular PER, você conseguiria vincular outras coisas, um acquisition ID, sei lá, qualquer identificador e você fazer, desculpa, uma busca baseado nele ou fazer um uma revogação baseado nele, só que é sensível porque tem que tomar cuidado para não virar mau uso. Aí a gente tem um contactbook, por exemplo, eu quero buscar todos os contatos que eu tenho dessa pessoa, eu tenho o person dela e ele ministra os contatos ali. Então, por isso que talvez o mais, talvez não, o que o lado que a gente foi foi a tua primeira opção, que era a gente ter um uma lista de contatos e a gente poder revogar essa lista de contatos de uma vez só.

  
  

### **00:23:10**

  

**Carlos Gabriel Sluzala:** Aí você precisaria de uma consulta prévia, né, igual você falou no em personar. Só que daí eu acho que a gente já pega um outro ponto que é a questão da se alguém usa o meu contato também, que é o que a gente já tinha discutido, talvez isso seja sensível, né? Você vai revoltar.

**Renato Zannon:** É, a gente p\*\*\*, aí a gente vai ter uma questão de a gente vai ter que tomar uma decisão aqui.

**Carlos Gabriel Sluzala:** É.

**Renato Zannon:** Qual que é o risco que a gente quer quer correr,

**Washington Da Silva Florentino:** Ja.

**Renato Zannon:** né? A gente quer correr o risco de bloquear, enviar um e-mail para quem a gente deveria continuar enviando ou a gente quer correr o risco de enviar um e-mail que a gente não deveria enviar? Me parece que o primeiro risco ele é mais aceitável. Eh, mas aí a gente tem que acho de forma explícita, tá? Eh, eu ia comentar mais alguma coisa, perdão. Ah, p\*\*\* aí mais tático, mas eh talvez uma boa primeira opção para uma boa primeira uma boa implementação para essa primeira opção seria o próprio serviço de consentimento ter, por exemplo, um point que recebe um ID versão de persone vai lá em person, lista contatos e atomicamente revoga tudo.

  
  

### **00:24:27**

  

**Renato Zannon:** fazer do tipo, eu bato em Pon, depois faço 15 chamadas para você individuais e tal, ponto de vista de de implementação fica mais prático, né? Mas aí é detalhe.

**Washington Da Silva Florentino:** Boa.

**Renato Zannon:** Enquanto eu tô só sobre pitacas de implementação, acho que aproveitar quem ainda não foi paraa produção, comentar uma coisa. Eh,

**Washington Da Silva Florentino:** Eh

**Renato Zannon:** a gente tinha um detalhe do que passou ali no nos slides que estava falando sobre o mefelismo de de hashing e tal e como você faz para anonimizar os dados. Eh, normalmente não se concatena dados eh antes de fazer hash, tá? Principalmente fechar 256. Tem um programa que se chama length extension, que é você tem casos em que você consegue pré-computar o hash, enfim, tem ter complexidades, tá? De modo geral, não se concatena coisa antes de rachear. Eh, faz um HMEC, tá? faz um HMEC 56, eh, que aí você eh assim, não acho que teria um cenário aqui de ataque nem nada do tipo. Eh, ao mesmo tempo, ainda mais que a gente tá falando de algo que a gente quer ter um argumento pra auditoria e tal, é o tipo de coisa que a gente já tira da tira um um uma má prática Sì.

  
  

### **00:25:49**

  

**Carlos Gabriel Sluzala:** fechado. Beleza, vou deixar no backlog aqui já. Valeu, Z. Yeah.

**Washington Da Silva Florentino:** Boa. Eh, aí complementando ali do lado de communication, né, o o que tá tendo de implementação ali em acquisition, eh, Comunication tá sendo a bordo ali de eh de todo de todo esse assunto, né? Tipo, a gente é defini é é o ponto definitivo ali, tipo, se vai enviar ou não uma notificação. Eh, a implementação que o que o Carlos tá fazendo, ela tá cobrindo muito bem os casos ali que a gente tá vai trafegar dados que tem de origem da segment e principalmente a Brazy, que a gente consegue automatizar melhor essa ingestão de dados ali dentro da plataforma e a plataforma tomar essa decisão se vai disparar pra gente ou não uma notificação. É, porém por conta da parte do do Autom da Customer IO, a gente tem um uma brecha muito grande ali de área de negócio, eh, gestão, eh, é uma gestão um pouco mais complicada ali de para quem a gente vai poder mandar uma uma notificação, eh, para quem a gente não vai mandar. Eh, É, e como a gente vai disparar essa notificação também, né?

  
  

### **00:27:02**

  

**Washington Da Silva Florentino:** Tem algumas campanhas ali que são transacionais que a gente precisa eh chegar até até o usuário final. E tem algumas campanhas que são eh de ativação do cliente, meio que marketing, só que atrelado ao contrato dele, que muitas vezes o time de negócio ele faz sob demanda mesmo a criação dessas campanhas, que é aquele caso do broadcast. com isso, eh, teve aquele seu questionamento, né, para o que que a gente poderia fazer aqui do nosso lado. Eh, inicialmente a gente não tinha, eh, pensado em uma tomada de decisão justamente por conta dessa complexidade grande de negócio que poderia ter por contato. Eh, aqui communication, a gente não tem informação no momento de disparo de uma de um de uma mensagem. Eh, principalmente na Iris, eh, no Hermes até a gente a gente tinha e tanto tinha um uma gestão de OPTIN. Eh, na IRIS a gente não tem informação de produto e qual é o até a gente tem se e qual é a intenção da mensagem, né? se é uma mensagem transacional ou não. Eh, mas a gente não tem a informação de produto para fazer uma gestão de aptin aqui do nosso lado, a gente não vai ter uma uma coisa unilateral, tipo, só de communication para poder fazer esse bloqueio.

  
  

### **00:28:23**

  

**Washington Da Silva Florentino:** A gente vai precisar eh consultar essa informação de algum lugar que vai estar mais complementada, que é a parte de acquisition. Eh, como a Customer é um ponto cego e é área de negócio, a gente vai depender das áreas de negócio, eh, fazer implementação de mudanças das campanhas para enriquecer com mais dados ali as campanhas pra gente. E aqui em communication, eh, a gente se comprometer a complementar melhor os dados ali da individuals para poder a gente também ter uma pequena gestão aqui do nosso lado, sem uma tomada de decisão tão grande aqui. nossa, mas sim eh com uma tomada de decisão baseada em uma fonte de verdade que seria, eh, que entraria dentro da parte do bloqueio eh, dimensional, né, que a gente vai precisar ter uma informação de origem daquele contato produto e qual a intenção dessa eh da mensagem pra gente poder conseguir fazer um bloqueio. Eh, então, pensando aqui pr numa resolução pra pra comunication, eh, já trazendo um só um pequeno disclaimer, essa é a primeira versão. Aí eu e o Carlos, a gente a ideia tá trocador ideia. Eh, eu consegui montar essa versão essa semana e ainda a gente vai precisar lapidar alguns pontos, talvez. Eh, mas qual que é a solução que eu tenho pensado, né?

  
  

### **00:29:50**

  

**Washington Da Silva Florentino:** Hoje a individual a gente tinha uma tabela para ela foi desenvolvida ali com uma intenção de ter uma pequena gestão de optin dentro da plataforma e ela já tinha uma tabela de optin que não é utilizada hoje. Eh, muito acho que por conta desse problema da gente não ter informações complementares daquele contato e a gente eh conseguir enriquecer esses dados. Eh, eu tô pensando em reutilizar essa tabela. Eh, aproveitando que ela tá vazia, a gente pode remodelar ela e mas ingerir dados nela com base nos eventos que o Carlos vai começar a gerar ali na na parte de optin com que ele tá gerando. Eh, a chave principal que eu tô considerando nesse ponto, até para trazer uma visão mais clara de origem e produto seria utilizar o Lap ID como como chave dessa tabela de de OPTIN. E atelá is ela perde com as intenções de de contato desse desse lead, né? Tipo, eh, eh, esse LP ele tá vai tá atrelado a um produto e atrelado a um produto a gente provavelmente vai saber origem e tendo o produto e origem desse contato e a origem eu tô considerando o se é um contato, um um lead que foi criado pela Creditas ou então se foi criado por um parceiro, eh, a gente conseguiria ali ter uma visibilidade um pouco melhor ali no momento do e da BU mandar mensagem pra gente utilizando LPID, a gente considerar se envia ou não na ponta.

  
  

### **00:31:30**

  

**Washington Da Silva Florentino:** Eh, então a gente utilizaria Lepage como chave, o registro ficaria dentro da individuals ali atrelado a a uma a um external e uma uma tabela de registro de de opins dentro da individuals. E a gente poderia utilizar o o a conversations API ali para poder fazer o gate de de tomada de decisão se dispara ou não plataforma de communication. Eh, aí isso daí meio que vai cobrir ali as origens do da mensagem, contato e optim aqui no da plataforma. Eh, então a gente teria essas etapas, né, em gestão de dados ali recebendo via eventos ali da da parte de acquisition, o os dados, eh, o disparo, eh, a gente teria um a tomada de decisão ali dentro da conversations, porém a gente vai ter que fazer uma campanha ali com o pessoal de das BUUS para poder fazer ajuste das campanhas, pra gente poder aprimorar os dados que a gente vai receber dentro do web hook de disparo de mensagem. Então, hoje o webhook ele só tá recebendo uma informação de contato. talvez ele receba até um em um em algum externo ali de identificador que hoje a gente tem o person externo que a gente tem, mas a gente poderia Yeah. e implementar ali dentro do do próprio web hook receber o o LAP ID no momento de disparo de uma campanha e enriquecer esses dados ali na Customer IO pro pras BUUS também para elas conseguirem eh disparar esses dados pra gente.

  
  

### **00:33:13**

  

**Washington Da Silva Florentino:** É aí a decisão no gate e no na conversation é no momento de disparo a gente ia consultar eh todo disparo de mensagem a gente depende de um contato tá criado na individual e no momento que a gente consultar esse contato na individual, a gente atraer se eh esse contato tem algum optim para conversations tomar a decisão se passa pros borders ou não essa essa mensagem. Aí gerando o resultado se envia ou não o a mensagem gerando o registro-se do da razão de envio ou não envio da mensagem ali na nossa base até para para ter eh métricas ali para as BUUS. Eh, aí as decisões técnicas, né? Tipo, pensei muito no no LageID justamente por ele ter uma associação maior ao ao leídia da da pessoa. Eh, reusar a tabela de optin ela já tem a gente já tem uma estrutura de dados ali para pensar da dentro da da indivíduos, mas a gente vai ter que aprimorar ela dentro do do contexto. Eh, eu nesta tabela a gente vai sempre manter o histórico de opins. Então, se a pessoa tiver um outro registro de OPINAM para aquele LP ID, a gente vai eh agregar esse dado na tabela e não e não excluir o dado anterior para para não perder eh o histórico de mudanças de OPTIN dentro da plataforma também.

  
  

### **00:34:45**

  

**Washington Da Silva Florentino:** Eh, o conversations como como gateway, a gente tem um ponto único ali de disparo de mensagens, que é o invoke da da do Create Direitectional Message. Eh, e também aprimorar dentro do Abirook ali, o vocabulário, né? Tipo, o a gente tem na no nos enuns desse dessa tabela, a gente tem algum algumas intenções já de mensagens, só que a gente não tem marketing, então a gente precisaria eh melhorar isso. E também no Hook a gente aprimorar eh quando que uma mensagem vai ser de marketing, quando que uma mensagem vai ser de transacional, para a gente não bloquear, por exemplo, um disparo de campanha de de cobrança, por exemplo. Eh, aí, qual que seria a régua de bloqueio? Eh, como eu disse, a gente não vai ter uma tomada de decisão unidirecional. Eh, communication, eh, seria atribuir muita responsabilidade para communication a gente falar, vou bloquear uma mensagem na plataforma ou não. É, e a gente precisa precisa de mais informações vindo no web hook ali que vai impactar as BUUS e vai ter que ter uma tomada de ação das BUUS para poder aprimorar as campanhas de disparo dentro da Cassimerau. Eh, tanto na Cassemer quanto na Brace, a gente eh vai ter que eh aprimorar ali pra gente ter mais uma camada de proteção aqui dentro da plataforma.

  
  

### **00:36:23**

  

**Washington Da Silva Florentino:** Eh, aí qual que seria a tomada de decisão? Eh, se a gente receber uma uma umberhook eh sem os dados complementares que a gente precisa para tomar decisão de disparo de uma de uma campanha, a premissa que eu tomei foi proteger o usuário. Então, eh, por exemplo, eu tentei mandar uma campanha para vocês ou não, só que eu recebi o web hook antigo ainda, sem informação, só tenho sem informação de contato. No momento que eu consultar seu individual, eh, eu posso consultar os dados que você tem de opt-in, que tá dentro da própria individual agora. E se você tiver alguma coisa e, eh, algum opt-in cadastrado lá, a minha eh tomada de decisão eh preliminar seria não enviar essa essa mensagem, porque você já tem alguma intenção de não receber alguma mensagem. Eh, caso você não tenha nenhum nenhum opt-in cadastrado na sua na eh no seu cadastro e a gente não recebeu nada de de acquisition, em tese, você não teve nenhuma intenção de de bloqueio de comunicação. Então, nesse caso, a gente ainda dispararia a campanha para você. Eh, caso eh tenha, a gente vai consultar de qualquer forma. Eh, caso a gente receba, né, o Lep ID, a gente vai eh ter uma decisão um pouco mais eh mais eh como posso dizer?

  
  

### **00:37:52**

  

**Washington Da Silva Florentino:** Eh, mais confiável, né? Porque a gente vai receber o LP ID, com base no LP ID, a gente vai ter a intenção da mensagem, o produto que você vai estar recebendo essa mensagem e e a gente vai poder olhar na tabela de optin que vai est replicada aqui na na base da individual se envia ou não aquela mensagem para você no momento que a gente receber esse web hook. Eh, até o momento e é mais ou menos isso que a gente tá, o que eu tô pensando aqui para communication. é uma solução um pouco mais simples, mais focada na plataforma e com menos responsabilidade. É, mas é ainda assim pensando num num último guard rail ali de disparo de campanha, ah, a gente teve bastante incidente ali tanto na mais focado na customer IO, né, de disparo de campanhas ali para uma camada de usuários que não tava eh bem estruturada. E com isso, eh, prevejo que a gente consiga pelo menos, eh, aumentar a camada de eh de não envios ali para pessoas que realmente não querem receber aquela comunicação ou que não devem receber. Então, eh seria mais ou menos esse ponto que a gente poderia atuar aqui em communication. Eh, e pensando mais como plataforma ali, que a gente não vai ter uma uma tomada de decisão tão de negócio ali, tipo, a gente vai ter que atuar muito com o time dequisition e com o time de negócios para poder ter uma tomada de decisão mais concisa.

  
  

### **00:39:30**

  

**Washington Da Silva Florentino:** Eh, foi mais ou menos essa ideia que ainda puxei para essa semana e a gente já tá começando a discutir.

**Renato Zannon:** Pô, é só um primeiro comentário, que você descreveu não é um OPT inton, é um opt

**Washington Da Silva Florentino:** É sim.

**Renato Zannon:** out.

**Washington Da Silva Florentino:** É, é que o nome da tabela ali tá como optin.

**Renato Zannon:** É, não, mas é que isso é importante porque assim,

**Washington Da Silva Florentino:** S.

**Renato Zannon:** eh, acho que não é só uma decisão de implementação.

**Washington Da Silva Florentino:** Tá.

**Renato Zannon:** Eh, a gente parte da premissa que a gente e eu não tô falando que acredita faz isso certo hoje, tá? Mas a ideia do optin é você não pode comunicar, exceto se você tiver autorização. E aí por por conta aí a gente não pode inverter isso e falar:"Eu posso comunicar excesso se você disser que eu não posso". Que aí é uma inção da lógica, entendeu? Então, eh, e isso até liga um ponto que eu ia comentar do que o Carlos tinha comentado, eh, eh, e acabei esquecendo, que é não ter migração. Eu acho que a gente precisa, tá? Senão a gente não faz um opt-in.

  
  

### **00:40:39**

  

**Renato Zannon:** É, ou isso ou a gente vai bloquear todas as comunicações da Creditas de repente.

**Washington Da Silva Florentino:** Exato.

**Renato Zannon:** Eh, então eu acho assim, a gente meio que tem que considerar um um tipo de migração de histórico aqui, sim, para saber. E e assim, a decisão de migração pode ser, cara, a gente vai assumir que todo mundo autorizou ou a gente vai ter alguma regra que vai inserir true para todo mundo, exceto tem pays, sabe? Mas pra gente criar uma base sólida de falar de off, a gente precisa que tudo que não esteja naquela base passe a ser bloqueado,

**Washington Da Silva Florentino:** Entendi.

**Renato Zannon:** sacou? Eh, então é é um pouco complexo fazer essa migração mesmo, tá? Eu acho que a gente vai ter que colocar uma energia adicional aqui e pensar como que a gente faz essa virada. Mas feito isso aí a gente cria uma boa base, tá? Que comprei um cdzinho na Praça da SE com Memil, não, você não pode se comunicar com esse monte de e-mail, né? Mas enfim, acho que a gente tem que acertar bem a lógica de negócio aqui, eh, e fazer o enforcement no nível da plataforma de comunicação. Acho que quanto a isso tá tranquilo.

  
  

### **00:41:54**

  

**Renato Zannon:** Eu só confesso que eu fiquei E eu fiquei na dúvida do quanto que o o esforço, benefício vai trazer pra gente trazer o Lap ID especificamente para

**Washington Da Silva Florentino:** É, o LPID,

**Renato Zannon:** cá.

**Washington Da Silva Florentino:** confesso que foi uma eh um ponto ali que eu quis trazer mais paraa discussão, porque eh vocês não você pode ter o seu contato e sua identificação são aqui na person, né? Mas você pode ter n leads aqui dentro, né? E eh pensando até na confiabilidade dos dados que a gente tá eh que eu vou tentar replicar para cá, eu eu não eu não tinha ali de cara ali um um identificador único que identifique seu lead eh e sua situação aqui na acreditas para poder fazer um bloqueio ou não. É porque por ter n leads ali, você pode estar em n fases de contratação ali do contato do contrato ali da Creditas que você pode ou não tá querendo fazer um bloqueio dentro de comunicação. Eh, aí eu pensei muito no LPG porque ele meio que identifica a fase atual ali do do cliente, mas eu não sei, eu eu tô trazendo ainda esse ponto ali para discutir com o Carlos ali se seria o melhor identificador. É, mas pode ser um ponto ali pr pra gente ajustar.

  
  

### **00:43:32**

  

**Washington Da Silva Florentino:** Eu acho que esse é um dos principais ali que ainda não tá com martelo

**Renato Zannon:** Deixa só reagir rapidinho,

**Washington Da Silva Florentino:** batido.

**Renato Zannon:** Carlos. Eh, eu acho que isso aqui vai trazer bastante complexidade, tá? Eh,

**Washington Da Silva Florentino:** Uhum.

**Renato Zannon:** não só eh, acho que o primeiro e mais óbvio, eh, pedir para quem configura a o a campanha ter de alguma forma o LP ID, vai ser bem complexo, tá? Porque e teria uma migração bem complexa do ponto de vista deles,

**Washington Da Silva Florentino:** Vai

**Renato Zannon:** porque não é uma informação que eles consultam hoje, né? Eh, então, e eu nem sei se tá disponível em todos os contextos deles. Então, por exemplo, a maior parte das eh comunicações de marketing não vão ter um LP ID porque não tem pedido de empréstimo, né? Eu tô justamente querendo esquentar a pessoa para que ela faça um pedido e aí talvez eu não tenha um pedido para associar. Eh, não, não vai ser, entendi que não é um pré-requisito, né? Não é que a gente vai bloquear tudo que não tenha, mas talvez em alguns casos aumenta bastante a complexidade. E aí eu eu questionaria só se, cara, às vezes pedi um metadado estático na hora de disparar a campanha no suficiente.

  
  

### **00:44:45**

  

**Renato Zannon:** Eh, tentando fazer met ali até com a tipologia que o Carlos mostrou, assim, que ali me parece que quem tá não necessariamente é algo que vai variar por cliente, por exemplo.

**Washington Da Silva Florentino:** Sì.

**Renato Zannon:** É algo que, cara, você sabe. sabe do ponto de vista que você tá configurando a campanha. Essa é uma campanha de auto e ela é uma campanha de marketing. Ponto, né? Eu não não preciso necessariamente saber individualmente cada um desses clientes em que estágio do empréstimo que eles estão. E aí talvez isso seja mais fácil do ponto de vista de migração e na implementação também, né? Porque pensa que não é só receber o Laped, você vai ter que consultar esse essa longation para saber em que estado ela tá.

**Washington Da Silva Florentino:** Sì.

**Renato Zannon:** Aí a gente tem aquelas campanhas de 400.000 mensagens, você derrubou L application, fácil, fácil. Então, enfim, eu acho que pensar em uma consulta a partir da plataforma de comunicação é sempre sensível, tá? Por conta do volume, eh, e a complexidade de implementação também. Então, se a gente não tiver um requisito específico de consultar algo que só vai ter lá, eu deixaria de lá.

  
  

### **00:45:51**

  

**Washington Da Silva Florentino:** Так.

**Carlos Gabriel Sluzala:** Bom, eu eu só queria comentar o caso lá da migração. Eh, assim, a questão do backfield, a gente poderia, eu acho que a gente tem que ter, mas como que tá hoje? Tá aí pode ser uma decisão errada. Eh, a gente tem canais abertos por padrão, dado uma base legal específica. Então, vou dar um exemplo aqui. Eh, execução de contrato tá aberto em para e-mail e SMS. Então, se você perguntar se um contato pode ser eh chamado dado a base legal de execução de contrato e esse contato não existe ainda no na base do team, ele vai devolver true para você que você pode contatar, porque eu tô assumindo que a gente não tem esse contato na base porque não deu para fazer uma migração, mas o a tua base legal ela é forte suficiente para você contatar ele. Então você pode em alguns canais não. por exemplo, WhatsApp Ph, você vai precisar de um optim explícito do cliente para ser comunicado. Ó, autorizo aí, beleza? Então, é uma abordagem pra gente evitar isso. Claro que os casos de marketing, por exemplo, você não vai conseguir comunicar de jeito nenhum, porque você vai precisar de um optim explícito ali, né?

  
  

### **00:47:07**

  

**Carlos Gabriel Sluzala:** Mas é é uma abordagem que a gente fez aqui.

**Washington Da Silva Florentino:** Boa.

**Cleonice Dos Santos Cavalcante:** reagiz ou não pode reagir que eu vou fazer uma outra pergunta.

**Renato Zannon:** Boa. É, eu ia, eu, eu concordo com essa approach, Carlos. Acho que faz sentido, tá? Eu acho que o ponto que seria ruim é fora da parte que é do domínio de gestão de conhecimento, consentimento, a gente assumir que não tive uma resposta sobre o team. Portanto, eu posso enviar. Eh, então, se tiver esse tipo de default, que esse default esteja no lugar que com que cuida desse domínio e tem esse tipo de lógica, vai ter uma discussão de negócio, etc. Mas aí, por exemplo, do lado da plataforma de comunicação, eu falaria:"Cara, consentimento disse que não sabe". Então é, não.

**Washington Da Silva Florentino:** Sim.

**Carlos Gabriel Sluzala:** Perfeito. Perfecto. Concordo muito.

**Cleonice Dos Santos Cavalcante:** Uma dúvida aqui, Tom. Essa solução é necessária se essa galera migrar para Braz?

**Washington Da Silva Florentino:** Eh, isso é um ponto de discussão que a gente pode avaliar. Eh, como como comentei, tipo, a Brazer meio que já vai ter essa ingestão de dados ali já na campanha e e os times de disparo de campanha, eles podem já consultar e tomar decisão ali de disparo com base nisso ou não.

  
  

### **00:48:32**

  

**Washington Da Silva Florentino:** Porém, eh, ainda as campanhas vão estar sendo gerenciadas por pessoas que podem não cobrir todos os cenários ali de disparo de campanha até na Brace. Eu eu entendo que na Brasil vai est mais eh tem um controle maior e uma gestão maior, só que até lá eles podem cometer algum erro. Eh, se a gente conseguir migrar tudo para lá, eh, a gente vai ter uma redução ali de campanhas erradas vindo paraa comunicação, mas se a área de negócio achar que aqui na plataforma a gente realmente precisa ter mais uma camada de eh de bloqueio, eh eu entenderia que valeria a pena a gente replicar isso aqui do nosso lado, só para ter mais um guarde reio e evitar um disparo de campanha que pode vir quebrado. Mas eh mas eu acho que vai muito pela pela eh a capacidade da gente conseguir fazer a migração ali da customer paraa braz. Quando que a gente vai conseguir fazer isso e quando que a gente vai ter a implementação do de opt in OPT out e e se o pessoal vai achar que vale a pena a gente ter essa implementação aqui do nosso lado. Inicialmente eu consideraria consideraria que não ali, tipo, tanto que o papo começou aqui com a gente, a gente falou, gente, vai ser uma complexidade enorme aqui pra comunication a gente

  
  

### **00:50:02**

  

**Cleonice Dos Santos Cavalcante:** Então,

**Washington Da Silva Florentino:** puxar,

**Cleonice Dos Santos Cavalcante:** eh eh seria interessante a gente ter esse comparativo, tá? Eh o que estando na customer,

**Washington Da Silva Florentino:** tá?

**Cleonice Dos Santos Cavalcante:** o que que a gente precisa fazer? Qual a complexidade? ter uma ideia de esforço, da dimensão de esforço para para executar isso aqui com a migração para braze, que é o que a orientação, a gente tem orientação de que todo mundo migre para braze, né? Os times não estão migrando porque estão focados em outras iniciativas, mas a orientação é que migre para braze uma questão de custo e tal. Eh, qual seria o nosso esforço? O que que a gente teria que se preocupar ainda aqui eh em garantir? E qual seria o esforço? Porque talvez não justifique, tá? a gente ter um esforço tão grande,

**Washington Da Silva Florentino:** Угуm.

**Cleonice Dos Santos Cavalcante:** sendo que esse esforço poderia estar em algum em outro lugar que seria o ideal na migração, fazer essa migração. É que o esforço de de migração não é nosso, né?

  
  

### **00:50:55**

  

**Cleonice Dos Santos Cavalcante:** é, dos outros times. Então, a gente teria que fazer uma negociação,

**Washington Da Silva Florentino:** Так. Yeah.

**Cleonice Dos Santos Cavalcante:** mas é importante a gente ter esse comparativo para entender. Faz sentido a gente ter um esforço muito grande que talvez ainda a gente deixa escapar alguma coisa na customer, que não deveria ser a solução que a gente tá usando hoje. Então, é importante ter esse comparativo da solução eh nos dois lugares paraa gente poder qual entender qual caminho a gente segue.

**Washington Da Silva Florentino:** Bá, beleza. Vou é é o o do lado da customer ali, o a implementação, tipo, já sendo bem prévio ali, a gente vai ter um eh tem um risco grande ali, tipo, eh, de fazer esse bloqueio aqui, communication. O o meu maior receio são campanhas legadas. Eh, tem muita campanha que ainda é importante, que gera retorno, mas que o pessoal não observa, tipo, no dia a dia, ele só vai observar no momento que parar. Eh, aí foi por isso que eu fui para essa abordagem, tipo, de tentar eh proteger o cliente ali no no optout dele, já considerando ali o terminologia correta.

  
  

### **00:52:17**

  

**Washington Da Silva Florentino:** Eh, porque se a gente for muito eh for muito abrupto ali nessa mudança ali, a gente vai quebrar ali muitos fluxos ali que não tão que o pessoal não tá tendo observabilidade, que foi criado por pessoas que já nem estão mais acreditas e e que geram retorno e eles só vão perceber isso no resultado. É aí esse essa tomada de decisão ali foi pensando em tentar minimizar muito isso.

**Renato Zannon:** Tô dando um pitco aqui. Eh, eu acho ruim acoplar as duas coisas. Eh, eu acho que eu concordo com com Tom a princípio que às vezes eh complexo a gente fazer essa quebra, né? Eh, e aqui eu daria uma sugestão para talvez eh dar melhor visibilidade, eh, que seria a gente às vezes ter uma implementação eh implementação shadow mode ou uma implementação desativada, que é do tipo solta a implementação, solta o bloqueio, só que não bloqueia de fato, ele só gera uma métrica, por exemplo, do que seria bloqueado. E a gente consegue dar visibilidade. Gente, a gente vai soltar isso aqui bloqueando de fato daqui, sei lá, duas semanas. E se a gente tivesse soltado hoje essa e SSFS campanha, teria 100% bloqueado.

  
  

### **00:53:46**

  

**Renato Zannon:** Eh, preciso da ajuda de vocês para para migrar isso. É, às vezes é mais fácil ter essa visão específica, né, com a lista do que vai ser bloqueado, do que se falar genericamente tudo vai ser, né, ajuda a às vezes tem algum nome que chama atenção, alguma coisa assim, a galera ajuda a motivar a movimentação. M.

**Washington Da Silva Florentino:** О.

**Cleonice Dos Santos Cavalcante:** Beleza, pessoal. Mais algum ponto aqui? Fechou,

**Carlos Gabriel Sluzala:** A gente marcaí um papo,

**Washington Da Silva Florentino:** Qu

**Carlos Gabriel Sluzala:** talvez nós dois,

**Cleonice Dos Santos Cavalcante:** então.

**Carlos Gabriel Sluzala:** só pra gente alinhar então alguma coisa que ficou desalinhado. Aí eu mandei os pontos,

**Washington Da Silva Florentino:** beleza,

**Carlos Gabriel Sluzala:** a gente vai conversando.

**Washington Da Silva Florentino:** fechou.

**Cleonice Dos Santos Cavalcante:** Valeu. Obrigada,

**Carlos Gabriel Sluzala:** Obrigado,

**Cleonice Dos Santos Cavalcante:** Zannon.

**Carlos Gabriel Sluzala:** gente. Obrigado.

**Washington Da Silva Florentino:** Não tem mais.

**Cleonice Dos Santos Cavalcante:** Tá.

**Renato Zannon:** Valeu,

**Cleonice Dos Santos Cavalcante:** Sim.

  
  

### **A transcrição foi encerrada após 00:54:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
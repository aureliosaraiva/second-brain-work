# **ð Observações**  

 ago. 13, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?usp=drive_web&tab=t.jt4zdkfmca12) 

  
  

### **Resumo**

Reunião abordou atualizações técnicas de projetos, integrações de sistemas e mudanças organizacionais internas da equipe.  
  
**Infraestrutura e atualizações Spike**  
Equipe discutiu defeitos em adaptadores USB e o status da integração do projeto Spike. O grupo decidiu implementar uma flag opcional para a versão 1 do projeto.  
  
**Desenvolvimento e testes backend**  
Atualizações de frontend foram corrigidas e solicitações de Pull Request de backend foram mescladas com testes pendentes. A equipe validará fluxos de produção com estratégias de liberação gradual.  
  
**Mudanças e gestão interna**  
Foram anunciadas reestruturações na tribo com novos responsáveis pela ferramenta CJ Tools. Assuntos pendentes sobre Cédula de Crédito Bancário foram adiados para a próxima agenda.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Atualizar Spike: Atualizar os mapeamentos dos próximos passos do Spike. Reenviar o documento para revisão da equipe.
  - \[Maicon Barbosa Fiuza\] Revisar PR: Solicitar revisão da pull request para Rodrigo e Eduardo Costa. Obter a aprovação necessária de um nível Lead ou Staff.
  - \[Natan Rodrigues De Oliveira\] Validar interface: Validar se a implementação atende aos requisitos visuais do Figma de benefícios. Garantir que todos os elementos estão posicionados corretamente.
  - \[Natan Rodrigues De Oliveira\] Criar vídeos: Gravar vídeos demonstrando as novas experiências de usuário. Enviar o material para o time de benefícios visando a obtenção de aprovações.
  - \[Natan Rodrigues De Oliveira\] Deploy feature: Ativar 10% da funcionalidade em produção. Monitorar o comportamento do sistema para identificar possíveis erros.
  - \[Renata Dias Batista\] Corrigir URL: Notificar o desenvolvedor sobre o erro na estrutura da URL de contrato. Solicitar a correção da informação removida incorretamente.
  - \[Renata Dias Batista\] Atualizar documentação: Revisar a documentação do processo atual. Adicionar os detalhes faltantes para tornar o guia completo.
  - \[Renato Filippelli\] Testar backend: Executar testes dos novos passos do backend. Finalizar a validação após o término das reuniões.
  - \[Renata Dias Batista\] Validar PR: Realizar testes na pull request pendente. Fornecer feedback sobre a qualidade da entrega.
  - \[O grupo\] Solicitar adaptador: Requisitar um adaptador de portas ao solicitar a troca do computador. Garantir a conectividade adequada para dispositivos externos.

  
  

### **Detalhes**

  - **Discussão técnica sobre equipamentos**: Henrique Luiz Sousa relata dificuldades técnicas com a porta USB do Mac M1, decorrentes de um defeito em um comutador KVM (Keyboard Video Mouse). Durante a conversa, o grupo discute a eficácia dos processadores M1 e M4 da Apple, e Henrique Luiz Sousa orienta os demais integrantes sobre o processo de abertura de requisição para troca de máquinas em caso de disponibilidade. Adicionalmente, Henrique Luiz Sousa e Renata Dias Batista recomendam que, ao solicitar um Mac, a equipe também peça um adaptador ou hub USB, visto que uma única porta é insuficiente para o trabalho diário ([00:01:15](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.x0llfso0ygs7)).
  - **Atualização sobre o projeto Spike**: Maicon Barbosa Fiuza apresenta uma atualização sobre o projeto Spike, indicando que pretende finalizar a integração em breve. Foi identificado um bloqueio na migração de ativos no repositório do "banquinho", o qual requer a aprovação de um engenheiro de nível L ou Staff. Maicon Barbosa Fiuza planeja entrar em contato com Rodrigo ou Eduardo Costa para solicitar essa revisão e desbloquear o progresso da funcionalidade ([00:05:49](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.sdaj20mgrb8s)).
  - **Agendamento da apresentação do Spike**: Natan Rodrigues De Oliveira verifica a agenda da equipe, e Maicon Barbosa Fiuza confirma que a apresentação do Spike, que incluirá novas contribuições de um Administrador de Banco de Dados (DBA), será realizada na próxima terça-feira ([00:08:21](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.6do8tly13v7t)).
  - **Status da implementação em produção**: Natan Rodrigues De Oliveira confirma que o código está em produção e que a equipe está executando cenários de teste relacionados à garantia de Fundo de Garantia do Tempo de Serviço (FGTS) e refinanciamento. O plano envolve validar os fluxos com os designs no Figma, criar vídeos de demonstração para aprovação da equipe de benefícios e, possivelmente, iniciar a liberação para 10% dos usuários amanhã, com uma estratégia de desativação para o final de semana caso ocorram erros ([00:08:21](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.6do8tly13v7t)).
  - **Atualizações de Front-end**: Renata Dias Batista reporta a correção de um problema em um botão e a resolução de uma questão na URL que envolvia a remoção incorreta de parâmetros de contrato. Além disso, Renata Dias Batista está revisando e atualizando a documentação para garantir que esteja completa e condizente com o processo finalizado ([00:09:19](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.jdvy4u4ppra5)).
  - **Status das solicitações de Pull Request de Back-end**: Renato Filippelli informa que as solicitações de Pull Request (PR) referentes aos novos passos de back-end foram mescladas, mas que ainda precisam de testes. Devido à participação em uma reunião de Cédula de Crédito Bancário (CCB) durante toda a tarde, a conclusão dos testes pode ocorrer apenas amanhã. Renata Dias Batista se oferece para auxiliar nos testes, uma vez que o trabalho da equipe já utiliza o código de Renato Filippelli ([00:10:30](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.6a82lfmvq206)).
  - **Uso da versão 1 no Spike**: Maicon Barbosa Fiuza questiona o status do Spike em relação ao uso da versão 1 (V1). Renato Filippelli confirma que não há bloqueios e sugere a implementação de uma flag opcional ([00:11:46](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.mjussnqobao)).
  - **Reorganização interna da tribo**: Ronaldo Dias anuncia mudanças organizacionais na tribo, informando que André, anteriormente responsável pela ferramenta CJ Tools, passará a atuar nas áreas de auto home e México. A gestão da CJ Tools passa a ser oficialmente de responsabilidade de Renan e Tati ([00:12:43](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.v64n0920tv74)).
  - **Encerramento e discussão sobre CCB**: Ronaldo Dias solicita atualizações sobre a discussão da Cédula de Crédito Bancário (CCB). A equipe decide não realizar refinamentos no momento e deixa qualquer assunto urgente para ser tratado na agenda de terça-feira ([00:14:16](https://docs.google.com/document/d/1jUKunGHa_r-YEP0Lzg2N5TTOlw-j0PjiMi4_xMVaOgA/edit?ouid=108913238464406425154#heading=h.set24j4zhfj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HqL-gqXQJ16SNqERDbcMDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 13, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:15**

  

**Maicon Barbosa Fiuza:** Hello.

**Renato Filippelli:** Hallo.

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Renato Filippelli:** Hallo.

**Henrique Luiz Sousa:** Minha câmera travou.

**Renato Filippelli:** Câmera travou.

**Natan Rodrigues De Oliveira:** Nossa\! Tava no mudo. Bom dia, gente.

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Agora tá normal. Henrique voltou aqui.

**Henrique Luiz Sousa:** Tá, eu tentei usar uma câmera externa,

**Natan Rodrigues De Oliveira:** Tá.

**Henrique Luiz Sousa:** mas o meu KVM não funciona a porta USB dele direito, tá com algum defeito que ele começa a travar e aí eu perco aí a câmera para de

**Renato Filippelli:** Beleza.

**Henrique Luiz Sousa:** funcionar. Esse que é o ruim do Mac, né? Eu tenho uma porta USB só, aí ela fica pro meu

**Natan Rodrigues De Oliveira:** Verdade.

**Henrique Luiz Sousa:** mouse.

**Natan Rodrigues De Oliveira:** Tu tá com com M4 já?

**Henrique Luiz Sousa:** Não, tô com M1.

**Natan Rodrigues De Oliveira:** M1.

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Caramba,

**Henrique Luiz Sousa:** queria, queria pegar o M4, cara, mas ainda não.

**Natan Rodrigues De Oliveira:** mas ele, mas ele dá conta de boa.

  
  

### **00:02:42**

  

**Henrique Luiz Sousa:** Normal, cara.

**Natan Rodrigues De Oliveira:** Sério

**Henrique Luiz Sousa:** Aham. Ah,

**Natan Rodrigues De Oliveira:** mesmo?

**Henrique Luiz Sousa:** o pessoal de trust tudo tá trabalhando com M1 também.

**Natan Rodrigues De Oliveira:** Ah, é.

**Henrique Luiz Sousa:** É, vocês t o M4?

**Natan Rodrigues De Oliveira:** Eu tô com um del aqui.

**Henrique Luiz Sousa:** Vocês estão com M4? Ah,

**Renata Dias Batista:** M. É o meu M1 também.

**Henrique Luiz Sousa:** de Um também.

**Renata Dias Batista:** M. Yeah.

**Maicon Barbosa Fiuza:** Da. Us.

**Natan Rodrigues De Oliveira:** Cara,

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** que processador bom esse Zem da Apple, né?

**Henrique Luiz Sousa:** Muito bom, cara.

**Natan Rodrigues De Oliveira:** Impressionante.

**Henrique Luiz Sousa:** Se vocês quiserem pegar um Mac também, só abrir a abre uma requisição de troca de máquina que vocês podem entrar na fila de espera. Aí se tiver disponível eles já trocam.

**Natan Rodrigues De Oliveira:** Ah, tá.

**Henrique Luiz Sousa:** É, não, se tiver disponível eles já trocam, senão vai para uma filinha e quando tiver é para pegar também.

**Renata Dias Batista:** Aí já tem que pedir o hub da das portas também. ficar só com uma não é vida não.

  
  

### **00:03:35**

  

**Henrique Luiz Sousa:** Eh, é isso aí. Quando pegar o Mac, pede um adaptador também.

**Natan Rodrigues De Oliveira:** Hosa,

**Henrique Luiz Sousa:** Aí eles dão um adaptadorzinho com uma porta HDMI e uma porta USB. E aí tem ou compra um hub, um hubzinho USB, porque uma porta assim é

**Natan Rodrigues De Oliveira:** aqui aqui eu tenho aqui eu tenho um baseu,

**Henrique Luiz Sousa:** difícil.

**Natan Rodrigues De Oliveira:** se eu não me engano, porque eu eu também já tive que usar MAC uma vez em alguma empresa aí.

**Henrique Luiz Sousa:** Hum,

**Natan Rodrigues De Oliveira:** Aí eu comprei aquele baseuzinho que tem várias portas, né?

**Henrique Luiz Sousa:** sei, sei.

**Natan Rodrigues De Oliveira:** Uma porta só não dá

**Henrique Luiz Sousa:** É bom. É, é,

**Natan Rodrigues De Oliveira:** não.

**Henrique Luiz Sousa:** eu não quis comprar o, o hub, eu falei assim: "Bom, vou comprar um KVM, né, que aí eu já conecto o o monitor, todas e ele e ele é um hub, né? Então ele tem quatro portas USB,

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** só que eu acho que eu comprei um dos mais baratinhos. E aí eu tava até lendo aqui que esses mais baratos tem o esse problema crônico de a porta USB às vezes falhar e e não funcionar direito.

  
  

### **00:04:37**

  

**Henrique Luiz Sousa:** Aí não não adiantou.

**Natan Rodrigues De Oliveira:** Mas o resto funciona certinho.

**Henrique Luiz Sousa:** É a parte de do monitor. Sim, eu eu conecto o meu note pessoal e o note do trabalho e aí eu consigo fazer um switch entre eles, né? Tem um um botãozinho aqui,

**Natan Rodrigues De Oliveira:** Uhum.

**Henrique Luiz Sousa:** ó. Não sei se dá para ver. Opa, aqui, ó.

**Natan Rodrigues De Oliveira:** Tô vendo.

**Henrique Luiz Sousa:** Aperta esse botãozinho,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** ele faz o switch pro pro computador pessoal. Aí é bom porque putz, eu tenho, como eu tenho a mesa aqui com monitor externo, você toda vez que você retrocar você fica desconecta cabo, conecta cabo, desconecta USB, conecta no outro. Então ajuda bastante,

**Natan Rodrigues De Oliveira:** Não

**Henrique Luiz Sousa:** mas pro monitor funciona. Só a USB aqui não rolou. Pois vou ter que comprar uma nova no KVM novo.

**Natan Rodrigues De Oliveira:** tá. Dá pra gente começar, acho, né? Alguém quer puxar aí?

**Renato Filippelli:** Não,

**Maicon Barbosa Fiuza:** Acho que eu puxei pegar aqui.

  
  

### **00:05:49**

  

**Renato Filippelli:** você perguntou Oh.

**Henrique Luiz Sousa:** Querer é uma palavra muito forte,

**Maicon Barbosa Fiuza:** Vamos.

**Henrique Luiz Sousa:** né? M.

**Natan Rodrigues De Oliveira:** É querer muito forte.

**Maicon Barbosa Fiuza:** Eu

**Renato Filippelli:** Se fosse assim, puxa aí,

**Natan Rodrigues De Oliveira:** K.

**Renato Filippelli:** Renato. Aí eu ia ficar

**Henrique Luiz Sousa:** Alguém pode puxar aí? Sacanagem.

**Maicon Barbosa Fiuza:** vou puxar no nas fotinhas aqui mesmo. Valeu. Boa. Tem um de o Spike, né? Eu voltei para esse cara agora de manhã. Ah, e eu tô vou deixar ali mapeado os próximos passos. Aí eu acho que dá para fechar ele finalmente que ser a parte da da abrigação ali do esquerí acho que ele fica mais redondinho, mas eu vou atualizar ele e vou mandar novamente lá para vocês darem uma revisada. Ah, e agora da parte do asset a esse cara aqui tá meio complicado porque lá no lá no banquinho eles estão sem L. Eu acho que sem step também. Aí tem uma GMUD lá de aprovação de PR lá que precisa de uma aprovação de L ou stff.

  
  

### **00:07:16**

  

**Maicon Barbosa Fiuza:** Aí o Zaguet ele até já aprovou lá do lado do banquinho, mas ainda tá pendente essa aprovação sobre essa migration aqui que aí desbloqueia o teste dessa do resto da feature, né?

**Renato Filippelli:** Mas é que que como que é um bloque isso?

**Natan Rodrigues De Oliveira:** Så

**Renato Filippelli:** Então,

**Maicon Barbosa Fiuza:** Isso lá no repo do banquinho tá subir um

**Renato Filippelli:** mas que que precisa a gente fazer?

**Maicon Barbosa Fiuza:** pé,

**Renato Filippelli:** Vai ter que falar com o Rodrigo.

**Maicon Barbosa Fiuza:** eu acho. É, Rodrigo, né? Vou acho que vou mandar uma mensagem para ele para pedir um review lá, porque precisa ser alguém que seja L ou Step para poder aprovar agora.

**Henrique Luiz Sousa:** Pode. Acho que será que o Eduardo Eduardo Costa tá nesse contexto também banquinho? Acho que sim, né? Ele é da tribo lá. Talvez dá um dê um dá um ping no Eduardo Costa também.

**Maicon Barbosa Fiuza:** Вот

**Henrique Luiz Sousa:** Ele consegue revisar.

**Natan Rodrigues De Oliveira:** Maon, só antes de você ir pro próximo, eh, eu acho que pra agenda das duas ali a gente não teria nada para hoje, né?

  
  

### **00:08:21**

  

**Natan Rodrigues De Oliveira:** Você vai apresentar a tua Spike com os novos insumos aí de DBA, tal.

**Maicon Barbosa Fiuza:** Cara, ainda não. Acho que eu consigo para de segunda que a gente tem,

**Natan Rodrigues De Oliveira:** Tá beleza?

**Maicon Barbosa Fiuza:** né? Segunda terça. Terça, né?

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** Aí lá acho que eu já consigo levar.

**Natan Rodrigues De Oliveira:** fechou.

**Maicon Barbosa Fiuza:** Boa. Deixa eu pular para tu aqui, mano.

**Henrique Luiz Sousa:** Sì.

**Maicon Barbosa Fiuza:** Me tirar, né?

**Natan Rodrigues De Oliveira:** Acho que tem que tirar o seu aí. Beleza.

**Maicon Barbosa Fiuza:** Tak.

**Natan Rodrigues De Oliveira:** Esse, gente, tá tudo em produção já, tá? Eh, todo o cód que a gente precisa para rodar. Eu só vou eu só vou rodar os cenários hoje, né? O pessoal tá me ajudando ali para fazer massa com garantia, né? Garantidor, massa com garantia, garantia FGTS. Eh, eu passei um ftil hoje de manhã para gerar um refim a partir desse ftil.

  
  

### **00:09:19**

  

**Natan Rodrigues De Oliveira:** Então, já é um outro cenário que a gente vai testar. E aí eu vou validar contra o Figma ali do pessoal de benefício para ver se tá tudo no lugar. Com isso, eu também vou aproveitar para fazer os vídeos, né, de cada experiência, mando pro pessoal de benefícios junto com a Érica ali, pegando approve de todo mundo, eh, a gente já pode ligar em produção, tá? Não sei se hoje, mas pelo menos amanhã, a gente pode ligar em 10% ali, só para ver se tem algum bug, algum erro, a gente desliga pro final de semana porque eu não quero trabalhar final de semana, segunda-feira a gente volta a ligar crescendo aí a porcentagem, tá? para ir acompanhando ao longo da próxima semana. Então é isso, tá andando, tá tá andando. Já estamos nos finalmentes.

**Maicon Barbosa Fiuza:** Boa demais, mano. Como é Renata?

**Renata Dias Batista:** Eh, eu consegui fazer uma gravação ali para poder mostrar. Tinha uns passos que que eu tava esquecendo ali, por isso que não deu aquele dia, mas aí eu vi que o botão não tava funcionando. Eh, corrigi ele já.

  
  

### **00:10:30**

  

**Renata Dias Batista:** E aí eu tava vendo também a rota, eh, a URL, eh, eu tinha falado para ele tirar a a lata, ele tirou o o numerozinho lá da do da informação ali do contrato. Então, eu tô eh falando com ele que ele fez errado aqui. Eh, e só isso também tô colocando eh a documentação que a gente já tinha, tô revisando ela ali para ela ficar mais completinha agora que a gente já fez o processo todo para poder ver ali eh o que que faltou na outra e tudo mais. E aí, essa aí também já não vai ter mais o que mexer não, só testar mesmo depois ficou tudo completo.

**Natan Rodrigues De Oliveira:** Cláudio, você fez errado. Faça certo. Vai

**Renata Dias Batista:** É tipo isso.

**Natan Rodrigues De Oliveira:** trabalha.

**Renata Dias Batista:** Fala que é para deixar lá que você tirou a lá que você tá bebindo tipo isso.

**Maicon Barbosa Fiuza:** Deixa eu ver como é um duin aqui.

**Renato Filippelli:** Bom, a parte do back end ali do dos novos steps, eu preciso retomar onde eu parei. A princípio, as PR já foram mergeadas. Agora eu preciso fazer um teste. Então acho que eu eu reservei um horário.

  
  

### **00:11:46**

  

**Renato Filippelli:** Putz, aí o Gui marcou a tarde inteira de CCB mãe. Não sei, talvez amanhã eu consigo terminar isso.

**Maicon Barbosa Fiuza:** อื Mm.

**Renata Dias Batista:** Mas acho que se eh os seus só tem alguns, né? Eh, que já estão funcionando. Acho que tá faltando só um, se não me engano. Eu eu fazendo meus testes, eu acabo puxando do seu que aí eu já não preciso mais colocar na mão. Acho que aí já dá,

**Renato Filippelli:** Ah, beleza. Eh,

**Renata Dias Batista:** aí eu já testo para você.

**Renato Filippelli:** eu acho que não falta nenhum, tá? Mas eu não testei de

**Renata Dias Batista:** Uhum. Eh, o último o último PR que eu olhei,

**Renato Filippelli:** fato.

**Renata Dias Batista:** el acho que tá faltando um, mas aí então eu testo aqui e te aviso direitinho.

**Renato Filippelli:** Fechou. Graças.

**Maicon Barbosa Fiuza:** Boa. Tem o do Spike lá do outros que estão utilizando a V1 daquele que sa. Acho que esse aqui a gente deixar bloqueado por enquanto, né?

**Renato Filippelli:** É, não tá bloqueado.

  
  

### **00:12:43**

  

**Maicon Barbosa Fiuza:** Não. Põe aqui uma

**Renato Filippelli:** Boa.

**Maicon Barbosa Fiuza:** flagzinha

**Renato Filippelli:** Favor.

**Maicon Barbosa Fiuza:** é opcional. Então aqui já tá dando. Então, de quadro é isso, gente.

**Ronaldo Dias:** Boa galerinha. Pessoal, entrei aqui na dele hoje mais excepcionalmente para duas duas pontos. Um é só para garantir que vocês estão atualizados aí da gente se reorganizando aqui na tribo. Eh, não sei se vocês ficaram sabendo aí, o André tá indo, o André L, né? O André que tá cuidando ali de CJ Tools, ele tá saindo de CJ T ele vai ficar responsável por auto home e México, tá? O Toca tava ali já com desafio grande, eh, nas duas tribos. Como o André já tinha conhecimento ali de alto fim, a gente fez um movimento dele para lá. E aí CJUS foi oficialmente agora para pro Renan e paraa Tati, tá? Jitus já tava sem prêmio, tava fazendo as vezes ali, então agora ficou oficialmente com Renan e com a Tati. Bom, então acho que impacto direto aqui é menor, mas só para vocês saberem, se precisarem do André, segue a um slack de distância por algum motivo, mas senão assuntos novos aí o o Renan e a Tati conseguem também ajudar em relacionados a a CJ.

  
  

### **00:14:16**

  

**Ronaldo Dias:** Fechou? E o outro, eu já vi que vocês, o, o Renato já até me deu um spoiler aqui, eu ia perguntar um pouquinho que pack estávamos ali naquela discussão toda, que eu vi que tá mais quente da CCB mãe, mas vi que já tem um arro à tarde, então depois só pedir se vocês puderem me dando uns updates aí ou se precisarem de ajuda também tô aí, tá bom?

**Henrique Luiz Sousa:** Beleza,

**Ronaldo Dias:** Do meu lado era mais esses, galerinha.

**Henrique Luiz Sousa:** boa. Eh, eu não tenho nenhum ponto para hoje também, não. É, eu ia perguntar sobre o refinamento, se a gente ia ter tema para refinar, mas com essa Warro o refinamento fica. Se tiver algum algum caso urgente, a A gente pode puxar amanhã, né? Ou senão a gente usa a agenda de de terça mesmo. Boa. Fechamos, galera. Beleza.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Bom almoço para todos.

**Ronaldo Dias:** Boa. Valeu pessoal.

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Valeu,

**Henrique Luiz Sousa:** pessoal.

**Natan Rodrigues De Oliveira:** gente. Falou.

**Renata Dias Batista:** Valeu, nós.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:15:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
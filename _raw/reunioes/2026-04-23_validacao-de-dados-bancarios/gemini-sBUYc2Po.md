# ð Observações  

 abr. 23, 2026

## Validação de dados bancários

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Validação de dados bancários](https://calendar.google.com/calendar/event?eid=M2JuMWtlaXJvaXNxNmU5OWVtN280M3NpcjYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?usp=drive_web&tab=t.8ldv9m8y3tew) 

  
  

### Resumo

Reunião abordou instabilidades no Netrin e a estruturação estratégica do domínio de validação bancária e redundância.  
  
**Instabilidade e mitigação Netrin**  
Indisponibilidade do Netrin prejudica indicadores de crédito. Equipe prioriza contorno na jornada síncrona para garantir estabilidade imediata.  
  
**Debate sobre domínio estratégico**  
Discussão sobre alocar validação bancária em Trust ou Banking. Decisão foca em resolver falhas existentes antes de migrações estruturais complexas.  
  
**Arquitetura e redundância**  
Viabilidade técnica permite adicionar segundo fornecedor dentro da política atual. Mover componentes de domínio gera transtornos operacionais desnecessários no momento.

  
  

### Próximas etapas

  - \[Rodrigo Silva De Carvalho\] Agendar Discussão: Puxar discussão lateral para definir domínio (Banking ou Trust) do componente. Incluir Lucas Souza e André nesse fórum.
  - \[O grupo\] Investigar Netrin: Continuar investigação para desbravar o problema de indisponibilidade de fato. Entender melhores práticas de uso da API Netrin.
  - \[O grupo\] Revisar Jornada: Seguir com revisão da jornada síncrona para adicionar fallback ou medida de contorno. Assegurar que cliente final não sinta indisponibilidade.

  
  

### Detalhes

  - **Discussão sobre Indisponibilidade do Serviço Netrin**: Rodrigo Silva De Carvalho iniciou a reunião destacando a preocupação com os indicadores de originação, especialmente para crédito consignado, citando a indisponibilidade com a Netrin, parceiro de consulta de chave Pix, como um dos principais ofensores. Foram adotadas duas abordagens para resolver o problema: uma investigativa com a Netrin e outra visando repensar a jornada, que é síncrona, para incluir medidas de contorno ou \*fallback\*.
  - **Questão do Domínio de Integração (Banking vs. Trust)**: O grupo discutiu se a consulta e integração com a Netrin deveriam permanecer sob a política atual dentro do "crio" ou ser movidas para o domínio de \*banking\*, uma discussão iniciada com Ana Lúcia ([00:01:24](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.4rfyurelssat)). Aurelio Saraiva e Ronaldo Dias expressaram uma visão semelhante de que isso não deveria necessariamente estar em \*banking\*, sugerindo que se assemelha a uma capacidade do contexto de \*Trust\* (confiança), pois se trata de uma validação de dados bancários, similar à biometria ou documentoscopia ([00:02:46](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.vao0snki8490)).
  - **Discussão sobre Alternativas de Fornecedores e Arquitetura**: Ronaldo Dias sugeriu que, dada a criticidade, seria interessante ter mais de uma opção de fornecedor para validação de dados bancários, similar ao que está sendo feito para biometria (Serasa e Único) e documentoscopia (Serasa e Certa) ([00:03:56](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.dpaetbu1x9i7)). Rodrigo Silva De Carvalho concordou que a Netrin é uma de várias áreas (como CERC e Cobana) que carecem de redundância, mas expressou dúvida se a validação bancária seria uma identificação de pessoa (\*Trust\*) ou um domínio de \*banking\* ([00:05:12](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.w6t7wliuskys)). Eduardo Costa ponderou que \*banking\* já lida com dados bancários e integrações de pagamento, tornando-o um candidato natural para centralizar a responsabilidade de validação ([00:06:27](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.x3uhw82a7i97)).
  - **Implicações da Mudança de Domínio e Prioridades de Desenvolvimento**: Aurelio Saraiva indicou que, embora concordem em ter a validação de dados bancários no contexto de \*banking\*, mover o componente exigiria pensar em novas estruturas, já que a estrutura atual não está preparada para isso ([00:07:49](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.acjyy43eq7bo)). Ronaldo Dias levantou a preocupação de que a transferência de \*ownership\* para \*banking\* criaria uma nova demanda, impactando potencialmente a conversão da nova esteira de originação de auto ([00:14:19](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.9k5rlnbmnhwl)). Rodrigo Silva De Carvalho reconheceu o risco e mencionou que outros programas dependem do sucesso da nova esteira ([00:16:01](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.ducl9vmedgs3)).
  - **Decisão sobre Próximos Passos e Priorização**: Rodrigo Silva De Carvalho sugeriu uma discussão lateral focada em definir o domínio mais apropriado para o componente de validação de dados bancários, incluindo Lucas Souza e André nos convites ([00:17:14](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.bg7vdnj95ci0)). Foi definido que esta discussão deve ocorrer em paralelo, pois a prioridade mais urgente é investigar e resolver o problema de indisponibilidade com a Netrin e revisar a jornada para mitigar o impacto no cliente final ([00:21:33](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.3drketoogwj1)). A discussão sobre redundância com um segundo fornecedor não está descartada ([00:17:14](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.bg7vdnj95ci0)).
  - **Viabilidade de Adicionar um Segundo Fornecedor Usando a Política Atual**: Em resposta à questão de urgência para um novo fornecedor, Rodrigo Silva De Carvalho informou que ainda não é uma prioridade, pois as indisponibilidades têm sido por curtos períodos. Eduardo Costa e Aurelio Saraiva concordaram que seria possível adicionar um segundo fornecedor usando a estrutura de política existente (\*crio\*), alterando a política para usar um \*driver\* alternativo em caso de falha do primeiro ([00:18:29](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.bezbe21r1qte)). Aurelio Saraiva argumentou que mover a validação para um novo serviço geraria mais transtornos internos (troca de chamadas de API, eventos Kafka) do que valor neste momento, sugerindo que é melhor rever a arquitetura de \*banking\* em um contexto mais amplo ([00:21:33](https://docs.google.com/document/d/1-OpSMwhEfX1fJewz2YAJbp3Oa1DGJVsFKjWsBUYc2Po/edit?ouid=108913238464406425154#heading=h.3drketoogwj1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eeJiOBH1_qHCdlzQvnNYDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 23 de abr. de 2026

## Validação de dados bancários - Transcrição

### 00:00:00

   
**Rodrigo Silva De Carvalho:** e que essa agenda acabou surgindo. Nos últimos nos últimos meses, a gente tem acompanhado ali os indicadores de originação e principalmente para consignado. O um dos ofensores, né, não o único, mas um dos ofensores tem sido vários apontamentos de indisponibilidade com a Netrin, que é o parceiro ali que faz a consulta de chave Pix. E aí, fazendo um paralelo com as indisponibilidades que foram registradas aqui internamente, incidente mesmo, versus os as sinalizações do próprio Bassem de incidente, que é sempre a justificativa de problema no BACEM, por isso que a consulta tá fora. Algumas datas elas são de fato correlatas, aconteceram mesmo no mesmo dia e faz sentido, outras não. Eh, e aí a gente partiu para duas abordagens, né? Uma é chamar a Netrin pra mesa, entender o que que tá acontecendo, que tipo de análise a gente pode fazer do lado de cá, fazer com eles, enfim, pensar e entender o que que tá acontecendo, dar um deep dive de fato no problema. E isso tem acontecido já aconteceram duas agendas e a gente já tá seguindo ali. Uma outra é pensar numa abordagem diferente da própria jornada, porque a jornada do consigo ali é uma jornada síncrona e isso eventualmente pode acontecer mesmo, né?  
   
 

### 00:01:24

   
**Rodrigo Silva De Carvalho:** essa consulta fica fora e aí se a gente não tem uma medida de contorno dentro da jornada, um fallback ali, o cliente na ponta fica fica vendido mesmo. Então há também uma discussão de se a gente consegue melhorar essa jornada. E aí essas duas frentes estão caminhando juntos. E aí diante desse cenário, houve eh a gente acabou chegando numa discussão de que se esse essa consulta, esse domínio ali de de integração com a NETRIN deveria estar num cenário que é hoje dentro de uma política no crio. Eh, se isso deveria estar no domínio de banking, enfim, é uma discussão que acabou iniciando no bate-papo com Ana Lúcia. E aí a proposta dela de puxar todos vocês aqui e a gente fazer esse bate-papo era de entender se em algum momento isso já houve uma discussão. Se não houve, eh, faz sentido a gente startar ela agora. é um contexto de banking. Vocês entendem que é um contexto de banking ou não, é um outro contexto. enfim, chamar vocês pra pra mesa aqui pra gente bater esse papo.  
**Aurelio Saraiva:** Eh, é, a gente já discutiu essas opções aí de tirar de política algumas vezes, porque na verdade a gente só tá fazendo uma validação, né?  
   
 

### 00:02:46

   
**Aurelio Saraiva:** Assim, não tô executando uma política, né? Não tenho outras regras. E se eu tiver, se eu tiver outras regras ali, ó, por exemplo, ah, eh, eu deveria ter uma política mais à frente, não necessariamente para uma validação de dados bancárias, eu deveria apenas validar se pertence o CPF ou não. Ponto, né? Eh, só para ficar em bank, eh, eu não tenho certeza se é se é necessário ficar em bank isso, tá? Para mim isso é parece uma capacidade do da do contexto de Trust, sabe? Do mesmo do mesmo jeito que Trust tá validando que eh uma pessoa real através de biometria, né? Ele tá dando um OK ali, sabe? Eh, documentoscopia, a mesma coisa, né? E para mim, dados bancários deveria ser eh um recurso de truste fazendo validação de dados bancários também, né? Apenas mais um serviço para fazer validação, né? Eh, não, para mim não precisaria estar no contexto de bank,  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** eu tenho uma leitura semelhante com Aurélio e acho que um ponto que a gente não chegou a explorar, tá?  
   
 

### 00:03:56

   
**Ronaldo Dias:** nunca tenha participado. A gente herdou recentemente, né, o contexto ali de dessa dessa desse componente de validação de dados bancários, né, eh, no componente de biometria, documentoscopia, onde a gente já tem uma dependência com fornecedor que sofre com problemas, indisponibilidades, a gente tá indo no caminho de ter alternativas. Eh, eu não sei se existe um outro player no mercado. Imagino que não deve ser um um monopólio da Netrin,  
**Rodrigo Silva De Carvalho:** Sim, tem vários outros.  
**Ronaldo Dias:** né? Eh, mas talvez um caminho seja eh que a gente pode tratar da forma como a gente tá tratando já de putz, tentar melhorar com o fornecedor,  
**Rodrigo Silva De Carvalho:** Exato.  
**Ronaldo Dias:** tentar melhorar a esteira porque mesmo, sei lá, caiu o Bassen, imagino que todos os fornecedores devem depender do Bassen no fim do dia. Então vai ter uma disponibilidade, algo que vai ter que ser tratado de forma síncro, né? Mas eh dado que é algo muito crítico, talvez fosse interessante a gente ter mais de uma opção, né? Eh, para biometria, a gente já tá fazendo isso, né? Para entre Serasa e Único. Para documentoscopia a gente vai já tá implementando também eh a Serasa e a Certa, se eu não me engano o nome da do fornecedor.  
   
 

### 00:05:12

   
**Ronaldo Dias:** Então, acho que aqui poderia ser uma opção também, tá? Aí eu talvez não tiraria do escopo onde tá, mas eu trabalharia com esse conjunto de opções aí da gente tentar melhorar obviamente com fornecedor, eh, tratar de forma síncrona, caso tenha alguma falha, a gente conseguir reprocessar ou atrasar na jornada e reengajar o usuário e talvez ter um fornecedor fallo ativo, alguma coisa assim pra gente poder alternar, tá?  
**Rodrigo Silva De Carvalho:** É sim, sobre fornecedor. Essa não é inclusive a única frente que é meio carente, Ronaldo. Acho que tem tem outras aqui que a própria registradora que é a CERC, a gente só tem CERC hoje se parar também para fluxo de sessão, eh, intermediação com as carteiras, né, com os bancos. Hoje é só cobana, se parar, para tudo também. Então, para desembolso e é mais uma frente que para. Então,  
**Ronaldo Dias:** Ja.  
**Rodrigo Silva De Carvalho:** essa da Netrin é mais uma que está em discussão sobre ter um eventual uma eventual redundância, né? E e faz todo sentido, sim. Agora, sobre isso estar no contexto de trust, eu entendi o apontamento, mas eu ainda fico com dúvida se isso é uma identificação da pessoa ou se é um domínio de de banking, assim.  
   
 

### 00:06:27

   
**Aurelio Saraiva:** é que é relevante saber que é um domínio de bem que eu posso ter validação assim, eu posso ter validação de dados bancário, qualquer uma, sabe?  
**Eduardo Costa:** É que assim,  
**Aurelio Saraiva:** Só tô faz só só quer só quero saber se se a se o se dá bancário ele é realmente de pertence à pessoa ou não,  
**Eduardo Costa:** eu  
**Aurelio Saraiva:** sabe?  
**Eduardo Costa:** é que hoje bem quem já tem essa preocupação, né, de ter um dado bancário válido e saber se integrar com fornecedores para fazer fluxo de pagamento e tudo mais. Então, eh, conhecer uma estrutura de dados bancários, de chave Pix e coisas assim, já é uma necessidade do time de banking, já que ele cuida desses fluxos de pagamento. Eu acho que a ideia era, dado que já tem um time que tem esse domínio, se a gente não poderia aproveitar o mesmo time para ele ser responsável também pela validação, para que a gente não tivesse dois times que tivesse que ficar tratando eh esse domínio de dados bancários, sabe? Talvez essa foi a ideia inicial.  
**Aurelio Saraiva:** Uhum. Assim eu não vejo, não vejo para mim tá em bem que lá tá é assim é que para mim tá que faz, tá? Tá em bem que trust, né? Assim, eu tinha sugerido Trust porque Trust já faz um monte de validações nesse sentido, sabe?  
   
 

### 00:07:49

   
**Aurelio Saraiva:** Eh, e vai fazer validação de renda, de cara, de endereço, de eh biometria, documentoscopia, né? Para mim, dado bancário, seria mais uma aí, mas se querem também mover lá para dentro de banque também não não vejo o problema, tá? Eh, a gente só precisa pensar numa numas estruturas assim, porque assim, para mim não faz muito sentido a gente criar uma nova aplicação só para fazer a validação de dados bancários, sabe? Aí a gente tem que pensar depois só nessas estruturas, onde que vai ficar isso lá dentro, porque hoje a gente não tem estrutura para isso dentro de bank. Claro, né? As coisas estão meio que misturadas ali,  
**Rodrigo Silva De Carvalho:** Eh,  
**Aurelio Saraiva:** né?  
**Rodrigo Silva De Carvalho:** e aquela Aquela parcela, aquela abstração que foi feita de contracts levou esse tema ou não?  
**Aurelio Saraiva:** Cara,  
**Rodrigo Silva De Carvalho:** Que foi para  
**Aurelio Saraiva:** adustração de de contracto ali, né? O serviço de contract,  
**Rodrigo Silva De Carvalho:** cor?  
**Aurelio Saraiva:** né? Assim, em termos de conectividade, o serviço tá todo amarrado com estrutura de bank, né? assim tem um um grau de acoplamento altíssimo ali, né?  
   
 

### 00:08:54

   
**Rodrigo Silva De Carvalho:** Sim.  
**Ronaldo Dias:** a gente ainda tá tá muito baseado no que existia, né? refazendo tudo essa parte de de conquista. Eh,  
**Eduardo Costa:** É.  
**Ronaldo Dias:** o componente agora,  
**Eduardo Costa:** Apresentou.  
**Ronaldo Dias:** o componente de validação de dados bancários, esse sim ele foi refeito agora, tá? Esse a gente reconstruiu mais recentemente.  
**Aurelio Saraiva:** É, mas é mas é só e é que a componente que é que a gente fez é só a interface,  
**Ronaldo Dias:** Só interface ali, né?  
**Aurelio Saraiva:** né? que é onde a gente armazena os dados e executa, né?  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** Mas eh no final ele chama política por trás, né?  
**Ronaldo Dias:** Sim.  
**Eduardo Costa:** Nesse componente novo, quem é que chama a política de validação Pix? Qual  
**Aurelio Saraiva:** O eh Lication tá na hora de armazenar a informação,  
**Eduardo Costa:** componente?  
**Aurelio Saraiva:** ele garante que a os dados bancários estão eh alinhado com os dados do participante na operação. Aí ele chama a política lá dentro e verifica isso, né?  
**Ronaldo Dias:** A chave Pix fica na lap nesse contexto, tá? A gente não considera como da da pessoa por si só,  
**Aurelio Saraiva:** Ка.  
**Ronaldo Dias:** mas da operação, que é a conta de depósito,  
   
 

### 00:10:08

   
**Eduardo Costa:** É, e aí e aí tem alguns problemas,  
**Ronaldo Dias:** né?  
**Eduardo Costa:** né? Porque low application é fluxo de originação. Então, quando a gente tá lá na parte de pagamento, né, de do banquinho que vai para banking payments, não tem essa questão da low application, essa entidade não tem. E também hoje, por exemplo, o sistema que faz o processamento de pagamento, ele tá na ECD, né, que é uma outra estrutura. Então, pensando agora, né, nessa questão de dividir as responsabilidades e fazer parte de bem, acho que a gente tem que pensar isso mesmo que o Horário falou. Se a gente fosse por esse caminho, qual o serviço que absorviria esse contexto? Eh, porque tem que ser algo que possa ser usado tanto na estrutura de originação quanto em algum componente ali de SCD, né, que hoje tem essa  
**Aurelio Saraiva:** Não, eu eu poderia usar assim,  
**Eduardo Costa:** suparação.  
**Aurelio Saraiva:** eu poderia usar isso aí lá em seguro, gente. Aí que tá.  
**Eduardo Costa:** Sim, sim. Yeah.  
**Aurelio Saraiva:** Posso usar em qualquer lugar esse ponto. Eh, assim, não vejo problema, pode estar em pink, né? Mas é ter que ser agnóstico, né, estruturas, né, porque é uma validação simples, né?  
   
 

### 00:11:18

   
**Ronaldo Dias:** No pósorigenação, a gente tem algum cenário que a gente utilize validação de os dados bancários. Pessoa tem algum cenário que ela muda ou informa alguma coisa do tipo pra gente ou é só na fase de originação que a gente tem isso?  
**Rodrigo Silva De Carvalho:** Há uma tratativa pelo time de operações. Se a chave, se a gente tiver alguma indisponibilidade ali na hora de tentar fazer o desembolso, alguma atuação do tipo, aquela chave não é daquele daquele CPF ou a chave é válida ou algo do tipo.  
**Ronaldo Dias:** É,  
**Rodrigo Silva De Carvalho:** Mas  
**Ronaldo Dias:** mas se a gente valida, é que hoje os produtos não estão todos validando, né?  
**Rodrigo Silva De Carvalho:** não,  
**Ronaldo Dias:** Mas a ideia é que todos validassem,  
**Rodrigo Silva De Carvalho:** eu acho que em alto não tem essa validação na jornada.  
**Ronaldo Dias:** né? Atualmente não.  
**Rodrigo Silva De Carvalho:** Eu não tenho certeza,  
**Ronaldo Dias:** A gente tá adicionando agora na na esteira nova.  
**Rodrigo Silva De Carvalho:** né?  
**Aurelio Saraiva:** É,  
**Rodrigo Silva De Carvalho:** Consignada sei que  
**Aurelio Saraiva:** então, então por isso que eu tô adicionando essa,  
**Rodrigo Silva De Carvalho:** tem.  
**Aurelio Saraiva:** a gente colocou essa validação na longation, né? Porque assim, a gente eh aí que tá longe, na verdade não não é aquela responsável fazer a validação, tá?  
   
 

### 00:12:18

   
**Aurelio Saraiva:** Ela ela armazena esse processo, garante que tem uma validação de dados bancário. Por quê? Porque toda operação de empréstimo, né? Eu preciso de uma validação de dados bancário, né? Independente se a pessoa pediu 20 empréstimo dentro de creditos, né? E aí é eh a gente garante que essas informações estão validadas dentro de long antes de seguir para para contract, né? Então dentro de long da validação da política, né? Que contract inclusive deveria verificar, tá? Se aquela lliation tem uma validação de dado bancário válido antes de seguir, né? Então isso é um isso e esse ponto que eu acho que também é um contexto de de bem que n fazer o desembolso, né? Olha, os dados bancários que eu tô recebendo aqui dessa dessa originação, qual que é o ID da política ou o ID da da validação que foi feita que garante que ela ela passou para uma análise antes de fazer o desembolso, né? Porque hoje dentro da estrutura de bem, né? De ali, eh, é uns dados bancários, né?  
   
 

### 00:13:18

   
**Aurelio Saraiva:** a gente não faz nenhuma validação e a gente faz uma transferência arbitrária. Ou seja, se no meio do caminho, né, eu conseguir manipular os dados bancários, né, eu transfiro os dados o dado de empréstimo para uma outra conta de outra pessoa, né, porque a gente não faz a gente não faz essas validações aí, né, que é algo que tem que ser amarrado, tá? Tem bastante coisa aí dentro de da estrutura de bank que precisa ser revista, né?  
**Rodrigo Silva De Carvalho:** E nada impede de eu ter um force low aqui com a chave XPTO e eu tenho um outro, uma outra originação aqui de outro produto para outra chave, certo?  
**Aurelio Saraiva:** Kom.  
**Rodrigo Silva De Carvalho:** E aí eu vou ter,  
**Aurelio Saraiva:** sem chave você  
**Rodrigo Silva De Carvalho:** eu posso fazer um consignado e e pedir para receber na chave 01 meu  
**Aurelio Saraiva:** fala  
**Rodrigo Silva De Carvalho:** CPF e eu posso fazer um um for um não, um fortil, né? É um fortilow de auto e pedir para receber numa outra chave, desde que ela seja minha. Pode ser uma outra  
**Aurelio Saraiva:** sim, sim.  
**Rodrigo Silva De Carvalho:** conta.  
**Aurelio Saraiva:** Por isso que aí tá, cada um tem uma lâmpla diferente,  
   
 

### 00:14:19

   
**Ronaldo Dias:** Sì.  
**Aurelio Saraiva:** né? Cada um vai ter dados bancários diferentes para poder chegar. Então eu posso ter 20 dados bancárias diferentes, né? Eh, claro, cada uma por solicitação ali, né, por ir mudar isso.  
**Ronaldo Dias:** que hoje, acho que hoje os únicos tipos de chave que a gente não aceita é aquela chave aleatória e CNPJ. Então, tem uma limitação aí do telefone,  
**Rodrigo Silva De Carvalho:** Entendi.  
**Ronaldo Dias:** CPF, e-mail, né? Mas pode ter vários para cada pedido de empréstimo, cada operação que a pessoa tiver aqui. E acho que trazendo um outro lado também, tá, pessoal? Eh, a gente deve trabalhar nesse nessa questão do da validação de dados bancários, eh, pensando até na esteira de autoecut. Então, se a gente fizesse uma transferência de de ownership, digamos assim, para para banking, a gente teria ou um winner sece ou uma demanda já surgindo em relação a isso, eh, por conta que a gente já prevê algumas ferramentas, soluções para ter no backoffice, eh, para suportar esse componente, né, né? E hoje seria feito pelo time que tá responsável por esse componente aqui na tribo, né? Acho que esse é um outro ponto também que acho que vocês ganhariam talvez autonomia para talvez evoluir alguma outra coisa, mas a gente por outro lado ou teria um iner search ou teria um pedido de de roadmap backlog aí caso vocês absorvessem isso esse esse componente, tá?  
   
 

### 00:16:01

   
**Ronaldo Dias:** E muito provavelmente a gente vai esbarrar em questões, a gente tá menos no curto prazo preso em conversão da estera nova, porque a gente ainda nem colocou ela para rodar efetivamente, mas a gente tem uma missão de não impactar eh a originação de autoecit e tombar contratos para cá. Então provavelmente passa a ter um peso relevante pra gente também olhar para esse para esse, sei lá, melhorias do componente, evoluções que a gente possa precisar ter de múltipl fornecedor, alguma coisa do tipo, eh seria começar a impactar de alguma forma negativa ali a conversão do produto de alto da nova esteira, tá? Então passaria a ter um peso pra gente também priorizar aqui do nosso lado.  
**Rodrigo Silva De Carvalho:** Sem contar o desdobramento, né, dos outros programas que dependem dessa nova esteira, né, estruturação,  
**Ronaldo Dias:** Exato.  
**Rodrigo Silva De Carvalho:** reestruturação é  
**Ronaldo Dias:** Exato.  
**Rodrigo Silva De Carvalho:** um exato.  
**Ronaldo Dias:** Cartões deve vir mais para mais próximo aí também já passar usar essa estrutura. Então, eh, eu acredito que se realmente a gente, obviamente a gente sempre prioriza, né, o que tem maior impacto, né, mas se esse esse aspecto passar a ter um impacto relevante pra gente a nova esteira, a gente com certeza priorizaria, tá?  
**Rodrigo Silva De Carvalho:** Beleza.  
   
 

### 00:17:14

   
**Rodrigo Silva De Carvalho:** Bom, acho que vou dar uma sugestão aqui, fiquem à vontade, mas acho que vale a pena a gente eh puxar uma discussão lateral aqui para entender em que domínio isso ficaria. Eh, e aí eu só preciso saber quem quem seriam as pessoas, tá? Pra gente incluir nesse fórum. Não sei se são vocês mesmo ou se a gente vai puxar outras pessoas. Eh, e aí paralelamente a gente segue com as duas outras frentes, né? Investigação com a Netre, entendendo ali o que que tá acontecendo, melhores práticas com com o uso da PI deles, inclusive, e a revisão da jornada que deve acontecer também. Então, e aí, claro, né, a discussão de um de uma redundância também só não tá descartada.  
**Ronaldo Dias:** Acho que atualmente esse tema ele tá com aqui do nosso lado, né? Vai diretamente ali no time com o André. O André já tá no invite. Eu só colocaria o Lucas Souza, que é o PM do time,  
**Rodrigo Silva De Carvalho:** Tá bom,  
**Ronaldo Dias:** tá?  
**Rodrigo Silva De Carvalho:** beleza. Mas é isso. Se surgiu alguma coisa aí no meio do caminho e que pode mudar aqui o o curso da discussão, só para sinalizar aí e a gente a gente retoma.  
   
 

### 00:18:29

   
**Aurelio Saraiva:** Tá uma uma dúvida. A gente tem alguma urgência em com relação a a colocar o novo fornecedor aí? Como é que a gente  
**Rodrigo Silva De Carvalho:** ainda não virou uma urgência, Aurélio,  
**Aurelio Saraiva:** tá?  
**Rodrigo Silva De Carvalho:** porque eh apesar das indisponibilidades, elas foram por um curto espaço de tempo. Eh, acho que não deram uma tempestividade necessária ainda para esse assunto, então ainda não há uma frente para avaliar novos fornecedores,  
**Aurelio Saraiva:** Uhum. Tá.  
**Rodrigo Silva De Carvalho:** tá?  
**Aurelio Saraiva:** E a gente consegue colocar um segundo fornecedor via cri aí do Você sabe responder isso? Consegue colocar o  
**Rodrigo Silva De Carvalho:** teria criado  
**Eduardo Costa:** Dá, dá.  
**Aurelio Saraiva:** fall,  
**Eduardo Costa:** Tem que mudar lá dentro da política,  
**Rodrigo Silva De Carvalho:** drag.  
**Eduardo Costa:** né? Vai tentar acessar um driver. Se der uma falha, ele aciona o segundo.  
**Aurelio Saraiva:** tá? Porque eh assim,  
**Eduardo Costa:** Так.  
**Aurelio Saraiva:** dado que a gente tem todas essas discussões aí assim, né? Tipo, para mim seguir com segundo fornecedor usando política, porque assim, mover isso aí para é assim, eu para mim faz não faz sentido tá dentro de uma política, tá?  
   
 

### 00:19:30

   
**Eduardo Costa:** Так.  
**Aurelio Saraiva:** Mas mover de uma política agora, fazer todo o esforço, criar umas aplicações, fazer integração direto com o serviço, tá? Mudar todos os local, eh,  
**Rodrigo Silva De Carvalho:** para continuar tendo indisponibilidade.  
**Aurelio Saraiva:** não, para continuar tendo disponibilidade e vai entregar o mesmo valor para todo mundo, não vai mudar nada,  
**Eduardo Costa:** é que assim,  
**Aurelio Saraiva:** sabe?  
**Eduardo Costa:** eh,  
**Rodrigo Silva De Carvalho:** Ja.  
**Eduardo Costa:** para dentro de uma política no crio, ele acessar um serviço, eh,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** tem que ser uma estrutura de que o pessoal chama de driver, né, que é um serviço desenvolvida lá pela Transúion. Então, todos os parceiros externos, eh, a Transúia disponibiliza suas integrações, então tem várias já prontas, tem alguns casos que aí não tem pronto e a gente solicita para transún, que inclusive foi o caso da Netrin. Na época eu eu eu achei que a gente tinha ido para uma política porque talvez a integração com a Netri já tava pronta no crible, mas não, ela não existia. A gente pediu paraa Transúor, eles foram lá e desenvolveram dentro para conseguir acessar a partir do crio. Então assim, se a gente escolhe um segundo fornecedor,  
   
 

### 00:20:37

   
**Rodrigo Silva De Carvalho:** M. M.  
**Eduardo Costa:** existe uma chance alta até de não ter um driver já pronto no crivol. Aí teria um esforço de um dos dois lados, que seria ou fazer esse desenvolvimento lá do lado da transunion ou a gente ter essa frente aqui para eh só que aí a gente teria que ter a integração com os dois, né? Se a gente decidir internalizar essa integração para tirar da política,  
**Ronaldo Dias:** Já não dá para ser uma mudança só no crio, tá gente? Porque a na interface a gente já comunica e a pessoa vai receber um Pix de um centavo do fornecedor tal,  
**Aurelio Saraiva:** Ah, mas isso é cop,  
**Ronaldo Dias:** porque no começo você gerava um ruído, pelo que eu fiquei sabendo,  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** Ah,  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** mas mas isso é cop,  
**Ronaldo Dias:** é um copinho,  
**Aurelio Saraiva:** né? Tipo, é tipo,  
**Ronaldo Dias:** tá?  
**Aurelio Saraiva:** é é menos doloroso do que trocar a chamada de IPI, um monte de evento cáfica que a gente escuta de resultado,  
**Ronaldo Dias:** Sim.  
**Aurelio Saraiva:** sabe? Eh, isso é muito mais doloroso do que trocar um texto, né? e pedir para Transúion criar o drive e a galera configura lá dentro.  
   
 

### 00:21:33

   
**Aurelio Saraiva:** É transparente para todo mundo, né? É isso que eu tô dizendo, tá? Eu acho que a gente tem que avaliar o quanto que de realmente vai trazer de benefício para esse momento,  
**Ronaldo Dias:** S  
**Aurelio Saraiva:** tá? Eh, e que me parece fazer talvez mais sentido a gente rever como que vai ficar a estatura de bem, né?  
**Rodrigo Silva De Carvalho:** M.  
**Aurelio Saraiva:** sabe que tá todo tá todo acoplado. Eh, e aí dentro da revisão da da da arquitetura de bank, aí a gente olha com a parte talvez de para ter a validação de dados bancário ali dentro, né? Mas olhando só dados bancário pontualmente, só fazer a mudança da política para um serviço vai gerar mais transtorno pra gente internamente e não vai entregar tanto valor, na minha visão. Parece, né?  
**Rodrigo Silva De Carvalho:** Oh. Beleza, eu puxo aí colocando as pessoas que você comentou, Ronaldo, aliás, o Lucas, né? É o Lucas.  
**Ronaldo Dias:** Isso.  
**Rodrigo Silva De Carvalho:** E assim, não não vejo que essa discussão ela precisa ter tanta prioridade. Acho que ela pode ir no paralelo aqui.  
**Ronaldo Dias:** Isso.  
**Rodrigo Silva De Carvalho:** Acho que o mais agravante hoje é desbravar qual é o problema de fato e entender como é que a gente consegue contornar isso pro cliente final não sentir lá na ponta. que aí no paralelo a gente vai discutindo e evoluindo dentro de casa. Belê,  
**Ronaldo Dias:** Beleza.  
**Rodrigo Silva De Carvalho:** fechou. Valeu, pessoal.  
**Eduardo Costa:** Isso.  
**Aurelio Saraiva:** Valeu, gente.  
**Rodrigo Silva De Carvalho:** Falou.  
**Ronaldo Dias:** Fô  
**Eduardo Costa:** Yes.  
   
 

### A transcrição foi encerrada após 00:23:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
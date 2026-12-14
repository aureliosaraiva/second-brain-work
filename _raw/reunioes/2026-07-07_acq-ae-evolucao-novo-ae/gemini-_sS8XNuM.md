# **ð Observações**  

 jul. 7, 2026

## **\[Acq + AE\] Evolução Novo AE**

convidado [Reginaldo Luis De Luna Junior](mailto:reginaldo.junior@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [\[Acq + AE\] Evolução Novo AE](https://calendar.google.com/calendar/event?eid=NTllNXFhcWg1cHIzdW52NHB0OGt2Z2VuNHRfMjAyNjA3MDdUMTIwMDAwWiBsZW9uYXJkby5jcnV6QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?usp=drive_web&tab=t.wsore9oodksp) 

  
  

### **Resumo**

Reunião de status abordou atrasos na implementação, desafios de autosserviço e estratégias para triplicar volume operacional.  
  
**Testes e cronograma técnico**  
Testes em stage foram retomados após correções de eventos. A equipe validará o consumo para avançar ao ambiente de produção.  
  
**Desafios do modelo autosserviço**  
Divergências surgiram sobre a adoção de autosserviço versus atendimento manual. Decidiu-se priorizar o fluxo automatizado para 90% dos casos atuais.  
  
**Crescimento e metas operacionais**  
Nova estratégia visa triplicar o volume de contratos. A meta estabelecida é alcançar pelo menos 50 contratos mensais.

  
  

### **Próximas etapas**

  - \[Chinnon Santos\] Realizar testes: Criar leads em stage e confirmar o consumo correto dos eventos.
  - \[Chinnon Santos\] Subir para produção: Implementar as correções em produção após a validacao bem sucedida dos testes.
  - \[Leonardo Cruz\] Discutir parcerias: Conversar com Tati sobre a estrategia de negocio para o modelo de parceiros.
  - \[Chinnon Santos\] Atualizar status: Comunicar o resultado dos testes atraves do canal de comunicacao da equipe.

  
  

### **Detalhes**

  - **Status dos testes de aquisição**: Chinnon Santos informou que os testes em ambiente de stage sofreram atrasos devido a incidentes no B2B e à necessidade de aplicação de listas de controle de acesso (ACLs). Durante o processo, foi identificado que eventos implementados anteriormente por outro desenvolvedor estavam incompletos, com atributos faltantes e tipagem incorreta, o que causou falhas na desserialização e impactou o ambiente de stage. As correções foram aplicadas e os testes foram retomados, com a implementação teórica concluída e a equipe gerando leads para validar o consumo dos eventos ([00:04:42](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.1wycdnei7bx3)).
  - **Cronograma para produção**: Chinnon Santos confirmou que, após a validação do consumo dos eventos em stage, a equipe procederá com a subida para o ambiente de produção para iniciar os testes com parceiros específicos ([00:05:59](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.f7vpopitxeue)).
  - **Desafios do perfil de parceiros**: Ronaldo Dias pontuou que o novo fluxo de autosserviço não contempla o perfil de parceiro que interage exclusivamente via comercial, e não através de autoatendimento ([00:05:59](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.f7vpopitxeue)). Leonardo Cruz expressou preocupação com a dinâmica atual das parcerias, onde o envio de documentos é feito manualmente por e-mail, e ressaltou a necessidade de envolver outras lideranças para decidir se o modelo de autosserviço será adotado ou se a dinâmica de trabalho dos parceiros precisa ser alterada ([00:07:43](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.mihn9gy1jxqk)). Ronaldo Dias defendeu a estratégia de automação, na qual a operação humana deve ser o último nível de atendimento ([00:08:59](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.mgzj8co5zdvh)).
  - **Estratégia para exceções e casos de borda**: Leonardo Cruz destacou que, em auto equity, os casos manuais representam menos de 3% dos leads, sendo um desafio maior na vertical de home, que é mais dependente do modelo manual ([00:08:59](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.mgzj8co5zdvh)). Aurelio Saraiva sugeriu priorizar o rollout para os 90% dos casos que se enquadram no novo fluxo, mantendo os casos de borda na esteira antiga até uma decisão futura, argumentando que a nova esteira deve simplificar os processos e, potencialmente, reduzir a necessidade de intervenção humana ([00:10:16](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.hq9v35nm6tym)). Ronaldo Dias observou que a vertical de home, que representa cerca de 40% da geração B2B, exigirá um planejamento mais longo para transição ([00:11:36](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.uwuiv0uy7sjy)). Leonardo Cruz comprometeu-se a discutir com Tati e Raul se é necessário construir uma solução para esses casos de borda agora ou postergar a decisão para evitar gargalos futuros ([00:12:33](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.eujvdao1d347)).
  - **Melhorias no autosserviço de acompanhamento**: Chinnon Santos apontou que, embora os parceiros utilizem o sistema para o cadastro, eles ainda dependem excessivamente dos analistas da Creditas para obter status de acompanhamento, sugerindo uma oportunidade de evolução para que os parceiros consigam realizar o acompanhamento de forma autônoma ([00:12:33](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.eujvdao1d347)).
  - **Estratégia de crescimento e aumento de volume**: Ronaldo Dias anunciou a liberação de novos perfis de vistoria, renda e residência na nova esteira, além da remoção do filtro que impedia clientes com contas existentes na Creditas de acessar a nova esteira, medida que deve triplicar o volume atual. A meta estabelecida por Ronaldo Dias é aumentar o número de contratos de uma média de quatro por mês para, no mínimo, 50 contratos neste mês ([00:14:07](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.phsav2me6z3d)).
  - **Próximos passos e comunicação**: Ronaldo Dias solicitou que a equipe mantenha o grupo atualizado sobre os testes via canal de comunicação, sem a necessidade de aguardar a próxima reunião de SNC. Chinnon Santos confirmou que notificará a equipe assim que o consumo dos eventos em stage for validado, permitindo que a subida para produção seja antecipada. O objetivo para a próxima reunião é discutir o fechamento de novos contratos e não apenas o status de implementação ([00:15:31](https://docs.google.com/document/d/1_OE0EYcfNoSDHAocEhfE1OoriYwtFhNMaMS_sS8XNuM/edit?ouid=108913238464406425154#heading=h.skqxgtzcbp3y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=EZFGhg7NeVRnlVtzuIJ9DxIXOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **\[Acq + AE\] Evolução Novo AE - Transcrição**

### **00:01:01**

  

**Aurelio Saraiva:** Ó,

**Renato Filippelli:** Você

**Aurelio Saraiva:** você de novo, hein?

**Renato Filippelli:** acompanha a Copa do Mundo?

**Aurelio Saraiva:** Eh, mais ou menos.

**Renato Filippelli:** A Espanha passou, hein,

**Aurelio Saraiva:** Eh, eu vi.

**Renato Filippelli:** pessoal? Faz bagunça

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** aí.

**Aurelio Saraiva:** ah, fez um showzinho aqui assim, tipo, de alegria, mas assim, tipo, não é nada assim, se passar na rua, parece que não tá rolando nem Copa.

**Renato Filippelli:** Entendi.

**Reginaldo Luis De Luna Junior:** Bom dia, pessoal.

**Aurelio Saraiva:** E aí, bom

**Renato Filippelli:** Bom

**Aurelio Saraiva:** dia,

**Renato Filippelli:** dia,

**Chinnon Santos:** Bom dia, pessoal. Não.

**Reginaldo Luis De Luna Junior:** Bom dia, Ja.

**Renato Filippelli:** Bom dia.

**Ronaldo Dias:** Bom dia,

**Renato Filippelli:** Bom dia,

**Chinnon Santos:** É, daqui do nosso lado tem só o Carlos e o Léo, mas eu acho que eles não vão, viu? E o Renan que já já desconfirmou,

**Renato Filippelli:** Что?

**Chinnon Santos:** já podemos começar aqui.

**Ronaldo Dias:** Podemos

**Chinnon Santos:** Boa. É da da parte de acquisition aqui,

  
  

### **00:04:42**

  

**Renato Filippelli:** Ok.

**Chinnon Santos:** pessoal, a gente atrasou um pouco eh esses testes em stage.

**Ronaldo Dias:** Ah. Yeah.

**Chinnon Santos:** Rolou uns incidentes aqui, um atrás do outro em B2B e a gente ficou envolvido aqui e faltou aplicar as ACLs em stage. Quando a gente aplicou, descobrimos que os eventos que já havia sido implementado por um outro desenvolvedor estavam todos errados, faltando atributos, tipagem errada. Aí começou a dar falha na sterilização, até flopou lá o data do Dog de Stage. A gente corrigiu, já subiu a correção e agora tá voltando os testes novamente em stage para poder iniciar aí produção. Mas basicamente a implementação teoricamente tava completa, né? Só faltava os testes. A gente começou a gerar os leads para gerar os eventos. Percebeu que não tava chegando o o consumindo os eventos, mas tava gerando certinho, correto? Era só do nosso lado aqui que não. Só que durante esse tempo de aplicar a CL até aplicar, rolou vários incidentes em Bub aqui que trazou todo o desenvolvimento do time aqui, mas eh estamos seguindo agora sem impedimento depois desse desse probleminha aí da da desceralização errada.

  
  

### **00:05:59**

  

**Leonardo Cruz:** M.

**Ronaldo Dias:** Boa. Mas vocês têm uma nova previsão, Chinão, quando vocês finalizam?

**Chinnon Santos:** É, a gente aplicou ontem, vai voltar os testes agora pela manhã. Vamos criar mais leads agora de manhã e confirmar o consumo dos eventos certinho. Confirmando aí a gente já sobe pra produção e já pode iniciar aquele teste com os parceiros específicos.

**Ronaldo Dias:** Boa. Eh, acho que um ponto que até legal que o Léo entrou. Depois acho que a gente tem que explorar um pouco com a Tati, Raul, Érica. Acho que tem que explorar um pouco ali nível de produto. Eh, a gente vai tá com um perfil de de parceiro que o cliente utiliza a jornada de alto serviço, né? Mas tem um perfil de parceiro que não interage com acreditas dessa forma, que geralmente é um contato mais via comercial. Eh, esse perfil de parceiro a gente ainda não estaria contemplando, tá? Que a gente não tem time comercial ainda, tá? Não sei se há uma estratégia nossa, talvez pensando em futuro, se a gente ainda quer esse modelo que passa pelo parceiro de forma mais direta ou se a gente não deveria evoluir para um outro algo diferente, talvez mais alto serviço. Se a gente quiser esse modelo, acho que a gente precisa estruturar um pouco como a gente faria isso e o que que talvez tenha de diferente em relação ao online, porque quando a gente começar a implementar eh algo de comercial ali pro pro cliente de online, a gente já prevu que seria necessário pro pro B2B, tá?

  
  

### **00:07:43**

  

**Ronaldo Dias:** Mas pode falar,

**Leonardo Cruz:** B, eu até cheguei a levantar essa bola, Ronaldo, porque me preocupou bastante,

**Ronaldo Dias:** Léo.

**Leonardo Cruz:** porque tem realmente esse perfil de pessoas que elas não vão entrar no aos servviço. Quer dizer, elas obviamente podem entrar, mas em nenhum momento eu acho que o time de parcerias entendeu que essa é uma mudança na dinâmica de trabalho deles. E isso é uma das coisas que mais me preocupa, assim, porque hoje a dinâmica é eh os clientes, os parceiros abrem o lead, mandam os documentos por e-mail pro time de parcerias aqui da Creditas e o time de parcerias da Acreditas sobe os documentos para eles. é tipo um fluxo que não é o que a gente tá imaginando, né?

**Ronaldo Dias:** Não.

**Leonardo Cruz:** E é o que trava também parcerias de escalar. Então aqui é uma coisa, uma decisão bem de negócio mesmo assim que a gente tem que envolver não só a gente,

**Ronaldo Dias:** Ja.

**Leonardo Cruz:** mas sentar com com Renato, com Jot, falar: "Galera, a gente tá pensando num caminho diferente, que que vocês estão pensando?" Porque isso realmente me preocupa, Ronaldo.

**Ronaldo Dias:** É, é o, eu acho que esse é um ponto importante porque a gente vem sendo muito provocado em criar uma esteira que dependa menos de pessoas, né?

  
  

### **00:08:59**

  

**Ronaldo Dias:** Eh, acho que pessoas deveriam ser a operação, né, deveria ser o último nível de atendimento. Então, assim, a gente deveria ter soluções paraa pessoa se autosservir. Eu acho que isso vale para qualquer perfil de cliente. Depois ele deveria ir para um agente, tentar resolver algo para, em última instância, a gente ter um cenário de eh da operação, um ser humano na operação atendendo. É, eu acho que isso muda um pouco a dinâmica como é hoje, é em B2B e acho que por isso que é um ponto importante, acho que passa produto e negócio, tá? Por isso que eu citei vocês

**Aurelio Saraiva:** O,

**Ronaldo Dias:** aí.

**Aurelio Saraiva:** qual que é o percentual desses eh desses leads que a gente recebe tipo documento manualmente ou precisa desse ação do consultor?

**Leonardo Cruz:** em auto equity são os leads que entram pelo portal basicamente que deve dar um um pouco menos de 3% do total de leads da BU, mas para parcerias eh em autoe equity não é tão impactante, é mais em home, não é um problema aqui,

**Ronaldo Dias:** É,

**Leonardo Cruz:** mas já tá começando a discutir,

**Ronaldo Dias:** mas para onde?

**Leonardo Cruz:** né, ter a nova esteira de home.

**Aurelio Saraiva:** M.

**Leonardo Cruz:** Então já é uma coisa que é bom a gente levar agora para que eles pensem também com calma.

  
  

### **00:10:16**

  

**Leonardo Cruz:** Não vai impedir os nossos 90%, mas é uma discussão que a gente tem que fazer agora antes que vira um

**Aurelio Saraiva:** Uhum. Tá legal.

**Leonardo Cruz:** problema.

**Aurelio Saraiva:** Não é que eu ia comentar que eh pra gente talvez dividir em duas frentes, né? Acho que uma frente é trabalhar 90%, fazer o rollout, tá? E e eu não me preocuparia nesse momento, né? E a gente chegar numa solução para esses outros percentuais, sabe? Eh, eu acho que não é um um objetivo assim crítico, tá? Por quê? Esse daí a gente vai deixar, vai cair lá na esteira antiga ainda, talvez, tá? E e a gente vai tomar uma decisão final do ano do que que a gente vai fazer com os ed cases aí, certo? Porque muito provavelmente eh pode chegar no no no ponto ali, que é uma grande aposta também que a a nova esteira vai aumentar a originação de simplificação, processos e tudo mais, né? E por si só, né? eh esse aumento deveria, de certa forma canibalizar esses outros percentuais que tão por fora, ou seja, ao ponto de que, ok, é mais fácil eu não investir neles agora, simplesmente desligar a esteira do jeito que tá, do que me esforçar fazer o processo, tá?

  
  

### **00:11:36**

  

**Aurelio Saraiva:** Eh, é uma aposta, tá? Mas eh, mas eu acho que não vale a pena eh a gente a gente pensar em grandes soluções aí,

**Ronaldo Dias:** Eu

**Aurelio Saraiva:** tá? Acho só para não significa que a gente precisa conversar, mas só paraa gente dividir os focos,

**Ronaldo Dias:** acho que é é mais talvez quando a gente chegar para home,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** porque em home acho que deve representar uns 40% da geração B2B e em home é 100% esse modelo, tá?

**Aurelio Saraiva:** Tá. É, é que é que o ROM vai demorar um vai demorar um pouco,

**Ronaldo Dias:** Um pouco mais,

**Aurelio Saraiva:** vai um pouco mais,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** sabe? Então assim, mesmo que a gente começa alguma coisa agora em T4 de home, a gente tá falando que eh pra gente atender a esteira inteira, a gente levaria pelo menos mais um ano ou seis meses aí no mínimo.

**Leonardo Cruz:** Bom,

**Ronaldo Dias:** É.

**Leonardo Cruz:** eu concordo com vocês. Eu acho que tem que ser uma discussão muito mais eu e a Tati com eles do que envolver vocês.

**Aurelio Saraiva:** Вот

**Leonardo Cruz:** Eu acho que é é uma discussão ainda tá em produto, negócio, entender essa parte.

  
  

### **00:12:33**

  

**Leonardo Cruz:** Acho que não tem que ser a mesma preocupação de vocês, mas é bom vocês levantarem essa bola paraa gente já começar a fazer essa discussão, porque é o tipo de coisa que vai demorar alguns meses. Se a gente deixar para fazer na hora de começar a construir a esteira, aí pode atrapalhar um pouco. Então eu vou, eu tenho uma reunião com a Tati hoje, eu já vou trazer esse ponto para ela, que daí a gente decide se já é hora, se a gente já começa. Mas é, eu concordo com vocês e não é uma preocupação para esse grupo aqui mesmo. Agora, claro,

**Chinnon Santos:** É, um ponto também para melhorar esse autoserviço é a gente evoluir na questão dos status. Hoje o pessoal eles até usam tudo tem lá, só que na hora que chega o acompanhamento, aí eles vão em cima dos analistas acreditas para qualquer coisa que seja. Então, muitas vezes às vezes tem um gargalo aí de do pessoal usar mais o autoserviço e demandar menos dos analistas nessa parte de o pós-cadastro. cadastrou ali, tá vendo na tela, mas dali paraa frente o acompanhamento eles vai em cima dos analistas. Yeah. É isso. Nossa parte aqui de acquisition. É isso.

**Ronaldo Dias:** Boa, pessoal.

  
  

### **00:14:07**

  

**Ronaldo Dias:** Acho que só para também dar visibilidade para vocês, tá? A gente deve liberar provavelmente entre hoje, imagino que vai ser hoje, tá? Mais tardar amanhã. Eh, perfis novos ali, né, de vistoria, renda e residência na Estera Nova. Você já deve trazer um volume maior, tá? E a gente deve liberar na sequência também. A gente vai remover um filtro. Hoje a gente tem um tratamento que a gente não coloca para esteira nova clientes que já tiveram algum tipo de contato com acreditos, eles já tiveram um account criado em algum momento. A gente tá removendo esse filtro também. eh, que aí deve aumentar umas três vezes ali o volume que a gente tem hoje, tá? Já um pouco na estratégia de rampar e gerar alguns contratos a mais aqui, né? A gente sair do volume de seis contratos que a gente tá aqui para alguma coisa já mais expressiva, tá? Então, obviamente quando entrar B2B a gente restringe ali o percentual de de B2B que entraria, tá? Eh, mas só para vocês terem visibilidade que a gente já tá pisando no acelerador e acho que a IB2B com certeza se a gente conseguir colocar no ar eh, nesse mês, validar e rola pode ajudar a gente a chegar nesse número aí que a gente tá perseguindo, tá?

  
  

### **00:15:31**

  

**Chinnon Santos:** Вот.

**Ronaldo Dias:** Belê?

**Chinnon Santos:** Yeah.

**Ronaldo Dias:** Quero sair aí de uma ordem de grandeza de mais ou menos uns nosso recorde foi quatro contratos do mês. Eu queria saltar para pelo no mínimo no mínimo 50 esse mês, tá? Então ajuda a gente nesse processo aí,

**Chinnon Santos:** Boa.

**Ronaldo Dias:** tá?

**Chinnon Santos:** Fechou. Yeah.

**Ronaldo Dias:** Então acho que é isso, pessoal. Vocês conseguem manter a gente atualizado aí dos testes? Acho que a gente não precisa esperar o SNC aqui para ter update. Acho que a gente tem o canal ali. Qualquer coisa vocês vão avisando a gente, porque a gente pode antecipar também. Se vocês derem um OK pra gente antes do próximo SNC, a gente já pode organizar uma subida ali a CNC mesmo. Pode

**Chinnon Santos:** Perfeito,

**Ronaldo Dias:** ser?

**Chinnon Santos:** perfeito. Confirmando aqui em stage o consumo dos eventos ou não? Daí eu já mando lá em cinc no canal pra gente e que o código também tá em produção pra gente começar mandar a gente de das parcerias já.

**Ronaldo Dias:** p\*\*\*\*, quem sabe nossa semana que vem, nesse mesmo papo aqui, a gente já tá discutindo o primeiro que fechou e não a

**Chinnon Santos:** Isso aí.

**Ronaldo Dias:** implementação. Então, boa, turma. Acho que é isso aí. Liberamos uns minutinhos.

**Aurelio Saraiva:** Valeu, gente.

**Ronaldo Dias:** Valeu, galera.

**Chinnon Santos:** Valeu,

**Renato Filippelli:** Али,

**Reginaldo Luis De Luna Junior:** Oh.

  
  

### **A transcrição foi encerrada após 00:17:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
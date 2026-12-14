# ð Observações  

 abr. 24, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?usp=drive_web&tab=t.8vy8u4p1p21) 

  
  

### Resumo

Discussão de atraso no PLR afetou planos pessoais, enquanto atualizações técnicas cobriram otimização de testes integrados e adequação de produtos, finalizando com a necessidade de licenças Cloud Code e ordenação de documentos.  
  
**PLR adiado e férias vendidas**  
O pagamento do PLR foi adiado em 1 mês, impactando planos pessoais. A venda de 10 dias de férias foi considerada para obter valor adicional, seguindo a discussão sobre diferentes necessidades de descanso.  
  
**Otimização de testes e MFE**  
A otimização dos testes integrados reduziu o tempo local para 5 minutos, mas menos na pipeline. Foi realizado um rollback no MFE devido a um problema de sobrescrita de texto, e a migração de infraestrutura para Fintec foi adiada.  
  
**iFrame e Licença Cloud Code**  
A implementação do iFrame está em andamento, priorizando documentos em vez de download. Foi confirmada a disponibilidade da licença Cloud Code para o time, e foi levantada a necessidade de ordenação de documentos na visualização do cliente.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Subir PR: Mandar o Pull Request de teste integrado para análise e revisão.
  - \[Maicon Barbosa Fiuza\] Abrir PR: Finalizar abertura do Pull Request para ajuste no cancelamento de documentos de contrato.
  - \[Renata Dias Batista\] Checar Licença: Chamar Gui para auxiliar na conferência da licença do Cloud Code.
  - \[Natan Rodrigues De Oliveira\] Analisar Sugestão: Procurar o canal de inteligência artificial para pesquisar a sugestão sobre Obsidian e economia de tokens.
  - \[Renata Dias Batista\] Implementar Ordenação: Avaliar a inclusão de um ponto para receber ordenação opcional de documentos durante a migração.

  
  

### Detalhes

  - **Discussão sobre PLR e Férias**: Os participantes discutiram o adiamento do pagamento do PLR, que era esperado para o final do mês, e agora está previsto para o final do mês seguinte ([00:00:00](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.71b4qr34ijmm)) ([00:02:45](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.2dfwk4m6mpaf)). Maicon Barbosa Fiuza compartilhou que estava planejando usar o dinheiro para comprar uma mesa, mas terá que adiar a compra ([00:02:02](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.zcwsgzhytl4i)). Maicon Barbosa Fiuza também mencionou que venderá 10 dias de suas férias para receber um valor adicional e Natan Rodrigues De Oliveira considerou fazer o mesmo ([00:03:29](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.q7lpvn46x3t8)).
  - **Experiência de Venda de Férias**: Renata Dias Batista compartilhou a experiência de seu pai, que vendeu suas férias por cerca de cinco anos seguidos, mas o seu empregador era flexível e, no final, ele acabava tirando as férias integralmente ([00:03:29](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.q7lpvn46x3t8)). Ela também mencionou que o pai dela parou de vender as férias e começou a tirá-las em um ato de provocação após uma desavença com o patrão. Eles comentaram sobre como as pessoas que trabalham principalmente com o corpo tendem a sentir menos a necessidade de descansar, enquanto quem trabalha com o intelecto pode sentir-se mais esgotado ([00:04:11](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.7mh9zttp7bzy)).
  - **Status da Otimização de Testes Integrados**: Natan Rodrigues De Oliveira forneceu uma atualização sobre as evoluções nos testes integrados, que agora estão em revisão de código. Houve um ganho significativo no tempo de execução local (redução de 12 para 5 minutos), mas a melhora não foi proporcionalmente traduzida na \*pipeline\* (redução de 23 para 17 minutos) ([00:05:51](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.6qey7tzaj46g)). Natan Rodrigues De Oliveira planeja entregar a funcionalidade dessa forma, pois os testes foram simplificados, mas sugeriu que uma melhoria na máquina da \*pipeline\* (por exemplo, mais CPUs) pode ser considerada caso o tempo de execução aumente novamente ([00:07:05](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.rtolenanz3il)).
  - **Atualizações sobre MFE e Adequação de Novos Produtos**: Maicon Barbosa Fiuza relatou um problema que surgiu com a adequação do MFE, onde o texto estava sobrescrevendo o campo de e-mail, mas um \*rollback\* foi realizado para manter a plataforma correta ([00:07:05](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.rtolenanz3il)). A adequação de novos produtos (RFC de documentação) está em revisão de código, e Natan Rodrigues De Oliveira concordou com os comentários de Renato, embora a ideia de migrar toda a infraestrutura para a Fintec tenha sido adiada por questões de tempo. Henrique Luiz Sousa concordou que, embora a migração para a Fintec e o uso de um banco de dados \*Postgres\* seja interessante, o momento atual não é ideal para uma reconstrução da aplicação ([00:07:58](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.567732yg8mm)).
  - **Ajuste no Cancelamento de Contratos**: Maicon Barbosa Fiuza informou que está finalizando o ajuste no fluxo de cancelamento de contratos, garantindo que os documentos também sejam cancelados quando houver um erro na geração do contrato. Anteriormente, o cancelamento se limitava ao cancelamento do contrato na API, mas não cancelava os documentos relacionados, e Maicon Barbosa Fiuza está abrindo um \*Pull Request\* para esta alteração ([00:09:12](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.r6dnlpee94vv)).
  - **Status da Implementação do iFrame**: Renata Dias Batista está trabalhando em duas tarefas relacionadas ao \*iframe\*, sendo que uma já está em revisão de código e a outra envolve a implementação da questão dos documentos. Ela decidiu pular temporariamente a questão do \*download\* dos documentos, por ser uma tarefa mais demorada, para garantir que as outras implementações avancem mais rapidamente ([00:10:27](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.x7k0wmy3669f)).
  - **Disponibilidade da Licença Cloud Code**: Henrique Luiz Sousa questionou se todos os participantes já têm a licença do Cloud Code, mencionando que agora todos da Prodtec devem ter acesso. Natan Rodrigues De Oliveira e Renata Dias Batista confirmaram que têm a licença, embora Renata Dias Batista precise verificar o acesso, e Maicon Barbosa Fiuza mencionou que precisará verificar o e-mail novamente ([00:10:27](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.x7k0wmy3669f)). Natan Rodrigues De Oliveira compartilhou que o Cloud Code foi útil e permite automações, como conectar-se ao GitHub e Notion sem precisar configurar o MCP ([00:12:23](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.qocwf6ibwrpq)).
  - **Uso de Obsidian com IA para Contexto**: Henrique Luiz Sousa sugeriu o uso do Obsidian como um "repositório global de conhecimento" para trabalhar com IA e economizar \*tokens\*. A ideia é salvar os contextos de projetos no Obsidian, permitindo que as sessões da IA acessem esses contextos de forma mais rápida, em vez de refazer a varredura dos projetos ([00:13:05](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.8rrfqy1h75r4)). Natan Rodrigues De Oliveira achou a sugestão interessante, pois aborda o desafio de ter que referenciar um diretório de documentação para fornecer contexto à IA ([00:14:19](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.d0il05vb5hej)).
  - **Ordenação de Documentos para Clientes**: Natan Rodrigues De Oliveira relatou uma solicitação do time de cartões sobre a ordenação dos documentos para a visualização do cliente. A Clicksign não oferece essa funcionalidade, e os documentos aparecem na ordem de criação, o que tem levado a e-mails com documentos importantes (como o CCB) não sendo a primeira página a ser exibida ([00:14:19](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.d0il05vb5hej)). Natan Rodrigues De Oliveira sugeriu que, durante a migração que Renata Dias Batista está fazendo, se fosse possível incluir uma opção para receber uma ordenação dos documentos no \*SGM\* e que isso fosse opcional para outros usuários como \*Loan\* ([00:15:22](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.lo2yytoamvaj)).
  - **Organização de Tech Talks para os Times**: Henrique Luiz Sousa anunciou que pediu a Luiz de Trust para realizar uma apresentação geral, e a ideia é promover encontros futuros para trazer temas que os participantes gostariam de discutir ou abrir um espaço para conversas sobre tecnologias e experiências do dia a dia ([00:15:22](https://docs.google.com/document/d/1aMK8-p4cXc99_sSZ_U_CrH90RDPhIfL-TOX0DfKM-dg/edit?ouid=108913238464406425154#heading=h.lo2yytoamvaj)). A intenção é ter um formato de \*Tech Talk\* com espaço para alguma parte prática ou bate-papo mais livre, estimulando a troca de conhecimento entre os times .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RTxYPaqNpLgvZT6kux6wDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 24 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** Hã. Ah, cara, que isso?  
**Maicon Barbosa Fiuza:** E aí, Natã?  
**Natan Rodrigues De Oliveira:** E ma bom  
**Maicon Barbosa Fiuza:** Tudo bem, meu bom? Pô, já tava contando com dinheiro de assim. Que crime.  
**Natan Rodrigues De Oliveira:** Pode crer. Eu tava esperando também, mas tudo bem, tudo bem. Pelo menos vamos receber, né?  
**Maicon Barbosa Fiuza:** É, não ficou para tão longe assim também, né? Acho que não vai vir agora, mas já vem no outro.  
**Natan Rodrigues De Oliveira:** É,  
**Maicon Barbosa Fiuza:** Então tá, tá.  
**Natan Rodrigues De Oliveira:** não, assim, eu eu não só não fiquei mais triste também porque eu realmente nem tava lembrando, então,  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** sabe quando você ah, pode crer.  
**Maicon Barbosa Fiuza:** sim.  
**Natan Rodrigues De Oliveira:** E aí, como eu não fiz planos para esse dinheiro, então eu não eu não senti tanto assim.  
**Maicon Barbosa Fiuza:** Aham.  
**Natan Rodrigues De Oliveira:** Mas você você fez algum plano?  
**Maicon Barbosa Fiuza:** Ah, infelizmente eu fiz no p\*\*\*.  
**Natan Rodrigues De Oliveira:** Qual qual plano?  
   
 

### 00:02:02

   
**Natan Rodrigues De Oliveira:** Quer dizer, se puder compartilhar também,  
**Maicon Barbosa Fiuza:** Ã,  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** com certeza vai tem nada demais, não. Tenho que pagar algumas coisas aqui, né? Aí eu falei assim, pô, vai vir ali, acho que três meses ali, pá, vai vir uns 1000 continhas a mais ali no salário, tal. Eu falei: "Ah, vou lançar a mesa aqui em casa, tá faltando uma mesa, né?" Ah, eu ia comprar já a mesinha, mas aí vou vou dar uma seguradinha,  
**Natan Rodrigues De Oliveira:** Nice.  
**Maicon Barbosa Fiuza:** né? Mas ali tá não tá tá longe não. Junho ali tá tá safe ainda.  
**Natan Rodrigues De Oliveira:** Não, então eu é é quase junho, né? Eu acho que vai cair porque assim era para cair dia 30 agora,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** Isso.  
**Natan Rodrigues De Oliveira:** E aí será que eles vão manter?  
**Maicon Barbosa Fiuza:** A pelo que é isso,  
**Natan Rodrigues De Oliveira:** Então, ó, eu tô vendo que final de maio é 29.  
   
 

### 00:02:45

   
**Maicon Barbosa Fiuza:** pelo que entendi, vai ser no final do mês que vem. E mês que vem também eu eu acho que eu não falei contigo ainda, mas eu não fiquei com a Renata também, só com o Ai meu Deus.  
**Natan Rodrigues De Oliveira:** Ah.  
**Maicon Barbosa Fiuza:** Eu foi com Gui. Não, pera aí. Não. Ih, rapaz, eu falei com quem? Eu foi quase ninguém, mas eu vou, eu tô para sair de férias mês que vem só. Ah, fez, eu acho que eu fiz só com o Henrique,  
**Natan Rodrigues De Oliveira:** Ah, pode crer.  
**Maicon Barbosa Fiuza:** mas só no final do mês.  
**Natan Rodrigues De Oliveira:** Legal, legal.  
**Maicon Barbosa Fiuza:** Aí eu vou pegar duas semanas, sair no dia 25.  
**Natan Rodrigues De Oliveira:** Nossa, então vai, então vai cair PLR, salário, férias, VR,  
**Maicon Barbosa Fiuza:** Eu infelizmente.  
**Natan Rodrigues De Oliveira:** rapaz.  
**Maicon Barbosa Fiuza:** E aí, bom dia.  
**Renata Dias Batista:** Ei, bom dia.  
**Natan Rodrigues De Oliveira:** Tá bom.  
**Maicon Barbosa Fiuza:** Tava tava chorando as mágoas aqui do que ficou pro mês que  
**Renata Dias Batista:** Tudo bem,  
   
 

### 00:03:29

   
**Natan Rodrigues De Oliveira:** O Bem,  
**Maicon Barbosa Fiuza:** vem.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** Aí eu eu ainda vendi minha alma pro capitalismo, infelizmente. Aí eu vendi 10 dias as minhas férias.  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** Aí vem um pouquinho mais.  
**Natan Rodrigues De Oliveira:** mas eu acho que eu também vou vender.  
**Maicon Barbosa Fiuza:** Vai.  
**Natan Rodrigues De Oliveira:** Também vou vender. Precisando pagar umas  
**Maicon Barbosa Fiuza:** Felizmente,  
**Natan Rodrigues De Oliveira:** coisinhas.  
**Renata Dias Batista:** Meu pai, ele ficou tipo uns 5 anos vendendo férias, só que aí o patrão dele era muito bonzinho, ele acabava fazendo as férias inteiras, sabe? 5 anos direto assim sentia  
**Natan Rodrigues De Oliveira:** Ah, vendendo tudo, tudo, tudo. Nossa.  
**Renata Dias Batista:** todo.  
**Maicon Barbosa Fiuza:** meu Deus.  
**Renata Dias Batista:** Eu sente falta não. E aí agora aí que acontece aí continuou nisso aí brigou com o patrão que não sei o quê.  
**Natan Rodrigues De Oliveira:** อื  
**Maicon Barbosa Fiuza:** M.  
**Renata Dias Batista:** Aí de pirraça começou a tirar peitos de pirraça,  
   
 

### 00:04:11

   
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** você não tá entendendo. Só porque o patrão, né, ia comprar de pirraça, vendeu só 10 e aí começou a tirar férias. E aí a cidade pequena e tal, vi mestre chamava ele lá em casa para poder fazer os trecos. Pega e avaliar mais e pronto.  
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** Agora quero ver todo brabão, né? Eu não eu não ia conseguir não. Nossa, chega um época que já tá tão tilte  
**Maicon Barbosa Fiuza:** Sim,  
**Renata Dias Batista:** já.  
**Maicon Barbosa Fiuza:** meu cérebro já foi,  
**Natan Rodrigues De Oliveira:** É verdade.  
**Maicon Barbosa Fiuza:** já com Deus aí.  
**Natan Rodrigues De Oliveira:** Nossa, é verdade.  
**Renata Dias Batista:** É, mas esse povo que trabalha só com o corpo,  
**Natan Rodrigues De Oliveira:** H.  
**Renata Dias Batista:** né? Ah, sente falta. Não, deitou ali, dormiu, descansou, acabou.  
**Henrique Luiz Sousa:** E aí, gente, bom dia.  
**Maicon Barbosa Fiuza:** E aí, Henrique?  
**Renata Dias Batista:** Bom  
**Maicon Barbosa Fiuza:** Bom  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Henrique Luiz Sousa:** Ja.  
**Maicon Barbosa Fiuza:** dia.  
   
 

### 00:04:56

   
**Renata Dias Batista:** dia.  
**Natan Rodrigues De Oliveira:** Nossa, mas 5 anos para Nintendo todas as férias, cara. Guerreiro, viu?  
**Renata Dias Batista:** Exatamente. E aí eu chamei ele para viajar comigo.  
**Maicon Barbosa Fiuza:** Fixado.  
**Renata Dias Batista:** Tinha que tirar, sei lá,  
**Natan Rodrigues De Oliveira:** Guerreiro.  
**Renata Dias Batista:** dois dias, faltava sexta para ele virar horizonte e para voltar na segunda. Ah, mas foi um desespero para faltar de de serviço que não sei o quê. E outro detalhe já é aposentado, tá?  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** Meu Deus, esse gosta de trabalhar.  
**Maicon Barbosa Fiuza:** inimigo do  
**Renata Dias Batista:** É, não,  
**Natan Rodrigues De Oliveira:** Caramba.  
**Renata Dias Batista:** não tem tudo que não quer descansar. Tô querendo, gente.  
**Maicon Barbosa Fiuza:** descanso.  
**Renata Dias Batista:** Eu erdei tudo para mim. Peguei tudo.  
**Natan Rodrigues De Oliveira:** Muito bom. Eita\! 36. Bora começar.  
**Henrique Luiz Sousa:** Bora  
**Maicon Barbosa Fiuza:** Bora que bora.  
**Natan Rodrigues De Oliveira:** Vocês querem compartilhar?  
**Maicon Barbosa Fiuza:** Ah, posso mandar aqui.  
   
 

### 00:05:51

   
**Maicon Barbosa Fiuza:** Tá fácil.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Boa. Vamos começar. Pequenas evoluções. Tendo o teste integrado.  
**Natan Rodrigues De Oliveira:** Boa. Boa. Esse cara ele tá ele tá em code review, né? Eu vou subir ali, vou mandar para vocês já já.  
**Maicon Barbosa Fiuza:** Mano,  
**Natan Rodrigues De Oliveira:** não teve o impacto que eu gostaria que tivesse. Eh, rodando o local até que teve de tipo 12 minutos caiu para 5 se assim, então teve uma melhoria de uma melhora de 6 minutos que dá 50%, né? Só que na pipeline não se traduziu proporcional, então caiu 6 minutos, só que na pipeline roda em 23, então de 23 caiu para 17, por exemplo, já é uma coisa. Mas então acho que o problema principal ali, né, não é exatamente os testes, talvez ali a máquina, né, a gente revê ali a máquina de pipeline e tudo mais, mas eu acho que eu vou entregar dessa forma porque realmente não tem muito mais para onde ir, tá? Eu tirei todas as dependências, assim, por exemplo, tinha teste integrado que avaliava até nos nanosegundos, quanto que uma data foi inserida em banco de dados.  
   
 

### 00:07:05

   
**Natan Rodrigues De Oliveira:** Então, essas coisas assim, eu tirei justamente para poder paralelizar eh todos os todos os testes criam seus próprios contratos ali e tal. Eh, isso já foi um ganho, só que não teve um efeito tão interessante assim na pipe, né? Eu vou entregar dessa forma. Se começar a subir de novo, a gente pode tocar nessa questão de máquina da pipe mesmo, tá? Subir ali um pouquinho, tá? Colocar mais CPUs. Beleza,  
**Maicon Barbosa Fiuza:** Boa, mano. Eu vou mandar ele aí.  
**Natan Rodrigues De Oliveira:** eu vou mandar o PR já já.  
**Maicon Barbosa Fiuza:** botar ele em review aqui já. Belezita.  
**Natan Rodrigues De Oliveira:** Beleza. Beleza. Pode ser.  
**Maicon Barbosa Fiuza:** Boa. Tem adequação do MFE. Esse cara eu tinha subido ele ontem, mas aí deu alguns problemitas hoje. Acho que o Renato ali pegou que o texto tava sobrescrevendo sempre o de e-mail. Aí eu tô dando uma outra olhada nele aqui para ajustar ele.  
   
 

### 00:07:58

   
**Maicon Barbosa Fiuza:** Mas eu fiz um rollback lá, então tá a plataforma tá o correta. Adequação novos produtos. Esse encode review é o do da documentação lá, né, Natã?  
**Natan Rodrigues De Oliveira:** Isso da RFC,  
**Maicon Barbosa Fiuza:** Isso.  
**Natan Rodrigues De Oliveira:** tá? Eh, o Renato comentou um pouco ali. Eh, foi foi bem interessante as coisas que ele comentou. concordei com muita coisa ali. E ele abriu margem pra gente pensar em talvez já colocar toda essa infraestrutura lá na fintec, né? Eh, é meu sonho, meu sonho. Mas como a gente precisaria entregar isso para dar suporte para top e tal, não sei se teria tempo, né? O problema é tempo. E aí assim pensando, pô, se a gente migrasse para Fintec, já iria para um banco de dados postres ali, pô, seria o sonho, né? Mas acho que por conta do tempo é melhor a gente ficar aqui dentro de casa mesmo.  
**Henrique Luiz Sousa:** Bom, eu concordo. Eu acho que a gente pode tentar reservar algum momento pra gente trazer paraa finecar nessa mudança de banco também.  
   
 

### 00:09:12

   
**Henrique Luiz Sousa:** Acho que é um momento bem bem interessante pra gente fazer isso. Só que não, agora não rola, né? Agora ainda tá difícil, mas eu eu acredito que a gente vai ter um espaço para conseguir planejar melhor esse essa reorganização da da nossa aplicação. Aí quase uma reconstrução,  
**Natan Rodrigues De Oliveira:** Legal.  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** É verdade, verdade.  
**Henrique Luiz Sousa:** Não.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Beleza.  
**Henrique Luiz Sousa:** M.  
**Maicon Barbosa Fiuza:** Induem aqui tem um comigo que ele é no fluxo ali quando direção de contrato, quando ocorria algum erro e o contrato era cancelado. A gente hoje em dia tem um cancelamento aqui do nosso lado, tem o cancelamento na LAP, mas a gente não cancela os documentos, a gente só cancela o documento para a PI lá de cancelamento de contrato. Aí eu fiz esse ajuste agora também para quando tiver algum erro ali na na geração, né, do contrato também ocorrer essa chamada lá para cancelar os documentos. Tô terminando de abrir o PR. Cabando a dele aqui, eu já mando também ali no canal para review. Tem um do iframe com a Renata.  
   
 

### 00:10:27

   
**Renata Dias Batista:** Esse aí eu tô com duas tarefas, então uma tá em code review, o Natan já deu uma olhada e aí eu já dei uma olhada em cima dele e agora eu já tô ali implementando a questão do dos documentos. Então eh pelo que eu vi aqui,  
**Maicon Barbosa Fiuza:** Boa.  
**Renata Dias Batista:** essa questão de download dá para eu olhar depois, então eu vou dar uma puladinha nessa que vai demorar um pouquinho mais para poder deixar os outros já implementados.  
**Maicon Barbosa Fiuza:** Show demais, mano. E ah, esse daqui a gente não puxou. estão como Dani de quadro. Eu acho que é isso, gente. Tem algum recado?  
**Henrique Luiz Sousa:** Eh, eu tenho um rápido. Vocês todos já estão com a licença do cloud  
**Maicon Barbosa Fiuza:** Hum.  
**Henrique Luiz Sousa:** Code.  
**Maicon Barbosa Fiuza:** Eu eu acho que  
**Natan Rodrigues De Oliveira:** Eu já tô  
**Renata Dias Batista:** A minha,  
**Maicon Barbosa Fiuza:** eu ainda  
**Renata Dias Batista:** a minha chegou,  
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** eu cliquei para abrir,  
**Maicon Barbosa Fiuza:** não  
**Renata Dias Batista:** mas foi para uma tela diferente. Aí eu tenho que conferir.  
   
 

### 00:11:28

   
**Renata Dias Batista:** Mas já chegou. Tem que chamar gu para poder olhar.  
**Henrique Luiz Sousa:** Ah, legal.  
**Maicon Barbosa Fiuza:** vou olhar aqui no e-mail de novo, mas a mim eu acho que não chegou ainda  
**Henrique Luiz Sousa:** Não,  
**Maicon Barbosa Fiuza:** não.  
**Henrique Luiz Sousa:** mas todo mundo solicitou lá quando quando mandaram e-mail permitindo,  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** né? Beleza. Eh, caso vocês tenham um problema ou não dê certo, a gente pode abrir de novo a solicitação. Eh, tá, vai, eles estão liberando para todo mundo de Prodtec, né? Então, todos nós temos acesso agora.  
**Natan Rodrigues De Oliveira:** Ah, é. Nossa, eu tive, nossa,  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** eu tive que criar um texto justificando.  
**Henrique Luiz Sousa:** Eu  
**Natan Rodrigues De Oliveira:** Nossa, vai ajudar bastante que não sei o quê.  
**Henrique Luiz Sousa:** fiz também, eu entrei na primeira leva, cara. E aí,  
**Natan Rodrigues De Oliveira:** Caramba.  
**Henrique Luiz Sousa:** eh, ontem, acho que foi ontem, ontem teve um workshop e aí a e a pessoa que tava conduzindo o workshop falou que protec agora vai ter acesso,  
   
 

### 00:12:23

   
**Natan Rodrigues De Oliveira:** Ah, legal.  
**Henrique Luiz Sousa:** então pra gente estimular todo mundo a a solicitar.  
**Natan Rodrigues De Oliveira:** sentido.  
**Henrique Luiz Sousa:** Boa. Mas eu também fiz um p\*\*\*  
**Natan Rodrigues De Oliveira:** Então eu tô É,  
**Henrique Luiz Sousa:** testão lá. falou: "Putza,  
**Natan Rodrigues De Oliveira:** nossa, eu tive,  
**Henrique Luiz Sousa:** tá legal que eu quero automatizar minhas atividades".  
**Natan Rodrigues De Oliveira:** nossa,  
**Henrique Luiz Sousa:** E aí detalhei tudo e tal.  
**Natan Rodrigues De Oliveira:** acho que eu também fiz isso. Beleza. Não, então é, eu eu tô usando esse cloud code e diferente do Open Code,  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** eu não preciso ficar configurando MCP. Eu entrei lá pela plataforma e consegue conectar tudo assim, GitHub, até Notion. E aí eu tava usando ontem, falei: "Ó, anota tal coisa em tal página lá no meu Notion". Ele foi lá e anotou certinho. Eu falei: "Caramba, que legal.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Deve ter várias automações aí interessantes,  
**Henrique Luiz Sousa:** É muito bom.  
**Natan Rodrigues De Oliveira:** né?  
   
 

### 00:13:05

   
**Natan Rodrigues De Oliveira:** Ainda preciso estudar um pouquinho,  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** mas  
**Henrique Luiz Sousa:** Sim.  
**Natan Rodrigues De Oliveira:** legal".  
**Henrique Luiz Sousa:** E tem uma tem uma um outra uma tradou no canal de inteligência artificial que o acho que o Manu abriu que ele falava sobre economia de tokens e usar o Obsidian como um VTE de conhecimento, um VTE global. É bem interessante também. Eu acho que vale depois dar uma olhadinha nisso e experimentar. Eu eu comecei a fazer essa essa configuração aqui,  
**Natan Rodrigues De Oliveira:** Nossa\!  
**Henrique Luiz Sousa:** mas a ideia é que você salve todos os contextos dentro do desse VT no Obsían e a partir disso o seu a sessões que você abre, né, ao invés delas fazerem a barredura dos projetos e pegar contexto de novo, elas coletam os contextos já do obsidian e fica mais rápido e consomento token.  
**Natan Rodrigues De Oliveira:** No, perfeito. Porque um um ponto que eu tenho com essas IAS é que eu tenho que entrar no repositório do projeto  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** e quando eu dou um comando eu tenho que pelo eh ao menos referenciar uma um diretório de documentação. Aí eu falo: "Ó, usa esse diretório aqui para você ter mais contexto." E aí eu eu tava tentando buscar justamente algo assim que  
   
 

### 00:14:19

   
**Natan Rodrigues De Oliveira:** já me dê todo o contexto e aí eu posso abrir o o Coud em qualquer diretório e simplesmente falar: "Ó, lá no Contrax faz faça tal coisa". ele saber onde tá o contract, o que que faz, o que que faz, né? Então, legal.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Eu vou dar uma olhada nessa prédio. Então,  
**Henrique Luiz Sousa:** É  
**Natan Rodrigues De Oliveira:** eu não tinha visto, não. Legal,  
**Henrique Luiz Sousa:** legal.  
**Natan Rodrigues De Oliveira:** gente. Um comentário que eu tenho aqui também, eh, o pessoal de cartões entrou em contato comigo ontem, foi rapidinho ali pelo privado falando sobre uma reunião que rolou, né? E aí a Nalu tava perguntando sobre ordenação de documentos para visualização do cliente, né? Hoje a gente não tem essa funcionalidade, né? E a própria Clicksign também não fornece isso. Aparentemente, pelo que eu pesquisei ali, é na ordem que a gente cria os documentos lá no envelope. Eh, e aí assim, em stagum chegar a e-mails com documentos para assinar que a primeira página não é a página da CCB, é a página do seguro prestamista ou até mesmo o documento de débito em conta, tá?  
   
 

### 00:15:22

   
**Natan Rodrigues De Oliveira:** Eh, aí eu queria ver, principalmente com a Renata, que tá fazendo essa migração, se é possível a gente colocar só um um ponto ali, né, pra gente receber uma ordenação dos documentos. Então, por exemplo, eu recebo ali um envelope, vou criar um envelope no SGM e aí eu mando três documentos, né? se eu puder falar qual que é a ordem deles, tal, pra gente poder respeitar isso, acho que seria interessante. E e claro que seja seja algo opcional, porque eh Loan também usa, tal, não sei se eles iriam mandar ali uma ordenação, mas que fosse opcional. E aí se o cliente manda essa ordenação, ele respeita a ordenação e manda esses documentos ordenados certinho ali para poder aparecer pro cliente, sabe? Se não for muito problema, tá? Boa. Valeu, Ri. Acho que seria legal a gente ter Beleza, gente. Era mais isso que eu queria trazer, tá?  
**Henrique Luiz Sousa:** sobre esse assunto aí para paraa primeira agenda, eu pedi pro Luís lá de Trust trazer um um overview geral assim e compartilhar um pouco dos conheciment dos conhecimentos, das coisas que ele tem estudado, né? Mas a ideia vai ser depois disso a gente eh trazer temas que nós gostaríamos de falar ou deixar uma um espaço mais aberto pra gente falar sobre coisas legais aí que a gente fez, que a gente tá tá usando no dia a dia e estimular essa troca aí entre todo mundo da da eh do dos times, né? Então, eh, peço que não percam, se puderem não percam esses papos, que é para ir agregando para todos nós.  
**Natan Rodrigues De Oliveira:** Entendi. Bom demais. É tipo um tech talkalk para pra  
**Henrique Luiz Sousa:** Isso. É, é, a ideia é seguir essa linha. Eu eu quero deixar mais aberto assim,  
**Natan Rodrigues De Oliveira:** gente.  
**Henrique Luiz Sousa:** mais à vontade pra gente conversar, mas o sempre que alguém tiver tema, a gente puxa esse modelinho de tecl e reserva um espaço depois para alguma alguma parte prática ou um bate-papo mais livre também.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Fechamos então.  
**Renata Dias Batista:** É mais então gente.  
**Henrique Luiz Sousa:** Beleza,  
**Natan Rodrigues De Oliveira:** Valeu,  
**Henrique Luiz Sousa:** partiu almoço. Valeu,  
**Maicon Barbosa Fiuza:** Valeu,  
**Henrique Luiz Sousa:** gente.  
**Natan Rodrigues De Oliveira:** gente. Eh, agora rodou em 11 minutos.  
   
 

### A transcrição foi encerrada após 00:19:01

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
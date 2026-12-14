# ð Observações  

 abr. 15, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MTVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?usp=drive_web&tab=t.tcwfsqs2gh6f) 

  
  

### Resumo

O alinhamento do projeto Contracts foca na prioridade do backend e das APIs para estruturar os contratos do futuro, definindo um fluxo único de contrato/assinatura antes da migração para o MFE, enquanto a revisão das tarefas abordou a finalização da funcionalidade de cancelamento e a correção de erros no MFE.  
  
**Alinhamento do Projeto Contracts**  
A equipe decidiu manter o plano de BUs enviando seus próprios templates de contrato, priorizando a resolução do backend e das APIs para estruturar os “contracts do futuro”. A estratégia acordada é definir primeiro o contrato no Contracts, incluindo o fluxo de endpoints, antes de migrar para o MFE.  
  
**Revisão de Tarefas no Board**  
A revisão cobriu a resolução de um problema de busca de score na Credit Analysis e a conclusão da feature de cancelamento, que foi para produção e teve a documentação publicada. A equipe também expandiu a tarefa de integração com a Click Sign API V3, exigindo a criação de novos endpoints.  
  
**Acompanhamento de Erros e Leads**  
Natan Rodrigues De Oliveira está corrigindo erros reportados no MFE, muitos relacionados à ausência da informação de “cidade natal”, que é exigida pela SCD. Guilherme Malinski enviará leads com erro de “perfil ouro” e problemas de dados para focar na correção da inconsistência da “cidade natal” na API.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Levantar Dependências: Listar dependências de iniciativa (integração consignado, autoect antigo) na agenda da PI Plan.
  - \[Renata Dias Batista\] Adequação Pacotes: Conversar com a equipe sobre o local dos pacotes de código para adequação.
  - \[Natan Rodrigues De Oliveira\] Ajustar Título: Corrigir o título em negrito apontado por Érica no ticket de migração.
  - \[Renata Dias Batista\] Atualizar Status: Mudar o status do épico de cancelamento para PPM Validation.
  - \[Natan Rodrigues De Oliveira\] Detalhar Erros: Inserir detalhes sobre os erros de Cidade Natal na thread criada por Guilherme.

  
  

### Detalhes

  - **Discussão da Conexão com a Internet e Atrasos da Vivo**: Guilherme Malinski e Maicon Barbosa Fiuza conversaram sobre o problema de internet de Maicon, que estava sem conexão desde sábado. Maicon explicou que a situação ocorreu após a transferência do serviço para uma nova residência e um erro do técnico em finalizar o chamado, o que gerou um limbo no atendimento da Vivo ([00:00:00](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.pxsavv5ngwv9)). Eles concordaram que a operadora é rápida para cancelar, mas demorada (10 dias) para mudar o cadastro para outro endereço ([00:00:46](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.6igczvs2kouj)).
  - **Alinhamento do Projeto Contracts e MFE**: Guilherme Malinski questionou Natan Rodrigues De Oliveira sobre o processo de implementação, dado que Aurélio sugeriu entender um fluxo diferente do MFE antes de implementá-lo. Natan confirmou que o plano de ter cada BU enviando seu próprio template de contrato será mantido, pois a ideia foi aceita. A prioridade é resolver o \*back-end\* e as APIs para estruturar o que eles chamam de "contracts do futuro", definindo como as informações chegarão ([00:01:43](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.ms6md1vhf28o)).
  - **Estratégia de Integração e Endpoints de Contrato/Assinatura**: Natan Rodrigues De Oliveira explicou que a visão de Aurélio é que as informações de assinatura e contrato deveriam ser tratadas como um fluxo único. O grupo considerou simplificar a obtenção de dados usando o \*endpoint\* de contrato em vez do de assinatura. A estratégia acordada é primeiro definir o contrato do \*back-end\* em \*Contracts\*, incluindo o fluxo de \*endpoints\*, para só depois migrar para o MFE ([00:02:58](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.ssszb0g3jtiy)).
  - **Dependências de Back-end e Colaboração da Equipe**: Guilherme Malinski perguntou se existiam dependências com eles para levantar informações sobre as APIs e o \*back-end\* de \*Contracts\*. Natan Rodrigues De Oliveira respondeu que não há dependência direta com Guilherme, sendo mais uma questão de a equipe desenhar e apresentar a proposta ([00:02:58](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.ssszb0g3jtiy)). Guilherme se ofereceu para dividir o trabalho com a equipe caso Natan ficasse sobrecarregado, visando acelerar a construção desses fluxos e apresentar uma estratégia ao Aurélio até o terceiro trimestre (Q3) para adaptação das outras BUs ([00:03:58](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.7lvfyxxloict)).
  - **Atualizações sobre Iniciativas e Depreciação de Endpoints Antigos**: Guilherme Malinski planeja levantar em uma agenda de PI Plan a dependência da iniciativa com a integração de consignado e a nova/antiga arquitetura Autoecit, para descontinuar os \*endpoints\* antigos ([00:03:58](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.7lvfyxxloict)). Natan Rodrigues De Oliveira informou que não está sobrecarregado, pois a parte de \*front-end\* já foi concluída, mas se comprometeu a manter a equipe informada ([00:04:53](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.xs34p85nkoif)).
  - **Revisão de Tarefas no Board – Análise de Crédito**: Renata Dias Batista iniciou a revisão do \*board\* de tarefas, começando por um épico relacionado a erros/bugs no qual Natan Rodrigues De Oliveira estava trabalhando. Maicon Barbosa Fiuza atualizou sobre a tarefa de \*Contracts\*, mencionando um problema resolvido na busca de \*score\*, que exigia um filtro para não capturar o \*score\* de \*decision\* quando o item já estivesse na \*lap\*. Maicon também está analisando a persistência de dados no \*credit analysis\* para salvar o status de aprovado ([00:05:51](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.h6pqbgwcgxo9)).
  - **Atualização da Integração Click Sign (Criar Envelope)**: Renata Dias Batista reportou que, para testar a criação de envelopes com a Click Sign (versão 3 da API), eles precisaram criar outros \*endpoints\*, o que expandiu a tarefa ([00:05:51](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.h6pqbgwcgxo9)). Ela está trabalhando na parte de fila, que não estava mapeada. Renata estimou mais dois a três dias para essa tarefa, que avançará as próximas, e precisará discutir com a equipe a organização dos pacotes ([00:07:05](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.g4a0tixpybm0)).
  - **Status da Migração de Componentes para Stage Validation**: Natan Rodrigues De Oliveira confirmou que a migração de componentes para \*stage validation\* (relacionada aos \*widgets\* do MFA) está nesse status. Ele precisa apenas ajustar um título em negrito, conforme apontado por Érica, para finalizar e fechar este épico ([00:07:05](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.g4a0tixpybm0)).
  - **Conclusão da Feature de Cancelamento**: Maicon Barbosa Fiuza confirmou que a \*feature\* de cancelamento foi concluída, subiu para \*staging\* e produção na tarde anterior, e a documentação já está publicada. Maicon repassou a API e a documentação para Sabrina de Autoecity na manhã da reunião. Natan Rodrigues De Oliveira sugeriu mudar o status da tarefa para \*ppm validation\* para acompanhar a integração pelo pessoal ([00:08:17](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.l5tn4hbyrau)).
  - **Acompanhamento de Erros e Problemas no MFE**: Natan Rodrigues De Oliveira mencionou que está acompanhando e corrigindo os erros que Renato está reportando, incluindo um erro no MFE corrigido na manhã. Eles também estão fazendo testes da esteira e da CCB mãe. Natan destacou que muitos dos erros que Guilherme Malinski enviou estão relacionados à "cidade natal", uma informação exigida pela SCD ([00:09:17](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.7ri01094z3s5)).
  - **Discussão de Leads e Problemas de Dados**: Guilherme Malinski criou uma \*thread\* sobre o erro de "perfil ouro" de ontem, incluindo o time de \*Auto Equity\* e Amanda de Cartões ([00:09:17](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.7ri01094z3s5)). Guilherme mencionou que a equipe de \*Auto Equity\* está fazendo modificações para atualizar a nacionalidade e outros dados necessários para a Pomelo (contratante para intermediação de cartão). Guilherme enviará a Natan todos os \*leads\* que passaram pelo perfil ouro, concentrando-se no caso de erro de "cidade natal", que parece estar preenchido no MDO, mas não está chegando na API ([00:10:37](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.m71mg7nwntzi)).
  - **Status da Flag de Auto Equity em Produção**: Natan Rodrigues De Oliveira perguntou sobre o estado da \*flag\* de \*Auto Equity\* em produção. Guilherme Malinski confirmou que está em 50%, o que significa que novos contratos podem estar chegando, mas alguns casos classificados como "perfil ouro" não caem na regra dos 50% ([00:10:37](https://docs.google.com/document/d/1kPaIirMQ2Yec7pc65m7FkSu_3QDBdwItPJfbrB9rHHU/edit?ouid=108913238464406425154#heading=h.m71mg7nwntzi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RTxYkxTkTo8MrCM1vCkEDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 15 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, Michel? Sou de boa?  
**Maicon Barbosa Fiuza:** E aí, Gui? De boa, mano. Sofrendo aqui com a minha internet, bicho. Eu tô desde sábado sem internet.  
**Guilherme Malinski:** p\*\*\*, aí é f\*\*\*, mano.  
**Maicon Barbosa Fiuza:** f\*\*\*. A vivo, eu troquei de casa, né? Aí eu fiz a transferência da internet para cá,  
**Guilherme Malinski:** Ага.  
**Maicon Barbosa Fiuza:** né? Aí o técnico esqueceu de atualizar o chamado falando que ele já tinha terminado. Aí entrou num limbo bicho, que eu liguei umas seis vezes na na Vivo, já não consigo resolver esse bagulho. Aí eu cancelei porque falava assim: "Não, pô, a gente vai resolver para você 10 dias úteis". Aí eu falei: "Não, pô, sacanagem. Eu cancelei". Aí eu pedi outra internet da Vivo também, mas no nome de outra pessoa. Aí vamos instalar hoje à  
**Guilherme Malinski:** Tá vendo, mano? Pior que é assim mesmo,  
   
 

### 00:00:46

   
**Maicon Barbosa Fiuza:** tarde.  
**Guilherme Malinski:** na hora de cancelar lá, os caras vem rapidinho, né, para poder tirar, remover o aparelho anterior e instalar uma nova, né?  
**Maicon Barbosa Fiuza:** Sim,  
**Guilherme Malinski:** Só que daí só para mudar o o cadastro para outra residência demora 10.  
**Maicon Barbosa Fiuza:** bicho.  
**Guilherme Malinski:** Inacreditável.  
**Maicon Barbosa Fiuza:** Eu fiquei caga, bicho.  
**Guilherme Malinski:** Aqui é f\*\*\*  
**Maicon Barbosa Fiuza:** Intancável.  
**Guilherme Malinski:** mesmo. O cara enrola muito. Aí você tá no 4G aí.  
**Maicon Barbosa Fiuza:** Tô no 4G.  
**Guilherme Malinski:** Aí é f\*\*\*.  
**Natan Rodrigues De Oliveira:** Alô.  
**Maicon Barbosa Fiuza:** E aí,  
**Guilherme Malinski:** E aí,  
**Maicon Barbosa Fiuza:** Natã?  
**Natan Rodrigues De Oliveira:** Ei, minha  
**Guilherme Malinski:** Nat?  
**Maicon Barbosa Fiuza:** Bom,  
**Natan Rodrigues De Oliveira:** gente, como é que tá aí, Gu, muita gente.  
**Guilherme Malinski:** Ah, sempre, né, mano? Aqui é meio cheinho,  
**Natan Rodrigues De Oliveira:** Nossa.  
**Guilherme Malinski:** né? Mas tipo assim, sobra lugar, né? Não é igual antigamente.  
   
 

### 00:01:43

   
**Guilherme Malinski:** Antigamente você tinha que chegar bem cedo, senão você não sentava. Mas hoje acho que tá bem mais controlado, sabe? Cada um tem sua mesinha. Boa. Mano, eu fiquei com dúvida do do que o Aurélio falou, mano. Eu vi que você falou que primeiro a gente tem que entender outro fluxo que não é o fluxo da MFE pra gente implementar para depois a gente pensar na MFE. Mas em resumo, então a gente não vai fazer aquele processo de contrato lá de da cada BU mandar o seu próprio template pra gente.  
**Natan Rodrigues De Oliveira:** Não, a gente a gente vai sim,  
**Guilherme Malinski:** É isso,  
**Natan Rodrigues De Oliveira:** tá? Eles eles compraram a ideia. O ponto é que como eh como Aurélio enxerga muito paraa frente,  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** ele tava pedindo pra gente primeiro resolver a questão do back end, deixar o back end, sabe, como se fosse o contricts do futuro. Primeiro ver a questão das APIs para ver por onde que essas informações vão chegar exatamente. a gente combina tudo certinho para depois falar do do MFE, porque, por exemplo, eu tava pensando que essas informações iriam chegar pra gente ptir de assinatura, né, que historicamente em BSP a gente tinha acordado que as informações de de assinatura chegariam pelo ponto assinatura.  
   
 

### 00:02:58

   
**Natan Rodrigues De Oliveira:** Mas o Aurélio, por exemplo, ele lhe deu uma outra visão, ele falou que, cara, na verdade eh a gente pode até entender que são informações de assinatura, mas na verdade são informações do contrato, é um fluxo só. Então, talvez a gente pegar essas informações no end point de contrato e o end point de assinatura ficaria um pouco mais um pouco mais simples, um pouco mais tranquilo e aí a gente poderia fazer isso por uma por outros eventos, coisas desse tipo. Então o que que ele falou? Primeiro vamos acordar como que vai ser o contrato do back end lá de contracts para aí sim acordando como é que funciona ali o fluxo de dos end points, a gente vai pro para essa parte do MFE.  
**Guilherme Malinski:** Pô, e aí, nesse acordo que a gente tem que fazer do de todo o back end das APIs que a gente tem em Contrax,  
**Renata Dias Batista:** Че?  
**Guilherme Malinski:** ele tem alguma dependência comigo para mim levantar alguma coisa? Como que funciona? Só para eu entender  
**Natan Rodrigues De Oliveira:** Não, acho que é contigo não. Ô,  
**Guilherme Malinski:** aqui.  
**Natan Rodrigues De Oliveira:** acho que é contigo não. É mais a gente desenhar aqui mesmo e e aí apresentar para ele,  
   
 

### 00:03:58

   
**Guilherme Malinski:** Tá, tá bom.  
**Natan Rodrigues De Oliveira:** chegar num num ponto em comum  
**Guilherme Malinski:** Tá, qualquer coisa,  
**Natan Rodrigues De Oliveira:** ali.  
**Guilherme Malinski:** Natã, se tiver ficando muita coisa para você, a gente tenta dividir com o time aqui também, tá? Pra gente pensar junto, talvez para conseguir construir esses fluxos aí que a gente vai precisar mexer.  
**Natan Rodrigues De Oliveira:** Mhm.  
**Guilherme Malinski:** E aí a gente já tenta apresentar pro Aurélio porque vai ter que vir mesmo isso daí para TopAP lá. E não só TopAP, né? Cartão, nova arquitetura. E aí a gente já define uma uma estratégia até Q3 para as outras BUUS já irem tentando se  
**Natan Rodrigues De Oliveira:** Угуm.  
**Guilherme Malinski:** adaptar para esse novo formato que vai chegar em algum momento, sabe? Consigo levantar lá numa agenda que a gente vai ter da PI Plan, que é aquela que vocês participaram, eu já levanto que a dependência dessa iniciativa vai ser integração de consignado com a gente, de novo autoect, autoecit antigo e aí a gente vai matando esses end points que existem antigos, né, para eles vingarem para esse novo que vai ser de a regra de negócio ficando em cada bu, tá?  
   
 

### 00:04:53

   
**Guilherme Malinski:** Mas daí qualquer coisa você divide aqui com o time para se precisar pra gente desenhar isso junto, tá?  
**Natan Rodrigues De Oliveira:** Não, de boa. Não, mas assim, eu vou eh eu vou sempre compartilhando com vocês, tá? É,  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** eu eu não tô muito atarefado não, até porque a parte do fronte ali já acabou,  
**Guilherme Malinski:** tá,  
**Natan Rodrigues De Oliveira:** então só tô com isso, basicamente.  
**Guilherme Malinski:** não fechou. Então, maravilha. Combinado.  
**Natan Rodrigues De Oliveira:** Beleza?  
**Guilherme Malinski:** Compartilha aí para nós.  
**Natan Rodrigues De Oliveira:** Alguém manda a tela aí hoje, gente.  
**Renata Dias Batista:** Posso compartilhar aqui só um instantinho?  
**Natan Rodrigues De Oliveira:** Beleza.  
**Renata Dias Batista:** Bom dia, gente. Vocês estão bem?  
**Natan Rodrigues De Oliveira:** Bom dia. Tô bem.  
**Maicon Barbosa Fiuza:** Certo.  
**Renata Dias Batista:** Tudo  
**Natan Rodrigues De Oliveira:** Você?  
**Renata Dias Batista:** joia? Bom, então começando aqui com esse daqui. Não tem nenhum, que esse aqui é o que você falou que você terminou, né, Natan?  
   
 

### 00:05:51

   
**Natan Rodrigues De Oliveira:** Não, não. Esse daí é um outro épico. A gente tava lidando ali com alguns erros, alguns bugs, coisa desse tipo.  
**Renata Dias Batista:** É que eu achei que tava nome diferente. Então, esse aqui eh do da nossa de contratos tá com Michael.  
**Maicon Barbosa Fiuza:** Boa. Esse cara aí teve um carinha ontem também, esse daí que é aquele que tá indo ali já, que teve um probleminha na busca do score ali. A gente faltava um filtrinho ali pra gente não pegar o score ali de decision quando já tivesse na lap, né? Aí só foi colocar esse filtro. E também tem essa questão de persistir os dados desse cred credit análisis aí que a gente não tá salvando o status ali de aprovado. Aí eu tô dando uma olhada nesse cara agora.  
**Renata Dias Batista:** Beleza.  
**Natan Rodrigues De Oliveira:** Bora.  
**Renata Dias Batista:** Eh, aqui comigo do wifame do Click Sign, eu comecei aqui pelo primeiro eh do criar envelope. Então, para testar eu precisei eh fazer um pouquinho esse essa tarefa ficou um pouquinho maior, que seria o envio mesmo para Click Sign da a conversa ali, né, com com a PI eh com a versão três.  
   
 

### 00:07:05

   
**Renata Dias Batista:** Então os end points, eu acabei criando outros ali e aí tem uma parte que é de fila que eu não tinha mapeado e aí eu tô mexendo nela. Vai ser a última parte aqui e aí eu já finalizo essa. Eu vou precisar de conversar com vocês sobre o sobre os pacotes mesmo, onde que eu coloco cada coisa. Eu achei que ficou confuso o jeito que eu coloquei, então, só paraa gente conversar rapidinho, eh, para poder fazer essa adequação aqui. E aí, então essa vai, eu, eu estimei ali, né, uns dois, três dias para cada tarefas que vai ficar um pouquinho maior, mas eh vai adiantar aqui para as outras também.  
**Maicon Barbosa Fiuza:** Beleza. Да.  
**Renata Dias Batista:** É aqui a criação das telas, a gente ainda não começou. E tem aqui migrar os componentes paraitage validation com  
**Natan Rodrigues De Oliveira:** Esse cara aí é o da migração de fato. Eh, ele tá em stage validation. Eu tava conferindo ali com a Érica, ela só apontou, ela apontou por um título lá que tava em negrito, tá? Eu só vou ajustar isso rapidinho. E aí, assim que ela der o faço a subida e esse eco fecharia, tá?  
   
 

### 00:08:17

   
**Natan Rodrigues De Oliveira:** Eh, a gente migrou o jeito que tá hoje lá no MFA pro pros widgets. Aí para essa nova questão aí que eu tô explorando, a gente pode abrir um outro épico aí para não ficar populando esse  
**Renata Dias Batista:** Uhum.  
**Natan Rodrigues De Oliveira:** daí.  
**Renata Dias Batista:** E aqui a fiture de cancelamento já foi fechada também, terminada,  
**Maicon Barbosa Fiuza:** Boa. Isso. Esse caso subiu ontem à tarde ali.  
**Renata Dias Batista:** finalizada.  
**Maicon Barbosa Fiuza:** Aí já tá tanto em staging quanto produção. Aí a Doc também já tá publicada. Aí, tanto que a Sabrina, eu acho que de autoecity, me procurou hoje cedo, aí eu já repassei para ela ali já a API e a documentação.  
**Renata Dias Batista:** Beleza.  
**Maicon Barbosa Fiuza:** Eu não sei se a gente dá um don desse cara ou espera o pessoal integrar para se surgir algum errinho, alguma coisa, a gente cria alguma tesque aí. Não sei.  
**Natan Rodrigues De Oliveira:** Acho bom esperar. Dá para colocar eh eh mudar o status para ppm validation ali, só paraa gente ir acompanhando um  
**Renata Dias Batista:** aqui,  
   
 

### 00:09:17

   
**Maicon Barbosa Fiuza:** Hum.  
**Renata Dias Batista:** né?  
**Natan Rodrigues De Oliveira:** pouquinho.  
**Maicon Barbosa Fiuza:** Boa.  
**Renata Dias Batista:** PP Ai, deixa não vou achar aqui agora não. Depois eu coloco aqui. Bom, então o tipo de board é isso aqui.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Beleza. Aí, gente, só para comentar, eh, eu tô vendo, eu tô vendo também ali os erros que o Renato tá postando, tá? E tô fazendo fix aí rapidinho. Eh, teve um hoje de manhã pro pro MFE, eu subi agora, tá? E aí, por enquanto eu vou acompanhando ali também em paralelo o pessoal de Autoe e fazendo os testes aí tanto da nova esteira quanto do da questão da CCB mãe. E aí, Gui, o erro lá que você tem me mandado, mano, eu tô vendo muito erro de cidade natal, velho. E não é a gente que precisa, mas a S a SCD, na verdade cobra, tá?  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** Por enquanto tá tá sendo esse os erros aí.  
**Guilherme Malinski:** eu criei uma trada, tá? Ô, Natã, aí eu detalhei um pouco lá que eu te mandei do perfil ouro de ontem às 5 e aí eu inclui o time de alto e a Amanda aqui de cartões também, tá?  
   
 

### 00:10:37

   
**Guilherme Malinski:** Eu não sei se eles porque eles estão fazendo vários inercers também no fluxo de auto equity para  
**Natan Rodrigues De Oliveira:** Ага.  
**Guilherme Malinski:** atualizar a nacionalidade, outros dados que precisa lá também para enviar para Pomelo, que é a eh que é a nossa contratante para fazer essa intermediação de cartão. E aí eu inclui ela aqui, tá? Aí depois se você puder detalhar um pouco lá o que você encontrou, eu vou te mandar todos os leads que passaram de perfil origo, que daí acho que fica mais fácil. Se bem que vai confundir porque a gente já resolveu o problema do número. Eu vou deixar só esse caso lá, daí se aparecer mais algum outro eu vou mandando lá também, se for o mesmo erro.  
**Natan Rodrigues De Oliveira:** F.  
**Guilherme Malinski:** Mas daí a gente fala por ele, tá? Sobre esse problema lá da cidade de Natal, porque no MDO tá preenchido. Não sei porque que não tá chegando para você aí. Não sei se foi algum fluxo que eles mexeram aqui. Aí eu já incluí ela lá também.  
**Natan Rodrigues De Oliveira:** Tá, fechou. Só uma pergunta,  
**Guilherme Malinski:** Beleza.  
**Natan Rodrigues De Oliveira:** a flag de auto equity em produção tá ligada, tá?  
**Guilherme Malinski:** Tá em 50%.  
**Natan Rodrigues De Oliveira:** Novos contratos então vão vão chegando, né? Então  
**Guilherme Malinski:** Isso. 50%.  
**Natan Rodrigues De Oliveira:** tá,  
**Guilherme Malinski:** Então tem caso que ele vai ser classificado como perfil ouro, mas tem caso que ele não vai cair na régua dos 50% lá,  
**Natan Rodrigues De Oliveira:** fechou.  
**Guilherme Malinski:** sabe? Mas é isso. Deixou.  
**Natan Rodrigues De Oliveira:** Valeu, minha gente.  
**Guilherme Malinski:** Valeu, galera.  
**Natan Rodrigues De Oliveira:** Bom moço para vocês.  
**Maicon Barbosa Fiuza:** Boa.  
**Guilherme Malinski:** Bom moço aí todo junto  
**Renata Dias Batista:** A gente tem Iso.  
**Maicon Barbosa Fiuza:** Valeu, gente.  
   
 

### A transcrição foi encerrada após 00:12:00

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
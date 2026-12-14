# ð Observações  

 mai. 28, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MjhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?usp=drive_web&tab=t.qn3cpexre6hw) 

  
  

### Resumo

Reunião de alinhamento técnico definiu parâmetros de contratos e mapeou complexidades de produtos e garantias mistas.  
  
**Status de desenvolvimento técnico**  
Implementação do frame da Click foi finalizada em stage. Equipe aguarda conclusão de telas de assinatura para migração Git.  
  
**Definição de identificadores contratuais**  
Equipe decidiu utilizar o Loan ID como parâmetro principal para operações em contratos associados à Cédula de Crédito Bancária mãe.  
  
**Escopo de cálculos e garantias**  
Responsabilidades de cálculo foram atribuídas ao sistema de Pricing. Cenários de produtos com múltiplas garantias requerem análise profunda de produto.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Dani\] Cancelar Contrato: Enviar o cancelamento de contrato via LAP ao aguardar a assinatura.
  - \[Natan Rodrigues De Oliveira\] Criar Guia: Desenvolver o guia de uso de migração para o novo git de contrato.
  - \[Natan Rodrigues De Oliveira\] Testar Cartão: Solicitar apoio do time de cartão para avaliar as alterações no template.
  - \[Natan Rodrigues De Oliveira\] Analisar Alterações: Avaliar as mudanças implementadas no agente relacionadas ao cartão de crédito.
  - \[Renato Filippelli\] Validar Loan ID: Discutir com Marcelo a viabilidade de identificar o Loan ID nas operações.
  - \[Renato Filippelli\] Confirmar Pricing: Validar as regras de pricing com Marcelo para as operações de reestruturação.
  - \[Natan Rodrigues De Oliveira\] Ajustar Fluxo: Finalizar o ajuste de fluxo aditivo após as reuniões de alinhamento.

  
  

### Detalhes

  - **Abertura da Reunião e Status Geral**: Os participantes iniciaram a reunião realizando uma breve verificação de disponibilidade e alinhamento sobre as pautas pendentes, confirmando o compartilhamento da tela para a revisão dos cards em aberto ([00:00:00](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.hvsi7fuwfnb4)). Renata Dias Batista, Henrique Luiz Sousa, Natan Rodrigues De Oliveira e Renato Filippelli iniciaram o acompanhamento das atividades da equipe, definindo a sequência da discussão técnica ([00:02:52](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.d93w7bxmiat6)).
  - **Status dos Tópicos em Desenvolvimento**: Foi discutido o card referente ao envio de cancelamento de contrato via LAP, com a recomendação de atribuir a tarefa a Dani, visto que o código foi disponibilizado recentemente. Sobre a criação do guia de uso e migração para o novo Git de contrato, Natan Rodrigues De Oliveira esclareceu que a tarefa ainda não foi executada, pois a equipe aguarda a finalização das telas de assinatura para realizar todo o processo de forma integrada. Além disso, Renata Dias Batista e Natan Rodrigues De Oliveira informaram que a implementação do frame da Click foi concluída e está em ambiente de stage, com o trabalho atual focado na limpeza da branch para evitar commits desnecessários ([00:04:57](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.nvipsbbmioo7)).
  - **Atualizações em PRs e Validação de Fluxos**: Renata Dias Batista reportou progresso na criação de telas relacionadas ao Spark e informou que está em processo de revisão de código com Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira detalhou que a atualização dos débitos via LAP está em etapa de validação (stage validation), aguardando a subida da branch para tratar o reenvio de notificações e upload de documentos ([00:06:06](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.ba6orx3dkxsy)). Adicionalmente, foi mencionado um ajuste no fluxo de cartão de crédito que requer uma análise técnica delicada, incluindo a colaboração da equipe de cartão para avaliar o template. Sobre o ajuste de fluxo de aditivo, Natan Rodrigues De Oliveira pontuou que o item permanece em "To Do", aguardando uma definição sobre como trafegar as referências dos contratos para associação dentro da Cédula de Crédito Bancário (CCB) mãe ([00:07:18](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.vvvgjqyp9t39)).
  - **Definição de Identificadores para Aditivos**: Renato Filippelli trouxe a necessidade de identificar parâmetros, como o "Loan ID" ou "Contract ID", para realizar operações em contratos associados à CCB mãe ([00:08:25](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.6mosphz4q96h)). Após discussão técnica, Natan Rodrigues De Oliveira e Renato Filippelli acordaram que a utilização do "Loan ID" é o melhor caminho para evitar a necessidade de alterações do lado da equipe de BSP Contracts, e Renato Filippelli se comprometeu a confirmar com Marcelo se essa informação está disponível para o uso pretendido ([00:09:56](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.n1pwykxg0mm8)).
  - **Responsabilidades sobre Cálculos e Pricing**: Renato Filippelli levantou questionamentos sobre a responsabilidade do cálculo do valor de desembolso em processos de reestruturação que transitam via LAP ([00:10:53](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.k9kdruq3i620)). Natan Rodrigues De Oliveira esclareceu que a equipe de BSP Contracts não realiza cálculos, limitando-se a registrar os dados e repassar as informações conforme solicitado pelo cliente, sendo que o cálculo de valores deve ser definido pelo sistema de Pricing ([00:12:13](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.h17ugevnxxx2)) ([00:14:33](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.flh2pouidkxz)). Henrique Luiz Sousa complementou que o cálculo de viabilidade e propostas deve ocorrer antes da etapa de Contracts, no momento da oferta, e que cenários envolvendo garantias mistas devem ser mapeados junto à área de Pricing ([00:15:44](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.2dy8rmnzczj7)).
  - **Análise de Cenários de Garantia e Produto**: Foi discutida a complexidade de operações que envolvem múltiplas garantias, como um contrato de consignado combinado com um de automotivo, o que implicaria na gestão de múltiplas CCB mães, visto que cada CCB é atrelada a uma garantia específica. Henrique Luiz Sousa reforçou que esses cenários de produtos mistos ainda não estão mapeados e requerem uma análise mais aprofundada envolvendo a equipe de Produto para definir as regras de negócio adequadas para tais casos hipotéticos ([00:18:29](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.5q4zpak08olm)).
  - **Validação de Erros de Integração e Encerramento**: A equipe discutiu brevemente erros ocasionais em integrações de cálculo e a influência das datas de ativação do contrato no processo de onboarding no sistema Loan ([00:20:16](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.wico1prefjmv)). Natan Rodrigues De Oliveira explicou que, quando ocorrem erros, a equipe envia a data de ativação correta do contrato, mesmo que a correção seja realizada posteriormente via script, garantindo a integridade da data. Sem mais pontos a tratar, os participantes encerraram a reunião ([00:21:13](https://docs.google.com/document/d/1nsTVitUu3-tkIl4imt6DxzsxlB0y5i4vv6rPgnV9gzk/edit?ouid=108913238464406425154#heading=h.z8olotwx5o66)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ub_7VNSJ83iRaNGuwV34DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Ana  
**Natan Rodrigues De Oliveira:** Ei, bom,  
**Renata Dias Batista:** Oi,  
**Natan Rodrigues De Oliveira:** certinho.  
**Henrique Luiz Sousa:** Bom  
**Natan Rodrigues De Oliveira:** Bom  
**Henrique Luiz Sousa:** dia.  
**Renata Dias Batista:** Bom  
**Natan Rodrigues De Oliveira:** dia,  
**Renata Dias Batista:** dia.  
**Henrique Luiz Sousa:** E aí, gente, vocês estão bem?  
**Natan Rodrigues De Oliveira:** certinho. M.  
**Renata Dias Batista:** Eu tô só com problema assim que a garota tá bem no colo. Desde que ele ficou doente não tomou banho, sabe? Eu acho que hoje hoje vai ter que tomar um banho, que meu narizinho tá reclamando aqui já, mas fora isso, fora essa tudo bem, tudo joia.  
**Henrique Luiz Sousa:** Ele tá tá tá melhor.  
**Renata Dias Batista:** Tá, agora tá bem  
**Henrique Luiz Sousa:** Hum,  
**Renata Dias Batista:** melhor.  
**Henrique Luiz Sousa:** que bom. É um banhinho não tem como, não tem como fugir, né?  
**Renata Dias Batista:** Ah, deve deve tá dando uns dois meses quase. Ah, nunca que ele ficou tanto tempo sem tomar banho. Deve ser deve ser a mais feliz da vida dele.  
**Henrique Luiz Sousa:** Ele não gosta.  
**Renata Dias Batista:** Não, então eu não entendo porque tomou banho desde quando chegou aqui,  
   
 

### 00:01:46

   
**Henrique Luiz Sousa:** Eh,  
**Renata Dias Batista:** toda semana e ainda não não aprendeu a gostar.  
**Henrique Luiz Sousa:** Aham. Aqui em casa a gente tem uma, a gente tem dois cachorrinhos, né? A, a Nala, que é a Poodle, ela é a mais velhinha, mas toda vez você fala: "Vamos tomar banho, ela começa a fazer festa". Só que a a minha esposa, o que que acontece, né? A minha esposa associou o banho comer um petisco, um petisquinho, né? Então ela sabe já que depois do banho ela ela vai ganhar lá o esse petisco, né? Então a gente compra aqueles eh um sachezinho de petisco da pedigri ou de alguma outra marca. Às vezes ela ela dá alguma carne também, alguma coisa diferente da ração. E aí fala fala do banho, vira aquela festa. A, e é engraçado que depois que sai do banho, ela fica correndo pela casa o tempo inteiro e pulando assim do do meu lado até ou do lado da minha esposa até que ela ganhe o o petisco dela. Aí depois que ganha ela fica tranquila.  
**Renata Dias Batista:** É, não, o cacaroto ganha também, mas não não vale para ele não vai dar tempo não.  
   
 

### 00:02:52

   
**Henrique Luiz Sousa:** Não  
**Renata Dias Batista:** Não vale, não vale não. Ele acha que é é mais caro,  
**Henrique Luiz Sousa:** liga.  
**Renata Dias Batista:** né? O banho deveria criar mais coisas, mas aí tudo que ele não gosta de fazer a gente faz, né? Quem sei lá, quem toma banho ganha petisca. Aí ele ele associa, pede, depois fica com aquela cara pedindo, mas gostar do banho de jeito mesmo.  
**Renato Filippelli:** Olá,  
**Henrique Luiz Sousa:** De jeito nenhum. E aí, Renato? Bom  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** dia.  
**Renato Filippelli:** M.  
**Henrique Luiz Sousa:** Vou girar um acho que ninguém mais confirmou que viria. Vamos iniciar  
**Renato Filippelli:** Sì.  
**Henrique Luiz Sousa:** dele.  
**Natan Rodrigues De Oliveira:** Pode ser. Ô re, você compartilhei hoje?  
**Renata Dias Batista:** Uhum.  
**Henrique Luiz Sousa:** Acho que eu puxo aqui.  
**Renata Dias Batista:** Tá até tá até aberto aqui  
**Henrique Luiz Sousa:** É. Ah, beleza.  
**Renata Dias Batista:** já. Eh, a gente tem duas aqui, uma em code review no Pequenas Evoluções, eh, enviar o cancelamento de contrato via LAP ao esperar a assinatura.  
   
 

### 00:04:57

   
**Natan Rodrigues De Oliveira:** Esse cara você pode colocar Dani, por favor. Ele subiu ontem, se eu não tô  
**Renata Dias Batista:** Beleza?  
**Natan Rodrigues De Oliveira:** enganado.  
**Renata Dias Batista:** E em TU tenho criar o guia de uso imigração eh para o novo git de contrato. Esse você tinha feito um guia já não tinha? Ou era outro guia?  
**Natan Rodrigues De Oliveira:** Eh, não, acho que era outra coisa. Esse daí eu ainda não fiz ainda não.  
**Renata Dias Batista:** Uhum.  
**Natan Rodrigues De Oliveira:** Eh,  
**Renata Dias Batista:** Tá.  
**Natan Rodrigues De Oliveira:** muito porque a gente ainda tá dependendo da das telas de assinatura, aí quando tiver tudo pronto,  
**Renata Dias Batista:** É,  
**Natan Rodrigues De Oliveira:** a gente faz tudo junto.  
**Renata Dias Batista:** é isso que eu ia perguntar, porque me parece bem associativo assim,  
**Natan Rodrigues De Oliveira:** É, pode  
**Renata Dias Batista:** tá? Eh, aqui na parte de implementar o frame da Click, eh, eu e o Natal,  
**Natan Rodrigues De Oliveira:** crer.  
**Renata Dias Batista:** a gente conseguiu finalizar tudo ontem, eh, tá em stage. Eh, foi testado, né, os hooks, tudo chegou certinho. Eu tô só movendo aqui para uma branch para poder deixar ela mais limpa, porque a outra tá bem eh tava bem confusa, com bastante eh comite ali eh desnecessário, não desnecessário, né, mas que dava para ter sido evitado.  
   
 

### 00:06:06

   
**Renata Dias Batista:** É, e aí tem algumas mensagens lá no PR que eu já abri, aí eu tô só rever para poder corrigir, mas essa aqui também já já hoje para já vai pra don para não ter mais nada para para fazer com essa aqui. Eh, criação das telas, eu comecei a mexer com a questão da do spark, então eu tô analisando aqui alguns projetos, algumas coisas que eu já tinha anotado, tudo mais. Continuo nessa validação aqui com contracts e outros segmentos tem eh code review com Nathan, ajuste de atualização do débito da LAAP, tem stage validation.  
**Natan Rodrigues De Oliveira:** Esse Ah, tá. Esse cara tá com PR aberto. Eh, quem arrastou o card deve ter sido a gente, mas eu ainda tô só validando uma última coisinha e aí eu mando o link lá para vocês, tá? Aí já é a atualização dos débitos lá que o Renato tinha comentado da gente poder falar que foi pago, tá? O que tá em stage validation? Tô só esperando a sua branch subir lá no contracts para eu já tratar tudo. Eh, desde a reenvio de notificação e o upload dos documentos também, tá?  
**Renata Dias Batista:** Essa é do cont,  
   
 

### 00:07:18

   
**Natan Rodrigues De Oliveira:** O isso no cont doing.  
**Renata Dias Batista:** né?  
**Natan Rodrigues De Oliveira:** Eh, eu deixei aqui já rodando o agente, já fiz algumas coisinhas.  
**Renata Dias Batista:** Угуm.  
**Natan Rodrigues De Oliveira:** Eu só preciso avaliar um pouquinho mais porque altera ali algumas coisas de cartão de crédito. Aí eu preciso entender se eu consigo colocar tudo onde eu quero colocar, tá? É um pouco mais delicado. Vou pedir ajuda do pessoal de cartão para testar também, para avaliar como é que foi, como é que ficou o template depois das minhas mudanças, tá? Eh, só para comentar o que tá em Tudu, eh, apesar de eu ainda não ter pegado, tem um ajuste de fluxo aditivo que eu tô só esperando as nossas reuniões aí pra gente chegar num comum acordo de como vamos trafegar ali o as referências dos contratos pra gente poder aqui encontro, fazer a associação e criar dentro da CCB mãe, tá? Então ele fica com essa pendência aí.  
**Renato Filippelli:** Desse ponto aquela trad que a gente tá falando, não é, Anat?  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** Bom, queria comentar a pós dele disso, se possível.  
**Renata Dias Batista:** Eh, tem aqui a questões da das visualização e o cancelamento dos contratos eh no  
   
 

### 00:08:25

   
**Natan Rodrigues De Oliveira:** Beleza.  
**Renata Dias Batista:** backoffice. Tinha uma aqui em validation com Michael, onde já deve ter passado, né?  
**Natan Rodrigues De Oliveira:** É, acho que sim. Eh, só falta a gente só revisar ali, repassar pela solução, como ele não tá aqui, né? eh repassar pela solução depois que a gente fechar os nossos épicos ali.  
**Renata Dias Batista:** Então, é isso.  
**Renato Filippelli:** Boa. Não sei se eu for a fila ou não, mas eu queria troquei uma ideia com com Oreg hoje, ele trouxe algumas preocupações pra gente, mas vamos começar pelo mais fácil, entendeu? Eu esse do aditivo, basicamente a gente precisa fazer uma operação em cima de um de um contrato que nesse caso ele tá associado eh ele tá no fluxo ali de CCB mãe, né? Eh, a operação que a gente vai executar, a gente não poderia eh o que que a gente precisa saber, o a identificação do do low andan group, do número do contrato, o que que seria interessante pra gente ter e conseguir fazer isso do lado de BSP.  
**Natan Rodrigues De Oliveira:** O o que seria interessante sem alterações? Ô, acho que o contract ID ou lapid, tá?  
**Renato Filippelli:** O contro ID é o quê?  
   
 

### 00:09:56

   
**Renato Filippelli:** O a N,  
**Natan Rodrigues De Oliveira:** Mas perdão,  
**Renato Filippelli:** a CS e essas coisas.  
**Natan Rodrigues De Oliveira:** pode repetir?  
**Renato Filippelli:** É o CCN contro  
**Natan Rodrigues De Oliveira:** Não, o o cont é de SCTC,  
**Renato Filippelli:** ID.  
**Natan Rodrigues De Oliveira:** o CTC LAAP. Aí a gente não precisaria alterar aqui nada do nosso lado, mas caso a gente precise alterar, por exemplo, ao criar o contrato lá em Loan, a gente pode salvar o Luan ID aqui dentro de casa também, tá?  
**Renato Filippelli:** O Luan Ed é o LOA ifin,  
**Natan Rodrigues De Oliveira:** Talvez seja uma opção,  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** loa. Isso.  
**Renato Filippelli:** Aí com ele é que assim a operação precisa sair nascer com uma associação de um contrato lá em eles têm essa informação,  
**Natan Rodrigues De Oliveira:** Pois é.  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** Pois é.  
**Renato Filippelli:** Então eu acho que de fato o melhor caminho seria o o Luan Ed  
**Natan Rodrigues De Oliveira:** Boa.  
**Renato Filippelli:** mesmo,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** tá? Eu vou conversar com o Marcelo se isso eles conseguem.  
**Natan Rodrigues De Oliveira:** Fe  
**Renato Filippelli:** Beleza?  
   
 

### 00:10:53

   
**Renato Filippelli:** Eh, aí falando de das operações ali de reestruturação, eh, como a gente tá trafegando todas as informações através da Lap, eu queria só garantir que alguns us cases a gente tá tá levando em consideração como como a gente vai calcular o valor do desembolso, porque o o num processo que a gente tá desenhando de só mandar low application ali tem é um saco de dados, né? Eh, eu entendo que fica a cargo de BSP Contracts fazer a eh não sei se realizar algum cálculo, fazer algum cálculo em cima das informações que estão ali ou se precisa consultar o saldo ativo, saldo atual, sabe?  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** Tá fazendo sentido a minha  
**Natan Rodrigues De Oliveira:** Eh, sim,  
**Renato Filippelli:** provocação?  
**Natan Rodrigues De Oliveira:** sim. Então, esse esse ponto,  
**Henrique Luiz Sousa:** Eu ia só perguntar,  
**Natan Rodrigues De Oliveira:** Henrique, você ia  
**Henrique Luiz Sousa:** o cálculo já desses valores não é não acontece antes na proposta e vem para  
**Natan Rodrigues De Oliveira:** comentar,  
**Henrique Luiz Sousa:** nós e depois quando vai fazer o desembolso tem um outro eh quando quando vai passar por lo tem um outro cálculo que valida.  
**Natan Rodrigues De Oliveira:** é isso, é isso que eu ia comentar. Eh, a gente não faz cálculo exatamente, né? A gente pega o o que o cliente pediu como net velho, né?  
   
 

### 00:12:13

   
**Natan Rodrigues De Oliveira:** o que que tem que ser desembolsado. A gente registra os débitos ali que tem ah e também coloca o finance amount de acordo com pring. Aí quem faz esse cálculo de fato, o que que vai ser desembolsado eh eh considerando os débitos e tudo mais, é o banquinho. A gente só repassa as  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** informações.  
**Henrique Luiz Sousa:** rapidão. Eh, quando é aditivo, passa por onboarding em lowan também ou não?  
**Natan Rodrigues De Oliveira:** Eh, como a gente não faz o onboard de de auto equity, né, outro superfície,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** eu não sei te responder.  
**Henrique Luiz Sousa:** Tá, mas o perfil ouro a gente faz é aí a gente,  
**Natan Rodrigues De Oliveira:** Perfil outro a gente faz porque é só é só forte  
**Henrique Luiz Sousa:** aí eles estão entregando agora tipo o top de do perfil ouro,  
**Natan Rodrigues De Oliveira:** l.  
**Henrique Luiz Sousa:** né, na na esteira nova. Nesse caso, nós teríamos que fazer o onboarding do aditivo também ou ainda é uma coisa que a gente tem que  
**Natan Rodrigues De Oliveira:** Eu eu entendo que é um contrato,  
**Henrique Luiz Sousa:** descobrir?  
**Natan Rodrigues De Oliveira:** então eu entendo que sim, tá?  
   
 

### 00:13:15

   
**Natan Rodrigues De Oliveira:** Mas seria bom confirmar.  
**Renato Filippelli:** É assim, a gente tá passando por, pelo que eu entendi, por BSP contract.  
**Henrique Luiz Sousa:** Boa.  
**Renato Filippelli:** Abu não vai fazer nada, né?  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** Só vai a camada de entre BSP e Lowan lá é BSP ComT. Então a gente tá passando a LAP e através da LAP operação cont precisa identificar toda a regra de negócio para se integrar com o banquinho  
**Henrique Luiz Sousa:** É, não, a minha dúvida é em BSP contract mesmo,  
**Renato Filippelli:** ali.  
**Henrique Luiz Sousa:** porque quando o contrato de force Loan chega, a gente faz um onboarding no banquinho, faz onboarding lá em Loan, né? Então, a minha dúvida é se o aditivo também precisa desse fluxo. Mas  
**Renato Filippelli:** É, essa parte de pricing eu preciso confirmar com o  
**Henrique Luiz Sousa:** beleza.  
**Renato Filippelli:** Marcelo. Mas pensando se a gente tem uma operação com n contratos, um de eh um de consignado, outro de de alto e a gente vai fazer uma reestruturação com débito em conta. A gente tem que prever esse use case também, sabe? Eh, você entende que Pricing deveria de fato informar se o valor é ele que deveria ter essa informação de que vai ser depositado  
   
 

### 00:14:33

   
**Natan Rodrigues De Oliveira:** Eu  
**Renato Filippelli:** pro cliente.  
**Natan Rodrigues De Oliveira:** entendo que sim, porque contracts a gente não calcula nada, nada, nada, nada. A a nossa única responsabilidade é realmente pegar os dados e apresentar, né? Seja pro banquinho, seja paraa LAN, seja pro cliente via contrato.  
**Renato Filippelli:** É isso no formato quando quando tava aberto,  
**Natan Rodrigues De Oliveira:** A gente não pode calcular nada.  
**Renato Filippelli:** né, as informações ali. Agora, como a gente passa low application, acaba acaba, eu entendo que acaba tendo o user cases dentro de BP contract para pegar esses esses user cases, entendeu?  
**Henrique Luiz Sousa:** cara.  
**Renato Filippelli:** Porque a BU não vai conseguir informar,  
**Henrique Luiz Sousa:** Eh,  
**Renato Filippelli:** né? A Low Application é só é só um dado bruto ali.  
**Henrique Luiz Sousa:** mas contracts entra no final da do processo,  
**Renato Filippelli:** Antes com campos aí abertos.  
**Henrique Luiz Sousa:** cara. Quando o cliente já aceitou, já tá já tá tudo definido. Como que a gente vai fazer algum cálculo se o cliente já recebeu a proposta antes, entendeu? a, o cálculos e e valores e parcelas e se ele tem, se ele pode ou não, tem que acontecer antes, tem que acontecer no momento da oferta.  
   
 

### 00:15:44

   
**Henrique Luiz Sousa:** Não faz sentido tá dentro de contracts isso, porque a gente é acionado na hora que ele já aceitou, né?  
**Renato Filippelli:** Tem um plano de parcelas ali. Em teoria tem o valor que o cliente vai receber em conta. Hum. Não sei se isso tem pricing para falar a verdade.  
**Natan Rodrigues De Oliveira:** Isso.  
**Henrique Luiz Sousa:** É, aí nesse caso que você comentou que vai envolver consignado junto com o auto também,  
**Renato Filippelli:** E  
**Henrique Luiz Sousa:** eh, a gente já tem algum caso de uso pensando nisso que aí eu acho que realmente vai ter que ser analisado em pricing e aí usando até a o o motorzinho deles lá de sugestão de preços, né?  
**Renato Filippelli:** é basicamente é uma dívida,  
**Henrique Luiz Sousa:** Mas tem que ser mapeado lá.  
**Renato Filippelli:** né? para pricing chega a ser uma dívida e a gente vai ter o detalhe da dívida novo subrecurso da low  
**Henrique Luiz Sousa:** É.  
**Renato Filippelli:** application. Teoria funciona bem,  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** é mais entender quem que tá com com essa responsabilidade, sabe? Ah,  
**Henrique Luiz Sousa:** É, acho que entraria lá na parte de oferta,  
**Renato Filippelli:** mas de fato o Pricing precisa,  
**Henrique Luiz Sousa:** né,  
   
 

### 00:16:50

   
**Renato Filippelli:** é,  
**Henrique Luiz Sousa:** cara?  
**Renato Filippelli:** Pricing precisa saber o que que Price Motores eles têm que avaliar ali, né, o que que o cliente tem,  
**Natan Rodrigues De Oliveira:** Mhm.  
**Renato Filippelli:** o que que ele vai operar e qual que é a saída.  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** É, eu vou precisar trocar uma ideia com o Marcelo eu não conversei com ele sobre isso, mas entendo que que seria price, vamos dizer assim, a gente tem dois contrat dois ã se for uma operação onde o cliente vai receber dinheiro em conta, tem um desembolso e ele tá com dois contratos ali para quitar na prática, a gente a gente exclui o contrato filho e cria um novo ou ele sempre vai ser filho, filho, filho. sabe dizer  
**Natan Rodrigues De Oliveira:** dentro de contracts ou você tá falando?  
**Renato Filippelli:** no no escopo de CCB mãe,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** se a gente faz um um não é aditivo, né, mas se a gente uma reestruturação onde o cliente vai pedir mais dinheiro para uma operação,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** a gente finaliza o CCB Figo e cria um novo contendo todo o plano ou a gente só adiciona?  
**Natan Rodrigues De Oliveira:** a gente adiciona e quando o contrato é quitado, a gente recebe um evento do banquinho falando que ele foi finalizado, que ele foi quitado e a gente atualiza isso em banco.  
   
 

### 00:18:29

   
**Natan Rodrigues De Oliveira:** Aí ele ele fica registrado lá, só que ele fica com status indicando que foi finalizado  
**Renato Filippelli:** Mas pra operação que a gente fez a última, ele vai compor todo o valor.  
**Natan Rodrigues De Oliveira:** todo valor.  
**Henrique Luiz Sousa:** É, mas espera aí, eh, esse cenário de ter um consignado e um e um e um outro de alto,  
**Natan Rodrigues De Oliveira:** Era  
**Henrique Luiz Sousa:** por exemplo, são garantias diferentes, né? Então, não é a mesma CCB. Aí eu acho que tem que envolver produto para discutir melhor esses casos, cara, porque não tá mapeado e acho que não encaixa no na estrutura atual.  
**Natan Rodrigues De Oliveira:** uma coisa que eu ia perguntar também. A gente tá falando de duas garantias aí.  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** Eu acho que seriam duas CCB mães, pelo menos pro que tá agora,  
**Henrique Luiz Sousa:** exatamente.  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** Teria duas CCB mães. Aí tem que entender como que lida com isso. Eh, qual que vai ser a nova garantia? Vai ser o carro ou vai ser o consignado de novo? E aí vai tá relacionado com a CCB, né? Então,  
   
 

### 00:19:20

   
**Renato Filippelli:** A CCB mãe não é cross  
**Henrique Luiz Sousa:** eh,  
**Natan Rodrigues De Oliveira:** Não.  
**Henrique Luiz Sousa:** não,  
**Renato Filippelli:** produto.  
**Henrique Luiz Sousa:** a CCB mãe ela é atrelada a uma garantia.  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** Então, eh,  
**Renato Filippelli:** Perfeito. Esse cenário não existe,  
**Henrique Luiz Sousa:** se tiver garantia  
**Renato Filippelli:** tá? Eu eu tô fazendo hipoteticamente uns uns exercícios  
**Natan Rodrigues De Oliveira:** Что?  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** aqui,  
**Henrique Luiz Sousa:** Boa.  
**Renato Filippelli:** mas pensando é a médio e longo prazo, talvez a gente possa ter se use  
**Henrique Luiz Sousa:** Seja possível, tipo uma casa e um carro.  
**Renato Filippelli:** case.  
**Henrique Luiz Sousa:** Pode crer, mas eh aí vai precisar acho que de uma análise melhor aí, envolver envolver produto também para pensar,  
**Renato Filippelli:** Uhum.  
**Henrique Luiz Sousa:** né, no nessas  
**Renato Filippelli:** Fechou.  
**Henrique Luiz Sousa:** regras.  
**Renato Filippelli:** Acho que para mim ficou mais claro aqui. Eu vou conversar com o Marcelo para ver se a gente fecha esse ponto aí da informação inicial onde a gente encaixa na LAP e só garantir que o valor se vai ter desembolso ou não. Isso o Pricey já tá prevendo ali.  
   
 

### 00:20:16

   
**Renato Filippelli:** Eh, na verdade é assim, eh, hoje já tá mapeado pegar essas informações de pricing do L de BSP cont.  
**Natan Rodrigues De Oliveira:** Informações quais, ô,  
**Henrique Luiz Sousa:** 3  
**Natan Rodrigues De Oliveira:** ô,  
**Renato Filippelli:** de eh débito em conta,  
**Natan Rodrigues De Oliveira:** Renato,  
**Renato Filippelli:** de depósito em conta, desembolso,  
**Natan Rodrigues De Oliveira:** sim. A, eh, a gente pega o valor líquido, que foi o que o cliente pediu, aí banquinho que vai resolver isso, né? Eh, dado que o cliente quer isso, ele tem tantos débitos, a gente vai fazer essa soma subtração, no  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** caso.  
**Henrique Luiz Sousa:** o banquinho tem umas as validações e o cálculo de taxa dele é diferente do de price, inclusive, né?  
**Natan Rodrigues De Oliveira:** Cálculo de taxa. Não, não,  
**Henrique Luiz Sousa:** Ué,  
**Natan Rodrigues De Oliveira:** ele pega,  
**Henrique Luiz Sousa:** é hã.  
**Natan Rodrigues De Oliveira:** ele pega pring mesmo.  
**Henrique Luiz Sousa:** E por que que tem tem um diferente, então?  
**Natan Rodrigues De Oliveira:** Então, é, é pós originação que tem uma calculadora diferente.  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** E  
**Henrique Luiz Sousa:** tá, mas a gente desembolsa eh considerando que foi feito em  
   
 

### 00:21:13

   
**Natan Rodrigues De Oliveira:** aí?  
**Henrique Luiz Sousa:** pricing.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** Aí quando a gente vai fazer o hambardin Loan, Luan fala que tá errado o que a gente desembolsou porque ele valida diferente.  
**Natan Rodrigues De Oliveira:** Não, eh, eh, quando acontecem erros desse tipo, são erros mais nossos assim, é tipo aconteceu alguma coisa,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** né, ou a a gente não considerou algum valor,  
**Henrique Luiz Sousa:** é.  
**Natan Rodrigues De Oliveira:** coisa desse tipo.  
**Henrique Luiz Sousa:** Não, mas a não, beleza, depois a gente puxa outro fórum,  
**Natan Rodrigues De Oliveira:** Hum.  
**Henrique Luiz Sousa:** mas é a data que a gente faz onboard em Loan influencia no cálculo deles, por exemplo,  
**Natan Rodrigues De Oliveira:** Não,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** eh, porque a gente a gente passa a data que o contrato foi ativado, aí eles têm que considerar essa data.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Então, mesmo que acontece um erro e a gente faça amanhã via script,  
**Henrique Luiz Sousa:** Entendi.  
**Natan Rodrigues De Oliveira:** a gente manda a data de ontem, né, no caso de  
**Henrique Luiz Sousa:** Uhum. Entendi. Entendi.  
**Natan Rodrigues De Oliveira:** hoje.  
**Henrique Luiz Sousa:** Tá.  
**Renato Filippelli:** Fechou. Meus questionários acabaram por hora.  
**Henrique Luiz Sousa:** p\*\*\*\*.  
**Natan Rodrigues De Oliveira:** Beleza, fechou então.  
**Renata Dias Batista:** Fechou.  
**Renato Filippelli:** Fechou.  
**Henrique Luiz Sousa:** Fechou, galera.  
**Natan Rodrigues De Oliveira:** Valeu,  
**Henrique Luiz Sousa:** Bom almoço para todos.  
**Renato Filippelli:** Valeu,  
**Natan Rodrigues De Oliveira:** gente. Vamos já.  
**Henrique Luiz Sousa:** Valeu,  
**Natan Rodrigues De Oliveira:** Yeah.  
   
 

### A transcrição foi encerrada após 00:22:28

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
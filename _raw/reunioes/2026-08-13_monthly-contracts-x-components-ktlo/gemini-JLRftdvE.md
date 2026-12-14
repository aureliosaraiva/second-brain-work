# **ð Observações**  

 ago. 13, 2026

## **\[Monthly\] Contracts x Components KTLO**

convidado [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Monthly\] Contracts x Components KTLO](https://calendar.google.com/calendar/event?eid=M2JxMTZibzRkaGVhc2JvZzM0bWJraXM5b2pfMjAyNjA4MDZUMTIzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?usp=drive_web&tab=t.lgukz63foe6o) 

  
  

### **Resumo**

Discussão sobre a migração para a versão 3 e a implementação da nova experiência de assinatura digital.  
  
**Arquitetura da integração V3**  
A migração para a versão 3 reestruturou o ciclo de vida dos envelopes e o fluxo de integração técnica. A equipe unificou webhooks para melhorar a rastreabilidade das informações.  
  
**Gestão de contratos centralizada**  
A nova arquitetura utiliza máquinas de estados para gerenciar contratos e roteamento centralizado por produtos. Foi decidido que a Cédula de Crédito Bancário centralizará as garantias das operações.  
  
**Nova experiência de assinatura**  
A interface de assinatura interna elimina o uso de e-mail e melhora a conversão ao manter o fluxo na plataforma. A estratégia de teste envolverá um lançamento gradual para validação.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Documentar Fluxo SGM: Adicionar o fluxograma apresentado sobre o SGM ao arquivo README do projeto.
  - \[Samuel Cezar Da Silva Chagas\] Analisar Controller: Investigar o controller de gerenciamento de assinaturas para entender se ainda passa pelo fluxo V1 e verificar a viabilidade de transição para o V3.
  - \[Renata Dias Batista\] Disponibilizar fluxograma: Finalizar o documento das telas e compartilhar assim que houver a definição final dos nomes.
  - \[Natan Rodrigues De Oliveira\] Habilitar experiência: Ativar o novo fluxo de assinatura para 10 por cento da base para testes e validação de erros.
  - \[A equipe\] Realizar teste AB: Executar a comparação de métricas na próxima semana para validar a eficácia da nova implementação de assinatura.

  
  

### **Detalhes**

  - **Estrutura dos Times e Objetivos**: A reunião iniciou com uma discussão sobre a divisão tática entre os times de Build e Run. Foi observado que essa separação é temporária, visando reduzir os custos de Keep The Lights On (KTLO) e permitir o avanço dos produtos, com a expectativa de retornar ao formato de squads integrados no futuro ([00:00:26](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.8ftqifpu48st)).
  - **Agenda da Reunião**: Foram definidos quatro tópicos principais para discussão: Click V3, componente de assinatura, contratos multiperfis e assinatura automática. As responsabilidades foram distribuídas entre os participantes para garantir a condução dos temas ([00:02:42](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.4c1iefta9dd0)).
  - **Ciclo de Vida do Envelope V3**: Renata detalhou a reestruturação da integração com a Click Sign, apresentando o novo ciclo de vida do envelope (Draft, Created, Wait Signature). Foi explicada a introdução de conceitos como \`envelope ID\` e \`provider key\` para melhorar a estruturação de documentos e assinantes, facilitando a consulta e o rastreamento das informações ([00:04:48](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.522zkt64x1f9)).
  - **Fluxo de Integração Técnica**: Foi apresentado o fluxo de seis etapas para a criação de envelopes na V3, que inclui a criação do envelope, vinculação de documentos, cadastro de assinantes, requisitos de assinatura, ativação e notificação. O processo utiliza uma fila no Signature Manager para garantir a execução sequencial ([00:10:59](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.otwkc4a1holv)).
  - **Gerenciamento de Erros e Deleção**: Foi discutida a implementação de uma lógica de verificação (guard logic) para o fluxo de deleção de envelopes. Essa correção visa evitar a duplicidade de informações no banco de dados e garantir que, em caso de falha durante o processo, os registros sejam removidos corretamente na Click Sign ([00:13:40](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.m7bbtlgaiyg0)).
  - **Status da Migração para V3**: Foi esclarecido que todos os fluxos que passam pelo PSB Contracts já estão utilizando a versão V3. Webhooks foram unificados para lidar com as informações tanto da V1 quanto da V3, e foi acordado que o diagrama de fluxo será adicionado ao arquivo README do Signature Manager para melhorar a documentação técnica ([00:19:22](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.zuwns8noj4y)) ([00:24:24](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.ju08aly2zucr)).
  - **Roteamento de Contratos**: Natan explicou a nova lógica de roteamento de contratos, centralizada no \`root contract use case\`. O sistema direciona o fluxo com base no tipo de produto (cartão de crédito, reestruturação, empréstimo inicial) para estruturas como CCB Mãe ou contrato standalone ([00:27:22](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.lx0bd8rvr8dy)).
  - **Máquina de Estados de Contrato**: Apresentou-se a nova arquitetura de gerenciamento de estados, onde cada etapa do contrato (ex: draft, proposed) é representada por uma classe específica. Isso permite uma gestão mais resiliente e clara do ciclo de vida do contrato, independentemente da esteira ([00:33:02](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.gs5glwdvr0p2)).
  - **Orquestração de Eventos e Pagamentos**: Foi discutida a mudança na responsabilidade de solicitação de pagamento. Agora, o orquestrador delega essa tarefa para a Business Unit (BU) após a assinatura do contrato, reduzindo a complexidade de regras dentro do componente de contratos ([00:36:46](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.b0zliknv2pkd)).
  - **Conceito de CCB Mãe**: Definiu-se que a CCB Mãe atua como um "guarda-chuva" para garantias. Isso possibilita que diversas operações de crédito, como financiamentos, refinanciamentos ou cartões, sejam vinculadas a uma única linha de crédito, formalizando a garantia de forma centralizada ([00:30:52](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.fwzne4h62o1s)) ([00:44:37](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.ush1iumvkgo6)).
  - **Esclarecimentos sobre a Tela de Revisão**: Ficou esclarecido que a tela de revisão de contrato tem como função principal apresentar um resumo das condições para o cliente, sem permitir edições, visto que as condições do contrato são fixas nesse estágio ([00:42:40](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.tgx4vvufxkwb)).
  - **Implementação de Assinatura Automática**: Maicon apresentou a funcionalidade de assinatura automática, utilizada em casos específicos, como no fluxo de cartões de crédito. A configuração é feita por meio da API da Click Sign, associando uma representante legal (Júlia) para assinar automaticamente documentos sem necessidade de intervenção manual do cliente ([00:45:39](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.ou8h9bpk5xu)) ([00:49:21](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.35x0tsc6hwy3)).
  - **Configuração de Autenticação**: Foi detalhado que o tipo de autenticação "auto signature" requer um mapeamento de dados (nome, e-mail, data de nascimento) na Click Sign para validar e processar a assinatura automaticamente, mantendo o fluxo contínuo ([00:51:17](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.rps9qlealy4q)).
  - **Experiência de Assinatura em Tela**: Renata e Natan explicaram o fluxo da nova experiência de assinatura em tela. O orquestrador gerencia os passos do cliente e o frontend utiliza um mecanismo de polling para aguardar a disponibilidade da \`provider key\` antes de exibir a tela de assinatura para o usuário final ([00:54:34](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.w1dadmhi5iv7)) ([00:57:34](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.omzs57e8r6eo)).
  - **Nova Interface de Assinatura e Integração**: Renata Dias Batista descreve a atualização no fluxo de assinatura, eliminando a necessidade de envio de e-mail ou SMS para que a pessoa assine o documento, permitindo que o processo ocorra diretamente na tela. Gabriel Da Costa Alves Junior questiona se a tela de assinatura pertence à Acreditas ou se integra com serviços externos, e Renata Dias Batista esclarece que se trata de um iframe da Click Sign embutido na interface da Acreditas. A equipe explica que, embora existam limitações para personalizar o modelo da tela, é possível adaptar o layout para manter a identidade visual da Acreditas ([00:59:00](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.bor0g97rbvh)).
  - **Demonstração da Experiência do Cliente**: Natan Rodrigues De Oliveira demonstra o funcionamento da nova interface de assinatura para o grupo, confirmando que o fluxo de integração já está sendo incorporado ao sistema. O objetivo principal da mudança é manter a pessoa dentro do ambiente da plataforma, evitando que o fluxo seja interrompido para verificação externa, o que agiliza o processo de originar e concluir o contrato ([01:00:24](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.8kcdezw73hdg)).
  - **Expectativas de Conversão e Estratégia de Testes**: Gabriel Da Costa Alves Junior ressalta que a redução de atrito ao evitar que o cliente precise sair da plataforma para consultar e-mails ou receber links é um ponto positivo para a experiência do usuário. Renata Dias Batista e Natan Rodrigues De Oliveira discutem que a nova jornada deve aumentar as taxas de conversão ao aproveitar o impulso da pessoa durante o processo. Natan Rodrigues De Oliveira informa que a estratégia de implementação prevê uma liberação inicial para 10% da base, possivelmente entre hoje ou amanhã, para verificar a existência de erros, seguida por um teste AB na semana seguinte para validar as hipóteses de conversão ([01:01:25](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.l29yi6jthw9p)).
  - **Implementação Técnica de CTC e LAP**: Natan Rodrigues De Oliveira detalha a mudança técnica nos endpoints, que passarão a utilizar o CTC (Plataforma de ID de Contratos) em vez de tratar as operações exclusivamente pelo LAP (ID da Proposta). A equipe explica que o LAP continua sendo utilizado para propostas, mas não é suficiente para casos onde uma mesma proposta gera múltiplos contratos, como quando o cliente solicita alterações nas condições originais. A adoção do CTC permite gerenciar o cancelamento e a criação de novos contratos mantendo o mesmo LAP, o que exige a atualização de colunas específicas no banco de dados para os novos endpoints ([01:02:33](https://docs.google.com/document/d/18SNGOpHHENdFGap_Aj2MRZJejt6eaASBBc8JLRftdvE/edit?ouid=108913238464406425154#heading=h.k11034smd1b8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ji8HHQ57cYuST2mpSVMKDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 13, 2026

## **\[Monthly\] Contracts x Components KTLO - Transcrição**

### **00:00:26**

  

**Natan Rodrigues De Oliveira:** E aí?

**Gabriel Da Costa Alves Junior:** E bom dia,

**Natan Rodrigues De Oliveira:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia,

**Gabriel Da Costa Alves Junior:** pessoal.

**Natan Rodrigues De Oliveira:** bom dia. Tão bem,

**Gabriel Da Costa Alves Junior:** É incorrido como serve.

**Natan Rodrigues De Oliveira:** G?

**Gabriel Da Costa Alves Junior:** Mas tudo

**Natan Rodrigues De Oliveira:** Tadinho,

**Gabriel Da Costa Alves Junior:** certo.

**Samuel Cezar Da Silva Chagas:** Bom dia, pessoal.

**Natan Rodrigues De Oliveira:** bom dia.

**Gabriel Da Costa Alves Junior:** Você tá você tá bem

**Samuel Cezar Da Silva Chagas:** Pô,

**Natan Rodrigues De Oliveira:** Bom,

**Samuel Cezar Da Silva Chagas:** tô com a gripe ferrada,

**Gabriel Da Costa Alves Junior:** mesmo?

**Samuel Cezar Da Silva Chagas:** mas tô melhor do que ontem, viu? Ontem tava, nossa, ontem tava osso. Fiquei até com febre ontem.

**Natan Rodrigues De Oliveira:** nossa, melhores, mano.

**Samuel Cezar Da Silva Chagas:** Não deu febre, graças a Deus.

**Natan Rodrigues De Oliveira:** Ô, eu vi pelos aceites dessa agenda que é só a gente, né? Tipo, não vai ter Henrique, não vai ter PM.

**Gabriel Da Costa Alves Junior:** Seria bom se eu tivesse, Mas não faz vários dias já que essa agenda tá sendo remarcada e tudo.

  
  

### **00:01:36**

  

**Gabriel Da Costa Alves Junior:** Tá meio complicado o tempo para eles.

**Natan Rodrigues De Oliveira:** É, pode crer. Já era para ter conseguido umas duas semanas atrás, né?

**Gabriel Da Costa Alves Junior:** Uhum.

**Natan Rodrigues De Oliveira:** Coisa assim.

**Gabriel Da Costa Alves Junior:** Mas num resumo, a gente tem tem feito agendas parecidas com os outros times também, mas era basicamente pra gente tá contextualizado sobre que tá acontecendo agora,

**Renata Dias Batista:** Não.

**Gabriel Da Costa Alves Junior:** o que vai ser passível de suporte daqui paraa frente e que tem de novidade, né?

**Natan Rodrigues De Oliveira:** Ô, eu tenho eu tenho conversado com Henrique recentemente e aí me parece que

**Maicon Barbosa Fiuza:** Pronto.

**Natan Rodrigues De Oliveira:** essa que essa divisão entre build só tática mesmo para esse ano,

**Gabriel Da Costa Alves Junior:** Угуm.

**Natan Rodrigues De Oliveira:** né? Ano passado estavam falando que a gente tava com muito custo de KTLO, tal, que os times não conseguiam avançar os produtos. Aí esse ano foi um movimento tático, né? A gente vai separar aqui só para resolver o programa mais em causa raiz e aí acho que ano que vem a gente volta para para squads que tocam tanto build quanto running em conjunto, né?

**Gabriel Da Costa Alves Junior:** Perfeito. É temporário.

  
  

### **00:02:42**

  

**Gabriel Da Costa Alves Junior:** A ideia é essa.

**Natan Rodrigues De Oliveira:** É assim,

**Gabriel Da Costa Alves Junior:** Eh,

**Natan Rodrigues De Oliveira:** assim espero.

**Gabriel Da Costa Alves Junior:** eh.

**Natan Rodrigues De Oliveira:** Confesso que eu que eu que eu curto, cara, tocar o build run junto, tá? Mas realmente lá em BSP, Maicon e Renata lembro assim, era era uma coisa bizarra, cara.

**Samuel Cezar Da Silva Chagas:** M.

**Natan Rodrigues De Oliveira:** Era muito.

**Maicon Barbosa Fiuza:** M. M.

**Natan Rodrigues De Oliveira:** Muito muito chamado.

**Samuel Cezar Da Silva Chagas:** É esse horário mesmo.

**Natan Rodrigues De Oliveira:** Bora.

**Samuel Cezar Da Silva Chagas:** O Henrique tinha comentado comigo isso mesmo.

**Natan Rodrigues De Oliveira:** Sim. Que bom, que bom. Confesso que eu prefiro. Ô, ô, gente, eu tenho eh o eu tenho, não, perdão, o Henrique mandou ali alguns pontos pra gente discutir. Acho que a gente não lembrou de mais nenhum, que são quatro, né? Eu vou até colar aqui no no Meet. E aí, eh, a gente podia pegar a pessoa que mais ficou à frente. Então, a gente tem click V3, pera aí.

  
  

### **00:03:38**

  

**Natan Rodrigues De Oliveira:** A gente tem Click V3, componente de assinatura, contracts multiperfis e assinatura automática. A minha sugestão é, Renata, pega click V3 e componente assinatura que mais ficou à frente, Maicon com assinatura automática que também ficou à frente. Aí eu posso pegar o multiperfis, pode ser?

**Gabriel Da Costa Alves Junior:** Так.

**Maicon Barbosa Fiuza:** Fechado.

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** Угу.

**Renata Dias Batista:** Pode ser, pode ser até a ordem mesmo, né? Que aí eu eu abro aqui,

**Natan Rodrigues De Oliveira:** pode ser, pode ser.

**Renata Dias Batista:** lembro o outro depois e e que faço que senão.

**Maicon Barbosa Fiuza:** Вот.

**Natan Rodrigues De Oliveira:** Boa, boa.

**Renata Dias Batista:** Enfim, deixa eu compartilhar. Hum. Deixa eu pera aí que eu tenho outra coisa para abrir aqui que já tava tudo separado, tipo, pra semana passada. Aí como nãoou semana passada, foi que ficam para trás. O tempo que a gente tem dividido para quatro, dá quantos minutos aí para cada um? Quem sabe fazer conta aí, por

**Maicon Barbosa Fiuza:** 25 f 20,

**Renata Dias Batista:** favor?

**Samuel Cezar Da Silva Chagas:** Acho que dá uns pouco menos de 15,

  
  

### **00:04:48**

  

**Maicon Barbosa Fiuza:** né? Ah.

**Samuel Cezar Da Silva Chagas:** eu acho. Так.

**Gabriel Da Costa Alves Junior:** uns 10 minutos para mais.

**Renata Dias Batista:** Sim. Eh, então vou aqui, qualquer coisa vocês podem me parar, me perguntar e etc. Eu não sei se é desse arquivo. Esse mesmo. Cinco. Tinha um uma documentação que tinha, não tem? Que ela fala certinho o que que alterou, que que tinha antes, que que tinha agora. Perdi. Acho que é aqui mesmo. Vamos começar por aqui. Eh, a gente tem aqui Eh, agora vocês estão vendo a tela direitinho?

**Maicon Barbosa Fiuza:** Estamos sem R.

**Renata Dias Batista:** Ã, então aqui, ó, a gente tem esse ciclo de vida aqui, eh, do envelope. Então, aqui, basicamente, o signature manager, ele faz essa conversa ali com a Click Sign BS. Eh, então a gente cria aqui ele como draft, né? Um envelope. Eh, a gente vai chamar aqui, isso aqui não importa muito. Depois ele vem aqui para created, eh, e depois ele vai para weit signature.

  
  

### **00:06:43**

  

**Renata Dias Batista:** Que que ele faz em cada lugar aqui? em draft ele só existe eh quando ele tá em create ele já existe lá na click e esperando na documentação já tá completo lá na click. Então a gente tem esse aqui como síncrono e o resto eh vai ser assíncrono de alteração de de tabela, depois né, e de dados no geral. Eh, documents, a gente tem essa chave eh nova aqui que é o provider key, que é o o documento lá na Click Sign e o envelope ID que a gente criou nessa tabela nova. Então, antes a gente tinha o envelope, eh, o conceito de envelope, mas era só um conceito mesmo ali para poder começar a pensar nessa nova estrutura da Clicksteign. Então ele ainda não era estruturado e funcionava certinho. Então a gente colocou aqui envelope ID dentro de documents pra gente poder eh encontrar, né? E aí antes o que era o principal lá dentro da Clexign era essa tabela aqui de documents eh que eles eram soltos lá, né? Agora a gente já tem eh o papel do envelope, então eh tudo que a gente vai procurar e tudo mais tá relacionado ao envelope. Eh e aí o signess também a gente mudou aqui eh o provider key, eh, que, né, vem lá da Click.

  
  

### **00:08:09**

  

**Renata Dias Batista:** E antes a gente tinha esse electronic signature key outra chave que era, acho que era a sign aqui, que juntos eles formavam URL. a gente não tem mais esse campo, né? A gente agora já tem um uma eh inteira lá que já vem da da Click. Eh, e aqui o os o a questão do dos envelopes mesmo. Então, a gente tem o plataforma ID, que a gente usa ali como principal, a preferência ID, e o ID mesmo, que é o que a gente vai usar lá na nas outras eh tabelas.

**Samuel Cezar Da Silva Chagas:** O plataforma ID que vocês usam aí nesse nessa estrutura de envelopes é o lapid ou não?

**Renata Dias Batista:** É láp.

**Samuel Cezar Da Silva Chagas:** Ja.

**Renata Dias Batista:** A láp fica como

**Samuel Cezar Da Silva Chagas:** Так.

**Renata Dias Batista:** como o dois. Então aqui tá mostrando ela eh as as migrations que a gente fez, né, para poder alterar ali. E aí no final, então ficou a gente tem um envelope com com esses campos, eh tem o documents com esses aqui, o signness. E a gente eh introduziu uma um conceito novo, uma tabela nova, que é o Signer Document requirements. Então a gente tem os qualifications eh requirements e os authentications.

  
  

### **00:09:34**

  

**Renata Dias Batista:** Então authentications vai falar como que a pessoa ali vai autenticar para poder fazer essas as as assinaturas. E o qualification é justamente ali qual o documento quem vai assinar. Vai ser uma uma ligaçãozinha ali.

**Gabriel Da Costa Alves Junior:** Então, Signers vincula com envelope e esse requirements tá dizendo para qual

**Renata Dias Batista:** Eh,

**Gabriel Da Costa Alves Junior:** documento cada sigu assinar em qual papel.

**Renata Dias Batista:** isso, o papel. Exatamente.

**Gabriel Da Costa Alves Junior:** Proszę.

**Renata Dias Batista:** Eh, pra gente, eu costumo procurar eh, a referência que eu tenho, eh, eu vou lá na tabela de contracts, por exemplo, pego o external ID, que é a LAP, e aí venho aqui na na tabela aqui do SGM e procuro o reference ID, que é também a LAAP, e aí eu já tenho essas informações para poder conseguir seguir aqui. Então, essa é o gancho que eu faço ali entre PSP Contracts e o SGM e as tabelas, né, do SGM. Aí aqui tem um fluxograma que mostra aqui o caminho todo que ele vai seguir. Então a gente eh faz lá primeiro um recebe aqui no no SGM, a gente recebe um postops eh nesse controller aqui. A gente vai chamar aqui o create eh draft envelop application.

  
  

### **00:10:59**

  

**Renata Dias Batista:** Então, tudo lá que é V3, a gente tem esses nomezinhos de V3 pra gente poder conseguir tirar depois. A maioria tá entre na na pasta mesmo V3, então tem applications V3, banderies V3, tudo eh separado. A gente vai criar ele como draft aqui no nosso no nosso banco. E aí a gente começa a fazer o o a parte assíncrona. Então, a gente vai criar, né, já tem a fila eh signature manager de P3. Então ele vai eh avisar aqui, vai começar o pouco o leite envelope e aí a gente vai ter ter os passos lá nos eh no datad também a gente usa esses esse esses passos aqui pra gente poder ver o que que rodou ou não. Então eu tenho uma tagzinha lá de passo um de três, um de s de se tudo mais para poder ver. Eh, então a gente tem aqui o create envelop, né, application. Então ele vai do draft para pro created quando esse aqui termina. E aí é sempre eh um após o outro. Quando esse aqui termina, a gente vem pro passo dois, que vai ser criar o documento lá no envelope. Eh, no passo três, a gente vai fazer o criar o Sagner no envelope.

  
  

### **00:12:18**

  

**Renata Dias Batista:** E no passo quatro, a gente vai adicionar esse esse signer lá no no envelope. E aqui esse criar é é diferente aqui, mas é só questão de de dados e e completar mesmo. aqui ele vai sem o provider aqui e a gente vai esperando ele poder colocar depois. E aí tem o passo cinco, que vai ser eh adicionar os requirements. Eh, então aqui a gente vai fazer um um loop ali dentro para poder eh colocar as informações. A gente chama, vai cadastrando isso lá na CCKSign e salvando aqui. E o passo seis, que vai ser o ativar o envelope. Então, depois de tudo isso, a gente pode ter um envelope completo já, mas ainda não tá ativado. Então, a gente vai aqui pro final e aí sim a gente vai mudar do created pro o signator. Então a gente já vai est pronto para para receber a assinatura. E aí lá eu coloquei também os passos sete que não tão aqui, que são as notificações. Então, eh lá tem a data no log, né? Tem a data certinha ali de que o o signatário foi foi notificado e tudo mais pra gente poder ter essa controle, né? que muitas vezes a gente recebe ali, ah, o cliente não não recebeu, mas assim, já foi notificado, então a gente pode conferir ali ou notificar de novo que tem essa rota separada.

  
  

### **00:13:40**

  

**Renata Dias Batista:** Eh, a rota separada também tem a do do delite, né, para poder eh excluir. Então, ele que que ele vai fazer? Ele vai passar por todos os envelopes. Eh, primeiro vai, né, inativar ali os o, perdão, os documentos. Vai inativar os documentos todos. E depois, por último, ele vai marcar o envelope como deletado ali também pra gente eh ter esse controle do que foi. Mas lá na Click o envelope ele continua eh existindo de

**Gabriel Da Costa Alves Junior:** dúvida rapidinha.

**Renata Dias Batista:** fluxo. Sim, pode

**Gabriel Da Costa Alves Junior:** esse esse do passo 1/6 ali que ele

**Renata Dias Batista:** ir.

**Gabriel Da Costa Alves Junior:** tem a que ele identifica a necessidade de de deletar os envelopers lá no no click que ele faz isso, é na base do SGM.

**Renata Dias Batista:** você tá falando essa parte aqui quando da falha, tá? Essa parte aqui eh são os guardes que a gente tem.

**Gabriel Da Costa Alves Junior:** É.

**Renata Dias Batista:** Eh, então quando se falhar aqui nesse primeiro, a gente vai fazer o delete lá na Click. A gente pode deletar desde que ele não esteja, tem dois estados lá, que é o create e o run.

  
  

### **00:14:57**

  

**Renata Dias Batista:** C'est não estiver running, que é esse último aqui, né, pronto para assinar, a gente pode deletar o envelope. Então, a gente tem os guardes que se eu tentei aqui ou salvar no banco, não deu certo, alguma, alguma coisa deu errada, a gente acaba excluindo lá de novo pra gente não ter várias informações que eh o que acabou acontecendo ali outro dia, né? E aí ele tem esse passo aqui para para todos eles. Então eu criei um documento, ele deu falha, a gente vai eh deletar tudo e começar de novo. Eh, a gente faz uma verificação também para poder ver se já existe o envelope, se já existe o documento e tudo mais, para tentar não duplicar ali também as informações. Eh, e aí da, né, da de uma tarefa ali que a gente teve que teve vários eh era vários requirements, eh, esse guardia aqui não tava funcionando. Então a gente foi para tentar de novo, mas não fez o delite lá. Então a gente acabou inserindo outro. Eh, a busca que a gente estava fazendo, a gente estava fazendo pelo provider key e aqui ainda não tinha carregado o provider key. Então a gente olhou lá, eh, já existe, aí existia, mas a gente interpretou como não, não existe, a gente acabou inserindo de novo sem fazer esse retry de de apagar.

  
  

### **00:16:07**

  

**Renata Dias Batista:** Então foi por isso que foi dando uma duplicação lá. Espero que agora não aconteça mais. A gente já corrigiu, os outros, né, já tinham. E esse era o que tava faltando, o eh ter essa informação lá para não

**Gabriel Da Costa Alves Junior:** Perfeito. Eh,

**Renata Dias Batista:** aplicar.

**Gabriel Da Costa Alves Junior:** por que eu pergunto? Eu atendi alguns chamados que haviam duplicação de assinaturas no CCKS e possivelmente então porque o guard delete require não tava implementado ainda.

**Renata Dias Batista:** Isso. E aí tava dando alguma falha ali ou de tempo de resposta ou da gente salvar no nosso banco e tava

**Gabriel Da Costa Alves Junior:** Так.

**Renata Dias Batista:** fazendo retrive várias vezes ali para cada cliente. E aí a gente eh se a gente olhar lá no log, a gente nem vê eh essa essa parte várias vezes, porque ele vai ali por parte dos panos só de retentativa, então ele nem acaba eh surgindo no log. Então, a gente olha o log, ele vai aqui ter passado aqui certinho por esses passos. Eh, sei lá, se três documentos passa aqui três vezes no no passo dois, se não me engano, três, cria documentos.

  
  

### **00:17:09**

  

**Renata Dias Batista:** Então ele vai criar lá três documentos, quatro documentos certinhos, mas não aparece que ele teve esse retry no log, mas aqui por dentro, por baixo planos, tem

**Gabriel Da Costa Alves Junior:** Perfeito. E esse retry, ele dá o retry no passo que falhou. Então, se se criou o criou o envelope, mas falhou no documento,

**Renata Dias Batista:** isso?

**Gabriel Da Costa Alves Junior:** quando o SKS for fazer ret, ele vai só no documento, tá bom?

**Renata Dias Batista:** Hum. Mais alguma questão aqui? Ficou claro? Tem alguma coisa que vocês queriam ver de novo?

**Gabriel Da Costa Alves Junior:** Tá claro?

**Natan Rodrigues De Oliveira:** O,

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** tem um ponto, perdão, gente, tem um ponto que eu queria só levantar eh para falar aqui pro pessoal sobre a questão do dos status, tá? Antes a gente tinha status bem complicados ali no envelope. A gente não sabia exatamente em qual estado estava o envelope, em qual em qual estado estavam os documentos lá na ClickSign. E aí com essa com esse ajuste aí a gente com esse ajuste não, perdão, com essa implementação agora a gente tem status um pouco mais claros, né? Se a Renata, se você puder levantar um pouquinho, a gente tem o draft to create e depois o create to ait.

  
  

### **00:18:21**

  

**Natan Rodrigues De Oliveira:** Então a gente, se tiver no draft, a gente sabe que não tá lá na click sign. Se tiver no creator, a gente a gente sabe que o cliente não recebeu esse envelope paraa assinatura e por aí vai, tá? Acho que é um ponto importante de se colocar, porque a gente pode bater ali no banco e já saber em qual estado tá em qual que é a situação daquele envelope. Eh, as chaves, a Renata falou bastante do provider key aí, só para reiterar que esse provider key agora ele ele meio que serve como a ponte

**Gabriel Da Costa Alves Junior:** Всё.

**Natan Rodrigues De Oliveira:** entre a gente e a Click, como o próprio nome sugere também, né? Então, por exemplo, se vocês precisarem usar algum end point para fazer alguma comunicação com a Clicks ou até mesmo se o pessoal da Clicksine ali, o Giba, o Liba, perdão, o Liba e outras pessoas pedirem alguma chave, é essa chave que a gente tem que usar, tá? E aí todas as tabelas têm exatamente essa essa nomenclatura de provider key. Então, a gente tem o provider key do envelope, do documento e do signers, tá? Para ficar um pouco mais fácil. E esse provider aqui também tem um ponto importante ali pra gente que a gente vai falar logo em seguida sobre a

  
  

### **00:19:22**

  

**Gabriel Da Costa Alves Junior:** Так.

**Natan Rodrigues De Oliveira:** assinatura em tela. Eh, e essa é a chave que a gente usa para ali no retorno do get signatures do contracts pra gente exibir uma jornada de usuário, tá? Então essa chave realmente é uma é uma chave bem importante ali pra gente, beleza?

**Samuel Cezar Da Silva Chagas:** Beleza. Eh, tem uma dúvida até um pouco voltando nos passos atrás ali, umas dúvidas mais básicas. Eh, a primeira é todos os fluxos já tão passando pelo V3 ou vocês estão ativando para alguns e deixando outros de fora. E o V1 e V3 eles vão conviver até certo ponto. Já tem alguma estimativa, não sei, de ficar só o V3 ou tem algo em mente para matar o fluxo V1 ou não tem? Queria saber mais dessas dúvidas mais conceituais assim mesmo.

**Renata Dias Batista:** Eh, a gente tem algumas todas todos os fluxos que passam por PSB Contracts já tá passando aqui na V3. Eh, e aí só um um um uma um detalhe aqui que eu não falei foi a questão que depois que enviou a gente vai ter os web hooks que eles vão receber ali o as informações de como que tá o andamento lá na ClickSign.

  
  

### **00:20:46**

  

**Renata Dias Batista:** Eh, e aí, então, hoje a gente tem, todo mundo passa ali por esse, a gente já unificou os web hooks, então a gente tem só um web hook que recebe tanto os dados, as, né, os os as informações Co? ali do da V1 e da V3, mas a gente encontrou algumas algumas aplicações que passam por fora de de SP Comprxs e acaba a gente não tendo, ainda a gente tá trabalhando nisso, a gente não tem uma previsão certinha para poder dividir os dois, mas tudo que a gente tem, né, de novo aqui, a gente já tá passando pela D3.

**Gabriel Da Costa Alves Junior:** Mas tá passando, então já os fluxos já migraram para V3 e não tão passando mais na V1.

**Renata Dias Batista:** Isso. Já estão todos passando pela D3.

**Maicon Barbosa Fiuza:** Se eu não me engano, eu acho que o time de lowan, eles utilizam o SGM também. Aí o fluxo de lowa structuring, ele ainda tá passando na V1.

**Samuel Cezar Da Silva Chagas:** É, minha dúvida é porque a gente tem muitos end points ali no management de controller, exemplo, de create signature, que eu acho que quando a gente iritava ele, ele passava Acho que ainda continua passando por todo o fluxo V1 de criar uma assinatura, não sei como tá hoje.

  
  

### **00:22:01**

  

**Samuel Cezar Da Silva Chagas:** E aí eu tenho medo da gente continuar usando esses end points do management ali e só carretar algum problema, sabe, por eles passarem pela V1 e enquanto todo o resto do fluxo já tá na V3. Não sei se eles tem que entrar lá para dar uma olhada como é que tá, se eles já estão passando pelo fluxo V3 também ou não. Eu não, eu não, não olhei para falar a verdade. Eu lembro que passavam tudo pelo V1, né?

**Gabriel Da Costa Alves Junior:** Eh, no caso, cabe as APIs escolherem qual fluxo vai usar. No caso, BSP Cont, ele tem URLs diferentes no SGM para poder startar um fluxo ou

**Renata Dias Batista:** Hoje a gente tem uma Future Flag,

**Gabriel Da Costa Alves Junior:** outro.

**Renata Dias Batista:** então a gente já tá com ela eh com tru para pro PSP passar, pros outros é ainda não. Ecoflexo que não, como que as outras estão passando por fora, eu não, eh, provavelmente só não fizeram mesmo a chamada, não atualizaram, né? Eh, aqui no projeto a gente tem, eu tentei criar, mas não foi muito esse esse eh envelope P3, a gente também tem esse prestes.

  
  

### **00:23:22**

  

**Renata Dias Batista:** Então aqui a gente consegue fazer aquelas chamadas. Eh, quanto deu deu aquele problema ali de duplicação, eu incluí mais alguns aqui. Então, assim, a gente já tem algumas coisas aqui preparadas. Então, se esses que vocês usam, né, normalmente não estiverem aqui, eh, a gente pode acrescentar e passar a chamar aqui para por essa rota. E aí, a diferença da da rota, hum, não me lembro exatamente qual que é. Esse aqui tem o o a validação do do Jason lá, né? A versão do Jason, acho que tem. Não tem, natan.

**Natan Rodrigues De Oliveira:** É isso daí tá ali. M. e headers V3, né?

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Aí tenho que passar o V3. Mas aí esse esse esses points que a Renata comentou não são eh de management, né? Eles são do próprio envelopes. Então acho que é barra envelopes, né? Barra envelopes envelope idra signers.

**Renata Dias Batista:** Isso acho que muda aqui em cima que a gente tava usando para poder ir direto aqui, ó. Enfim, tá por aqui,

  
  

### **00:24:24**

  

**Natan Rodrigues De Oliveira:** Linha, linha 33 ali não é 31,

**Renata Dias Batista:** mas é lá em

**Natan Rodrigues De Oliveira:** perdão.

**Renata Dias Batista:** cima. É, tá a mesma coisa do outro para envelopes. Então, a gente tem aqui eh pensado nisso mesmo, né, pra gente fazer as coisas, né, meio que manualmente para refazer e tudo mais. Eh, o delete e o notification a gente já tem aqui normal como eh, né, como vespa cont chamando aqui eh se precisar e tem a rota também para poder enviar via postman tudo mais para poder resolver coisas pontuais mesmo.

**Samuel Cezar Da Silva Chagas:** Beleza. Vamos saber desse controller aí. Depois eu dar uma olhada nela.

**Gabriel Da Costa Alves Junior:** О. Yeah.

**Natan Rodrigues De Oliveira:** Ah, ô re, só para finalizar, eh, seria muito bom se você colocasse a aquele aquele diagrama que você mostrou lá no lá no RIDM do SGM.

**Renata Dias Batista:** Uhum.

**Natan Rodrigues De Oliveira:** Seria massa demais.

**Renata Dias Batista:** Sim. Vou vou acrescentar lá.

**Natan Rodrigues De Oliveira:** Boa.

**Renata Dias Batista:** por aqui. Acho que é isso.

**Natan Rodrigues De Oliveira:** Tem a assinatura em tela. Você vai falar também?

  
  

### **00:25:46**

  

**Renata Dias Batista:** Acho que posso falar depois que aí eu vou abrindo minhas minhas outras coisas aqui.

**Natan Rodrigues De Oliveira:** Beleza. Posso falar então do multi multiperfis? Eh, gente, eu acho que a gente já comentou um pouquinho dos multiperfis ali que a gente tá rodando agora, né? A gente usa os states. Eh, eu acho que disso vocês já manjam um pouco, né, do eh draft state, como é que a gente entra aqui, como que auto principalmente entra aqui em contracts já sabem, né? Ou vocês querem que eu dou?

**Samuel Cezar Da Silva Chagas:** Mais ou menos. Se puder dar mais uma pincelada,

**Natan Rodrigues De Oliveira:** Tá beleza.

**Samuel Cezar Da Silva Chagas:** acho que é bom.

**Natan Rodrigues De Oliveira:** Deixa eu ver se eu tenho aqui um desenho fácil,

**Gabriel Da Costa Alves Junior:** Всё. Yeah.

**Natan Rodrigues De Oliveira:** senão vou pro código ali mostrar por cima rapidinho. Pera aí. Pô, acho que não, hein. Beleza, eu vou pro código aqui rapidinho. Tô vendo minha tela?

**Maicon Barbosa Fiuza:** Então, sim.

  
  

### **00:27:22**

  

**Samuel Cezar Da Silva Chagas:** Sim. M.

**Natan Rodrigues De Oliveira:** Deixa eu abrir. Não é esse, não é o contracts, né? Tá beleza, gente. Eh, a gente tem uma classe principal aqui, contract, esse cara aqui. Agora falando de eh novo fluxo de contracts, né? No fluxo do consignado, eu já tinha apresentado para vocês esse cara aqui, ó. Bem no comecinho quando a gente veio, lá no começo do ano até, né, quando a gente fez essa divisão de squads, tal, eu falei aqui do consignado, mais ou menos, como é que funciona. É um fluxo muito específico de consignado, tá? Muito, muito específico de consignado. Agora,

**Gabriel Da Costa Alves Junior:** Ка.

**Natan Rodrigues De Oliveira:** todos os outros contratos, eh, alto, seja antigo no esteira, eh auto fim, home, consignado no Q4 também, eles vão mudar para essa nova rota. Eles eles entram por end points diferentes ali, né? Alguns entram pelo V1, outros entram pelo V2, outros estão entrando pelo novo end point V2 que a gente tem um V2, um V2 do V2, mas todo mundo cai aqui nesse nesse us case principal, beleza?

  
  

### **00:28:29**

  

**Natan Rodrigues De Oliveira:** Nesse us case principal, a gente consegue fazer um roteamento, esse cara aqui, a gente consegue fazer um roteamento para onde a gente vai criar um determinado contrato. A gente tem aqui um uma coisa muito específica de cartões, depois futuramente isso aqui vai ser aglomerado nos outros também, mas aí a gente tem eh principalmente aqui essa essa esse condicional de elegibilidade para V2. O que que é esse V2? A V2 ela vai ser especificamente do de CCB mãe, tá? Então no código isso aqui for V2 é CCB mãe. A gente inclusive tem um log aqui, né, para deixar muito claro qual que é o fluxo que tá seguindo. Então se entrar aqui na V2 a gente roteia paraa CCB mãe, que é a nova estrutura de contrato. Se não, a gente roteia pro V1, que é o contrato estenda longe, tá? Mas esses esses dois passos eles vão pro mesmo eh paraa mesma máquina de estados lá, eh gerenciamento de estados que a gente implementou aqui dentro de casa. Tudo bem? Só para falar um pouco desse condicional, caso vocês se deparem com isso, hoje a gente olha para três caras, para três condições.

  
  

### **00:29:42**

  

**Natan Rodrigues De Oliveira:** Se é cartão de crédito, cartão de crédito, independentemente eh independentemente da esteira do produto ou de feature flags lá no Flagmith, cartão de crédito, a premissa dele é CCB mãe, tá? Então, se vocês virem um contrato que tem a feature de cartão de crédito, com certeza ele é CCB mãe. Eh, o mesmo vale para restructory. Então, se entrar aqui um top, se entrar alguma alguma operação de reestruturação, não sei se o pessoal tá fazendo aditivo, eh, refim, reestruturação, essas coisas, mas a premissa de reestruturação também é CCB mãe. E aí para os contratos first la principalmente que não tem cartão. E bom, se é first low, não é reestruturação, né? Então, pros contratos first low que não tem cartão, a gente tá com uma flag lá no flag smith para poder habilitar por producte. Então, a gente até vê o product, então a gente pode habilitar para auto equity, auto refin, payrollow, home, coisas desse tipo. Tudo bem? É assim que a gente decide hoje. E aí a flag vocês podem acompanhar lá no flag smith, eu posso passar depois qual que é.

  
  

### **00:30:52**

  

**Natan Rodrigues De Oliveira:** Vocês podem ver por aqui também, tá? Beleza, eu vou seguir aqui pelo fluxo de CCB mãe, mas o o fluxo de estenda dona ele é bem direto ao ponto, tá? Ele é basicamente a mesma coisa, só que não tem o passo do CCB mãe. A CCB mãe aqui para para contracts pro produto tem um significado maior, né? Mas para contracts é apenas uma formalização da garantia. Antes a gente colocava garantia no contrato, aí a gente tá usando essa abstração para subir a garantia para uma linha de crédito, né? Então, abaixo dessa garantia, o o cliente pode fazer várias operações ali com essa garantia. Pode pegar um fhl, pode pegar um refinanciamento, pode fazer uma reestruturação, pode pegar um aditivo, pode pegar um cartão e por aí vai. Tudo bem? Então, a gente tem aqui execute first law. Eh, a gente cria mãe, vai ser basicamente, é, não, basicamente não, vai ser um, vai ser um, vai ser uma classe própria dela ali, mas ela vai ter um número também eh ligado ao produto. Aqui tá a R porque tá muito específico, né?

  
  

### **00:31:56**

  

**Natan Rodrigues De Oliveira:** Mas depois a gente vai mudar isso aqui para de acordo com que o com que tá entrando, tá? Então, a gente cria CCB Mã, a gente cria o contrato, a partir daqui é um first loan padrão, é um contrato standalone padrão. Tudo bem? Eh, novamente aquilo que eu disse, a CCB mãe, ela é apenas o guarda-chuva da garantia, tá? Aqui para contracts isso, sim. Beleza. E aí, a partir daqui a gente já começa a entrar no novo fluxo de estados, de gerenciamento de estados. Então, a gente tem um contract event, alguma coisa que são os eventos do contrato. Nesse caso aqui eu tô publicando um contrato do tipo um evento do tipo created, tá? E aí a gente é direcionado pro draft station. Pera aí. Vamos pro strat, não? Vamos pro strategy aqui. Beleza? Aí a gente tem esses states, pessoal, cuja a classe mãe, a classe base, né, a classe abstrata é esse cara aqui, em que ele vai fazer todas as operações para aquele determinado estado, tá?

  
  

### **00:33:02**

  

**Natan Rodrigues De Oliveira:** Então vai ter o process, que é a função principal ali, tá? Que vai fazer todo o processamento, depois eu mostro para vocês. E tem aqui a parte final do rend failure, de algumas outras coisas que a gente tem aqui, eventos cáfica e também eventos da Lap. Beleza? Aí a gente, cada estado vai implementar justamente esse cara. Deixa eu ir pro draft, que é o principal, só para vocês terem uma noção. Eh, a partir desse draft aqui, a gente monta o estado inicial do contrato, seja ele CCB mãe, né, com CCB mãe ou um contrato standalone, tá? Eh, eu não sei se eu vou ter um um gráfico melhor. Se eu atualizei aqui o readm rapidinho. É, dei atualizada, mas tá bem grande a nossa state machine, né? Então, cada status do contrato é representado por um estado que eu que eu mostrei ali, né, desse base contract state. Então, se a gente volta lá, a gente tem um draft state que eu acabei de apresentar para vocês. Ele vem pro proposed, depois tem a signature sign e por aí vai.

  
  

### **00:34:12**

  

**Natan Rodrigues De Oliveira:** Tudo bem? Então a gente separou mais ou menos dessa forma aqui dentro de contracts. Esse é o novo fluxo que a gente fala, novo fluxo de contracts, que aí a gente depende muito da LAP, a gente depende muito ali de algumas integrações com CAFCA também para avisar qual que é o estado do contrato e por aí vai. Beleza? Eu acho que isso aqui assim isso aqui já tá um tempo, né? A gente já tá funcionando assim desde fevereiro ali com autoecut esteira atual barra antiga. Tudo bem? Isso aqui vocês podem ver no ver pelo próprio código também tem documentação aqui já feita. Mas eu acho que o o ponto principal que eu queria mostrar aqui no código é aquele route lá, tá? Root, perdão, aquele root contract us case, que é o ponto de entrada para todos os contratos. É ali que a gente decide se vai para CCB Mã, se vai para contrato standalone e por aí vai. Agora eu quero finalizar com isso aqui. Eh, falando de outros perfis que estão entrando aqui em um contrato, eu e a Renata, a gente tá implementando agora eh uma uma alteração ali no orquestrador, justamente pra gente poder habilitar eh todo esse novo fluxo que inclusive eu mostrei aqui para vocês, né?

  
  

### **00:35:34**

  

**Natan Rodrigues De Oliveira:** Então, a gente teve algumas mudanças ali na LP. Esse esse evento aqui, Renata, ele mudou, né? Esse esse contraction boarding é do antigo. Aí tem um novo evento, né? Você lembra de cabeça qual que é?

**Renata Dias Batista:** Eh, cont um board automátic, eu acho.

**Natan Rodrigues De Oliveira:** Automática.

**Renata Dias Batista:** Eu tô tentando alterar esse desenho aí tem uns dias já, Enfim,

**Natan Rodrigues De Oliveira:** Não tá em paz. E aí, ô pessoal, eh, agora a gente tá 100% na Lap, a gente já tá um pouco mais adequado à nova arquitetura. Tudo bem? Esse dois aqui eu posso até excluir depois, porque ele foi meio que quebrado aqui no 2.1, 2.2. Então, a gente mantém o mesmo esquema ali, né, do onboard automatic, ele vai paraa BU aí auto equity lo low. você pode ver como BU, tá? Porque futuramente vai ter consignado autofim, home, por aí vai. Eh, depois que a BU cria o contrato, a gente vai ter eh a orquestração das telas. Isso pode existir ou não, principalmente essa primeira tela aqui de review, tá?

  
  

### **00:36:46**

  

**Natan Rodrigues De Oliveira:** De revisão. Para autoect, por exemplo, não vai não vai existir, mas para consignado vai. Esse aqui é um passo meio opcional, tá? A depender da BU. Depois a gente vai ter a assinatura em tela que a Renata vai se aprofundar um pouco mais ali paraa frente, tá? Então assim que a gente deu a revisão como concluída, como completa, a gente entra aqui no contractory request automatic paraa BU solicitar a assinatura de maneira automática. Então, não vai ser mais a gente que solicita assinatura, vai ser a BU passando ali todas as informações que a gente precisa agora, como template, as pessoas que vão assinar, quais são os canais que essas pessoas vão assinar e por aí vai. Tudo bem? Depois que a BU solicita assinatura diretamente para contracts via backend, ela dá o complete no evento dela. A gente vem aqui para baixo do orquestrador e aí a gente vai ter a tela de a assinatura em tela especificamente, que é a nossa nova experiência que a gente tá criando. A Renata vai se aprofundar mais nela, tudo bem? Depois que o cliente passou pela assinatura em tela ali com sucesso, a gente manda um outro evento ali também.

  
  

### **00:37:54**

  

**Natan Rodrigues De Oliveira:** a gente gerencia ali, na verdade, dois eventos para disponibilizar o issuance, né, que é o último passo de solicitação de pagamento. Então, anteriormente a gente que fazia solicitação de pagamento eh de maneira automática. Então, o cliente assinava, a gente recebia o CAFCA ali do SGM, a gente processava essa assinatura e depois já solicitava o pagamento. Agora não, a gente tem uma quebra, tá? uma quebra muito muito direta, que é justamente nesse issue daqui, né? Ó, o cliente assinou aqui pela máquina de estados, o cliente assinou, a BU vai solicitar o pagamento. Então agora é a responsabilidade da BU solicitar pagamento e não mais a gente processar, saber qual contrato tem que pagar ou não. Com esse ISED aqui, como eu falei para vocês, cada estado aqui mais ou menos tem o seu state específico. Então, se a gente for pro issue de state, p\*\*\*\*, velho, nem aqui A gente vai pro issue state e aqui que a gente faz toda a comunicação com a scd. Agora a gente centralizou, tá? Até a assinatura do contrato concluída, a gente não tem comunicação com o banquinho.

  
  

### **00:39:09**

  

**Natan Rodrigues De Oliveira:** A partir da solicitação de pagamento que a gente conversa com o banquinho. Então a gente faz o refresh do dos débitos. Caso seja algum contrato que tenha débitos na Lap, a gente pega esses débitos para fazer alguma atualização. Por exemplo, Autoquity. Eh, os débitos só são atualizados na LAP depois que o cliente assina. Tem alguns casos muito específicos disso, né? Então, a gente faz o refresh, a gente faz o create application, a gente faz o sign enviando a CCB, a gente manda todos os outros documentos lá paraa Lap e depois a gente solicita o pagamento, tá? A gente tá fazendo tudo nesse issue de state aqui, que é justamente esse último passo que eu mostrei para vocês. Eh, esse cara aqui seria bom vocês terem acesso também. Partilhar.

**Gabriel Da Costa Alves Junior:** Maravilhoso, né? a ver grande parte dos das dificuldades e falhas e problemas que teve eram nesses

**Natan Rodrigues De Oliveira:** Так.

**Gabriel Da Costa Alves Junior:** espaços que eram de responsabilidade de contracts, mas realmente com vários produtos e fluxos passando ia ficar muito complexos se fosse pra gente tratar especificidade de cada fluxo. Agora a BU fazendo essas coisas vai simplificar muito, muito, muito.

  
  

### **00:40:25**

  

**Natan Rodrigues De Oliveira:** Exato, cara. Esse é o ponto. A gente a gente também quer se adequar nova esteira, né? Tipo, cada core component orquestrado,

**Gabriel Da Costa Alves Junior:** Faz

**Natan Rodrigues De Oliveira:** na verdade. Então a gente já tá se adequando à nova esteira e também eh tirando essa essa carga que tem aqui do nosso lado, sabe? De tanta regra, de tanta busca, de tanta coisa. Cara, a gente só quer pegar o que a BU mandou, processar o PDF, mandar pro cliente. E é isso, cara. Para ser simples e direto ao ponto.

**Gabriel Da Costa Alves Junior:** muito sentido.

**Natan Rodrigues De Oliveira:** Beleza, gente? Então, passei aqui mais ou menos o novo fluxo ali dos states que todo mundo vai começar a entrar por ali. Agora vocês têm um ponto de partida que é o root contract, né, o use case. Mostrei os est os estados do contrato. Cada estado é representado por uma classe, né, que tem ali o status state, tipo issue de draft. Eh, falei da separação ali de comunicação com a SCD, que é um dos pontos mais críticos que a gente tinha ali, né?

  
  

### **00:41:25**

  

**Natan Rodrigues De Oliveira:** Ah, o o cliente assinou, a gente não mandou assinatura, deu quebra no envio do no envio do documento de assinatura, tudo mais, essas coisas. Então, a gente ganha um pouco mais de resiliência e deixa com a responsabilidade da BU. E também passei pelos novos eh pelos novos eventos da Lap. Eu acho que é isso assim do meu lado, tá? Algum comentário, Renata, Maicon ou alguma pergunta? Samuel e Gabriel.

**Gabriel Da Costa Alves Junior:** rapidinho. Acho que não sei se é tanto do contexto agora,

**Natan Rodrigues De Oliveira:** Так.

**Gabriel Da Costa Alves Junior:** mas essa tela de essa etapa de revisão aí eh a resumo,

**Natan Rodrigues De Oliveira:** Ah,

**Gabriel Da Costa Alves Junior:** mas é uma revisão também algo.

**Natan Rodrigues De Oliveira:** eh

**Gabriel Da Costa Alves Junior:** Pode ser uma tela onde alguém pode ajustar alguma coisa que tiver errado.

**Natan Rodrigues De Oliveira:** ajustar,

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** cara. a gente permite vário, a gente tem uma props para essa tela em que cada bu vai eh ajustar o vai personalizar o texto para cada para cada esteira ali, né? Então, por exemplo, a gente pode receber um título diferente, um subtítulo, alguma, algumas linhas ali a gente pode também mudar, por exemplo,

  
  

### **00:42:40**

  

**Gabriel Da Costa Alves Junior:** อ

**Natan Rodrigues De Oliveira:** consignado tem uma linha para falar especificamente do débito da folha de pagamento. Isso não serve para autoecut. Então a gente colocou meio que uma props e cada bu meio que muda o texto que tem nessa tela, tá? Mas por exemplo, auto já não vai mais usar. Isso aqui vai ser de consignado, por

**Gabriel Da Costa Alves Junior:** Tá, mas no caso essa tela,

**Natan Rodrigues De Oliveira:** exemplo.

**Gabriel Da Costa Alves Junior:** a ideia dela é antes de prosseguir para uma assinatura, por exemplo, dá um resumo pro cliente do que da operação que tá sendo feita.

**Natan Rodrigues De Oliveira:** Isso

**Gabriel Da Costa Alves Junior:** Mas quando se fala em revisão, ele pode ajustar alguma

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** é verdade.

**Gabriel Da Costa Alves Junior:** coisa?

**Natan Rodrigues De Oliveira:** Eh, bom ponto. Esse esse ponto de revisão, ele ficou com a gente aqui porque a gente já tinha essa nomenclatura anteriormente, mas nessa tela de contracts a gente não permite revisão porque quando chega em

**Samuel Cezar Da Silva Chagas:** No.

**Natan Rodrigues De Oliveira:** contar mudar as condições do contrato, tá boa.

**Gabriel Da Costa Alves Junior:** Por isso que eu perguntei, tipo,

**Natan Rodrigues De Oliveira:** E aí é é um resumo,

  
  

### **00:43:36**

  

**Gabriel Da Costa Alves Junior:** então na verdade é um resumo mesmo,

**Renata Dias Batista:** É,

**Natan Rodrigues De Oliveira:** tá?

**Gabriel Da Costa Alves Junior:** tá

**Natan Rodrigues De Oliveira:** É eh isso aqui,

**Renata Dias Batista:** é isso que eu ia falar, que o nome mesmo era resumo.

**Gabriel Da Costa Alves Junior:** bom?

**Renata Dias Batista:** Então é só uma formação mesmo.

**Natan Rodrigues De Oliveira:** isso, isso aqui fica melhor. É, isso aqui fica melhor mesmo, porque realmente a gente não pode mudar. E aí, Autoequity vai ter uma tela de realmente revisão que aí o cliente vai poder fazer edição, tá? Mas isso é uma tela que não é nossa, não é de cont. Isso aí é uma tela do orquestrador, o pessoal que vai criar e gerenciar essa tela aí, tá?

**Gabriel Da Costa Alves Junior:** Eh, um outro ponto rapidinho, a a CCB mãe, no caso, faz agora entrou na minha cabeça o que é tudo isso, realmente a garantia ficar acima das operações, até porque agora com cartão mais de um negócio pode ser feito para mais uma garantia, né? Eh, eh, então essa essa a haveria uma é criada uma

**Natan Rodrigues De Oliveira:** Isso.

**Gabriel Da Costa Alves Junior:** CCB separada paraa garantia. Qual o artefato que a garantia gera no final?

  
  

### **00:44:37**

  

**Natan Rodrigues De Oliveira:** É uma é um documento, tá? a gente vai ter um documento que vai ser enviado pro cliente. Esse documento vai formalizar a abertura de linha de crédito. A gente aqui chama de CCB mãe, né, mas formalmente é uma linha de crédito. Aí a gente coloca a garantia nessa linha de crédito. Essa linha de crédito é uma linha de crédito. Você pode particionar e usar da forma com que você achar melhor, cartão de crédito, um first lowan, um refinanciamento, um aditivo e por aí vai.

**Samuel Cezar Da Silva Chagas:** E no banco é é gerado como se fosse um contrato mesmo,

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** Beleza?

**Samuel Cezar Da Silva Chagas:** né, com com o número. A CCB mãe, por exemplo, AR01 e CCB filha AR02 ali na sequência

**Natan Rodrigues De Oliveira:** 02. Perfeito.

**Samuel Cezar Da Silva Chagas:** atrelada a mãe ali.

**Natan Rodrigues De Oliveira:** Perfeito. Isso aí.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Natan Rodrigues De Oliveira:** Beleza, podemos seguir então. Bora lá, Michel assinatura automática. Não.

  
  

### **00:45:39**

  

**Maicon Barbosa Fiuza:** Boa, boa. Posso mandar aqui? Deixa eu compartilhar aqui. Eu pensei em mostrar em duas partes. Eu acho que primeiro o que é assinatura automática e depois como que a gente tá usando aqui na Creditas. O a parte do que é essa assinatura automática, né? É basicamente a gente conseguir cadastrar um signer que a gente consegue assinar automaticamente os documentos que vão para ele, né? Aí esse processo aqui na na Creditas tá no nome da Júlia Barroto, se não me engano, ela fica como representante legal, né? Aí eu criei um documento tempo lá atrás explicando o passo a passo desse cadastro, desse signer, né, desse documento de assinatura automática. Mas basicamente o que rola a gente cadastrou um termo, né? Então essa júria assinou, eu assinei aqui também. E esse termo ele só vence se a gente venha na Click Sign e alterar aqui o as configurações de API. Então, se eu trocar esse meio aqui, esse término vem seguir, né? Mas tirando isso, esse termo não vence.

  
  

### **00:47:00**

  

**Maicon Barbosa Fiuza:** Então a gente colocou ela como assinante legal, né? Então sempre que Deixa eu, deixa eu voltar atrás, né? Deixa eu ir no caso de uso. Hoje em dia, né? O time de cartões, ele quando a fatura não é paga do cartão, ele tem um fluxo que ele paga essa fatura, né? quita e gera um novo contrato. Só que esse novo contrato gerado, ele não precisa ser assinado pelo cliente. Então ele só tem essa assinatura de representante legal. Aí esse representante legal fica no nome da Júlia, né? Então se a gente for aqui nos documentos, deixa eu pegar o CPF. Achei aqui, a gente consegue buscar pro CPF. aqui, ó. Deixa eu ver. Aí a gente vê que o documento ele teve o processo de assentura automática. A gente documentos, se a gente for no histórico aqui, a gente viu aqui o ponto de autenticação. Então essa feit ela tá muito específica do fluxo de cartão.

  
  

### **00:48:13**

  

**Maicon Barbosa Fiuza:** Quando não é paga a fatura, eles quitam essa fatura e gera um novo contrato, né? Aí dá pra gente ver pelo metabase também. Se a gente pesquisar por tipo de produto, sempre vai ser fatua de cartão de crédito, né? A gente tem duas aqui. E também pela Clix a gente consegue pelo CPF dela ver os documentos. Então esse fluxo em si, ele tá atrelado a V3 da CCKSign. Só tem na V3 CCKSign. Se a gente desligar V3 CCKSign aí volta para assendura manual, né? que a gente coloca outro signer lá na para assinar. Então vai pro time de cartões. E se esse cara desse um problema assim, só seria se a gente alterar na click sign aquele campo lá de API que eu mostrei. Ou não sei, por exemplo, se a Júlia algum momento sair da empresa, a gente teria que abrir um chamado para para Greg para poder desativar a conta dela ou alterar aqui, né, o usuário de API. Alguém tem alguma dúvida, gente?

  
  

### **00:49:21**

  

**Maicon Barbosa Fiuza:** Eu acho que eu falei muito rápido.

**Gabriel Da Costa Alves Junior:** Não entendi muito bem. O, no caso, a sinaltura automática,

**Maicon Barbosa Fiuza:** Isso.

**Gabriel Da Costa Alves Junior:** ela é feita nesse, nesse exemplo do cartão aí, por exemplo,

**Maicon Barbosa Fiuza:** Uhum.

**Gabriel Da Costa Alves Junior:** eh, pessoal, ela ela atrasou a fatura,

**Maicon Barbosa Fiuza:** Isso,

**Gabriel Da Costa Alves Junior:** é feito um crédito para compensar isso e isso é assinado automático.

**Maicon Barbosa Fiuza:** isso aí eles quitam aquele antigo contrato, né, da fatura, eles geram um novo, mas aí esse novo já gerado com o o adivo, não, né, com as questões ali do preço a mais, né, que a pessoa não pagou. Aí essa nova assinatura não é mandado pro cliente assinar, né? Já no primeiro contrato que ele assinou, já tem uma cláusula lá falando que se ele não pagar, vai ser gerado outro contrato e essa assinatura não precisa ser feito por ele,

**Gabriel Da Costa Alves Junior:** อ

**Maicon Barbosa Fiuza:** né? Aí tem um representante legal aqui naquele dias, que é essa Júlia, só que ficaria meio que ela sempre ter que assinar, né?

  
  

### **00:50:23**

  

**Maicon Barbosa Fiuza:** Então ela sempre teria que olhar o e-mail dela quando rolasse esse processo para assinar. Aí a gente cadastrou ela como signer automático, né? Clicner, né? Então, todos os documentos que vierem no nome dela com o tipo de assinatura signer, né, que a gente deixou lá, vai ser assinado automaticamente. Pera que sa

**Gabriel Da Costa Alves Junior:** Essa Júlia, ela é uma pessoa da Creditas.

**Maicon Barbosa Fiuza:** isso.

**Gabriel Da Costa Alves Junior:** Alô.

**Maicon Barbosa Fiuza:** Ela acho que é vice-presidente, né?

**Gabriel Da Costa Alves Junior:** e foi autorizado. E o cliente autoriza, não sei se isso ficou escrito,

**Maicon Barbosa Fiuza:** Так.

**Gabriel Da Costa Alves Junior:** mas o cliente autoriza que quando ele fala que não precisa de uma assinatura, tá, tá implícito que ele tá dando poder para alguém assinar por ele, que no caso é a Júlio.

**Maicon Barbosa Fiuza:** Isso aí. Acho que no primeiro documento que ele assina já de cartão, né? Vem lá, tem uma cláusula lá falando se ele não pagar,

**Samuel Cezar Da Silva Chagas:** Ja.

**Maicon Barbosa Fiuza:** vai ser gerado um novo e vai ter não vai ser necessário a assinatura

  
  

### **00:51:17**

  

**Gabriel Da Costa Alves Junior:** Tá. E quando chega e quando o clique sign pede para essa Júlia assinar,

**Maicon Barbosa Fiuza:** dele.

**Gabriel Da Costa Alves Junior:** a Júlia assina de pro cliente dá a impressão que é automático porque a Júlia assina de verdade lá no e-mail dela ou não. O cli também assina

**Maicon Barbosa Fiuza:** Essa só a clicar e já deixa,

**Gabriel Da Costa Alves Junior:** automático,

**Maicon Barbosa Fiuza:** deixa eu mostrar aqui. Ela já assina sozinho.

**Gabriel Da Costa Alves Junior:** tá?

**Maicon Barbosa Fiuza:** Então esse usuário é porque tem um, deixa eu pegar aqui que fica melhor. Deixa eu ver, tem um depar aqui que eu cadastrei,

**Gabriel Da Costa Alves Junior:** Угу.

**Maicon Barbosa Fiuza:** né? Então sempre que manda o mesmo nome, o mesmo e-mail, o documento e a data de nascimento. E o tipo de autenticação, acho que a Renata chegou até comentar, né, que agora a gente coloca o tipo de autenticação do signer, né, para ele assinar. Aí tem um tipo de autenticação que é esse auto signature. Então sempre que vier um signer com auto signature, a Clix faz um deparo para ver se tem algum documento já de termo assinado com esses dados.

  
  

### **00:52:15**

  

**Maicon Barbosa Fiuza:** Aí esses dados estando correto, ela já processa autor automaticamente. A gente só recebe o web hook normal ali de opa, usuário assinou. Aí já segue a estrela normalmente.

**Gabriel Da Costa Alves Junior:** Legal.

**Maicon Barbosa Fiuza:** Aí se der algum BO, provavelmente é o time de cartões que vai entrar em contato com a gente,

**Samuel Cezar Da Silva Chagas:** M.

**Maicon Barbosa Fiuza:** mas eles estão olhando ainda muito caso a caso assim. Então, por exemplo, só teve dois casos de assinatura até hoje por esse fluxo.

**Gabriel Da Costa Alves Junior:** M.

**Samuel Cezar Da Silva Chagas:** E ele é exclusivo pro cartão, cartão de crédito. Quando a pessoa deixa de pagar

**Maicon Barbosa Fiuza:** Isso,

**Samuel Cezar Da Silva Chagas:** ali,

**Maicon Barbosa Fiuza:** isso, gente. Tu vai

**Samuel Cezar Da Silva Chagas:** é igual você falou, é tudo configurado ali pela API da Click Sign.

**Maicon Barbosa Fiuza:** puxar

**Samuel Cezar Da Silva Chagas:** E se essa Júlia amanhã sair da empresa, a gente cadastraria outro usuário

**Maicon Barbosa Fiuza:** isso aí para cancelar esse ou a gente fiz faria esse esquema aqui de

**Samuel Cezar Da Silva Chagas:** ali.

**Maicon Barbosa Fiuza:** trocar esse cara aqui.

  
  

### **00:53:12**

  

**Maicon Barbosa Fiuza:** Aí todos os documentos que de assinatura automático seriem validados, teria que criar novo ou a gente abre um chamado lá na CREX para cancelar esse documento atual.

**Samuel Cezar Da Silva Chagas:** Mum.

**Renata Dias Batista:** Bom, então para finalizar, falando mais de assinatura, eh, esse aqui tava bom porque a cada 10 minutos o povo trocava o nome, etc. Aí tem hoje de manhã o povo tá assim: "Ah, fizemos tudo, parece que não vai mudar mais não, mas não sei se esse foi o o os últimos nomes que que ficaram lá com com os times, mas é bem próximo disso." Eh, então a Gente, esse aqui vai ser a sequência que já existe hoje, né? Então, eh, o contrato, contrato não, né? O lead, ele passa ali pelo eh, credit card análises ou antes, tem algum outro, se não for o caso de usar o cartão, e chega aqui contra umbarding, é como ele funciona hoje. Então, hoje esse aqui vai dar os triggers pra gente poder eh fazer aqui o restante, né, do dos traços. Aí com assinatura em tela, a gente vai ter eh muito mais espaço. Então aqui eh eh lá na no orquestrador a gente tem essa divisão aqui de customer.

  
  

### **00:54:34**

  

**Renata Dias Batista:** Quando é customer eh são eventos eh são são steps que são para tela e quando ele ser automátic ele já é o back end mesmo é que vai resolver. Então, normalmente que eles vão eh quando um completo, então todos os os steps eles eh são lançados com pending, a gente vai fazer as ações todas e quando a gente completar a gente manda de novo eh para pro orquestrador como o completed e aí ele já vem pro próximo, ele já tem esse conhecimento lá de como que ele vai eh passar pro próximo, que é aquela imagenzinha ali que o Natan tava falando ali, tava tudo, né, junto dos dois casos. eh vai para back end, nut e tudo mais, mas eh funciona assim. Eh, e aí aqui paraa assinatura em tela, eh, o orquestrador então ele vai criar o o boarding, que no caso aqui já vai ser o novo. Eh, vai lançar aqui, né, o o evento. Esse aqui é para autoecity, então eh foi um necessá lá dentro. Então, é só para aqui a gente pode abstrair que pode ser qualquer eh buu que vai usar. Então, pode ser ali o consignado, né, do natal qualquer outro. o fluxo aqui vai ser o mesmo.

  
  

### **00:55:50**

  

**Renata Dias Batista:** Então, a BU vai chamar aqui eh vai escutar esse evento e vai chamar o barracas aqui na no código. Eh, antes, não é esse código, a gente tem alguns, a gente tem um end point aqui, eh, se eu não me engano, esse construct eh, do V1. Aí a gente tem o o create que já vai pro V2. É isso mesmo. É isso. E o e o V2 a gente tem que elha também a questão do Jason. Então ele vai ter que passar lá eh o Jason certinho pra gente na na chamada. Então, a gente eh tem aqui um o os tipos, né, de end points diferentes. Eh, e aqui também no no controller a gente também tem aqui de signature para poder fazer a chamar a assinatura. Então hoje quando a gente chama onboarding, o onboarding vai chamar aqui o contract B2, que é o que já Mas tudo direto, não tem nada dividindo, o fluxo segue sozinho. E agora a gente vai chamar agora com o board eh com o board com contract generation automatic, eh ele vai chamar esse fluxo que é só o contract, ele não vai fazer mais nada, ele só cria um contrato e aí a gente vai continuar seguindo aqui. Então, a gente vai chamar eh a gente vai voltar, né, com ele, como a gente já vai ter essa informação aqui da do plataforma ID, que é uma informação básica ali que a gente vai ficar trocando entre eles,

  
  

### **00:57:34**

  

**Renata Dias Batista:** e retorna o compled. Quando eles vê esse compliced, ele vai gerar pra gente aqui o contract signature eh customer. Então, aí ele vai falar: "Olha, a gente já tem um contrato. Eh, o a BU aqui ela vai chamar já a assinatura da assinatura e o depois disso, a gente tem dois ds. Então, o back end vai chamar a assinatura no contacts e o customer vai liberar aqui no vai avisar pro pro CD web que a gente já pode mostrar a tela. Então, a gente vai mostrar a tela aqui. A gente vai fazer e então quando a gente cria, chama o barra assinatura, é aquele que a gente só cria o envelope. Então a gente já retorna aqui com a plataforma, mas a gente não tem o provider aqui, que é o que a gente precisa. Então o se seu ID git aqui, ele vai ficar fazendo esse pulling aqui para ver se aquele provider que já existe, eh, vai ficar, né, carregando a tela, mostrando, carregando. E aí quando já existir, aí ele vai liberar a tela de de assinatura e o seu o C e o ID que a gente vai mostrar lá a tela de assinatura para as pessoas já conseguirem ver o documentos e assinar na hora. Então você vai passar pelo seu pelo pelo fluxo todo, vai ver ali a sua o seu resume, vai ver o o vai esperar ali, né?

  
  

### **00:59:00**

  

**Renata Dias Batista:** E a sua assinatura já sai direto ao invés de ser enviada por e-mail ou por SMS, igual ela acontece hoje. E aí tem um fluxograma aqui bem mais complicadinho que é das telas mesmo, né, da dos arquivos e tudo mais. Não vou passar lá dentro não, mas é só a ideia mais básica aqui mesmo que eu tô tentando trocar os nomes, mas como já foi tanta confusão ali de nome, meu meu Cláudio já tá ignorando já os nomes aqui nas nomenclaturas, mas aí a gente gera aqui direitinho e disponibiliza assim que eles também bateram o martelo lá no nos nomes. bateu o martelo pela última vez, porque pela última última já foi algumas

**Gabriel Da Costa Alves Junior:** Gente, que maravilha. Eh, essa tela de assinatura, ela ela é uma tela da Acreditas que vai conseguir se comunicar com algum book, alguma coisa do Click Sign, até porque a pessoa acho que ela vai ter que ter achado Ah. passar código ou é uma tela do click que a gente consegue encaixar

**Renata Dias Batista:** Eh,

**Gabriel Da Costa Alves Junior:** dentro?

**Renata Dias Batista:** isso é um frame da Click que ele eh vai dentro da nossa tela. Então, eh, a gente não consegue ali mexer muita coisa, alguns algumas informações ali de, né, layout e tudo mais, a gente consegue ver, mexer e ficar adaptado ali com a cara da Creditos, mas basicamente o modelo, né, da tela e tudo mais, a gente não vai mexer, não.

  
  

### **01:00:24**

  

**Renata Dias Batista:** Eh, então a gente tem aqui essa última tela. Eu tentei gravar, então vai ver muita coisa errada aqui. Calma, então. Deixa eu ver. Não, ainda nessa parte. aqui. É, não foi, não foi nesses prints que tem. 58 milhões de print. Será que vai ser aqui?

**Natan Rodrigues De Oliveira:** Se quiser eu posso mostrar aqui se você não achar.

**Renata Dias Batista:** Mas consegue mostrar porque o meu não tá é lá.

**Gabriel Da Costa Alves Junior:** Ja.

**Renata Dias Batista:** Não tá

**Natan Rodrigues De Oliveira:** Consigo. Pera

**Renata Dias Batista:** rodando

**Samuel Cezar Da Silva Chagas:** Eu acho que ali na inst novo fluxo já tá rolando essa tela.

**Natan Rodrigues De Oliveira:** aí.

**Samuel Cezar Da Silva Chagas:** Não, já ou não?

**Renata Dias Batista:** já.

**Samuel Cezar Da Silva Chagas:** É, acho que eu lembro de ter passado para ela.

**Renata Dias Batista:** Uhum.

**Natan Rodrigues De Oliveira:** Quer ver no fluxo? Ah, mas esse aqui a gente consegue nada. A gente não vai ver a tela, aquele hub da Láp, tá? Deixa eu ver.

  
  

### **01:01:25**

  

**Natan Rodrigues De Oliveira:** Ah, beleza. Vou acompanhando aqui. Eu fico com medo quando eu gravo tela, porque eu não sei se vai sair eu cantando música alta, se vai sair eu ouvindo música, essas coisas. Mas tá, tá mutada. Ó, aqui já começa, tá gente? Aí a gente vai carregar o iframe da Click Sign aqui. Essa URL eu vou eu vou falar um pouquinho depois do CTC, que é um ponto importante. Aí aquela mesma experiência que a gente tem pelo pelo e-mail, tá? Só que direto ali pro cliente, até pro cliente assinar mais rápido, a gente originar, botar para dentro de casa. Eu só não sei se eu gravei pelo celular. Acho que eu gravei

**Samuel Cezar Da Silva Chagas:** Угу.

**Natan Rodrigues De Oliveira:** também. Beleza. Eh, bom, aqui já é consignado, tá? Mas acho que deu para vocês verem um pouquinho ali, né? Beleza. E

**Gabriel Da Costa Alves Junior:** o fato ele não ter um não ter que sair, ter que meio que pausar a experiência porque ficar ali uma consulta,

  
  

### **01:02:33**

  

**Natan Rodrigues De Oliveira:** pode

**Gabriel Da Costa Alves Junior:** um poling para verificar se a assinatura já foi feita e não ter que receber link no e-mail já.

**Renata Dias Batista:** Eles têm umas umas projeções, né, do do tanto que vai aumentar ali de conversão. E eu não lembro os números agora, Mas é uma um número bem grande ali de não interromper e acaba que vai muito também

**Natan Rodrigues De Oliveira:** É

**Renata Dias Batista:** com essa questão de, como é que eu digo de pressa ali, né, do cliente, você vai num impulso,

**Natan Rodrigues De Oliveira:** o fomo,

**Renata Dias Batista:** ah, vou pegar aqui.

**Natan Rodrigues De Oliveira:** né?

**Renata Dias Batista:** É. E aí então vaiar bastante

**Natan Rodrigues De Oliveira:** Boa. Inclusive a gente vai subir a experiência que tô conseguindo. Acho que a gente vai habilitar de fato só semana que vem, né? A hoje, amanhã, talvez habilite 10% só para ver se tem algum bug e tal. Mas aí semana que vem a gente vai fazer um teste AB justamente para validar essa hipótese que o pessoal tem aí. Ô, eu não sei se você vai se aprofundar nisso, mas só para passar aqui, pessoal, eh como a Renata disse, eh agora todos os nossos end points, eles vão carregar esse CTC aqui, que é o plataforma ED de contratos, tá?

  
  

### **01:03:45**

  

**Natan Rodrigues De Oliveira:** A gente até pensou em colocar lap para ficar todo mundo no no mesmo patamar, mas para uma lapas propostas de contrato que não foram paraa frente. Por exemplo, eu eu na vou solicitar um empréstimo aqui com Acreditas, tem uma LAP, aí eu criei ali em contra, só que eu não gostei de uma de uma condição,

**Samuel Cezar Da Silva Chagas:** M.

**Natan Rodrigues De Oliveira:** eu não gostei de alguma coisa que eu vou ter que trocar o contrato. Aí a gente mantém a mesma lap, que é a mesma proposta, só que a gente cria um contrato novo, tá? E aí isso gera um contrato novo. Por isso que a gente tá tratando com CTC, que é o plataforma ED de contrato. A gente não consegue tratar exatamente com a LAP justamente porque a gente tinha que dar essa opção de cancelamento de contrato e geração de um novo para uma mesma LAP. Aí a partir disso aqui é lá pelo eh direto no banco, se vocês forem contras, vai ter uma coluna de plataforma edita. Aí a gente tá usando isso aqui para basicamente tudo dos novos end points que a Renata mostrou, só para deixar claro. Beleza, vou cancelar aqui.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Renata Dias Batista:** Mais alguma dúvida?

**Samuel Cezar Da Silva Chagas:** É,

**Gabriel Da Costa Alves Junior:** que não agentar um pouquinho mais que só queria,

**Samuel Cezar Da Silva Chagas:** acho que não da minha página também.

**Gabriel Da Costa Alves Junior:** olha, parabéns.

**Samuel Cezar Da Silva Chagas:** muita coisa,

**Gabriel Da Costa Alves Junior:** Vocês estão impressionados muita coisa e muita coisa

**Samuel Cezar Da Silva Chagas:** hein?

**Gabriel Da Costa Alves Junior:** boa. Ansioso para ver isso rodando.

**Natan Rodrigues De Oliveira:** Mais Valeu,

**Samuel Cezar Da Silva Chagas:** Legal mesmo. Show de bola, galera.

**Natan Rodrigues De Oliveira:** gente.

**Gabriel Da Costa Alves Junior:** Muito obrigado,

**Natan Rodrigues De Oliveira:** Obrigadão.

**Gabriel Da Costa Alves Junior:** pessoal.

**Renata Dias Batista:** Valeu também,

**Samuel Cezar Da Silva Chagas:** Valeu demais, pessoal.

**Renata Dias Batista:** gente.

**Samuel Cezar Da Silva Chagas:** Parabéns aí pelas entregues aí. Até a próxima aí.

**Renata Dias Batista:** Valeu.

**Gabriel Da Costa Alves Junior:** Valeu, valeu.

**Renata Dias Batista:** Até vocês também.

**Maicon Barbosa Fiuza:** Что?

**Renata Dias Batista:** Yeah.

  
  

### **A transcrição foi encerrada após 01:05:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
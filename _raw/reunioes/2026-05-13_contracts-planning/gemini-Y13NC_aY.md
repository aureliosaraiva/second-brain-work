# ð Observações  

 mai. 13, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=a2NuNnJ1aDczcjhhY2IwZGxrZnZybmZiZnFfMjAyNjA1MTNUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?usp=drive_web&tab=t.r1jcv5vdypk6) [Gravação](https://drive.google.com/file/d/1ub6gHmcoAPqTxl0JI_M8svzNgx8GganR/view?usp=drive_web) 

  
  

### Resumo

Reunião definiu prioridades para migração de widget e implementação de assinatura automática com backoffice de contratos.  
  
**Status do roadmap**  
Roadmap avançou com integrações de API e redesenho de componentes. Migração completa para widget depende de telas de assinatura.  
  
**Implementação CCB mãe**  
Time adotará estrutura de CCB mãe para todos os perfis. Arquitetura antiga exige adaptações técnicas e operacionais significativas.  
  
**Backoffice e automação**  
Backoffice focará inicialmente em visualização e cancelamento de contratos. Assinatura automática simplificará processos para cartões de crédito.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Mapear Casos Top: Abrir spike para mapear ajustes técnicos. Incluir cenários de Top com Gravam e CCB mãe.
  - \[Guilherme Malinski\] Estruturar Spikes: Criar iniciativa e vincular épico. Puxar spikes referentes à criação das telas de assinatura e sucesso.
  - \[Guilherme Malinski\] Avaliar Reenvio: Entender a necessidade de habilitar a opção Reenviar no portal de operações. Analisar o requisito no portal de operações.
  - \[Guilherme Malinski\] Revisar Cópia: Revisar o texto (cópia) do modal de cancelamento.
  - \[Guilherme Malinski\] Refinar Tela: Refinar o design da tela no Figma. Focar na visualização e cancelamento para a primeira entrega.
  - \[Guilherme Malinski, Erika Miwa Takahama\] Finalizar Escopo: Alinhar o escopo da primeira entrega do Backoffice. Finalizar a estruturação do épico ainda hoje.
  - \[Guilherme Malinski\] Agendar Reunião: Agendar reunião com a equipe CJ Tools. Mapear o uso dos componentes prontos do template do portal.
  - \[Guilherme Malinski\] Abrir Spike: Abrir spike para mapear a construção do botão Criar Novo Contrato. Avaliar dependências com o Orquestrador.
  - \[Guilherme Malinski\] Revisar Fluxo: Revisitar a lógica de cancelamento e criação de contratos. Analisar a viabilidade do padrão 1 para N ou edição via PATCH.
  - \[Guilherme Malinski\] Confirmar CNPJ: Validar com Iana da Clicks se o CNPJ da Creditas Fintec está na lista de contas cadastradas para uso.
  - \[Guilherme Malinski\] Criar Itens: Criar os 2 itens (backoffice e assinatura automática). Enviar ao canal após a criação, incluindo documentação técnica e e-mail de contato para ClickS.
  - \[Guilherme Malinski\] Agendar Reunião: Puxar uma agenda com o pessoal do portal de operações. Chamar a equipe para tirar dúvidas em conjunto, se necessário.

  
  

### Detalhes

  - **Início e Status do Roadmap:**:  A reunião começou com a verificação de áudio, seguida pela introdução ao roadmap de contratos, que inclui entregas como o ajuste do orquestrador para o novo Autoec e a migração para o \*widget\* da etapa de contrato ([00:00:00](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.dtd7hz683s9n)). As atividades concluídas envolvem a implementação da API 3.0 da Clicks, o \*endpoint\* de cancelamento, o redesenho com Natan Rodrigues De Oliveira e a monitoria de contratos assinados com Maicon Barbosa Fiuza ([00:09:01](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.ooibtyksh41)).
  - **Próximas Prioridades do Roadmap:**:  As próximas funcionalidades a serem trabalhadas incluem o \*backoffice\*, que será detalhado para a equipe, a assinatura automática de contratos (uma funcionalidade para o cartão) e a criação das telas de assinatura e de sucesso, as quais não existem atualmente ([00:09:01](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.ooibtyksh41)). Além disso, Guilherme Malinski mencionou que criaria uma iniciativa e vincularia a um épico para as \*spikes\* e passaria por dois tópicos para detalhar o contexto ([00:12:15](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.fg72pifgxwku)).
  - **Status da Migração de Componentes para Widget:**:  Renato Filippelli questionou sobre a migração de componentes para o \*widget\*, perguntando se já havia usuários e se existia documentação para auxiliar as BUs na migração. Natan Rodrigues De Oliveira esclareceu que a migração não está 100% pronta, pois a tela de assinatura que indica SMS ou e-mail foi removida do \*widget\*, e a equipe está aguardando as telas de experiência de assinatura em tela ([00:10:05](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.alp96lq0c8h6)).
  - **Disponibilidade Completa do Novo Componente:**:  A migração do componente só estará totalmente utilizável após a conclusão da "criação de tela de assinatura e sucesso". Natan Rodrigues De Oliveira concordou que, por enquanto, não é possível considerar o item pronto, pois a funcionalidade de assinatura em tela está pendente, o que impede o uso total ([00:11:11](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.edtowuwcnsgs)).
  - **Mapeamento Técnico de Casos de Uso (CCB Mãe):**:  Guilherme Malinski planeja abrir uma \*spike\* para mapear ajustes técnicos necessários para cada caso de uso no contexto da CCB mãe. A principal preocupação é com cenários onde um contrato anterior é quitado, mas o novo gravame não precisa ser vinculado novamente à filha, pois a mãe já está vinculada ([00:12:15](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.fg72pifgxwku)).
  - **Implicações da CCB Mãe para BUs:**:  Guilherme Malinski explicou que o objetivo é que todos os perfis de Autoecity (e eventualmente todas as BUs) estejam no sistema CCB mãe até o final de junho. A diretiva em Auto é que todos os \*uses\* entrem como CCB mãe na King Contracts, o que exigirá adaptações, incluindo a consideração de débitos e outros casos para ver se alguma alteração será necessária ([00:13:26](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.uzt1d9njf4k4)).
  - **Discussão sobre a Complexidade da CCB Mãe:**:  Renato Filippelli questionou por que a complexidade da CCB mãe estava sendo transferida para as BUs, sugerindo que o time deveria absorvê-la. Guilherme Malinski esclareceu que as BUs precisam apenas passar os parâmetros para a emissão do contrato, e o time de Contracts já está abstraindo a complexidade para lidar com a lógica de não vincular novamente o gravame, por exemplo, se a estrutura já for CCB mãe ([00:15:44](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.cymnexn31agn)).
  - **Rotas e Implementação da CCB Mãe:**:  Natan Rodrigues De Oliveira confirmou que o time pretende usar os novos \*endpoints\* de redesenho, que agora são os IDs de plataforma de contratos, para todas as migrações ([00:17:59](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.rs9ub6xkoe4u)). Ele também esclareceu que a funcionalidade CCB mãe existe com um \*if\* (condicional) interno, e teoricamente, se essa condição fosse removida, todos os contratos já poderiam passar como CCB mãe, independentemente de ser esteira legada ou nova ([00:21:26](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.nvpzdlwgbjho)).
  - **Desafios da Implementação da CCB Mãe na Arquitetura Antiga:**:  Guilherme Malinski destacou que o principal problema é a estrutura antiga, onde apenas perfis ouro acionam Contracts. Os outros perfis (com débito, IQ, garantidor, Top) não chamam Contracts e teriam que começar a acioná-lo no arranjo CCB mãe, o que exigiria que a \*Lap\* salvasse informações que atualmente só salva para perfis ouro ([00:19:15](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.on8wu4pgbsxc)).
  - **Benefícios e Alternativas para a CCB Mãe:**:  O ganho de negócio com a CCB mãe é a possibilidade de oferecer cartão para outros públicos ([00:26:31](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.cf2pwbl6uhco)). Uma proposta para lidar com a dificuldade de implementar a CCB mãe na arquitetura antiga é que o time de Cartões cuide dessa expansão, como já fizeram na antiga arquitetura ([00:27:38](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.bxvffxda6bj5)). Alternativamente, o foco poderia ser na nova arquitetura, expandindo mais rapidamente os perfis para passarem por CCB mãe ([00:25:22](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.rremau1mc4uc)) ([00:28:33](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.1p8mm235d191)).
  - **Apresentação do Backoffice no Portal de Operações:**:  Guilherme Malinski apresentou a interface do \*backoffice\* no Portal de Operações, que está sendo desenvolvida pelo time de CJ Tools. O objetivo é que cada time seja responsável pela sua seção, e a aba de Contratos permitirá visualizar todos os contratos gerados, cancelados ou rejeitados, com o motivo detalhado para o analista ([00:29:46](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.8amyiaw264v0)).
  - **Funcionalidades da Aba de Contratos no Backoffice:**:  As funcionalidades iniciais da aba de contratos incluem a visualização detalhada de todos os contratos e a opção de cancelamento, utilizando um \*endpoint\* já criado ([00:32:07](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.f3h6bhp4jl4p)). O cancelamento manual por um analista exigirá a seleção de motivos macros já utilizados no dia a dia ([00:33:20](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.ymj9xnv65fio)).
  - **Escopo Inicial de Entrega do Backoffice:**:  A equipe decidiu que a primeira entrega do \*backoffice\* será a funcionalidade de visualização dos contratos, o mapeamento dos erros de \*rejected\* e \*cancel\*, e o botão de cancelamento. A criação de um novo contrato e o reenvio de documentos, que são ações mais complexas, ficarão para uma entrega posterior (Q3), após a conclusão de \*spikes\* e mapeamento de dependências com o orquestrador ([00:39:19](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.au0uu311pl15)) ([00:42:27](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.f751qnoz3ei0)).
  - **Integração do Backoffice com o Orquestrador:**:  Henrique Luiz Sousa e Renato Filippelli discutiram como o Orquestrador pode gerenciar as ações do \*backoffice\*, como o cancelamento ou a solicitação de um novo contrato. O ideal é que o \*backoffice\* gere um \*step\* para o Orquestrador, que então decide o fluxo, tornando-o isolado e transparente para Contracts ([00:36:57](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.8jmuio37ketf)) ([00:42:27](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.f751qnoz3ei0)).
  - **Estrutura de Dados e Contratos por LAP:**:  Renato Filippelli esclareceu que informações detalhadas sobre o motivo do cancelamento devem permanecer em BSP Contracts e não na \*Lap\*, mas podem ser consultadas via \*Lap\* pelo número do contrato ([00:43:30](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.16ybhu3eo30e)). Ele também observou que a \*Lap\* não foi projetada para lidar com múltiplos contratos, sugerindo que BSP Contracts deve ser a fonte para trazer todos os contratos de uma determinada \*Lap\* ([00:45:34](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.w3wehtic2k28)).
  - **Múltiplos Contratos por Proposta e Edição:**:  Natan Rodrigues De Oliveira confirmou que o mapeamento atual é de um para um (uma \*Lap\* para um contrato), sendo por isso que existe a ideia de \*patch\* (edição) para alterações não críticas, evitando a criação de um novo contrato ([00:45:34](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.w3wehtic2k28)). Henrique Luiz Sousa sugeriu uma \*spike\* para avaliar o impacto de mudar o Contracts para ser um para N com a \*Lap\*, o que seria necessário se o cancelamento resultar na criação de um novo contrato (novo número, novo PDF) ([00:48:57](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.vwd3sy6dp9u)).
  - **Contexto da Assinatura Automática para Cartões:**:  Guilherme Malinski introduziu o contexto da assinatura automática, focando no cenário de um cliente com CCB mãe e filhotes de \*first loan\* e cartão ([00:55:51](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.n35hibxfhyav)). Caso o cliente tenha uma dívida de cartão não paga (uma CCB filha), essa fatura expirada precisa ser quitada, e um aditivo deve ser feito na CCB filha de cartão em nome da Creditas Fintec ([00:57:09](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.9x65tz8hmzag)).
  - **Mecanismo de Assinatura Automática:**:  O papel do time será desenvolver o mecanismo de assinatura automática, que será acionado por um evento do time de Cartões. Este mecanismo deve quitar a CCB filhote da fatura e criar e vincular um novo contrato (aditivo) ao aditivo de cartão de crédito ([00:58:02](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.6f622kn6ffaf)).
  - **Mecanismo de Assinatura Automática e CCB**: Guilherme Malinski detalhou o processo de emissão de uma Cédula de Crédito Bancário (CCB) no qual a Creditas assina em nome do cliente, citando uma cláusula no contrato de cartão que permite a emissora fazê-lo. Esse processo automático é realizado pela Creditas Fintec, que vincula um aditivo ao cartão de crédito, evitando a necessidade de um mecanismo manual de emissão e assinatura. O resumo do processo é o pagamento da fatura pendente, a geração de um novo contrato aditivo assinado automaticamente e a adição desse aditivo à CCB do cartão de crédito do cliente ([00:59:21](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.76jvy3j3dmnh)).
  - **Validação do CNPJ para Assinatura Automática**: Natan Rodrigues De Oliveira levantou a necessidade de confirmar se o CNPJ da Creditas está cadastrado para viabilizar a assinatura automática. Guilherme Malinski expressou que acreditava que as contas já estavam criadas, citando uma tabela anterior da Iana que indicava que as contas geradas na Click San já estariam prontas para uso, e que ele se lembraria de ter visto a Creditas Fintec na lista. No entanto, Guilherme Malinski se comprometeu a confirmar com Gabi e validar com Iana se o CNPJ correto está incluído na lista para garantir o uso da razão social Creditas Fintec ([01:00:37](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.ffqtd9ofbaea)).
  - **Próximos Passos e Documentação**: Guilherme Malinski planeja criar os itens de rastreamento (spikes) para a assinatura automática e o backoffice e compartilhar toda a documentação relevante no canal de comunicação, incluindo a documentação técnica e os e-mails de contato para a ClickS ([01:00:37](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.ffqtd9ofbaea)). Eles também se colocaram à disposição para agendar uma reunião com a equipe do portal de operações para sanar dúvidas em conjunto, oferecendo-se como ponto focal para essa interação. A prioridade é criar e fornecer todos os materiais necessários para a primeira entrega ([01:01:35](https://docs.google.com/document/d/1VqKU0Ivs7oi3AjdW2aoaVd7bzIFTT--LxuRY13NC_aY/edit?ouid=108913238464406425154#heading=h.wj9uuun73iq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Lyawgez3kKTi3dPECNynDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 13 de mai. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** Sei se é o meu, mas eu não tô te ouvindo.  
**Natan Rodrigues De Oliveira:** Alô. E certinho. E aí, Renato?  
**Renato Filippelli:** Sor Так. M. Okay.  
**Guilherme Malinski:** E aí galera, belê? Desculpa demora aí. Deixa eu ver se a Renata e o Henrique vem e já começa.  
**Natan Rodrigues De Oliveira:** B  
**Renato Filippelli:** П.  
**Guilherme Malinski:** Tem alguma coisa? H falou que tá vindo, então vou esperar ele para começar aqui, tá?  
**Henrique Luiz Sousa:** E aí, gente, boa tarde.  
**Guilherme Malinski:** E aí,  
**Henrique Luiz Sousa:** Desculpa.  
**Guilherme Malinski:** imagina boa.  
**Maicon Barbosa Fiuza:** Tá.  
**Guilherme Malinski:** A Renata não respondeu. Eu vou colocar para gravar aqui, daí eu passo por tudo aqui. Qualquer coisa depois ela dá uma olhada,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** tá? Ó. Então, vamos lá. Boa. Então, no momento, a gente está assim, então, com roadmap de contrax. A gente já entregou aquele primeiro ajuste lá de orquestrador para poder adaptar pro novo autoect usar o nosso componente.  
   
 

### 00:09:01

   
**Guilherme Malinski:** A gente migrou lá, só que a gente tinha feito lá a migração também para widget do da etapa do contrato lá para que eles precisavam pra gente para eles conseguirem utilizar. Aqui a gente ainda tá finalizando essa implementação da API 3.0 da Clicks para possibilitar a assinatura em tela. A gente já fez o end point de cancelamento do contrato. Finalizamos o redesenho ali com o Natã também e a monitoria de contratos assinados com o Michael, tá? Só falta mesmo eu dar o double check ali que não me deram acesso ainda, mas em teoria já tá pronto também. Beleza? Aí agora o que a gente vai fazer vai ser o backoffice, que eu vou passar por ele aqui para explicar para vocês mais ou menos como que vai ser feito, tá? A assinatura automática do contrato, que também é uma feature ali pro cartão. E aí eu tenho um desenho legal aqui que a gente conseguiu montar lá no inerson, que eu deixei guardado. E aí dá para passar por ele aqui para explicar como que vai ser essa feature, tá? E a gente vai ter também a criação das telas de assinatura e a tela de sucesso, que hoje a gente não tem para depois do que a Renata desenvolver ali, tá?  
   
 

### 00:10:05

   
**Guilherme Malinski:** Fala aí, ô  
**Renato Filippelli:** O migrar componentes para já tem alguém usando?  
**Guilherme Malinski:** Renato.  
**Renato Filippelli:** A gente só disponibilizou, né? É, eu acho que vale pelo menos a gente ter um um norte,  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** alguma coisa para ajudar o as beus que que vão fazer essa migração, o que que precisa ser feito?  
**Guilherme Malinski:** Uma documentação de integração.  
**Renato Filippelli:** ou pelo menos sinalizar. É, ou pelo menos sinalizar,  
**Guilherme Malinski:** Fala.  
**Renato Filippelli:** porque cara,  
**Natan Rodrigues De Oliveira:** По  
**Renato Filippelli:** nem a gente tava sabendo, na verdade, nem a Tati tava sabendo que precisava alterar alguma coisa do lado de novo, novo o, sabe? Hoje a gente não tá usando widget, certo? que a gente tá  
**Natan Rodrigues De Oliveira:** Então a isso, isso a gente não tá usando widget, mas a gente também, eu acho que não tá 100% pronto, ô Renato, porque a nossa tela de de assinatura,  
**Renato Filippelli:** usando.  
**Natan Rodrigues De Oliveira:** que hoje lá no componente é aquela tela que indica dica, né, pro cliente ir pro SMS ou pro e-mail. Ela foi tirada, ela não foi colocada no widget e a gente tá esperando justamente a tela, a tela de assinatura em tela, né, as telas de experiência de assinatura em tela.  
   
 

### 00:11:11

   
**Natan Rodrigues De Oliveira:** Então, acho que ainda a gente não tá 100% pensando bem, né?  
**Renato Filippelli:** Não entendi. Então tá, a gente tá entregue ou não  
**Natan Rodrigues De Oliveira:** Então tá entregue, só que a gente só migrou a tela de a tela de revisão,  
**Renato Filippelli:** tá?  
**Natan Rodrigues De Oliveira:** por exemplo, porque a tela de assinatura a gente já ia aproveitar o a a iniciativa que a gente tá entregando agora, né, com a Renata. Então eu acho que agora não dá para usar ainda, né?  
**Renato Filippelli:** E quando que daria?  
**Natan Rodrigues De Oliveira:** Esse ponto quando não,  
**Renato Filippelli:** É que não ficou claro para mim.  
**Natan Rodrigues De Oliveira:** beleza. Quando a gente eh quando a gente fizer, quando a gente terminar aquele cara ali que o o que tá circulando, criação de tela de assinatura de sucesso, tá? É,  
**Renato Filippelli:** Tá  
**Natan Rodrigues De Oliveira:** é, acho que não dá para considerar que tá pronto, então, porque realmente não tem como usar, tá?  
**Renato Filippelli:** bom.  
**Natan Rodrigues De Oliveira:** ficaria faltando essa essa última parte da da assinatura.  
**Renato Filippelli:** Beleza, valeu.  
**Guilherme Malinski:** Boa. Eh,  
**Renato Filippelli:** Вот.  
   
 

### 00:12:15

   
**Guilherme Malinski:** aí são essas três aqui. Eu vou, essa daqui já tá no board ali, eu já tinha refinado ela ali que é para criação. Já tem o Figma também tudo criado no épico. E aí eu vou passar por essas duas aqui para falar o contexto. Depois eu também crio uma iniciativa, vinculo a um épico lá também pra gente poder puxar as spikes, tá? Fora isso, tem um tema aqui que eu também vou precisar de ajuda. Se ele tá fácil aqui, esse aqui, ó. a gente mapeou lá, né, tecnicamente mais ou menos o que é onde ia ter que ter ajuste aqui, né, para para cada use case que a gente for ter aqui. E aí e aí eu vou abrir uma spike principalmente para esses casos aqui de top, aonde a gente quita um anterior, mas a gente não vai precisar vincular o gravando novamente, porque eu já vinculei a mãe na lá para fazer o gravam, eu não preciso fazer de novo. Então a filha ela pode ser vinculada ao mesmo fundo sem precisar vincular o novo gravame lá, tá? Então aqui vai, hoje a gente não tem nada disso porque em resumo a gente quita, a gente faz um aditivo, acho, só em top, mas na reestruturação a gente acaba quitando o contrato e a gente vincula novamente o Gravam lá na frente depois, tá?  
   
 

### 00:13:26

   
**Guilherme Malinski:** Então tem alguns cenários aqui que a gente não vai precisar fazer isso e até para entender no cenário de débitos como que isso se ia ia se replicar aqui pela esteira, tá? No caso, que a gente tem que coletar um boleto, mandar para frente lá pro banquinho, como que isso se seria aqui na nossa estrutura, se seria lá no orquestrador. Então eu vou detalhar certinho aqui no é, mas é mais para mapear esses casos aqui, tá?  
**Renato Filippelli:** Ja.  
**Guilherme Malinski:** Que hoje eles vão ser novos aqui pra gente, que a gente não tem, para ver se vai ter algum ajuste que a gente vai precisar fazer, tá? E aí aqui é tudo pensando naquele novo end point que a gente tá tendo, tá? Porque em algum momento todas as VUUS vão entrar nesse sistema de CCB mãe, tá? A diretiva aqui em alto é que até fim de junho todos os os perfis, todos os uses eles entrem como CCB mãe na na King Contx, tá? Então a galera tá correndo lá para isso. Tem top, tem um novo Autoecity, tem o antigo Autoecity, o antigo top, o novo Topap eles estão desenvolvendo também. Todos eles vão ter que se adaptar nessa estrutura de CCB mãe.  
   
 

### 00:14:28

   
**Guilherme Malinski:** Então, por isso que esse item aqui é legal a gente ver só a gente precisa mudar alguma coisa para já deixar pronto pros produtos, tá?  
**Natan Rodrigues De Oliveira:** Qual que é o prazo, ô Gui?  
**Guilherme Malinski:** Esse daí é até fim de junho. Todas as BU elas todos os perfis de autoecity precisam estar no modelo de CCB mãe. A gente sabe que o modelo principal que é o que é o perfil ouro aqui no geral, que não tem débito, não tem q, já tá pronta a estrutura porque cartões criou. Então, se tiver um contrato lá com cartão, vai incluir uma nova cláusula e vai entrar no arranjo de CCB mãe e CCB filhote. O que eles vão implementar lá em auto é eles vão chamar o esquema de CCB mãe também se o cliente der um opt out lá no cartão na nova arquitetura. É isso. Então todo mundo vai entrar como uma CCB mãe, tá? E aí a gente tem que ver só pros outros casos aqui de débit que se vai mudar alguma coisa, tá? Mas em resumo é isso. E aí eles estão negociando ainda porque aparentemente não dá tempo de fazer tudo isso até junho porque é muita coisa, tá? Isso aqui é lá com o time de orquestrador e o time de reestruturação e também das antigas arquiteturas lá, né?  
   
 

### 00:15:44

   
**Guilherme Malinski:** Então do MDO antigo também que lá só roda perfil ouro. Eles estão pensando em implementar esse arranjo de CCB mãe lá também, só que não tem não tem braço, né? lá é catelió, teria que entrar na fila de catelor, mas enfim, que é o outro spike que eu vou passar também, tá? Para ele, se virar a tarefa a gente mapeia ali no roadmap também.  
**Renato Filippelli:** A gente mudou o contrato para esse para poder fazer esse esse novo esquema de CCB.  
**Guilherme Malinski:** O template você  
**Renato Filippelli:** H não, a API de entrada MBSP  
**Guilherme Malinski:** fala  
**Renato Filippelli:** Contracts.  
**Natan Rodrigues De Oliveira:** Eh,  
**Renato Filippelli:** Por que que a gente tá passando essa complexidade pros clientes se a gente não poderia absorver isso?  
**Natan Rodrigues De Oliveira:** Eh  
**Guilherme Malinski:** cliente não sabe de nada.  
**Renato Filippelli:** Cliente que eu digo ass.  
**Guilherme Malinski:** Eh, é porque a BU ela vai ter que passar os parâmetros pra gente poder receber para poder fazer a emissão desse contrato. Em teoria não vai mudar nada aqui para eles. Vai ser mais a complexidade de negócio de cada us que vai passar por contracts. Do nosso lado, a gente já tá abstraindo tudo pra gente olhar, que é para ver, pô, se eu recebo um valor de, se eu recebo um contrato aqui, as informações do lá de alto, por exemplo, ele já tá numa estrutura de CCB mãe, eu não preciso vincular novamente o Gravam.  
   
 

### 00:17:03

   
**Guilherme Malinski:** Então isso aqui eu só tenho que ver ali como que vai ficar a nossa estrutura. Mas em teoria eles não precisam se preocupar com isso aqui, tá? É mais com mandar as informações dos cases aqui pra gente ou salvar na lap lá pra gente poder usar e gerar um template com isso e e fazer chegar até o banquinho, né, essas coisas também.  
**Natan Rodrigues De Oliveira:** Eu tinha entendido que viria pela lapation lá,  
**Guilherme Malinski:** É isso mesmo.  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** Top e tal.  
**Guilherme Malinski:** provavelmente eles vão salvar se tem débito ou a quantidade e o IQ também eles vão falar se tem Q ou não.  
**Natan Rodrigues De Oliveira:** Isso  
**Guilherme Malinski:** E aí aqui tem uma complexidade do boleto. Eu não sei como ficaria, mas tem isso  
**Natan Rodrigues De Oliveira:** é é uma coisa que eu não entendi direito como é que vai ficar essa questão do IK externo,  
**Guilherme Malinski:** também.  
**Natan Rodrigues De Oliveira:** né? O Aurélio tinha comentado de orquestrar por lá, tal. Por enquanto eu tô só abstraindo, mas o ô Renato te respondendo,  
**Guilherme Malinski:** Ja.  
**Natan Rodrigues De Oliveira:** a gente tem os novos end points lá do do redesenho e é eles que a gente quer usar para tudo.  
   
 

### 00:17:59

   
**Natan Rodrigues De Oliveira:** Então quem for migrar, quem for fazer alguma coisa, tem que seguir por aqueles novos end points que agora a gente tá eh falando os de plataforma ID de contratos, que é o CNT e o ID.  
**Renato Filippelli:** Eh, não, beleza. É que surgiu esse ponto de todo mundo tá com CCB, mãe e filho até junho. Essa é a única ação que a gente consegue eh para de fato alcançar isso. E aí não penso só em BSP contra se acreditas, tá? Esse de fato é o é o mais eh é o caminho mais rápido pra gente conseguir chegar nesse nesse marco ou ainda tem outra oportunidade que a gente não analisou, por exemplo, de alguma forma fazer o meio de campo sem ser o o redesenho, né, do que que a gente tá montando aqui, mas viabilizando a CCBM aí pro pro pras BEUS. Eu não, eu peço desculpas, eu não participei das conversas com vocês sobre isso, mas eu não sei se a gente estressou esse  
**Guilherme Malinski:** Boa.  
**Renato Filippelli:** ponto.  
**Guilherme Malinski:** Isso daí a gente tá tentando estressar com a Gabi, tá a Tati, a Gabi, a diretora de produto,  
**Renato Filippelli:** É, eu eu tava nessa agenda,  
**Guilherme Malinski:** tá a Amanda lá também,  
   
 

### 00:19:15

   
**Renato Filippelli:** mas aí justamente esse ponto tá tá meio nebuloso, né,  
**Guilherme Malinski:** tá?  
**Renato Filippelli:** que veio de cima para baixo essa esse de junho e talvez a gente precise pensar numa alternativa meio de campo para conseguir de fato virar para esse novo estilo de contrato,  
**Guilherme Malinski:** É, o problema é que em cada,  
**Renato Filippelli:** né?  
**Guilherme Malinski:** vamos, vamos falar da estrutura antiga, tá? Que é o maior problema lá pelas discussões, tá? Eh, então hoje 1% dos leads eles vão paraa nova arquitetura, o restante passa lá pelo MDO, que é o formato antigo lá que a gente tem a rodando em esteira hoje. Perfeito. Lá nessa nova esteira a gente chama contract só quando é perfil ouro. A gente não chama contract quando tem débito, quando tem q, quando tem garantidor, quando é top. A gente nem pensou em top lá também para chamar contract. Então, teoricamente, os novos contratos first loan da antiga arquitetura, todos esses perfis que eu mencionei, eles teriam que acionar contrax no arranjo de CCB mãe, passar os parâmetros lá paraa Lap, que eu acho que hoje não salva os outros perfis, não, não devem salvar essas informações na Lap.  
   
 

### 00:20:24

   
**Guilherme Malinski:** Eu acho que é só o perfil ouro que salva para contar. Tanto que na migração a gente foi fazendo só focado em um perfil primeiro, pensando que a gente teria esse ano aqui para migrar o restante e aí pensando com calma qual informação precisava salvar.  
**Renato Filippelli:** Mas quando você diz que eles não usam o BSP contract, que eles integraram direto com o  
**Guilherme Malinski:** Isso integram direto lá com a ClickSign também para fazer todo a  
**Renato Filippelli:** banquinho.  
**Guilherme Malinski:** solicitação e em resumo gera o próprio templet também. Então a gente e e a até o onbarding lá em service quem fazia era output também. Eles que fazem um evento para fazer  
**Renato Filippelli:** Tá. Aí falando de BSP contras,  
**Guilherme Malinski:** isso.  
**Renato Filippelli:** quem tá integrado, que é nova arquitetura e perfil ouro da anterior, né? Esse eles precis a gente precisa ajustar alguma coisa.  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** O a precisa ajustar alguma  
**Guilherme Malinski:** Esse ABU da antiga arquitetura,  
**Renato Filippelli:** coisa.  
**Guilherme Malinski:** ela precisaria também acionar o não só a geração do contrato da maneira como é hoje, mas chamar o arranjo de CCB mãe lá e filhote, sabe? que nem cartões já fez.  
   
 

### 00:21:26

   
**Guilherme Malinski:** Hoje cartões na antiga arquitetura chama a estrutura de CCB mãe quando tem o optim de cartão. Só que quando não tem isso não tá feito lá. Ó, o cliente não deu optim, não vai ser CCB mãe. Pelo que eu entendi, é isso que tá lá  
**Natan Rodrigues De Oliveira:** Só só para adicionar aqui para vocês.  
**Guilherme Malinski:** agora.  
**Natan Rodrigues De Oliveira:** Eh, não existe um end point específico disso, tá? Ô, Renato, eh, isso é uma é uma decisão interna que a gente tá tomando aqui em um IF, que é a LAP, tem o a questão do cartão de crédito e o cliente fez o OPT inim, mas se a gente quiser é só desligar isso e todos os contratos começam a passar, independente se é esteira legada ou nova esteira, tá? Todos vão para aquele route use case que a gente tem.  
**Renato Filippelli:** Mas por que tem alguma definição de negócio para não ser todos já mãe nesse nível ou não?  
**Natan Rodrigues De Oliveira:** A gente o o pessoal de cartão tava fazendo só para cartão também pra gente poder testar como é que seria, como é que iria se comportar tanto na SCD quanto em Finops. Era mais por segurança mesmo.  
**Renato Filippelli:** Fallout,  
**Natan Rodrigues De Oliveira:** É rollout.  
   
 

### 00:22:32

   
**Renato Filippelli:** mais Fallout,  
**Natan Rodrigues De Oliveira:** Rollout. Isso aí.  
**Renato Filippelli:** mas não tem nada técnico de negócio que poderia mudar assim, a gente poderia começar a fazer um board já com em cont com esse estilo CCB mãe.  
**Natan Rodrigues De Oliveira:** Se se a gente tirar o if, a gente já consegue em teoria.  
**Guilherme Malinski:** Pô, legal saber disso. Eu não sabia também,  
**Renato Filippelli:** Так.  
**Guilherme Malinski:** porque daí já resolve bastante, tá? Porque daí em teoria, por exemplo, a nova arquitetura e a antiga que já chama contracts já não precisaria nem se preocupar com o arranjo de CCB mãe e filhote, né? Conseguiu,  
**Natan Rodrigues De Oliveira:** Então a aí manda aí,  
**Guilherme Malinski:** gente. Fala aí.  
**Natan Rodrigues De Oliveira:** Gu, perdão.  
**Guilherme Malinski:** Não fala aí. Pode  
**Natan Rodrigues De Oliveira:** Não, beleza. Eh, então eu tô falando em teoria que é um if,  
**Guilherme Malinski:** falar.  
**Natan Rodrigues De Oliveira:** de fato, é um if. Eu só preciso, a gente só precisa ver como é que seria a questão de template, como é que tá implementado isso que é um pouco mais a fundo ali, tá?  
   
 

### 00:23:17

   
**Natan Rodrigues De Oliveira:** Por isso que eu acho que é super válido o Spike, mas em teoria cliente ouro autoec, independente da esteira já pode trafegar para CCB mãe.  
**Renato Filippelli:** Não vou conseguir nada. Vai precisar disso aí  
**Guilherme Malinski:** Cara, não sei ainda, tá? Esse é uma Isso. Eu perguntei pra Gabi,  
**Natan Rodrigues De Oliveira:** Угу.  
**Renato Filippelli:** também.  
**Guilherme Malinski:** a gente tá só esperando ela para pra gente ver, mas em geral, principalmente os produtos de alto aqui, vão vão vir nessa estrutura, tá?  
**Renato Filippelli:** Boa. Então, fechou. Eh, é mais é mais esses pontos assim, sabe? Se já tá em BSP, beleza. Acho que é mais fácil. Eh, e aí acho que o que o Nata comentou, se não falta nenhuma configuração mesmo pra gente habilitar, né? Porque eu entendo que a minha preocupação era mesmo a gente integrando com BSP, as BUUS integrando com BSP ainda precisava fazer alguma coisa do lado da BU, sabe? Mas pelo que entendi, a princípio ainda tá tá dentro do componente BSP contracts.  
**Natan Rodrigues De Oliveira:** No.  
**Guilherme Malinski:** É sobre CCB, mãe, filhote, isso é com a gente mesmo.  
   
 

### 00:24:21

   
**Guilherme Malinski:** O que a BU tem que fazer é para que a eh que a jornada de um perfil diferente do perfil ouro, ela seja exatamente como ela deve ser. Então, se o cliente ele tem um débito, a gente tem que receber essa informação que ele tem débito lá pela Lap e tem que trafegar isso para algum lugar para poder ser quitado o débito e devolvido o valor.  
**Renato Filippelli:** Cara,  
**Guilherme Malinski:** Mas aí eu não sei, o Aurélio falou do orquestrador lá com a gente, com Natã também, que em algum momento era o orquestrador que ia fazer tudo isso. Ele ia pegar os valores e acionar tal lugar de no momento que fosse acionar, a gente encontra que não ia nem precisar se preocupar também. A gente só ia gerar o contrato, só que ainda não é assim hoje, né? Então é  
**Renato Filippelli:** É isso falando da nova arquitetura que tá planejada para final do ano. Agora a gente tem esse caso de CCB mãe até final de junho,  
**Guilherme Malinski:** isso,  
**Renato Filippelli:** que aí muda completamente a história, não vai est no no workador,  
**Guilherme Malinski:** é, então, entendeu? E aí a gente tem,  
**Renato Filippelli:** não.  
**Guilherme Malinski:** como a gente que cuida disso hoje, dessa comunicação lá, tem que tá informação na LAP pra gente poder mandar pro  
   
 

### 00:25:22

   
**Renato Filippelli:** E é uma alteração bem crítica,  
**Guilherme Malinski:** banquinho.  
**Renato Filippelli:** principalmente no core, nos legados ali, né? Porque vai mudar completamente a forma de Ah,  
**Guilherme Malinski:** Vai, vai mesmo. Por isso que a gente tá fazendo uma uma proposta de trocar para CCB  
**Renato Filippelli:** Ja.  
**Guilherme Malinski:** mãe apenas na nova arquitetura, que é o que a gente vai ter braço para fazer. Então,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** pô, a Tati se preocupa em expandir a nova arquitetura para quem não é perfil ouro daí, débito, IQ, garantidor, todo esse perfil. E lá em Topap, pros novos leads que forem solicitar um top, ou seja, ele pode não ter entrado como uma CCB mãe, mas se ele é um perfil ouro e tá solicitando um top, eu já aproveito, faço uma reestruturação, que daí é esse caso aqui, e coloco ele na CCB mãe quando ele voltar paraa minha esteira. E aí eu não me preocupo nem com a esteira antiga de top, que é o que já tá rolando lá, deixo do jeito que tá. Me preocupo com a nova de auto e a nova de Topap. Só top eu vou preencher os buraquinhos, né, dos leads que estão vindo da arquitetura antiga e aí em algum momento a gente vai ter 100% dos leads assim já, né?  
   
 

### 00:26:31

   
**Guilherme Malinski:** Mas pelo que eu tô entendendo, não é o que a galera tá querendo. Eles estão querendo explorar o máximo oportunidade de em todas as esteiras já nascer com CCB. Mãe, não tem, pelo que eu vi, nenhum ganho de negócio pra gente tá querendo correr tanto com CCB. Mãe, nunca foi assim. a gente não não, enfim, a gente tá tentando só entender o principal ganho lá, porque tá tá um prazo curtíssimo.  
**Henrique Luiz Sousa:** Eu tenho dois pontos aqui.  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** Primeiro, o ganho de negócio. Aí o que eu havia entendido de conversas que eu participei é a possibilidade de oferecer cartão para para outros públicos, né? e expandindo até para quem já tem contrato. Então, a eu tinha tinha participado de agendas que falava disso. E outro ponto eh a CCB, essa frente de puxar a CCB mãe eh, na esteira antiga de auto, por exemplo, isso não seria feito por cartões mesmo em inersc.  
**Guilherme Malinski:** Pô, esse é um ponto que tá lá também paraa discussão. Deixa eu ver quando que é a reunião.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Acho que eu vou pôr vocês também.  
   
 

### 00:27:38

   
**Guilherme Malinski:** Acho que é amanhã. É amanhã. Amanhã eu vou incluir vocês também que daí tá Mazuk aqui também,  
**Henrique Luiz Sousa:** Угуm.  
**Guilherme Malinski:** tá? O pessoal de engenharia, o Aurélio também. Mas é essa é uma das propostas, tá? Que caso queira ser feito na antiga arquitetura, o time de cartões que faça como eles fizeram na antiga também. na antiga, eles que fizeram lá no tanto no serviço quanto todas as implementações backend de gerar o contrato quando tem cartão. Se quiser expandir para outros perfis que isso ficasse lá com time de cartões para poder ajudar, senão a nova arquitetura somente e o time da Amanda de reestruturação não vão ter braço para tudo isso em Q2, né, até fim de junho agora. Mas essa é uma das ideias,  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** tá,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** que a Tati tá  
**Henrique Luiz Sousa:** Legal. E aí,  
**Guilherme Malinski:** mapeando.  
**Henrique Luiz Sousa:** só para nova arquitetura, porque a gente tá fazendo agora. pode entrar para pros times aqui de de arquitetura mesmo fazer.  
**Guilherme Malinski:** Isso, isso aí. a nova arquitetura,  
   
 

### 00:28:33

   
**Henrique Luiz Sousa:** É,  
**Guilherme Malinski:** a gente se preocupa em expandir mais rápido os perfis para passar eles por CCB  
**Henrique Luiz Sousa:** é. Tá beleza.  
**Guilherme Malinski:** mãe.  
**Henrique Luiz Sousa:** Então, aí nós faríamos aqui em contrats,  
**Guilherme Malinski:** A, eh, a gente faria a parte de contra se tiver ajuste, tá?  
**Henrique Luiz Sousa:** tá tá alguma,  
**Guilherme Malinski:** Mas  
**Henrique Luiz Sousa:** alguma alteração lá no do que necessite do orquestrador seria o pessoal de lá, tá?  
**Guilherme Malinski:** isso informação na Lap eles vão ter que mandar lá também, a gente não se preocupa, a gente só recebe e garante que isso vai tá correto. É isso.  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** Tá boa?  
**Henrique Luiz Sousa:** Да.  
**Guilherme Malinski:** Beleza. Aí esse aqui eu vou abrir a spike ali só pra gente mapear de cada case aqui o que que teoricamente a gente precisaria fazer, tá? já pensando na estrutura de CCB mãe aqui e não tá porque vai que ocorre alguma algum entrevista, a gente já tem mapeada também, tá? Aqui é mais para entender, para até depois a gente conseguir documentar um guia de integração de cada uso que até um ponto que o que a gente que o Renato trouxe, né, pensando em widget pra gente também já deixar isso pronto lá quando a gente conseguir, porque em algum momento todas as besos vão estar utilizando contrax e ter tudo documentado aqui, vai ser legal até para expandir outro produto, alguma coisa do tipo, tá?  
   
 

### 00:29:46

   
**Guilherme Malinski:** Então eu vou apresentar o backoffice aqui, tá? que que a gente vai precisar fazer do nosso lado e depois eu passo pro contexto do da assinatura automática, tá? Aqui no Figma o que que acontece, tá? A gente tem o portal de operações que ele é uma solução feita lá pelo time de CJ Tools e eles, eu não faço ideia, tá galera? Mas ele já tem todos os, não sei se é componente o nome disso aqui, já tem toda essa, esse template aqui do que que dá para construir aqui dentro. Pronto, tá? E aí cada time ficaria responsável pelo seu cantinho aqui dentro do perfil do cliente, tá? Então, por exemplo, esse daqui de acho que isso tá errado aqui, mas, por exemplo, a gente vai ter o de biometria, que daí é o time de trust que vai fazer lá. Depois vai ter a aba de documentos que daí vai ter cada detalhe de cada time que cuida desse dessas informações aqui dentro, tá? Para mais para dar o status aqui pro pro analista que tiver abrindo esse lead aqui, tá bom? E o de contrato ele vai ficar assim, ó. A gente vai ter uma abinha aqui que é a de contrato. A gente vai conseguir visualizar todos os contratos que já foram gerados desse lead, tá?  
   
 

### 00:31:03

   
**Guilherme Malinski:** se foi cancelado, se ele foi rejeitado aqui no no time de contrato por algum motivo, se ele foi cancelado, qual foi o motivo também quando a gente recebeu a gente não tem su mapeado, tá? Então vai ser uma coisa pra gente fazer, pô. se foi rejected lá, que é quando é um alerta de fraude, né, que acontece lá no banquinho, a gente recebeu o input, fazer uma tradução e ter bem detalhado qual que é o motivo dessa rejeição. e por input vai ser vai aparecer aqui também no portal de operações já detalhando qual que foi o motivo da rejeição, até para isso aqui fica mais sobre negócio ali, sobre os times se resolverem do da atuação do que precisar acionar alguém de contrato para entender porque que foi rejeitado e aí ficar aquela comunicação turbulenta lá da galera tentando descobrir o problema. Tá cancelado a mesma coisa aqui. Eu vou trazer só um exemplo lá no perfil ouro, quando a gente começou a lançar na antiga arquitetura, tinha casos que estavam sendo cancelados aqui em BSP. Aí tinha que ir lá chamar o Natã, atrapalhar o Natã, falar: "Natã, por que que tá sendo cancelado? Ele, ah, Gui, mandou DDI, tal, não sei o quê.  
   
 

### 00:32:07

   
**Guilherme Malinski:** Então, ele que tinha que me informar o problema, sendo que a gente pode ter um rastreio melhor desse erro aqui, já sendo transparente paraa BU entender também o que que aconteceu. Beleza? Aí vai ter essa aba que vai poder ter o detalhe de todos os contratos em linha do tempo aqui do que que aconteceu. A gente vai ter a opção deviar, que hoje ela tá desabilitada porque a gente não puxou, tá? Então isso aqui é só para detalhar no Figma, mas a gente não precisa se preocupar com ela. Agora eu vou entender ainda a necessidade. A gente vai ter o botão de cancelar, que é o que a gente fez, o end point para cancelar um contrato e gerar um novo, uma vez que o o contrato atual ele foi cancelado também, tá? Então se o contrato foi cancelado aqui, o que tá aguardando a assinatura, vai permitir o usuário aqui do portal de operações dele criar um novo, tá? Se ele quiser cancelar, vai abrir aqui um modal que ele vai poder selecionar o motivo do cancelamento. E aí esse modal ele vai ter esses macros aqui do motivo, tá? que daí já alinhei lá com o time de formalização para não ficar um campo aberto, eles detalharem muito porque que foi cancelado.  
   
 

### 00:33:20

   
**Guilherme Malinski:** Esses aqui são os macros que eles já usam no dia a dia para informar um cancelamento. E aí esse motivo quando for cancelado manual por um analista, ele também vai deve ser replicado aqui no motivo do cancelamento, tá? Que daí aqui tem que revisar só o cópio depois. A Éca acho que não teve tempo ainda, tá? Então seria o motivo do cancelamento. Aí apareceria aqui o que o usuário selecionou ali. Beleza? Uma vez cancelado, aí ele libera para criar um novo contrato, tá? Aqui a gente não precisa se preocupar muito por enquanto da onde que eu vou puxar a nova informação do contrato, porque não tem calculador ainda. A gente mantém o mesmo que a gente tem hoje. Solicitou a criação, eu vou tentar buscar a proposta mais recente de pricing lá, que é o que a gente faz hoje já, tá? Mas enfim, aqui eu só tô vendo lá com a TAT como que a gente vai fazendo essa primeira entregue com o Aurélio, porque ainda não tem calculador aqui, tá? Então eu já queria deixar tudo pronto de contrato para isso aqui não virar um outro, uma outra atividade pra gente depois, beleza?  
   
 

### 00:34:18

   
**Guilherme Malinski:** Depois que solicitou a criação também, ele só aparece aqui se ele tem certeza que quer criar um novo e ele gera um novo contrato aqui. Beleza, caras? É, é mais ou menos isso aqui, tá? Que a gente vai precisar fazer aqui no portal de operações do do nosso componente de contrato. E aí eu tenho muita dúvida de como que eu ajudo vocês a construir isso aqui, tá? Mas eu posso puxar uma agenda ali com o pessoal que construiu aqui todo o template, como utilizar, a gente coloca todo mundo numa agenda aqui pra gente poder mapear, tá? Como que a gente vai fazer isso, mas em teoria já tá tudo pronto, esses componentes aqui, esses essas caixinhas, os botões, toda essa estrutura já tá pronta pra gente poder utilizar, tá? Então não deve ser, não vai ser tudo do zero aqui, tá? Então acho que é só para deixar claro esse ponto também. Fala aí, Renato.  
**Renato Filippelli:** Em algum momento a gente falou de isolar os templates e a solicitação de contrato, né? Isso não se aplica aqui ainda.  
**Guilherme Malinski:** Deveria, deveria. E aí a gente consegue até saber isso pelo tipo do lead, né? Então, por exemplo, eu não sei se tá aqui, mas eu acho que é em algum lugar a gente vai ter informação desse lead se ele vai ser um first lance, se ele tá sendo um top, se ele solicitou um cartão,  
   
 

### 00:35:42

   
**Guilherme Malinski:** se ele tem um IQ, se ele tem um débito,  
**Renato Filippelli:** Tá, mas não tá mas abriu.  
**Guilherme Malinski:** se ele vai ter algum.  
**Renato Filippelli:** Não vai ser responsável enviar qual que é o template do contrato. Como que contrato você vai saber através da LAP  
**Guilherme Malinski:** Ô, ô, Natã, explica melhor aqui, por favor.  
**Renato Filippelli:** agora?  
**Guilherme Malinski:** Mas em teoria é isso mesmo. Eu criaria o template e a gente buscaria esse template. Ou a gente ou eles enviaram pra gente, não sei.  
**Natan Rodrigues De Oliveira:** A ideia é que a BU enviaria.  
**Renato Filippelli:** Mas isso hoje não tá não tá não tá no ar ainda, né? Neta, é uma ideia ou já  
**Natan Rodrigues De Oliveira:** Já já temos end point,  
**Renato Filippelli:** tá  
**Natan Rodrigues De Oliveira:** mas ainda ninguém usa. M.  
**Renato Filippelli:** é para você entender essas responsabilidades. Aí eu acho que cancelar contrato tudo bem, mas quem gera contrato tem que ser a, né? Talvez no portal fique um botão de de alguma coisa referente ao orquestrador soltar essa essa etapa novamente. o Gui e aí o Orel pode ajudar um pouco mais nesse ponto.  
**Guilherme Malinski:** É, isso daí tá bem nebuloso para mim, viu, Renato?  
   
 

### 00:36:57

   
**Guilherme Malinski:** Isso aí que você comentou, cara, de quem constrói o que aqui, tá? Eu quando eu pergunto eles falam que é tudo contrax, tem que se preocupar com todas as funções. Mas pensando nesse us case de que a BU que cuida do seu próprio template e manda para contrato só fazer a emissão, aí realmente é o que você falou, deveria ficar com outro time, talvez para solicitar essa geração, criar todo o mecanismo por trás, né? Mas é isso é bem nebuloso para mim aqui  
**Renato Filippelli:** Mas assim,  
**Guilherme Malinski:** também.  
**Renato Filippelli:** basicamente O orquestrador, o que poderia ser feito, no meu ponto de vista, é a gente nessa tela gerar uma etapa para o orquestrador e o orquestrador decide o que faz. Aí isso seria cross produto, funcionaria para qualquer produto,  
**Guilherme Malinski:** Co?  
**Renato Filippelli:** falando de de contracts, porque o orquestrador que sabe as etapas. Aí vamos ver assim, a gente tem um cancelar contrato, de fato, tem um cancelamento de contrato do lado de BSP contracts, né? Mas também teria uma etapa que sairia notificada pro orquestrador falando, ó, eh, o contrato foi cancelado, é um sinal. Aí o orquestrador vai entender, pô, esse cara, eu vou solicitar um novo contrato, ele vai gerar uma nova um novo step.  
   
 

### 00:38:06

   
**Renato Filippelli:** Aí a BU vai ler esse step e vai falar: "Opa, qual que é o template?" Aí vai mandar para contract de novo, entendeu? Eu acho que é mais ou menos nesse cenário. Eh, não 100%. O que pode acontecer aqui, que eu tô querendo dizer é que a gente pode ter integração bastante com a low application também, não só com BSP Contracts, tá? Aí a gente discute nos refinamentos  
**Guilherme Malinski:** Não. Beleza,  
**Renato Filippelli:** aí.  
**Guilherme Malinski:** perfeito. Aí até pra gente aqui, eu acho que até melhor, tá? Desse botão aqui, ele não, enfim, eu vou, eu preciso refinar essa tela aqui porque o criar o contrato, um novo contrato, pelo que eu entendi, ele vai vir só em Q3. É quando o consultor tiver também no meio do fluxo aqui, um cliente ele pode reclamar para cancelar o contrato, tá? Então talvez fazer o básico primeiro, que é visualizar o que já tá gerado e poder cancelar e também os motivos bem mapeados do cancelamento e o rejeitado. E aí a partir disso a gente deixa aberto para novas evoluções ali, né, de tanto o orquestrador mandar um evento, né, ali na na estrutura e tomar a gente tomar uma decisão com base no que a gente tá ouvindo ali, enfim.  
   
 

### 00:39:19

   
**Guilherme Malinski:** e aí conseguir seguir esse fluxo ali, tá?  
**Henrique Luiz Sousa:** Så  
**Guilherme Malinski:** Então só vou depois passar com a Érica aqui de novo, mas aí a gente dá uma enxugada no que a gente vai puxar nessa primeira entrega. E aí em teoria seria isso aqui, certo? Essa tela aqui com os botões de cancelar o contrato apenas do contrato que tá atual ali aguardando a assinatura, porque provavelmente é isso que vai chegar aqui para um analista informalização, tá? vai chegar um contrato assim que veio lá do alto serviço e ele só vai poder cancelar e nem se ele quisesse cancelar também ele ia conseguir muito porque ele não ia ter contato direto ali com o cliente, tá? Ou o cliente assina aquele contrato ou não acontece nada. Mas aqui já é meio caminho andado de deixar essa fiture pronta aqui pro pro analista, tá? Agora o criar o novo contrato, a gente pode pensar com mais calma ali para deixar mapeado também.  
**Henrique Luiz Sousa:** Boa. Eu acho que faz bastante sentido a gente quebrar entregáveis, sim. Um primeiro de visualização, né, do dos contratos e eh os depois os de ação, né? Então, até ser até diminuir a complexidade e a gente entrega valor mais  
**Guilherme Malinski:** Não. Perfeito.  
   
 

### 00:40:24

   
**Guilherme Malinski:** Aí, aí, ô Henrique, você acha que assim é eu separo lá em um épico para criar essa  
**Henrique Luiz Sousa:** rápido.  
**Guilherme Malinski:** visualização e aí eu já posso abrir um outro pra gente poder ir fazer na Spike sobre como que a gente poderia construir esse novo eh esse botão, né, do criar o novo contrato com quem ficaria, mas para mapear as dependências, você acha que faz sentido assim também?  
**Henrique Luiz Sousa:** Vai sim.  
**Guilherme Malinski:** Então,  
**Henrique Luiz Sousa:** Aí inclusive a gente começa já começa a atacar um enquanto vai fazendo discover do outro ainda,  
**Guilherme Malinski:** beleza. Isso porque daí aqui é muito é mais técnico ali da decisão,  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** né? Se vai ficar com orquestrador, com aonde que ficaria. Mas enfim, aí a gente já mapeia tudo aqui,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** aproveitando que o Renato é de lá também, ele já dá uma força pra gente aqui nesse caso.  
**Henrique Luiz Sousa:** Boa, cara. Já gostei da da sugestão do Renato de a gente indica a step, né, e o orquestrador sabe lidar com isso. Aí só precisa entender depois se, por exemplo, quando for um cenário onde a step tá no meio do workflow, se ela vai se ela vai entender que precisa executar tudo de novo, as outras steps ou se ele entende que é uma step pontual, só que precisa ser executada, né?  
   
 

### 00:41:33

   
**Renato Filippelli:** É isso é tudo mapeável. ali no orquestrador, tá?  
**Henrique Luiz Sousa:** Ah,  
**Renato Filippelli:** Então a gente consegue desenhar o fluxo e ele e ele seguir,  
**Henrique Luiz Sousa:** boa. Bo, por exemplo, biometria, né?  
**Guilherme Malinski:** Так.  
**Henrique Luiz Sousa:** Pessoa,  
**Renato Filippelli:** sabe?  
**Henrique Luiz Sousa:** o operador clica em solicitar uma biometria, a gente cria a step de biometria e aí a gente consegue param parametrizar ali de alguma forma, que é só para executar a biometria e voltar pro estado atual da desse  
**Renato Filippelli:** Sim.  
**Henrique Luiz Sousa:** workflow.  
**Renato Filippelli:** É,  
**Henrique Luiz Sousa:** Ah,  
**Renato Filippelli:** ele só ele só retriga o o que você pedir.  
**Henrique Luiz Sousa:** boa. Ah, boa,  
**Renato Filippelli:** Ele a gente pode solicitar só o retrigger de alguma algum step  
**Henrique Luiz Sousa:** boa.  
**Renato Filippelli:** específico. Essas regras ficam tudo no orquestrador.  
**Henrique Luiz Sousa:** Legal.  
**Renato Filippelli:** Por exemplo, a alguma, vamos falar documentoscopia, não sei por, mas se refazer ele precisa rodar algumas outras três. Aí isso também fica parametrizável lá,  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** sabe?  
   
 

### 00:42:27

   
**Renato Filippelli:** Ele depois de rodar documentoscopia,  
**Henrique Luiz Sousa:** Hum. Legal.  
**Renato Filippelli:** ele roda as outras. ele executa as outras também. E assim fica mais eh fica isolado, né? Porque aqui a gente só fala com step da application e quem que vai executar ou quais são os próximos passos é o orquestrador e a DU que cuida disso. Fica  
**Henrique Luiz Sousa:** Sim. Uhum.  
**Renato Filippelli:** transparente.  
**Henrique Luiz Sousa:** Inclusive ele consegue garantir que dependências daquela step executem também, né? Isso é muito bom.  
**Renato Filippelli:** Sim.  
**Guilherme Malinski:** Boa. Então depois aqui, só para ficar salvo na gravação, a gente vai entregar uma primeira entrega aqui de visualização só dos contratos, mapear certinho os retornos de cada erro do rejected e do cancel lá que a gente tem já hoje, quais são os motivos dos erros e deixar isso transparente, tanto para, enfim, aí eu não sei onde a gente vai salvar essa informação, se a gente tem que persistir na LAP também o motivo do porque foi cancelado, do porque foi rejeitado. Isso daí a gente pode fazer ali também no refinamento, tá? para descobrir onde que a gente salva para a gente poder utilizar isso aqui dentro do backoffice.  
   
 

### 00:43:30

   
**Guilherme Malinski:** Beleza? E o botão de cancelamento. E aí os status também, mas aqui os status acho que já tá bem claro, tá? Tu aguardando assinatura assinado e o pago também, tá? Uma vez que a gente recebe o evento, a gente tem que detalhar aqui também. E fica para uma outra entrega, o de ação, que daí seria o de criar um novo contrato, o reenviar-se. Se daí eu já mapeio também, se vai precisar mesmo entregar para já. E aí a gente toma essa decisão de como que vai ser feito isso com orquestrador,  
**Renato Filippelli:** Tá, é só reagindo,  
**Guilherme Malinski:** tá?  
**Renato Filippelli:** eu entendo que o detalhe do motivo do cancelamento por contrato ainda ficaria em BSP compras, porque o que que o step faz é só saber o estado que está o step, ele não tem essa  
**Guilherme Malinski:** Ah, não. Perfeito.  
**Renato Filippelli:** capacidade.  
**Guilherme Malinski:** Mas eu eu essa informação eu tenho que salvar lá na lap ou não preciso? Fica aqui. E a BU consulta. É isso.  
**Renato Filippelli:** Nós consultou o quê?  
**Guilherme Malinski:** O motivo do porque foi cancelado e rejeitado.  
   
 

### 00:44:29

   
**Renato Filippelli:** Isso ficaria em BP contract fica disponível aqui através da LAP pelo número do contrato.  
**Guilherme Malinski:** Entendi.  
**Renato Filippelli:** Consegue ter rastrebilidade,  
**Guilherme Malinski:** Tá bom.  
**Renato Filippelli:** mas não fica na lap essa informação,  
**Guilherme Malinski:** Tá bom. É, não sei.  
**Renato Filippelli:** sabe?  
**Guilherme Malinski:** Eu viajei só eu comentei porque a gente tá salvando tudo lá, por isso que eu comentei. Mas boa.  
**Renato Filippelli:** E o número do contrato muda se a gente cancelar e criar um novo?  
**Guilherme Malinski:** Hoje muda,  
**Renato Filippelli:** Isso é bom ou ruim? Ou nenhum dos Nem nem bom nem  
**Guilherme Malinski:** cara. Tem tem um negócio que o Natã tinha falado que em algum  
**Renato Filippelli:** ruim.  
**Guilherme Malinski:** momento caso a gente quisesse aí, Natã, você pode mandar ficar quieto se eu tiver falando besteira, mas a gente poderia editar as condições de um contrato já gerado sem cancelar o mesmo, tá? Acho que a gente tem função para usar isso ali, pelo que eu entendi, tá? Hoje a gente tem custo com a Click, acho que é por contrato inspirado, assinado e o cancelado lá. Acho que são esses os três custos que a gente gera com a Click lá hoje, tá?  
   
 

### 00:45:34

   
**Guilherme Malinski:** Então, teoricamente, a gente, se a gente mapear legal ali, poderia ter até uma redução de custo em cima disso.  
**Renato Filippelli:** Boa. Eu vou só reagir num ponto. A LAP ela não tem e n contratos paraa Lap só tem um contrato hoje, tá? Então nessa tela eu enxergo que com base no na LP a gente vai em BSP Contracts e trazer todos os contratos daquela LAP. Então essas informações que estão sendo mostradas aí elas devem estar em BSP Cont. E aí, por exemplo, tem teve mais de um contrato, isso BSP Contras com base no na LPID, ele consegue trazer, entendeu?  
**Guilherme Malinski:** Угу.  
**Renato Filippelli:** Nat gostou muito não.  
**Natan Rodrigues De Oliveira:** Eita, pera aí. É, então, eh, hoje a gente tem o mapeamento de um para um, uma lap para um contrato. Por isso que quando eu tava comentando com você, Gui, era sobre essa questão da edição do contrato, né? Se for pontos eh muito hum pontos não críticos, né? a gente podia fazer um pet do contrato em vez de criar um novo contrato. Aí a gente não teria essa dependência, quer dizer, a gente não teria problema porque hoje tá um para um com lap e contrato.  
   
 

### 00:46:49

   
**Guilherme Malinski:** Mas hoje o número do contrato muda. M.  
**Natan Rodrigues De Oliveira:** Então hoje a gente a gente não consegue gerar um a gente não consegue editar um contrato, né? A gente tem que girar um outro  
**Renato Filippelli:** Mas pelo menos o lap é possível essa tela  
**Natan Rodrigues De Oliveira:** pro mesmo lápis.  
**Guilherme Malinski:** Ela  
**Natan Rodrigues De Oliveira:** Eu acho que não.  
**Renato Filippelli:** pensando que o lap é 1 2 3 4 ela não é verdade então porque ela tem três contratos  
**Guilherme Malinski:** tem,  
**Natan Rodrigues De Oliveira:** Ela tem três contratos.  
**Renato Filippelli:** aí.  
**Guilherme Malinski:** mas ela tem dois já cancelados e um novo,  
**Natan Rodrigues De Oliveira:** Então aí  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** seria  
**Guilherme Malinski:** Não dá para gerar três de uma vez. Não dá. Tá três  
**Natan Rodrigues De Oliveira:** não, mas mesmo se tiver cancelado,  
**Guilherme Malinski:** novos.  
**Natan Rodrigues De Oliveira:** a gente não geraria. Quer dizer, a gente pode mudar isso, entendeu?  
**Renato Filippelli:** Amen.  
**Natan Rodrigues De Oliveira:** Mas hoje acho que essa tela não é verdade.  
**Erika Miwa Takahama:** Mas quando gera um novo contrato, uma nova proposta é criada.  
**Renato Filippelli:** A ideia é que não, só que o BSP Contrax não trabalha dessa forma, pelo que eu tô entendendo, ele é sempre um para um.  
   
 

### 00:48:01

   
**Renato Filippelli:** Ou seja, hoje não é possível cancelar um contrato e gerar um novo d mesma proposta.  
**Guilherme Malinski:** Mas a gente faz isso na na antiga esteira de alta.  
**Natan Rodrigues De Oliveira:** Vou até confirmar isso.  
**Guilherme Malinski:** com aquele pante de  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** cancelamento.  
**Natan Rodrigues De Oliveira:** mas o o de cancelamento Gui vocês vocês vão pelo banquinho, né? Vocês não geram um novo contrato no  
**Guilherme Malinski:** Ah, é, é mesmo,  
**Natan Rodrigues De Oliveira:** contracts?  
**Guilherme Malinski:** é mesmo. Você tem razão. Fugiu, cara. Isso aí é mesmo. E uma vez que é cancelado lá, eu eu a gente segue manual pelo banquinho.  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** É mesmo?  
**Erika Miwa Takahama:** Mas se não me engano em autofim, eh, tem isso, né, de gerar o novo contrato e o anterior é cancelado. Mãe.  
**Guilherme Malinski:** É que lá é lá é o mesmo esquema, eu acho. Não é, Natã? Lá é eles que fazem a integração também com a click.  
**Natan Rodrigues De Oliveira:** É al autofim não passa por aqui não.  
**Guilherme Malinski:** É.  
   
 

### 00:48:57

   
**Natan Rodrigues De Oliveira:** Mas esse esse é um  
**Henrique Luiz Sousa:** Acho que vale um spike pra gente entender, né, o impacto de alterar em contracts,  
**Natan Rodrigues De Oliveira:** ponto.  
**Henrique Luiz Sousa:** tornar um para n com a lap, né, e vê se se cabe esse esforço agora pra gente ter isso.  
**Natan Rodrigues De Oliveira:** Então, eu até ia perguntar aqui para vocês se esse é um ponto que faz sentido pro negócio, né? para uma mesma proposta, a gente pode ter vários contratos, não contratos ativos, mas nessa nessa dinâmica de cancelar e gerar um novo contrato. E é um novo contrato mesmo, novo número, novo tudo faz sentido pro pro  
**Renato Filippelli:** É,  
**Natan Rodrigues De Oliveira:** negócio?  
**Renato Filippelli:** trazendo uma visão assim de novo autoecut, em algum momento a gente vai ter a possibilidade de editar a proposta. Então eu já tenho, posso estar com contrato gerado,  
**Natan Rodrigues De Oliveira:** Угуm.  
**Renato Filippelli:** mas eu cliente, putz, não quero mais em 10, eu quero em nove. Vou lá, edito, pá, volto. De alguma forma eu vou ter que seguir para uma assinatura de uma nova novo PDF. Agora, isso para mim não necessariamente é o novo número de contrato,  
**Natan Rodrigues De Oliveira:** Perfeito.  
   
 

### 00:50:02

   
**Renato Filippelli:** poderia ser o mesmo no meu ponto de vista. Agora de risco, eu não sei se tem alguma avaliação em cima disso, sabe?  
**Erika Miwa Takahama:** Mas e a gente não tem planejado quando a gente vai ter edição de contrato, né?  
**Guilherme Malinski:** Ainda  
**Erika Miwa Takahama:** É, então é minha preocupação é até a gente ter essa edição.  
**Guilherme Malinski:** não.  
**Erika Miwa Takahama:** Se precisar de alguma edição vai ter que cancelar.  
**Guilherme Malinski:** Mas aí, eh, ô Natã, uma dúvida, tá? Esse pet que você falou,  
**Natan Rodrigues De Oliveira:** Boa. Hã,  
**Guilherme Malinski:** isso já daria pra gente fazer sem muito esforço ou não?  
**Natan Rodrigues De Oliveira:** eu entendo que sim,  
**Guilherme Malinski:** Porque daí Érica, meio que assim,  
**Natan Rodrigues De Oliveira:** porque  
**Guilherme Malinski:** né? Aí Natas vê só para você ver se tá certo. Eu vamos supor que eu tenho só o 23,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** tá? Ele entrou aqui em autoecity e gerou só o 23, tá? Ele foi cancelado. p\*\*\*. E se ele é cancelado, eu consigo fazer um pet também e um cancelado já ou não?  
   
 

### 00:50:53

   
**Natan Rodrigues De Oliveira:** atualmente não.  
**Henrique Luiz Sousa:** Так.  
**Guilherme Malinski:** Se eu quisesse dava. Não deve dar não, né? se tá cancelado, mas tá bom, porque daí eu entendo que teria que ter dois, sim, sabe? Um, um para N aqui, se fosse assim, porque vamos lá, né? Foi cancelada a geração porque faltou o número do telefone. E aí para eu gerar um novo se ele já foi cancelado, entendeu? Tipo, tem que ter um para Nesse nesse cenário, né? Nesse tipo de cenário que aconteceu lá em na antiga esteira também. Perfeito. Porque daí não dá para eu editar um contrato que já tá cancelado sobre o mesmo contrato aguardando assinatura. Aí eu acho que daria pra gente fazer sem muito esforço, usando esse método de petch aí que o Natã falou, que uma vez que eu quero trocar uma condição desse contrato, eu reaproveito ali o número do contrato, a, enfim, algumas informações ali e sobrescrevo, né, tipo, com as novas informações ali. Daí eu usaria o mesmo número. É, eu acho que isso aí é mais que três, sabe?  
   
 

### 00:52:01

   
**Guilherme Malinski:** É, também  
**Renato Filippelli:** É, acho que vale deixar uma spike de fato para isso vai vir em algum momento,  
**Guilherme Malinski:** acho.  
**Renato Filippelli:** tá? E esse ano de fato a gente vai ter,  
**Natan Rodrigues De Oliveira:** Sim.  
**Renato Filippelli:** pelo que eu lembro, a gente vai ter isso,  
**Guilherme Malinski:** Tá.  
**Renato Filippelli:** mas é só pra gente não perder essa conversa.  
**Guilherme Malinski:** Não, beleza. Eu vou rever depois dessa gravação aqui e aí eu vou eu vou pensar melhor nesse cancelar mesmo, cara. Mas para esse primeiro momento eu tô com dúvida mesmo,  
**Renato Filippelli:** Ч.  
**Guilherme Malinski:** tá? Tinha que ser um para n e hoje já não dá. Então teria que ser,  
**Natan Rodrigues De Oliveira:** Bo  
**Guilherme Malinski:** teria que ver já, né? Como que resolver isso aqui também, na verdade, porque vamos lá, né? Imaginando que eu tentei gerar um contrato em contracts, tá? E ele foi cancelado nessa primeira entrega, ele vai cair pra antiga esteira lá para refluxo. Você sabe, Renato, se é isso? Ele tá lá no aos serviço sozinho, o cliente tá fez tudo que tinha que fazer, tratou todas as informações lá que gerou uma decisão assistida para ele, fez tudo.  
   
 

### 00:52:57

   
**Guilherme Malinski:** Solicitei a geração, mas foi cancelado. Ele vai cair para fall na estrutura  
**Renato Filippelli:** Cara, hoje sim, mas Eu não vejo se case  
**Guilherme Malinski:** antiga.  
**Renato Filippelli:** chegar tão tão recente assim. A gente vai ter os refluxos que a gente vai entregar na nova arquitetura, né? Então eu entendo que quando tiver os refluxos,  
**Guilherme Malinski:** Certo.  
**Renato Filippelli:** o cliente vai conseguir atualizar as informações no caminhar. Não vai ser sim ou não, sabe? vai ter tipo um GR zone e ele vai ter uma tela ou algum agente ou algum consultor vai entrar em contato com ele e aí não  
**Guilherme Malinski:** Certo.  
**Renato Filippelli:** seria não voltaria para ser antiga. faz  
**Guilherme Malinski:** Certo. Não, beleza. Isso que a gente vai entregar agora em Q2. Se a gente, se der tempo, né, se der tudo certo,  
**Renato Filippelli:** isso.  
**Guilherme Malinski:** é isso que a gente entrega em Q2. da hub lá também para ele visualizar o que ele tem que fazer, o analista em formalização ajustando ali dentro do backoffice. Só que uma vez que eu solicito a geração em BSP contracts, pode ser que esteja tudo certo, mas uma informaçãozinha que passa errada,  
   
 

### 00:53:55

   
**Renato Filippelli:** Uhum.  
**Guilherme Malinski:** ele vai cancelar, mesmo que tenha coletado, entendeu?  
**Renato Filippelli:** É hoje como está ele voltaria para ser  
**Guilherme Malinski:** Tá bom?  
**Renato Filippelli:** antiga.  
**Guilherme Malinski:** Só que daí para Q3, que é onde a gente pensa que não vai ter esse fall mais teria que dar para resolver aqui, certo? Tá bom. Tá. Então beleza. Paraa primeira entrega aqui dá para ser um só, eu acho. Não tem problema. Uma um contratinho só aqui de visualização, sabe? E sendo um aqui que hoje é um para um, né? Só dá para ver. Só dá, vai dar para ver ele mesmo. E o status desse aqui. Daria para cancelar, mas eu não poderia gerar um novo. Acho que é isso que daria para fazer. E aí fica igual essa tela aí, ó, teoricamente,  
**Renato Filippelli:** É o que a gente sentiu falta num contrato que a gente assinou na nova Esteira é de fato o contrato disponível no backofice, acho que tá atendendo quando o cliente assinou talvez a opção aí de visualizar o contrato  
**Guilherme Malinski:** tá?  
   
 

### 00:54:49

   
**Guilherme Malinski:** Beleza.  
**Renato Filippelli:** em si para ele conseguir o quem acessar o BOF conseguir ver,  
**Guilherme Malinski:** Beleza. Não,  
**Renato Filippelli:** sabe?  
**Guilherme Malinski:** tá bom. Acho que vai ser um só aí, Érica. Depois eu te eu chamo você ali só pra gentear. Mas teoricamente ia ser um quadradinho só, que é para visualizar o status atual do primeiro contrato gerado e um botão para cancelar. Se a gente quiser inativar esse contrato que foi gerado na nova arquitetura, dado que ele teve um fallback lá para falar com o consultor, enfim, algum cenário assim, ele cancela aqui o contrato já. E aí não dá para gerar o novo por enquanto. E aí enquanto a gente vai mapeando esse I1 um para muitos ou se a gente edita no mesmo já gerado, se dá para editar num contrato já cancelado e reaproveitar alguma coisa, só pra gente mapear tudo isso também. Então, beleza. Então, até hoje eu termino isso aqui, tá? Se se Érica me ajudar, a gente termina já e eu já tento passar ali o épico bonitinho e já estrutura algumas os outros ali paraa gente descobrir, tá?  
   
 

### 00:55:51

   
**Guilherme Malinski:** Que são essas esses assuntos aqui que a gente tá falando. Boa aí, galera, rapidamente sobre assinatura automática, se der tempo. Deixa eu abrir ele aqui. Eu tenho um desenho aqui legal, ó. como que vai funcionar, tá? Não dá para eu rabiscar, mas vocês estão vendo meu mouse aí, não sei se vocês estão vendo meu mouse,  
**Natan Rodrigues De Oliveira:** Так. M.  
**Guilherme Malinski:** tá? Beleza? Então, a gente vai ter aqui em algum momento estrutura aqui de CCB mãe, tá? Para um cliente de cartão. E esse cliente de cartão, ele vai ter uma CCB filhote de first loan aqui, beleza? E nessa CCB de first loan ele vai ter também, opa, e nessa CCB mãe, ele também vai ter aqui um contrato de cartão, beleza? Uma filhote de cartão. Aí no cenário que o cliente tem um cartão de crédito e ele também tem um fertilono, a gente pode imaginar o cenário no qual ele tem lá o crédito que ele pode utilizar desse cartão de R$ 15.000 aqui, tá? Vamos supor que ele, sei lá, ele usou 5.000 de crédito e ele não pagou o 5.000 de crédito, tá?  
   
 

### 00:57:09

   
**Guilherme Malinski:** Que ele pegou ali. Ou seja, ele tá me devendo esses 5.000 que ele virou uma fatura. Dado que isso daqui vai virar uma fatura pendente para ele me pagar, isso aqui vira outra CCB filho que é dessa fatura que ele tem que me pagar. Beleza? Esse 5.000 virou uma CCB filho ali que é um crédito pendente do cliente pagar. Quem levantou a mão pode falar.  
**Renato Filippelli:** Sim, eu gosto de causar se celular que eu tô causando a minha vida.  
**Guilherme Malinski:** Não fala aí, mano. Fica à  
**Renato Filippelli:** Eh, MSP contra ser reativo.  
**Guilherme Malinski:** vontade.  
**Renato Filippelli:** Alguém vai falar para gerar conforme a fatura, né?  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** Falou. M.  
**Guilherme Malinski:** Isso aí. Beleza. Esse cartão e já tem isso pronto, tá? Se eu não me engano lá só vou confirmar com o Anderson. Parece que essa estrutura aqui de falar quando precisa fazer alguma coisa já tá pronta. Falta só essa assinatura automática mesmo, que é o que eu vou falar agora.  
   
 

### 00:58:02

   
**Guilherme Malinski:** Mas isso é um bom ponto, tá, Renato? Já meio que tem pronto lá. Essa CCB filhote, que é essa fatura de 5.000, se ela expirar a data de pagamento, se ela vencer, não dá para pagar mais ali, eu vou quitar essa fatura de 5.000 do meu cliente, tá? Eu vou quitar ela e eu vou fazer um aditivo em nome da Creditas Fintec na CCB de cartão dele, na filhote de cartão dele, tá? E isso meio que a gente continua alimentando o contrato de cartão dele com a fatura que ele não me pagou, assim sem eu ficar num prejuízo ali, tá? Esse é o contexto de negócio. O que que a gente tem que fazer? Uma vez que eu recebo lá um evento, um acionamento ou um alerta, não sei como que é, do time de cartões, que tem uma fatura que o cliente não me pagou, eu tenho que desenvolver o mecanismo de assinatura automática, na qual eu pego esse cartão, esse essa CCB filhote, eu vou quitar ela, vou quitar essa fatura e eu vou fazer um aditivo, ou seja, um novo contratinho ali e vincular no aditivo de cartão de crédito.  
   
 

### 00:59:21

   
**Guilherme Malinski:** E essa CCB quem vai assinar é Acreditas. A gente tem uma cláusula lá no no contrato de cartão que informa que a emissora do do contrato ela pode assinar em nome do cliente, tá? Então a gente faz isso nessa conta da Acreditas aqui, que é Acreditas Fintec, ela assina automaticamente e já vincula o aditivo no cartão de crédito ali, tá? senão eles iam ter que fazer um mecanismo totalmente manual lá para fazer essa emissão, assinar manual e isso não ia dar certo a longo prazo, tá? Então a gente, se a gente já conseguir entregar isso aqui para ele, já é um baite entregável lá para não ter essa superdependência manual, tá? Em resumo, é isso, tá? Quando receber o acionamento de ter uma fatura pendente que já venceu, eu quito essa fatura, gera um novo contrato de aditivo assinado automaticamente aqui por contracts, tá? e faço o aditivo do do com cartão com a CCB de cartão de crédito dele. Vocês têm alguma dúvida disso? Eu tenho toda a documentação. Eu tenho o e-mail já com o que eu perguntei lá pra Iana da Clicks para dúvida técnica se precisar de integração, mas ela já me passou documentação lá da aba delas também.  
   
 

### 01:00:37

   
**Guilherme Malinski:** Eu compartilho tudo isso daqui no que eu vou criar, tá? Pra gente poder começar essas spikes aqui também, tirar a dúvida com o pessoal, como que integra. Fala aí,  
**Natan Rodrigues De Oliveira:** Não, só tem um ponto para pra assinatura automática,  
**Guilherme Malinski:** Nat.  
**Natan Rodrigues De Oliveira:** a gente precisa cadastrar a Creditas, né, o próprio CNPJ lá e passar alguns alguns documentos assinados pra gente poder de fato usar essa assinatura automática. Isso já tá feito, você sabe,  
**Guilherme Malinski:** Eu acho que as contas já estão criadas, tá, Natã?  
**Natan Rodrigues De Oliveira:** Gui.  
**Guilherme Malinski:** Se eu não me engano, a quando a gente viu aquela tabela lá da Iana, ela confirmou comigo que se for uma daquelas contas que a gente já gera na Click San, já tá tudo certo pra gente utilizar, tá?  
**Natan Rodrigues De Oliveira:** Tá  
**Guilherme Malinski:** Aí se, enfim, aí que só vale, eu vou confirmar lá qual que é o CNPJ, que é um ponto legal que você trouxe com a Gabi,  
**Natan Rodrigues De Oliveira:** beleza.  
**Guilherme Malinski:** pra gente para eu validar lá com a Iana se esse CNPJ tá lá naquela listinha, mas eu acho que tá porque eu lembro de ter visto Creditas Fintec ela também gerando um contrato, tá?  
   
 

### 01:01:35

   
**Guilherme Malinski:** que vai ser essa essa razão social aqui pra gente utilizar, tá?  
**Natan Rodrigues De Oliveira:** Fechou. Yeah.  
**Guilherme Malinski:** Mas eu só vou confirmar lá só para garantir. Belê? Bom, eu vou passar aqui depois vou criar o Eu mando lá no canal quando eu tiver os dois criados, tanto do backoffice quanto aqui do da assinatura automática. Vou deixar lá documentação técnica, e-mail de contato para ClickS. E também se vocês precisarem aqui, eu acho legal, se vocês quiserem, eu puxo uma agenda para falar lá com o pessoal do portal de operações, chama o pessoal para a gente tirar umas dúvidas em conjunto, mas eu acho que é mais a enfim, se a gente precisar muito, né? Tem que ver com vocês ali como que vocês vão querer fazer, mas eu deixo também os pontos focais ali, vocês me chamam também, tá? sobre o portal de operações. Não faço ideia de como constrói, por isso que eu tô meio sem informação lá de como que vocês vão fazer, mas a gente pode ir vendo junto, tá? Aí eu crio tudo aqui bonitinho para essa primeira entrega. Belê? É isso. Então, galera, quem tiver dúvida, fechamos aí. Vocês são muito bom, pô. Tá, tá difícil aqui, viu? Vocês não tem dúvida, fala pouco. Sou muito bom. Fechou? Então galera, depois eu passo tudo ali no canal, a gente vai se falando,  
**Henrique Luiz Sousa:** Valeu,  
**Guilherme Malinski:** belum.  
**Natan Rodrigues De Oliveira:** Beleza, valeu.  
**Renato Filippelli:** Да.  
**Natan Rodrigues De Oliveira:** Alo.  
**Erika Miwa Takahama:** 죠?  
**Renata Dias Batista:** Gente,  
**Maicon Barbosa Fiuza:** Ч.  
   
 

### A transcrição foi encerrada após 01:03:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 mai. 19, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=azltMzVpaThzMzJyZzkycmtvNTk2djluMTZfMjAyNjA1MjBUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?usp=drive_web&tab=t.khndlqh3ww) 

  
  

### Resumo

Reunião definiu arquitetura da CCB mãe e priorizou fluxos de desenvolvimento para o segundo trimestre.  
  
**Arquitetura CCB mãe definida**  
Foi tomada a decisão de modificar o fluxo para acionar o componente de sistema bancário de produtos prevendo cenários sem cartão de crédito. A estrutura centralizará a CCB mãe para gerenciar topups e CCBs filhote.  
  
**Escopo e dependências técnicas**  
A aplicação de baixo nível será essencial para identificar contratos internos e externos. Foi confirmado que o desembolso em topups exige novos fluxos no sistema bancário.  
  
**Priorização do segundo trimestre**  
O ajuste do contrato de CCB mãe foi definido como a prioridade principal. As interfaces de telas possuem prioridade sobre as melhorias no backoffice para manter o foco no cronograma.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Enviar feedback: Informar Gabriel sobre o funcionamento correto da interface de programação de aplicação criada para processar o caso.
  - \[Guilherme Malinski\] Detalhar fluxos: Descrever os ajustes necessários no sistema de contratos para atender aos fluxos de ouro, interveniente quitante e garantidor.
  - \[Guilherme Malinski\] Validar campos LAP: Confirmar com Amanda e Edu a existência de um novo campo de tipo de operação na plataforma de aplicação de empréstimos.
  - \[Guilherme Malinski\] Informar requisitos LAP: Enviar para Aurélio os requisitos necessários para habilitar os perfis no sistema de aplicação de empréstimos.
  - \[O grupo\] Direcionar chamados: Solicitar que futuros chamados sejam abertos diretamente para o time Cató.
  - \[Natan Rodrigues De Oliveira\] Mapear dependências bancárias: Listar requisitos na LAP, o esforço da equipe e as necessidades de implementação no banco. Enviar as informações antes da reunião de arquitetura de amanhã às 17 horas.
  - \[Maicon Barbosa Fiuza\] Mapear backoffice: Mapear atividades e o fluxo esperado para a funcionalidade de visualização e cancelamento de contratos. Concluir o levantamento antes do período de férias.
  - \[Guilherme Malinski\] Criar spike: Abrir uma spike no quadro principal do projeto para a demanda de backoffice com o contexto discutido.
  - \[Renata Dias Batista\] Finalizar implementação PI 3.0: Concluir a implementação e os testes da PI 3.0 da ClickSI. Finalizar a entrega até amanhã.

  
  

### Detalhes

  - **Feedback sobre Chamado de Perfil Ouro**: Henrique Luiz Sousa questionou sobre o status do chamado referente ao "perfil ouro", ao que Maicon Barbosa Fiuza respondeu que Gabriel criou uma PI para processar o caso. Maicon Barbosa Fiuza realizou testes e planeja fornecer um feedback positivo, sugerindo que, para chamados futuros, a equipe deve solicitar diretamente a abertura de um ticket para o time de Catóol ([00:00:00](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.y5chynkmkfdo)).
  - **Introdução ao Roadmap de CCB Mãe**: Guilherme Malinski iniciou a apresentação do roadmap, detalhando a necessidade de adaptar a estrutura atual para receber contratos de clientes com ou sem cartão de crédito, garantindo que ambos entrem na estrutura de CCB "mãe" ([00:04:31](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.pg3zgmbz8gce)). A equipe planeja utilizar a spike técnica conduzida por Natan Rodrigues De Oliveira para mapear todos os casos de uso, incluindo débitos, Interveniente Quitante (IQ) e garantidor ([00:05:45](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.8495ts2ftw01)).
  - **Estratégia de Arquitetura para CCB Mãe**: Renato Filippelli confirmou a decisão de modificar o fluxo atual para acionar o componente de BSP prevendo cenários sem cartão de crédito. Guilherme Malinski e Renato Filippelli alinharam que a CCB "mãe" deve ser centralizada, permitindo o gerenciamento de "topups" e a criação de CCBs "filhote" vinculadas, que conterão as condições específicas de cada operação solicitada pelo cliente ([00:07:04](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.hb4itvggb0m)).
  - **Processamento de CCB Filhote e Assinaturas**: Guilherme Malinski e Renato Filippelli discutiram que, em casos de inadimplência de cartão, uma CCB "filhote" é gerada automaticamente, embora o processo de assinatura ainda ocorra manualmente via caixa de e-mail. O grupo pontuou que essa estrutura está pronta, mas que o fluxo em produção ainda não foi totalmente testado devido à ausência de faturas não pagas até o momento ([00:08:32](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.skxit55eryv)).
  - **Diferenciação entre Topup Aditivo e Reestruturação**: Guilherme Malinski explicou a distinção entre os dois modelos de "topup": o aditivo, que gera uma nova operação independente, e a reestruturação, que cancela ou quita o empréstimo original para consolidar tudo em uma única CCB com um novo plano de parcelas ([00:09:49](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.pambv9xdoazz)). Natan Rodrigues De Oliveira questionou a parametrização desses contratos, e o grupo concluiu que essa definição será um requisito para a Low Application (LAAP) ([00:11:05](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.j02501kxn6qv)).
  - **Dependências da Low Application e Débitos**: O grupo debateu que a Low Application (LAAP) será fundamental para informar ao sistema quais contratos devem ser reestruturados ou se tratam de aditivos ([00:12:25](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.zh64vrvxrcoj)). Renato Filippelli explicou que um recurso chamado "débitos" na Low Application (LAAP) conterá as informações de contratos internos e externos, permitindo que o componente de contratos identifique a operação necessária ([00:14:23](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.r8n23bl0pb26)).
  - **Definição de Perfis Ouro, Débitos e IQ**: Guilherme Malinski detalhou os perfis de clientes: o "Ouro", que não exige comprovações adicionais; clientes com débitos, como multa, licenciamento, IPVA ou dívida ativa; e o IQ (Interveniente Quitante), que se refere a veículos financiados por outras instituições ([00:19:18](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.duoxp1ru0bgk)). Foi esclarecido que o processo de IQ é essencial para vincular o veículo à Creditas, exigindo que o valor seja quitado e abatido do crédito solicitado ([00:22:24](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.ns4rsxofaspu)).
  - **Fluxo de Garantidor e Quitação de IQ Interno**: Guilherme Malinski explicou que o perfil "garantidor" ocorre quando o veículo de um terceiro é utilizado como garantia no empréstimo ([00:24:49](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.2m5agjv6p53f)). Em relação ao IQ interno, a equipe notou que, na nova estrutura de CCB "mãe", a quitação ocorrerá sem a necessidade de um novo vínculo de gravame, visto que a garantia já estará atrelada à CCB "mãe" ([00:23:41](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.1pkqqpmnnqao)).
  - **Desembolso em Topups e Fluxos do Sistema Bancário**: Natan Rodrigues De Oliveira esclareceu que, para o "topup aditivo", é necessário implementar fluxos de desembolso no sistema do banco, visto que o fluxo atual de cartão de crédito não contempla essa funcionalidade ([00:31:58](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.hhrhpldexr1w)). Guilherme Malinski confirmou que a equipe precisa desenvolver essa capacidade para processar o desembolso corretamente, independentemente do tipo de topup ([00:33:06](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.zg4qn2mlqyre)).
  - **Responsabilidades Pós-Originação**: A equipe discutiu se alterações pós-assinatura, como datas de vencimento ou parcelas, deveriam ser de responsabilidade do domínio de contratos ([00:34:19](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.a7e74peslbd8)). Natan Rodrigues De Oliveira ressaltou que, atualmente, a responsabilidade do domínio termina após a ativação, mas Guilherme Malinski sugeriu que discussões futuras sobre a centralização dessas informações seriam benéficas ([00:35:12](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.3mpwhtes4tru)). Renato Filippelli reiterou que, independentemente da complexidade, a comunicação com as Unidades de Negócio deve ser feita exclusivamente via BSP Contracts ([00:36:18](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.51xdsk6va2ad)).
  - **Tratamento de Exceções de Endereço**: Guilherme Malinski mencionou o caso de clientes com residência divergente (UF divergente), que hoje é tratado manualmente via planilhas. Foi decidido que, para o escopo de contratos, essa informação deve apenas ser repassada, pois o tratamento de exceções não cabe ao domínio de contratos neste momento ([00:43:18](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.iblrtwoyevql)).
  - **Mapeamento de Tarefas e Planejamento Técnico**: Guilherme Malinski solicitou que Natan Rodrigues De Oliveira detalhe as necessidades técnicas, incluindo o que deve ser extraído da Low Application (LAAP), o esforço de desenvolvimento do time e as dependências junto ao time de Banking ([00:44:35](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.q2bbxdmk91x3)) ([00:52:51](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.q1yihsw8v3nh)). Essas informações serão fundamentais para a reunião de priorização agendada para o dia seguinte ou sexta-feira, facilitando o desbloqueio de ações com outros times ([00:45:37](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.cvc8aa4uozz4)) ([00:51:33](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.pooxzb6f2ozo)).
  - **Entregas do Segundo Trimestre e Backoffice**: Renata Dias Batista informou que a implementação da PI 3.0 da ClickSI está próxima da conclusão e deve ser finalizada até o dia seguinte, permitindo o início da criação das telas de assinatura ([00:55:07](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.qz7lom2p7obk)). Maicon Barbosa Fiuza iniciou a "spike" do backoffice para visualização de contratos e motivos de cancelamento, comprometendo-se a finalizar o mapeamento antes de suas férias ([00:56:11](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.5590nd5gee7m)). Guilherme Malinski reforçou a importância de manter o foco nas entregas de Q2 até o fim de junho ([00:57:08](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.vhmdq1mjweyu)).
  - **Priorização de Escopo e Fluxo de CCB Mãe**: Guilherme Malinski aborda a segmentação de novos perfis, excluindo aqueles classificados como "ouro", dentro do fluxo de CCB Mãe. Natan Rodrigues De Oliveira questiona qual item possui maior prioridade, sendo o backoffice ou a assinatura automática de faturas. Guilherme Malinski explica que o processo atual para faturas não pagas, que vincula a dívida à CCB mãe e gera uma CCB filhote, depende atualmente de assinatura manual por e-mail, e ressalta que não é possível realizar múltiplas tarefas de alta prioridade em paralelo ([00:58:48](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.5nka6mrlexkw)).
  - **Gestão de Riscos e Planejamento para o Segundo Trimestre**: Guilherme Malinski expressa preocupação com os riscos associados ao planejamento do segundo trimestre (Q2) e identifica que a criação das telas necessárias ainda não possui um esforço definido, exigindo a execução de um spike para mapear as tarefas necessárias ([01:00:00](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.ltlmqj85ej2g)). Guilherme Malinski sugere que, para manter um cronograma otimista, o esforço para o ajuste do contrato de CCB Mãe seja estimado em duas semanas ([01:00:59](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.b9cefgbqvyna)).
  - **Priorização de Desenvolvimento e Dependências**: Guilherme Malinski define o ajuste do contrato de CCB Mãe como a prioridade principal. Sobre a automação da assinatura de e-mails, Guilherme Malinski sugere que essa tarefa pode ser postergada ou cancelada, visto que o fluxo atual não impacta a nova esteira e a implementação poderia servir como um incentivo para a migração para a API9, ressaltando a necessidade de validar essa decisão com Tati ([01:00:59](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.b9cefgbqvyna)).
  - **Estratégia de Foco na Esteira Atual**: Natan Rodrigues De Oliveira e Guilherme Malinski concordam que a criação da interface de telas possui prioridade sobre as melhorias no backoffice. Natan Rodrigues De Oliveira argumenta que o esforço da equipe deve estar concentrado na conclusão da esteira atual para outros perfis antes de direcionar o foco para a migração para a nova esteira. Guilherme Malinski confirma que as prioridades imediatas, envolvendo o trabalho de Natan Rodrigues De Oliveira e Renata Dias Batista, serão focadas em CCB Mãe e outros perfis, deixando a definição do spike para as telas para um momento subsequente, quando os requisitos estiverem mais definidos ([01:01:54](https://docs.google.com/document/d/1l_Q2Un7Bk1iHh74-rzpDvJjRoXqh0DB6DkY1Ikkpxh0/edit?ouid=108913238464406425154#heading=h.7pvwwm2pa1dh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AmNCe7uFhoFh0yPyPofeDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 19 de mai. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí tarde.  
**Henrique Luiz Sousa:** Ô, aproveitando, deixa eu dar uma pergunta para vocês. Ô Renato, eu Gui, eu peguei uma sala aqui, se vocês quiserem colar aqui a gente TV.  
**Guilherme Malinski:** É mesmo.  
**Renato Filippelli:** Quero não.  
**Guilherme Malinski:** Tô indo aí.  
**Henrique Luiz Sousa:** Beleza, fica à vontade, cara. Tá, tá de boa. Eh, ia perguntar aquela trad que eles abriram lá de perfil ouro, aquilo lá já não já não seria para Catóol olhar ou ainda faz sentido a gente continuar atuando nisso?  
**Maicon Barbosa Fiuza:** que eu acho que vale com a TLO, eu acho que é até um ponto que o Gabriel tinha tinha levantado  
**Henrique Luiz Sousa:** Так.  
**Maicon Barbosa Fiuza:** que ele criou uma PI lá para processar esse caso, né? Aí como me marcaram, vou testar aqui para ver se deu bom. Aí eu até vou dar o feedback para ele que deu certo. Aí eu só tô Mas eu acho que dá pra gente reparar.  
**Henrique Luiz Sousa:** Uhum. Boa. E aí? Acho que Aham.  
**Maicon Barbosa Fiuza:** Uhum.  
   
 

### 00:01:45

   
**Henrique Luiz Sousa:** Mas aí nas nos próximos chamados a gente eh próximas vezes a gente pede para abrir um chamado  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** e direciona já para para Cató olhar.  
**Maicon Barbosa Fiuza:** Boa. Yeah.  
**Henrique Luiz Sousa:** áudio aí todo mundo ouve assim aqui.  
**Maicon Barbosa Fiuza:** E aí, gente?  
**Natan Rodrigues De Oliveira:** Tá com eco.  
**Guilherme Malinski:** Ação.  
**Maicon Barbosa Fiuza:** É,  
**Henrique Luiz Sousa:** Configuração é abri a configuração.  
**Maicon Barbosa Fiuza:** tá um pouquinho de  
**Natan Rodrigues De Oliveira:** Viste?  
**Maicon Barbosa Fiuza:** eco.  
**Natan Rodrigues De Oliveira:** Eu ouvi um cinco. E aí?  
**Henrique Luiz Sousa:** Oi,  
**Maicon Barbosa Fiuza:** É. Yeah.  
**Henrique Luiz Sousa:** Agora não tem.  
**Guilherme Malinski:** Alô,  
**Henrique Luiz Sousa:** Alô  
**Guilherme Malinski:** alô. Ah, pera aí. Então, é o meu som aqui. Ah, tem que abaixar aí.  
**Henrique Luiz Sousa:** aí agora que melhorou.  
**Guilherme Malinski:** Aí agora acho que melhorou. Melhorou.  
**Henrique Luiz Sousa:** Tá com eco.  
**Guilherme Malinski:** Tá com eco ainda ou não?  
   
 

### 00:04:31

   
**Henrique Luiz Sousa:** tá ainda.  
**Guilherme Malinski:** Tá ainda.  
**Renato Filippelli:** Não sei dizer.  
**Natan Rodrigues De Oliveira:** Não tô vendo mais não.  
**Guilherme Malinski:** Tá com hã,  
**Renato Filippelli:** Aparece quando a gente fala só.  
**Natan Rodrigues De Oliveira:** V. Ah.  
**Renato Filippelli:** Não, acho que não tá não.  
**Guilherme Malinski:** eu acho que agora acabou,  
**Renato Filippelli:** Alô,  
**Guilherme Malinski:** né?  
**Renata Dias Batista:** É, acho que agora foi.  
**Guilherme Malinski:** Boa, já foi embora. Beleza. Boa, galera. Deixa eu compartilhar a tela aqui, compartilhar toda a aba aqui que eu tô fazendo um desenho.  
**Natan Rodrigues De Oliveira:** Так.  
**Guilherme Malinski:** Mas vamos começar aqui pelo roadmap. Deixa eu abrir o certo aqui que é esse aqui. Deixa vocês aqui no boa. Eh, será que a gente quer passar pelos perfis, né? Perfis antes de mapear as atividades e ajud pode ser. Tá boa. Eh, galera, dada a reunião que a gente teve agora de pouco sobre CCB mãe e também os perfis que a gente vai precisar receber aqui em contíbitos e Q garantidor e o resto tá aqui em cima.  
   
 

### 00:05:45

   
**Guilherme Malinski:** Eu vou repassar aqui só para detalhar mais ou menos aqui e aí eu vou me basear na spike que o Natan tá tocando, que ele deixou aqui nos comentários também uma descrição técnica de cada caso aqui, tá? Só pra gente ir mapeando ali o que que a gente vai ter que fazer e quais são os cases que a gente vai ter em contrato aqui, tá? Então tem aqui embaixo o mapeamento técnico. Deixa eu esticar essa parada aqui. Beleza. Tá. Então na estrutura que a gente vai ter que adaptar para acontecer é o seguinte. Um cliente de autoecity, ele pode ou não ter um contrato de cartão, tá? Ele pode ou não ter um contrato de cartão. Independente se ele tem ou não o contrato de cartão, ele vai ter que entrar na estrutura de CCB mãe, certo? Isso até junho. Aí eles estão definindo a estratégia de qual que vai ser a arquitetura, se vai ser a atual ou se vai ser a nova, a antiga ou a nova, tá? Que vai passar esses perfis para cá. Beleza? Fala aí,  
**Renato Filippelli:** Na verdade já tá decidido, né?  
   
 

### 00:07:04

   
**Guilherme Malinski:** Renato.  
**Renato Filippelli:** na a gente vai ter que mudar a estrutura do fluxo atual para já chamar o componente de BSP prevendo cenários eh sem ser cartão de crédito. É  
**Guilherme Malinski:** Perfeito. E com o cartão também, certo? Os dois, tá?  
**Renato Filippelli:** é CCB mãe agora não atrelado mais a cartão e não somente nova  
**Guilherme Malinski:** uma um produto diferente,  
**Renato Filippelli:** arquitetura.  
**Guilherme Malinski:** todo mundo cria uma CCB mãe, né? Boa.  
**Renato Filippelli:** Todo mundo cria e todo mundo, a gente vai precisar ter o contexto de de gerenciar os topups ali  
**Guilherme Malinski:** Perfeito.  
**Renato Filippelli:** para no fluxo de receber mã também. M.  
**Guilherme Malinski:** Boa. E nesse fluxo de CCB mãe, esse cliente ele pode ter um IQ, pode ter débito e pode ser o garantidor, tá? E aí essas regras elas vão ser dessa filhote first lan aqui, tá? Depois eu vou detalhar no fluxo de baixo ali no outro desenho esse caso em específico, mas é só para detalhar. Uma vez que esse cliente que entrou no fluxo de CCB mãe, ele pede um crédito, então ele entra numa operação de crédito, a gente vai criar uma filhote first lancada a essa CCB mãe que vai ter todas as condições da operação que aquele cliente solicitou.  
   
 

### 00:08:32

   
**Guilherme Malinski:** Beleza? Se esse cliente ele tem um um contrato de cartão, uma vez que ele não paga a fatura do cartão dele, a gente vai gerar uma CCB aditivo, que ela nada mais é do que uma fatura não paga filhote, que vai ser vinculada a essa CCB mãe também. Eu tenho uma dúvida nessa parte. Isso hoje já tá implementado. Eh, cartões já fez essa essa parte da CCP filhote pro para uma fatura ou não? Já tem pronto eh toda essa estrutura, só não tem pronto a assinatura automática, tá beleza? Tá. Então eles já desenvolveram no caso de é que a gente não chegou lá ainda de não ter uma fatura não paga para realmente ver o fluxo em produção, tá? Mas uma vez que não pagou a fatura, ele já gera essa CCB filhote aqui de fatura não paga. Só que hoje para isso acontecer tem que ter uma assinatura e essa assinatura tá sendo manual lá pelo para uma caixa de e-mail, tá? Pelo que o Anderson me comentou comigo, vai ser dessa forma, beleza? Se esse cliente não tem um, enfim, aqui não importa mais se ele tem cartão ou não, mas se ele quer pedir um topup, ele pode ser de duas formas.  
   
 

### 00:09:49

   
**Guilherme Malinski:** Ele pode ser um aditivo ou ele pode ser uma reestruturação. Se ele quer um top aditivo, a gente só vem e cria uma CCB filhote vinculada a essa CCB mãe, fazendo o top aditivo. Tranquilão. Beleza. Aí também tem um modelo de top que é o topup reestruturação, que esse modelo ele é usado para não comprometer tanto a renda do cliente e ele poder pegar um valor a mais, porque a gente faz outro plano de parcela sobre o valor que ele quer me pedir e aí a gente consegue dar um pouco mais de dinheiro para ele sem comprometer a renda. Na prática, o que que é qual que é a diferença do aditivo e da reestruturação? o o aditivo, você não faz um novo plano de parcelas, você gera um outro uma outra operação com com conjunto de parcelas eh a mais, sabe? Eu não sei explicar, mas é tipo assim, ele é independente da outra. Eu tenho um primeiro contrato onde eu pago uma parcela de 1000, é criado um uma nova CCB com mais 300 de parcela. Aí ficam as duas CCBs no final, na prática, pro cliente, a parcela dele é 1300, mas a gente tem os dois empréstimos ali.  
   
 

### 00:11:05

   
**Guilherme Malinski:** Isso são dois empréstimos, exatamente, né? reestruturação, o empréstimo inicial ele é cancelado ou quitado, alguma coisa assim, e o segundo é criado. É tipo, é, é isso. Isso, a reestruturação, o top reestruturação, quando ele é chamado, ele mata tanto um top aditivo existente, caso tenha Uhum. caso tenha, quanto a primeira operação de first lan que ele pediu, tá? Tá? Assim, a gente gera apenas uma uma CCB aqui com top e reestruturação que contém o primeira operação de first lan que ele pediu e também o dinheirinho a mais que ele pediu agora nessa nessa operação, tá? E aí é um um plano de parcela só pros dois empréstimos, mas daí não é dois empréstimos, mas viram só porque viram um e aquele valor, né? Fala aí,  
**Natan Rodrigues De Oliveira:** Boa. Eh, falaram lá naquela reunião que a gente tava que a escolha desses contratos tem que ser  
**Guilherme Malinski:** Natã.  
**Natan Rodrigues De Oliveira:** parametrizada, certo? A gente vai fazer um MVP considerando todos os contratos menos a filhote de cartão, ou a gente já vai fazer a integração com auto de que a auto ou alguém precisa falar pra gente quais contratos serão reestruturados?  
   
 

### 00:12:25

   
**Guilherme Malinski:** Ato vai ter que falar.  
**Henrique Luiz Sousa:** auto vai tá pra Gente,  
**Natan Rodrigues De Oliveira:** Hum.  
**Guilherme Malinski:** Tá pra gente vai tem que falar porque entendi a  
**Natan Rodrigues De Oliveira:** Nesse nesse MVP.  
**Guilherme Malinski:** pergunta. É que tipo assim, é aí Natã, vê se eu entendi, tá? Também você tá perguntando se hoje a gente que ia ter que adivinhar qual que é a operação que tá chegando ou se alto ia falar: "Pô, isso aqui é um aditivo, pô, esse daqui precisa fazer uma reestruturação". É isso, né? Tá,  
**Natan Rodrigues De Oliveira:** Exatamente.  
**Renato Filippelli:** Aí vi low application.  
**Guilherme Malinski:** ele esteja aqui é quem é quem tá  
**Renato Filippelli:** O application que vai ter tem que ter as operações  
**Guilherme Malinski:** chamando isso,  
**Natan Rodrigues De Oliveira:** Quais contratos serão reestruturados?  
**Guilherme Malinski:** quem tá chamando parametriza isso na low application e a gente entende o que o que precisa,  
**Renato Filippelli:** ali.  
**Guilherme Malinski:** o que eles pediram, né?  
**Natan Rodrigues De Oliveira:** Mas esse nó  
**Guilherme Malinski:** Eu acho que esse é um eh essa  
**Natan Rodrigues De Oliveira:** existe?  
**Renato Filippelli:** Não vai ter que ser criado.  
**Guilherme Malinski:** parametrização a gente vai precisar repassar para quem for utilizar, né?  
   
 

### 00:13:18

   
**Guilherme Malinski:** Então a gente precisa mapear a para o top aditivo, né? Eh, eu preciso dessas informações e eu preciso de, sei lá, de um campo aqui tipo de top aditivo para que eu saiba como lidar com ela. Então, eh, e foi uma coisa até que o Aurélio pediu para para passar para ele depois a o que a gente precisa na Lapiabilizar esses perfis do nosso lado.  
**Natan Rodrigues De Oliveira:** Ah, beleza. Menos mal, porque assim são duas coisas, a gente tem uma discussão aberta para débitos e qus e aí teria essa também.  
**Guilherme Malinski:** Угуm.  
**Natan Rodrigues De Oliveira:** Então a gente tem duas dependências com a LAAP, visto que é final de junho, né? Mas de boa, já que tá tá mapeado, tá em paz.  
**Renato Filippelli:** Essa outra seria outro subrecurso, Nata, débitos tem a discussion e tem o quê?  
**Natan Rodrigues De Oliveira:** Tem a discussion e os contratos para ser  
**Renato Filippelli:** É que assim,  
**Natan Rodrigues De Oliveira:** reestruturado.  
**Renato Filippelli:** eh, os débitos são os contratos que o cliente vai fazer o ou aporte ou a operação, né,  
**Natan Rodrigues De Oliveira:** Ah,  
**Renato Filippelli:** que estão na LAP.  
**Natan Rodrigues De Oliveira:** verdade.  
**Renato Filippelli:** Então,  
   
 

### 00:14:23

   
**Natan Rodrigues De Oliveira:** Verdade.  
**Renato Filippelli:** acho que ele contempla esses dois, né?  
**Natan Rodrigues De Oliveira:** É uma coisa só. Verdade.  
**Renato Filippelli:** Não são todos os contratos do cliente,  
**Guilherme Malinski:** Que que é?  
**Renato Filippelli:** mas a gente tem um na Low Application, a gente chegou a criar um recurso chamado débitos, não lembro esse nome, certo? Mas ali contém todas os contratos internos e externos que aquela operação vai realizar, então seja AP, refinanciamento, enfim, vai tá tudo dentro da LAAP. Eu entendo que os contratos da operação, a BU vai precisar informar dentro desse recurso de débitos. IBSP contracts através do produto do Type vai identificar e vai fazer as operações  
**Guilherme Malinski:** Isso. Pensando em tops,  
**Renato Filippelli:** ali.  
**Guilherme Malinski:** tu tá falando para poder segmentar o top, se ele é aditivo ou reestruturação. É isso ou não? Não entendi.  
**Renato Filippelli:** Hum.  
**Guilherme Malinski:** Isso daí é sobre o quê? É sobre, você tá falando sobre débito de fortil  
**Renato Filippelli:** Não, não,  
**Guilherme Malinski:** normal.  
**Renato Filippelli:** não é fortil, mas eu não sei se tem algum algum campo que informa se é um um top, se é um aditivo ou uma reestruturação.  
   
 

### 00:15:33

   
**Renato Filippelli:** Hoje é o que o time de estruturação, reestruturação tá tocando, né?  
**Guilherme Malinski:** Isso aí. Acho que com certeza é um ponto que eu posso ver lá com a Amanda e com o Edu. Eh, se hoje a  
**Renato Filippelli:** vai ter o novo campo na lap type tem operation type.  
**Guilherme Malinski:** gente  
**Renato Filippelli:** Lá tem first low, restrutur e eh outro nome é estruturação e reestruturação.  
**Guilherme Malinski:** tá que eu tenho que falar  
**Renato Filippelli:** O que vale a pena a gente identificar ter que partir da gente, tá? Eh, isso o que que falta pra gente com base na lap fazer outros processos? Então, a gente vai falar paraas BU, ó, para BU no caso, né? Independente de operação, você vai ter que me mandar isso, essas informações e ela tem que estar na lap.  
**Guilherme Malinski:** Tá daqui. Deixa só ver aqui se se o notou alguma coisa. Bom, esse do Topapilha única, que é essa reestruturação, a gente precisa fazer isso aqui, ó. Eita\! Eh, rapidinho queria aproveitar eh, Maon e Renata, eh, esses perfis e tudo isso que a gente tá discutindo, eh, ele, isso tá claro para vocês?  
   
 

### 00:17:01

   
**Guilherme Malinski:** Vocês têm dúvida com com relação a algum algum ponto, alguma regra de negócio também?  
**Maicon Barbosa Fiuza:** Acho que por enquanto não. Acho que são superfis não ouro, né? A gente só pegava os que não tinham débito, essas coisas.  
**Renata Dias Batista:** É, eu diria que superficialmente deu deu para entender.  
**Guilherme Malinski:** Boa. Eh, se vocês tiverem dúvida, quiserem aproveitar para esclarecer, é importante, tá? Eh, e importante entender e não ter dúvidas, né? Eh, boa. Aí, galera, daqui eu tenho essas anotações aqui do Natã e aqui não tem quitação, tá? Eh, não vai ter mesmo, tá? Ô, Nat, aquilo lá que a gente tinha falado mesmo, que o Igor falou, tá? A Gabi tinha confundido o IQ falando com uma CCB. Então falava: "Eu tenho que quitar uma CCB quando eu for fazer uma reestruturação, vou ter que vincular de novo a garantia." E aí ela tinha entendido que eu ia precisar, mas na verdade não, tá? A gente usa a garantia sempre da mãe para vincular lá no gravame.  
   
 

### 00:18:19

   
**Guilherme Malinski:** E é apenas uma vez que é feito, a gente não precisa fazer nas filhotes aqui. Uma vez que eu mato uma e gera uma nova, eu não preciso, tá? Então aqui já não sei se tem aqui em top aditivo, depois a gente pode revalidar na Spike que eu acho que vai ter que voltar com ela, tá? Só para dar outro double check em cima aqui com esse novo contexto e aí mapear bem certinho o que que a gente vai precisar fazer aqui dentro de casa, tá? No top aditivo, no reestruturação. Aqui tá tá descrito, mas acho que a gente precisa um pouco mais a fundo, sabe? Do que que vai precisar fazer e aí a gente já mapear as tarefas também, sabe? pra gente levantar o número que vai ter do lado de contracts para atuar. A gente tenta mapear um o tempo que levaria para realizar esses ajustes aqui, tá? E isso tudo pensando também em débitos que eu não coloquei aqui, mas débitos e garantidor, tá? Como que vai ser? E aí garantidor, enfim, tem que ter alguma coisa lá na tela, pensando para ele também, enfim, eu consigo pensar em alguma coisa para apoiar aqui, tá?  
   
 

### 00:19:18

   
**Guilherme Malinski:** Mas só para detalhar isso um pouco melhor lá depois, tá? pra gente já sair com tarefa. É, eh, uma dúvida e e que ainda eu não assim bem o que significa, tá? Vamos lá. A gente, eu já vou aproveitar e vou desenhar aqui junto, tá bom? Beleza. Ó, em uma operação, vou fazer assim, ó. Em uma operação de first l de top. Top. Eu posso ter que eu tenho toque e de top eu posso ter aqui os seguintes perfis, tá? Eu posso ter o cara que ele tem, que ele é ouro, ou seja, que ele é isento de tudo. Ele não precisa me comprovar nada, nenhum documento. Ele não tem débito, ele não tem IQ. Daí eu vou explicar o que que é o IQ. Ele não tem nada. Ele é um perfil lindo, maravilhoso, não dá trampo e tem uma alta taxa de conversão. Do lado do ouro, eu tenho o cara que ele tem o débito. Que o que que é o débito? Ele é multa. Licenciamento.  
   
 

### 00:20:41

   
**Guilherme Malinski:** Nossa, tava ficando ruim aqui. Restrição também. Aí restrição não, restrição é outra coisa, é um bom ponto também, tá? Mas daí restrições ele nem chega em contrato, aí não atrapalha. Aí ele barra antes, sei lá, que daí é tem estado restritivo, tem o chassi que entra em restrição, se tá remarcado ou não. Mas aí é outra outro, mas é outro belo também. Aí o deve ter multa, licenciamento. Posso pegar minha cola aqui, tropa? Calma aí. Opa, pegar uma colinha aqui. É multa, IPVA, licenciamento e dividativo. Tá para cá. Multa, licenciamento, IPVA e dívida ativa. Esses são os débitos que a gente tem hoje, tá? E aí a gente tem o IQ. O IQ nada mais é do que a financiadora. nem é financiadora como que é o nome que é interanciadora do teu carro ou a B3 eh ou creditos interveniente que acredit boa interveniente interveniente que grande que nada mais é do que quando o seu carro tá financiado lá pela Volkswagen, sei lá, alguma empresa que financia, Creditas também tem lá o Fim que financia, o seu carro, ele tá vinculado àquela instituição.  
   
 

### 00:22:24

   
**Guilherme Malinski:** E para que eu possa pegar a garantia e vincular uma operação de crédito, eu preciso que o seu carro esteja no nome da Creditas. Eu preciso vincular o seu interveniente quitante a mim, Creditas. Uhum. Tá? Então esse processo de IQ ele acontece tanto quando você financia o seu carro ou quando você vai lá no site da AB3, que hoje é uma das nossas maiores concorrentes, e você faz uma intenção de uma operação de crédito. Hoje eles já vinculam o IQ para elas, que você tá com uma intenção. Então isso bloqueia todas as outras do mercado a tentar realizar uma operação de crédito porque é detectado um IQ com você. Entendi. E para isso acontecer, quando é esse de intenção, o cliente tem que ir lá na B3 e falar que não quer mais conseguir com a B3 e voltar com a gente. Agora, quando é um IQ já tem um valor quitante para você finalizar aquele interveniente quitante e liberar o seu carro da instituição, a gente consegue quitar do nosso lado. Uhum. Então o cliente vai lá na na no aplicativo da financiamento lá, não sei onde que ele pega isso, ele tem que pegar o boleto, mandar pra gente, a gente passa isso pro banquinho e o banquinho abate no valor de crédito o que ele tá pedindo e devolve o que sobra.  
   
 

### 00:23:41

   
**Guilherme Malinski:** Ah, beleza. Tá. Então é isso que é o IQ. Eh, eu preciso limpar o IQ para poder vincular acreditas no seu carro. E aí eu tenho garantia. Geralmente quando tá esse perfil IQ é um IQ de outra instituição financeira. Isso aí no top atual a gente tem o IQ interno hoje. Uhum. A gente tem o IQ interno e quando existe a reestruturação hoje é só para você entender, se não vai acontecer, a gente é melhor nem pensar até dor de cabeça, esse fluxo vai morrer, não vai existir, tá? Mas no I interno, que é quando o cliente já vinculou o carro dele aqui na Creditas e acontecia uma reestruturação, existia novamente o vínculo de Gravame, porque eu que tenho um contrato e tô vinculando de novo, entendeu? Então acontecia, só que como receber filho agora não vai acontecer mais porque ela tá mãe exato e pelo que eu vi ela gasta de fazer esse vínculo, acho que é 600 conto que gasta para vincular alguma coisa assim. É bem caro assim no geral, então é um dinheiro legal. Então dentro de first loan e topap, tá? Então isso aqui acontece nos dois, tanto em top não vai acontecer em topap mais.  
   
 

### 00:24:49

   
**Guilherme Malinski:** O o garantidor é quando o carro entra como garantia do empréstimo para uma outra pessoa. Isso, exatamente. É isso mesmo. Então donos não dono. Exatamente. É isso. É o não dono. Então quando ele pega o carro da Acho que tem um grau lá que a gente aceita, eu não lembro. Acho que não sei se é até terceiro grau, alguma coisa assim. Tipo, minha mãe quer um empréstimo e usa o meu carro como garantia. Aí vai sair no meu nome, eu sou garantidor, mas a dívida dela. Isso. Isso. Exatamente. Perfeito. É isso aí. Pro ouro. Deixa eu pegar esse esse bagulho aqui bonito. Pro ouro. Eu entendo que com cartão e sem cartão a gente tá OK. aqui se eu quiser muito, mas o Aurélio falou que eu nem preciso me preocupar com isso, então eu vou na dele no mais básico lá. A gente não precisa se preocupar com o front, com a tela de resumo de contrato, tá?  
   
 

### 00:25:52

   
**Guilherme Malinski:** Então a gente não precisa na lá na nossa tela de resumo atual avisar pro cliente que ele tá contratando um cartão em algum lugar. Não precisa. Ele falou que eu não preciso me preocupar com isso até que em algum momento a gente queira se preocupar. Eu pensei que era a questão de débitos também. Também, pelo que eu entendi, também. Então, enfim, aqui eu só vou pôr uma asterística só para eu que você falou agora, vou dar um double check lá. Mas é isso aí. O débitos eu não preciso me preocupar porque em algum momento o orquestrador lá ele, ALAP vai ter essa informação dos débitos e a gente consegue antes de gerar um contrato, de repente já avisar pro cliente lá em tela quanto que ele vai receber abatendo o valor que ele tá me pedindo, tá? Então não teor não não necessariamente precisa ser do componente de contrax. Isso dá pra gente fazer antes, tá? Então aqui eu não preciso me preocupar pro cara que tem débito. Pegar aqui a cola do Nutan. Não, ouro. A gente precisa disso aqui. Que que você falou? É isso, ô Renato, que não que já tá pronto ou não?  
   
 

### 00:27:07

   
**Guilherme Malinski:** Ou é outra coisa? Esse da discussion aqui tá aberto. Você tinha falado aquela hora que hoje vai ter um campo na lap que você vai passar o total de Era disso ou não?  
**Renato Filippelli:** vai ter um objeto que dá para listar todos os contratos que o cliente já tem paraa operação que ele tá fazendo agora. Então pode ter algum contrato que ele tá renegociando, que é alterado  
**Guilherme Malinski:** Não,  
**Renato Filippelli:** de  
**Guilherme Malinski:** de débito, de se ele tem débito lá, multa, licenciamento e  
**Renato Filippelli:** Ah,  
**Guilherme Malinski:** PVA.  
**Renato Filippelli:** isso isso na verdade já está num componente de assets. O componente de assets tem tem informações referente a a dívidas e débitos do veículo. Já tá associado na Lap também. tem essa  
**Guilherme Malinski:** E essa discussão aqui é o que, Nat,  
**Renato Filippelli:** informação.  
**Guilherme Malinski:** que você falou?  
**Natan Rodrigues De Oliveira:** É dos IQ IQ e débitos.  
**Guilherme Malinski:** Então, mas se a gente já tem na LAP, não tem discussion ou  
**Natan Rodrigues De Oliveira:** Eu entendi que a disc tava  
**Guilherme Malinski:** tem?  
**Renato Filippelli:** É,  
**Natan Rodrigues De Oliveira:** perto.  
**Renato Filippelli:** então vai ter na Lap com base nessa discussão.  
   
 

### 00:28:16

   
**Natan Rodrigues De Oliveira:** Ah, tá.  
**Guilherme Malinski:** Ah, tá.  
**Renato Filippelli:** A gente começou a discutir como que a gente entende e a gente já conseguiria implementar.  
**Guilherme Malinski:** Tá. Ah, beleza. Então, a gente precisa mapear para receber essas informações aqui em contrato, pra gente poder alimentar o template ali e fazer a emissão do contrato e mandar isso lá pro banquinho também, tá? esse valor aqui que eles vão fazer um double check no valor que tá chegando com a nova consulta para poder quitar os débitos do cliente, tá? Então tem isso aqui. Aí no IK é a mesma coisa, né? Eu acho. Só que daí, cara, aqui, p\*\*\*, que aqui é f\*\*\*, porque hoje o IK a gente coleta o boleto, mas o boleto não, não tem que ser é de contracts isso. Acho que não é de contracts, né? Acho que vai ficar com negócio, mas na esteira antiga não, no Ah, tá. Tá ligado? A gente vai mexer na antiga, vai ser alto que o time de cartões aqui vai ter que mandar. Então só vou mapear aqui, cara.  
**Natan Rodrigues De Oliveira:** Não, então, mas só um ponto, o IK interno vai ser mandado via também, né?  
   
 

### 00:29:32

   
**Natan Rodrigues De Oliveira:** o IQ  
**Guilherme Malinski:** Eh, eh,  
**Natan Rodrigues De Oliveira:** interno,  
**Renato Filippelli:** que sim.  
**Guilherme Malinski:** você tá falando, você tá falando do caso que ele financiou aqui pela Creditas e ele quer pedir um crédito também  
**Natan Rodrigues De Oliveira:** não? Ou top, reestruturação, né? Eh, quando a gente precisa quitar um  
**Guilherme Malinski:** no Não é que pensando novo não vai ter,  
**Natan Rodrigues De Oliveira:** contrato,  
**Guilherme Malinski:** entendeu? Quitação de quê? na nova estrutura aqui não vai ter equitação de quê? CCB mais,  
**Natan Rodrigues De Oliveira:** a gente não vai quitar contrato,  
**Guilherme Malinski:** entendeu?  
**Natan Rodrigues De Oliveira:** contrato de alto, CCB filhote normal e top aditivo.  
**Guilherme Malinski:** Eu vou quitar, mas eu não vou precisar vincular um novo IQ.  
**Natan Rodrigues De Oliveira:** Não. Então, mas o, quando eu falo que tá, eu tô falando em pagar o contrato. A gente tem que encerrar esse contrato com o fundo que comprou.  
**Guilherme Malinski:** Ah, tá. Sim,  
**Natan Rodrigues De Oliveira:** Aí, aí, aí ele vem,  
**Guilherme Malinski:** sim.  
**Natan Rodrigues De Oliveira:** ele vem como que interno.  
   
 

### 00:30:29

   
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** Hum. É mesmo, cara. Tá. Deixa eu pensar aqui. Entendi. Tá. Então aqui eu tenho. p\*\*\*, então aqui também é assim, cara. Calma aí, deixa eu só anotar aqui que é sem quitação e esse aqui  
**Natan Rodrigues De Oliveira:** О, Eu eu acho que tá anotado errado aí, cara. É porque topup aditiva a gente não faz quitação mesmo. O ponto que eu tinha anotado era desembolso,  
**Guilherme Malinski:** O topup. O que que você falou?  
**Natan Rodrigues De Oliveira:** o top aditivo.  
**Guilherme Malinski:** Hã?  
**Natan Rodrigues De Oliveira:** Eh, eu eu não tinha comentado sobre quitação, até porque aditivo a gente não quita realmente, mas geralmente a gente precisa fazer o desembolso pro cliente, né? Aí lá no banquinho o top aditivo, ele tá específico de cartão de crédito que não faz desembolso. Aí esse era um dos pontos que eu tinha comentado ali na spike, porque eu achava que a gente ia fazer inner source e tal, mas não é sobre quitação não, tá?  
**Guilherme Malinski:** Tô confuso ainda, mano.  
   
 

### 00:31:58

   
**Natan Rodrigues De Oliveira:** Não sei se ficou claro não. Ó, vamos lá. A gente tem dois tipos de top, né? O aditivo e o reestruturação.  
**Guilherme Malinski:** Tá  
**Natan Rodrigues De Oliveira:** O reestruturação ele é tipo um refinanciamento.  
**Guilherme Malinski:** sim.  
**Natan Rodrigues De Oliveira:** Então a gente vai ter que quitar os contratos para gerar um contrato novo que vai sobrescrever, né? Vai aglomerar os contratos em um só. O aditivo não. O cliente só quer um dinheiro a mais naquele contrato que ele tem aberto, certo? No aditivo, a gente precisa fazer um desembolso, porque o cliente tá pedindo um um valor extra. E aí lá no banquinho tá implementado pro aditivo sem desembolso, porque ele é específico do aditivo relacionado a cartão de crédito, fatura, fatura vencida, fatura não paga, entendeu? Aí o que que a gente tem, perdão, o que que a gente tem de dependência? No caso do aditivo filhote, a gente tem de dependência implementar no banquinho um fluxo de desembolso, só que não vai ficar com a gente, né?  
**Guilherme Malinski:** Tá, entendi.  
   
 

### 00:33:06

   
**Guilherme Malinski:** Tá. Então o filhote aditivo,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** eu não preciso quitar um IQ interno, eu só faço um aditivo e eu preciso realizar um desembolso.  
**Natan Rodrigues De Oliveira:** Não.  
**Guilherme Malinski:** O fluxo de desembolso a gente não tem no banquinho hoje e precisa construir, tá? Beleza? O de reestruturação, eu preciso quitar um IQ interno. Aí não preciso vincular novamente o Gravame porque a mãe já vai estar vinculada e com o desembolso também, certo?  
**Natan Rodrigues De Oliveira:** Então, esse caso, eu acho que pode ou não ter desembolso, né? Não, não sei.  
**Guilherme Malinski:** Eh, normalmente é, cara.  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** O o que não vai ter desembolso normalmente é alteração da data de validade lá da da que é data de vencimento da fatura do dele.  
**Natan Rodrigues De Oliveira:** Ah, entendi.  
**Guilherme Malinski:** Aí sim acho que não tem desembolso. A data de vencimento, a gente eh tem alguma ação do nosso lado,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** do lado de contex ou é totalmente fora, né?  
**Natan Rodrigues De Oliveira:** É pós  
**Guilherme Malinski:** Pósiginação,  
   
 

### 00:34:19

   
**Natan Rodrigues De Oliveira:** originação.  
**Guilherme Malinski:** tá? Parcela também é pós originação, né? a quantidade de se eles quiserem renegociar a parcela, essas coisas.  
**Natan Rodrigues De Oliveira:** Não sei te responder. Eu não sei se isso seria um tu seria um refinanciamento, né? Não sei te  
**Guilherme Malinski:** É, então é isso, é isso aí que você falou do se é com ou não se bolso.  
**Natan Rodrigues De Oliveira:** responder.  
**Guilherme Malinski:** Isso aí me pegou porque e se ele quer só trocar a parcela, né? Mas acho que não pode. Daí não é top, aí é reestruturação mesmo, aí é outra coisa, tá? Mas acho que é outra coisa, só para não confundir. Mas a a uma mais uma dúvida ainda com relação à data de vencimento. Na CCB filha a gente tem um campo de data lá, não tem? Esse campo fica desatualizado mesmo quando o cliente faz esse fluxo de via pós originação? Eu entendo que sim também,  
**Natan Rodrigues De Oliveira:** Eu entendo que sim,  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** porque  
**Guilherme Malinski:** Seja na seja na no contrato atual como na estrutura de CCB,  
   
 

### 00:35:12

   
**Natan Rodrigues De Oliveira:** ã se ele  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** se ele quer alterar a data de vencimento, não, ele passa pel um fluxo de assinatura. Ele passa pelo um fluxo só que não é atualizado do nosso lado. Isso é com pós-originação.  
**Guilherme Malinski:** Tá. Não deveria ser nosso.  
**Natan Rodrigues De Oliveira:** Então eu acho que não,  
**Guilherme Malinski:** Será?  
**Natan Rodrigues De Oliveira:** porque o os dados que a gente que a gente é responsável é mais até a assinatura, quando o cliente assina e paga, né? Quando o cliente assina e a gente paga e ativa o contrato, acabou. Nossa nossa responsabilidade acaba sobre o  
**Guilherme Malinski:** Mas será que esse pensando em futuro,  
**Natan Rodrigues De Oliveira:** contrato.  
**Guilherme Malinski:** tá? Não só agora, mas será que esse aditivo que ele assina, essas informações também não deveriam estar centralizadas dentro do nosso domínio?  
**Natan Rodrigues De Oliveira:** Não sei te responder, mano.  
**Guilherme Malinski:** Porque talvez eh é é gerado lá um um aditivo de contrato,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** ele vai ter assinatura e tudo mais, né? Então, pensando no histórico ali do contrato do cliente. Eh, e aí não para agora, mas acho que vale a gente eh conversar um pouco sobre esse tema no futuro.  
   
 

### 00:36:18

   
**Guilherme Malinski:** Tá bom? Não. Beleza. Tá. Então aqui, só para retomar aqui a gente vai ter que receber um IQ que externo. Quer falar, Renato?  
**Renato Filippelli:** Quero.  
**Guilherme Malinski:** Fala  
**Renato Filippelli:** Obrigado. Na dúvida se eu falo ou não,  
**Guilherme Malinski:** aí.  
**Renato Filippelli:** mas eh ainda reagindo ao que o Henrique trouxe, a ideia é a gente não expor a complexidade de BSP mãe, não, CCB mãe eh, para fora de BSP contract. Lógico, o banquinho vai precisar entender, a gente precisa comunicar com ele, mas as BU, a comunicação única tem que ser BSP contract. Então você tem alteração de contrato, mesmo se for uma assinatura automática, entendo que tem que tá de responsabilidade nossa. Talvez esse tema seja não tão prioritário como os demais, mas a gente tem que contemplar também.  
**Guilherme Malinski:** Eu vou deixar essa caixinha fora da parte branca aqui,  
**Renato Filippelli:** E aí?  
**Guilherme Malinski:** só pra gente lembrar dela depois.  
**Renato Filippelli:** E aí, só trazendo um pouco da uma dificuldade que eu tô tendo para enxergar o todo dessa nossa conversa versus o que a gente precisa até junho. Eh, eu acho que a gente tá levantando o as necessidades aqui pra gente entender se a gente consegue atender e precisar de ajuda de times ou de BSP ou de da esteira atual, né?  
   
 

### 00:38:01

   
**Renato Filippelli:** É, mas esse é o propósito,  
**Guilherme Malinski:** Boa.  
**Renato Filippelli:** certo?  
**Guilherme Malinski:** Isso é  
**Renato Filippelli:** Tá? Então acho que é bom a gente listar tudo que a gente tem dúvida e se for cair  
**Guilherme Malinski:** isso.  
**Renato Filippelli:** ou se a gente não sabe quem tocar, a gente alinha num com quando a gente for conversar com todos.  
**Guilherme Malinski:** Tá aqui vai precisar de ajuda do banquinho, tá, Renata? Principalmente aí, Nat tem até o fluxo da CCB mãe lá hoje, né, que a gente tem também que hoje tá sendo feito um aditivo lá no banquinho que precisaria corrigir, né, pensando em fluxo de CCB mãe, que é o que você comentou no Slack comigo. Então tem esse outro ponto que a galera teria que se adaptar lá para acontecer mais ou menos como que tá no desenho  
**Natan Rodrigues De Oliveira:** S. Yeah.  
**Guilherme Malinski:** aqui, né? Manter esse esse fluxo aqui, tá boa? Então, ó, só para detalhar aqui, então, no first l filhote, eu posso ter a quitação de um IQ externo e um IQ interno também, porque se ele tá com um carro financiado aqui pela Acreditas e ele tá pedindo um crédito, teoricamente eu vou ter que quitar o que ele tem com Acreditas para liberar o crédito para ele aqui também, para bater no valor.  
   
 

### 00:39:15

   
**Guilherme Malinski:** E aí eu preciso receber essa informação e mandar pro banquinho. Só que aqui eu não sei se é contract first lon. Eu acho que não. Ô Natã, hoje a gente trafega algum dado de que lá pro banquinho?  
**Natan Rodrigues De Oliveira:** Sim.  
**Guilherme Malinski:** A gente fala o que? Sim ou  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** não?  
**Natan Rodrigues De Oliveira:** não. É que assim, a gente não trafega alto, né? Porque alto não passa por aqui, mas consignado, por exemplo, a gente manda o ink interno, a gente manda o número do contrato, algumas outras informações que eu não tô lembrando, mas a gente trafega sim.  
**Guilherme Malinski:** Tá? Então,  
**Renato Filippelli:** Так. Yeah.  
**Guilherme Malinski:** o IQ externo a gente também teria que ter como receber aqui dentro de contraxe e repassar isso lá pro  
**Natan Rodrigues De Oliveira:** É, eu entendo que sim.  
**Guilherme Malinski:** banquinho.  
**Natan Rodrigues De Oliveira:** Aí seria por aqueles doock aí dis que o pessoal comentou ou não?  
**Renato Filippelli:** É, e acho que esse é o desafio, a gente entender não só o first loan dentro do componente BSP contras que a gente consegue  
   
 

### 00:40:08

   
**Guilherme Malinski:** Se  
**Renato Filippelli:** atender todos os tipos de proposta para autoeput e se faltar informação, a a base da verdade vai ser a LAP. Então a gente precisa entender o que que o banquinho precisa pra gente resgatar da lap e repassar para lá.  
**Guilherme Malinski:** E aí eu  
**Renato Filippelli:** Você você comentou, ô Gui, eh,  
**Guilherme Malinski:** tenho  
**Renato Filippelli:** perch, mas só recapitulando aqui, o nosso scopeo agora não tá só em fortilow, já tá para CCB mãe todos os cenários,  
**Guilherme Malinski:** Sim,  
**Renato Filippelli:** certo?  
**Guilherme Malinski:** sim. É, não é que eu tô, eu só separei aqui porque eu ia explicar o que que era um um no detalhe,  
**Renato Filippelli:** Ah, você tava numa caixinha de de FCH L.  
**Guilherme Malinski:** mas isso aí tem o do top aqui que, cara, é resumindo, é é mesma coisa, é vai ser o mesmo fluxo aqui, tá? Só que daí é a mesma coisa aqui, só não vai ter que externo aqui, né, no no topo, mas é a mesma coisa aqui. Aí aqui eu tenho aqui também. Então, só para então aqui no topup aí, calma aí rapidinho. Aí tem o garantidor.  
   
 

### 00:41:37

   
**Guilherme Malinski:** O garantidor é uma pessoa solicitante. Sol citante e a dona do ea local. Então aqui são duas assinaturas, tá beleza? no top aí aqui não é assim, mas enfim que aqui é um pouco diferente porque daí entra na estrutura de aditivo e reestruturação, mas acho que independente se é aditivo ou reestruturação, se ele tem débito, vai ter que informar o valor do débito lá também para poder ser quitado o débito. Antes de liberar o top, eu vou ter um IQ interno aqui. I externo eu não vou ter no topup porque a garantia é minha. Eu tô fazendo um topup para ele. Eu vou quitar o IQ interno dele sem precisar vincular novamente um gravando. Certo? Isso quando for estruturação, aí eu quito o IQ interno dele e também posso ter o garantidor seguindo lá em top. Top a mesma coisa que o outro. Eu acho que são esses todos os usas aqui pra gente. Não enxergam mais nenhum, tá? Tem a UF divergente lá, mas pelo que eu vi, isso daí é tratado normal aqui por contract. A gente só repassa o que a operação fez em autoecut paraa frente lá pro banquinho.  
   
 

### 00:43:18

   
**Guilherme Malinski:** Isso deveria ser uma informação. E como que vai passar isso hoje? Eu tô pensando aqui. O antigo fluxo de autocut, eles usam umas planilhas lá. E é o que a eu falei na reunião, ô Renato, isso é muito corner case que acontece hoje lá em alta, sabe? Esse perfil de UF divergente que ele tá com endereço de licenciamento diferente do endereço atual. Eles reportam isso pro banquinho via slack e um sheets lá. E aí eles já tentam tratar por lá quando o cliente não quer fazer um, não quer atualizar o endereço dele pelo pelo Detran. E aí teria que ajustar esse em alto também se quisesse um fluxo automático. Enfim, eu tô só pensando aqui junto, tá? Mas não sei se tinha que tá na lap isso, mas para contrax não influencia, mas para que o fluxo funcione como um todo, esse caso ele tá mapeado também, mas não é, acho que não é nosso aqui, mas só para deixar no jogo aí também. Boa, galera. Eu acho, eu acho que são todos só isso tudo, né? E aí, o que que a gente vai precisar fazer, tá? A gente vai precisar detalhar bem certinho o que que a gente vai ter que ajustar do nosso lado, o que que outro time teria que ajustar do lado dele.  
   
 

### 00:44:35

   
**Guilherme Malinski:** Aí a gente pode puxar conversas para isso aqui, tá? com o pessoal Natã puxou da última vez, mas dado essa nova definição aqui para, enfim, só para esclarecer também ali do IK que eu tive que perguntar ali do Gravam também, a gente precisa só mapear essas tarefas do que que a gente vai precisar ajustar aqui do nosso lado, tá? E aí eu vou criar lá, vou ajustar, não sei se eu crio uma nova ou se eu põe na mesma, não sei, detalhando melhor todos esses fluxos aqui, tá? pra gente já sair com quantas tarefas a gente vai ter que fazer em contrato para que esse fluxo aqui aconteça, tá? Para perfil ouro, IQ e garantidor. Beleza? Mapeando as tarefas ali já que a gente precisa fazer de ajustinho no back end ali aonde a gente precisa receber tal informação, qual que é a informação que eu tenho que receber. E aí aqui pensando bem no IK aqui que eu comentei do first que eu vou receber um IK externo, como que eu vou passar isso lá pro banquinho? Hoje a gente só pega o IK interno lá pelo número do contrato, mas como que eu pego um IQ externo também, já que o domínio é nosso para mandar pro banquinho?  
   
 

### 00:45:37

   
**Guilherme Malinski:** Então, pra gente pensar bem nesse fluxo aqui de como que a gente vai conseguir construir, mapear essas tarefas aqui e tudo que precisar de outro time e que nem o Natã fez mesmo ali, deixar bem claro ali, bem descrito pra gente poder envolver essas pessoas dos outros times aqui para apoiar, tá? O que a gente mais quer que o time do banquinho atue nas demandas que a gente vai precisar lá no banquinho para passar por esses perfis de contracts aqui, tá? Esses novos perfis. E aí, antes de você falar, Natã, a gente tem uma devolutiva dessa reunião ou na quinta ou na sexta. Eu só vou ver como que vai funcionar aqui. Se a gente conseguisse só finalizar esse mapeamento aqui com base no que você já pesquisou na tó melhor aqui nos uses tudo que a gente vai fazer do nosso lado, as tarefas que vai gerar e a dependência com outros times, que daí a gente apresenta nessa reunião, movimenta o pessoal para ajudar que que for precisar ser incluso aqui, né, fora do time de contrato, vai alinhar com o time de cartões, que é quem vai puxar toda a parte de integração do auto antigo comx. Então eles vão estar cientes aqui também do que a gente vai estar fazendo e faz essa devolutiva pra gente discutir lá se vai dar se vai dar tempo de entregar tudo em Q2 ou não, porque o prazo é até fim de junho.  
   
 

### 00:47:00

   
**Guilherme Malinski:** A gente tá com tudo isso daqui já pronto para receber os produtos ali, tá? Antigo de alta e os novos também, porque o que a gente fizer não é jogado fora. Fala aí, Nat.  
**Natan Rodrigues De Oliveira:** Boa. Só para aí, Michael e Renato, me corrigem se eu falar alguma coisa que vocês não concordem. Eh, mas só para acalmar o coração aqui, eu entendo que as as mudanças que vão que precisam acontecer aqui no Contrax, elas são muito muito escassas, assim, muito, é, são pouquíssimas mudanças, tá? Porque, por exemplo, essas informações, Gui, me corrija se eu tiver com entendimento errado. Essas informações elas são complementares. Então, eu tenho um first low, um cliente ouro, eu vou ter só a pessoa sem débitos. Aí eu posso ter um cliente first lowan que tem débitos, eu vou ter o carro e os débitos, eu vou aí eu posso ter também um um uma contrato com garantidor. Então essas informações elas são complementares. A gente não precisa ficar com uma lógica muito densa. A gente pode manter com a lógica atual que basicamente vai na Lap, pega tudo que tem na LP e constrói as informações aqui dentro de casa.  
   
 

### 00:48:08

   
**Natan Rodrigues De Oliveira:** A gente já tem a estrutura de débitos novamente, né? como a gente lida bastante com benefícios, a gente faz tudo para benefícios. Então, eh, reestruturação de benefícios, que ele chamam de refinanciamento, a gente já tem toda essa lógica, né? Eh, o que o trabalho principal vai ser pro banquinho, tá? Aí eu queria entender com vocês se vocês já têm o time que foi escolhido para fazer inner source lá ou se vai ser o time de banking, porque a gente precisa entender com quem falar sobre essas mudanças, tá? Eu tô colocando o Gabriel nas conversas que eu tenho aqui, porque ele é do banquinho, ele consegue me ajudar, tal, mas parece que esse tema não chegou lá, então não sei se eles vão se desprender para me ajudar a entender esses pontos. Eles também não têm contexto do que foi alterado para cartão de crédito. Eu notei isso hoje. Quem mais falou comigo foi o Igor, que fez inner sóce lá em banking com essa questão do cartão de crédito. Então eu só eu só queria pedir para eh nos passar nomes que de fato vão implementar lá no banquinho pra gente conversar com mais seriedade, porque a grande maioria das alterações é lá que vai ocorrer e não aqui em contracts, tá?  
   
 

### 00:49:20

   
**Guilherme Malinski:** Tá, duas dúvidas, Natã. Uma, o IK externo a gente precisaria desenvolver em conta, certo? essa estrutura porque ela não existe  
**Natan Rodrigues De Oliveira:** Então ela ela existe eh tipo,  
**Guilherme Malinski:** hoje.  
**Natan Rodrigues De Oliveira:** a gente consegue armazenar em banco, a gente consegue passar pro banquinho. O que não existe é buscar esse cara na Lap que a gente precisa implementar, mas é basicamente pegar o que tem na LAP e colocar dentro de casa.  
**Guilherme Malinski:** Tá? Aí o segundo ponto é paraa gente descobrir como que vai ser e quem vai ser que vai fazer esse ajuste lá no banquinho,  
**Natan Rodrigues De Oliveira:** Eu  
**Guilherme Malinski:** eu precisaria só ter mais ou menos detalhado aqui. Não sei se você vai saber também, mas o que que vai precisar ajustar lá no banquinho?  
**Natan Rodrigues De Oliveira:** sei por cima.  
**Guilherme Malinski:** Tá? Porque daí de cada perfil a gente deixar claro ali que vai precisar de um ajuste lá no banquinho. A gente faz a devolutiva nessa agenda que eu comentei que ou é amanhã ou é na sexta, tá? dia, pô, pro perfil que tem débito e perfil que tem IQ aditivo com desembolso, precisa ter um ajuste no banquinho.  
   
 

### 00:50:31

   
**Guilherme Malinski:** Uma vez que eu mando essa informação na LAP do jeito tal, o banquinho vai entender isso do jeito tal e vai desfazer o desembolso. Então, precisa realizar um ajuste nesse fluxo, porque isso não existe, sabe? Acho que de cada um igual igual tá naquela planilha, acho que só complementar mesmo com o us que a gente tá desenhando e o que que vai precisar ser feito,  
**Natan Rodrigues De Oliveira:** Boa. Ô, ô, Henrique,  
**Guilherme Malinski:** sabe?  
**Natan Rodrigues De Oliveira:** só para eu reagir aqui antes de você comentar, ô Gui, esse é um dos pontos que eu queria ajuda do do pessoal que vai implementar no banquinho, porque eh não são ajustes simples.  
**Guilherme Malinski:** Tá, tá.  
**Natan Rodrigues De Oliveira:** O pessoal de cartão de crédito fez uma implementação muito específica para para cartão mesmo, né? eh CCB mãe com cartão de crédito. Então assim, precisa mudar todo um mindset ali de código que eles implementaram para poder viabilizar esses novos topups. Esse que é o ponto. Eu tenho assim uma uma noção do que precisa ser feito, mas eu preciso de alguém que realmente vai colocar a mão no código para me ajudar a desenhar isso aí,  
**Guilherme Malinski:** Bom,  
**Natan Rodrigues De Oliveira:** falar o que que de fato precisa ser necessário.  
   
 

### 00:51:33

   
**Guilherme Malinski:** acho que eu é, acho que eu consigo ajudar aqui um pouquinho também, né? Eh, o, eu tô em conversa com o Anderson e ele quer puxar uma agenda com o pessoal de de banquinho para tentar priorizar lá do lado deles essa essa alteração, mas ainda não tá bem definido. Vai ser ou vai ser banquinho ou vai ser o pessoal de cartões que vai atuar. Eh, então vai ser ou o Igor ou, né, ou lá de cartões, ou no melhor cenário o pessoal do banquinho mesmo. Então, esse é o primeiro ponto. Eh, agora a gente tem eh ele, o Anderson marcou uma agenda para falar um pouquinho ali da mais técnico, né, do que do que vai ser preciso em cada arquitetura, né? Então, acho que tá para amanhã às 5: da tarde, se eu não me engano. Então, eh, aí eu queria já pedir para você, Natã, eh, uma ajuda pra gente mapear o que que o que nós precisamos, né, bem ao máximo de detalhes no que no que tá dentro do nosso domínio, né, mas o que nós precisamos de informações na LAP para viabilizar eh qualquer cada um dos perfis, né, tentar entender um pouquinho o nível de esforço que nós temos do nosso lado.  
   
 

### 00:52:51

   
**Guilherme Malinski:** Ah, beleza. Eh, vai ser pequeno, mas a gente pequeno significa que a gente precisa de dois devs até o até o fim de junho. Pequeno significa que um dev faz em em duas semanas. A gente tentar ter uma visão, eu sei que é é um pouco complicado, mas tentar aprofundar um pouquinho mais essa visão de de esforço, né, do que tá dentro do nosso contexto. E você me passou algumas atividades que precisam ser executadas no banquinho, né? Eh, eu sei que você não tem não a fundo ali e eh o dentro do domínio do banquinho, né, você não tem tanto domínio, mas eh o que você conseguir de informações que ajude eh vai servir como input pra gente já levar, né, nessa conversa de priorização com o banquinho e cartões também. Então, se você conseguir, por gentileza, eh, listar esses três pontos aí, né? o que precisa na Lap, o que o o esforço do nosso lado e o que precisa no banquinho já vai ser um input muito importante pra gente eh ajudá-la no desbloqueio dessa dessa tarefa e facilitar a priorização nesses outros times.  
**Natan Rodrigues De Oliveira:** Quanto que vocês precisam?  
**Guilherme Malinski:** Quinta vai ser um papo de arquitetura,  
   
 

### 00:54:11

   
**Natan Rodrigues De Oliveira:** Quinta  
**Guilherme Malinski:** né? Não, o papo de arquitetura é amanhã no fim do dia. Se você conseguir antes, acho que ajudaria antes dessa agenda.  
**Natan Rodrigues De Oliveira:** antes dessa agenda aí.  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** Beleza, beleza.  
**Guilherme Malinski:** beleza.  
**Natan Rodrigues De Oliveira:** Eu vou correr atrás aqui e vou ver com o Igor ali também que ele ele manja um pouco mais. Eu vou sentar ali com ele amanhã ou ainda hoje,  
**Guilherme Malinski:** Boa.  
**Natan Rodrigues De Oliveira:** se Mas beleza,  
**Guilherme Malinski:** Beleza.  
**Natan Rodrigues De Oliveira:** eu entrego  
**Guilherme Malinski:** Mas eh, tá, mas eh dentro do banquinho você,  
**Natan Rodrigues De Oliveira:** sim.  
**Guilherme Malinski:** nesse momento não precisa se aprofundar tanto, tá? É, pode ser mais superficial mesmo, mapeando ali as ações, as coisas que precisa, tá tudo bem, né? Aí o time que for que for tocar isso vai precisar se aprofundar e a gente vai ter outras dispensas. Acho que não precisa entrar tanto nesse mérito agora, mas é mais a gente ter essa visão do do dos pontos que são necessários, né, do lado de lá.  
**Natan Rodrigues De Oliveira:** Beleza. Aí, só uma pergunta que eu tinha anotado aqui também,  
   
 

### 00:55:07

   
**Guilherme Malinski:** Beleza?  
**Natan Rodrigues De Oliveira:** eh, com isso, a gente não vai despriorizar nenhuma entrega que a gente tem, assinatura automática,  
**Guilherme Malinski:** Boa.  
**Natan Rodrigues De Oliveira:** backoffice,  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** tela.  
**Guilherme Malinski:** esse era o próximo ponto que eu até pedi pro Gui repassar primeiro os perfis para ficar mais claro para todos nós o o o esforço e as coisas que nós teríamos que fazer. E agora acho que vale a gente repassar as entregas que a gente tem e discutir sim o que a gente consegue ainda fazer em Q2, né? Boa. Vamos lá, então. Eh, a Renata, ela tá tocando essa tarefa de implementar PI 3.0 aqui da ClickSI, que é o que ela tá puxando agora. Aí, você tem, você tem noção de mais quanto tempo finaliza essa PI3.0 aqui para já começar a criação da  
**Renata Dias Batista:** Eh,  
**Guilherme Malinski:** tela?  
**Renata Dias Batista:** eu já fiz alguns testes da station, já corrigi algumas coisas e aí eu tô no no último passo que é realmente conversar ali com a Clix, já pedi uma ajuda do Nathan pra gente poder tentar agilizar essa parte. Então, eu acredito que até hoje, nossa, hoje é terça-feira ainda, tô achando que já era sexta.  
   
 

### 00:56:11

   
**Renata Dias Batista:** Eh, que até amanhã, no máximo ali. Depois amanhã a gente já finaliza isso com tudo pronto,  
**Guilherme Malinski:** Tá, eu vou esticar aqui até aqui mais ou menos e aí a gente finalizando essa a  
**Renata Dias Batista:** testado.  
**Guilherme Malinski:** gente já desbloqueia para começar a criação das telas aqui de assinatura e a tela de sucesso que a gente vai ter. Beleza?  
**Renata Dias Batista:** M.  
**Guilherme Malinski:** Aí, show. Esses duas tem que tem que ser Q2 também. Tem nessa criação, sim. Tá aí. Bom, eh, outro prioritário é o backoffice, tá? A gente tem que ter a nossa tela de contrato lá para visualização e o motivo de e cancelar e o motivo do cancelamento do contrato, tá? E também refletindo todos os status lá. Essa tarefa ela já tá aqui em para puxar, tá? Spike não tá?  
**Maicon Barbosa Fiuza:** Boa, boa. Comecei já dar uma olhada nesse cara hoje.  
**Guilherme Malinski:** Ah,  
**Maicon Barbosa Fiuza:** Eu só não consegui vincular no nosso quadro,  
**Guilherme Malinski:** tá bom.  
**Maicon Barbosa Fiuza:** mas essa daqui,  
   
 

### 00:57:08

   
**Guilherme Malinski:** Tá,  
**Maicon Barbosa Fiuza:** deixa eu mandar no chat aqui.  
**Guilherme Malinski:** manda aí para mim, depois eu arrumo ela aqui.  
**Maicon Barbosa Fiuza:** Uhum.  
**Guilherme Malinski:** Câmera? Ah, é que ela tá em épico. Tem que abrir uma spike no principal.  
**Maicon Barbosa Fiuza:** Ah. Uhum.  
**Guilherme Malinski:** Eu posso posso copiar esse contexto aqui e aí eu abro uma spike ali, tá?  
**Maicon Barbosa Fiuza:** Mas não precisa preocupar não. Qualquer coisa eu abro aqui também. De  
**Guilherme Malinski:** Tá bom, demorou. Você pode pegar aqui o Tub,  
**Maicon Barbosa Fiuza:** boa.  
**Guilherme Malinski:** que é o fluxo esperado aqui para fazer esse mapeamento dentro da spike e desbloquear as tarefas. E aí as tarefas a gente vincula dentro desse mesmo eco aqui que é o entregável, tá? Ô,  
**Maicon Barbosa Fiuza:** Beleza.  
**Guilherme Malinski:** só um um uma dúvida. Eh, tem tempo hábil para você concluir isso antes de sair de férias?  
**Maicon Barbosa Fiuza:** Sim, sim. O spike eu consigo, então eu consigo deixar mapeado que a gente tem que fazer,  
   
 

### 00:57:59

   
**Guilherme Malinski:** Consegue?  
**Maicon Barbosa Fiuza:** as atividades tudo pronto. Aí quando voltar eu posso já atuar  
**Guilherme Malinski:** Beleza,  
**Maicon Barbosa Fiuza:** nela.  
**Guilherme Malinski:** beleza, beleza, beleza. Então vou consider, Mar, você é de férias.  
**Maicon Barbosa Fiuza:** Sai aí eu volto dia,  
**Guilherme Malinski:** É,  
**Maicon Barbosa Fiuza:** deixa eu ver aqui certinho, dia 8.  
**Guilherme Malinski:** são duas semanas, né? É. Tá bom. Porque daí, ó, se você conseguir mapear essa semana aqui, a fazer essa spike do que de como que a gente vai fazer esse desenvolvimento,  
**Maicon Barbosa Fiuza:** Isso.  
**Guilherme Malinski:** se a gente já consegue até, eu sei que vai ser f\*\*\*, mas se der para puxar o refinamento, a gente consegue puxar também sobre essas tarefas que a gente tem que fazer e já desbloqueia para puxar logo na semana que vem o backofice aqui também. E aí sem sem ter que ter a dependência de esperar você voltar de repente para tocar tudo aqui, tá boa?  
**Maicon Barbosa Fiuza:** Beleza.  
**Guilherme Malinski:** Aí a gente tem esse cont outros segmentos que eu vou colocar aqui.  
   
 

### 00:58:48

   
**Guilherme Malinski:** Eu vou colocar outros segmentos é bonito, né? E CCB mãe, vou colocar aqui, tá? Então a gente tem uns outros segmentos que são os outros p perfis aqui, pô. Aí contrax outros perfis que tudo que não é ouro com o fluxo de CCB mãe aqui também tá. Fala aí na  
**Natan Rodrigues De Oliveira:** Ô, só uma pergunta, eh, o que que é mais prioritário? O backofice ou assinatura  
**Guilherme Malinski:** boa.  
**Natan Rodrigues De Oliveira:** automática?  
**Guilherme Malinski:** Esse aí cara eu vou ver ali com a Gabi, porque que que tá acontecendo hoje, tá? O que eu comentei, uma vez que uma fatura não é paga, já tem a estrutura que vincula essa fatura não paga a CCB mãe, gerando uma CCB filhote, fatura não paga. E aí hoje isso é mandado para uma caixa de e-mails na qual existe uma assinatura manual, tá? Então, eh, se isso for, é, que não vai dar para paralelizar três coisas de jeito nenhum, tá? A cria, esses aqui são bem bem prioritários, tá? E cara, talvez eu puxaria mais aqui pro fim do mês, sabe?  
   
 

### 01:00:00

   
**Guilherme Malinski:** Esse daqui, cara, é que ele é bem importante também, pensando em cartão, mas cara, se ele for um blocker aqui, a gente vai ter que derrubar alguma coisa, sabe? E que seja esse daqui. É, eu já tô vendo com bastante risco tudo que a gente tem para para Q2. É.  
**Natan Rodrigues De Oliveira:** É,  
**Guilherme Malinski:** Porque,  
**Natan Rodrigues De Oliveira:** então eu ia Ah,  
**Guilherme Malinski:** ó,  
**Natan Rodrigues De Oliveira:** manda aí, Gu.  
**Guilherme Malinski:** não imagina porque, ó, eh, considerando que é que a criação da tela não vai ser duas semanas, eu acho. Não sei como que, como que é o esforço. Não, a gente não fez nada aqui ainda. Não sei. É criação das telas, a gente ainda tem um spike para puxar também. Tem, tem um spike para puxar. Então, dessa spike aqui vai sair as tarefas, dá pra gente criar as telas e aí já vai um tempinho aqui, né? Uhum. Tá bom, cara. Eu posso ver iso do backoffice, tá? Também, ó. Vamos ordenar aqui, ó, que eu acho que fica melhor para enxergar.  
   
 

### 01:00:59

   
**Guilherme Malinski:** O principal é o contrato todo mundo CCB, mãe. A gente precisa ajustar do nosso lado e deixar tudo pronto, tá? Então aqui eu vou pôr, vou vou diminuir o tempo só para eu ficar mais otimista. Duas semanas, tá? de esforço, considerando que a gente mapeia essa semana que tem que fazer e aí a gente já puxa aqui na outra semana, caso dê tempo da gente mapear tudo. O segundo que não pode deixar é o da cria. p\*\*\*, esse daqui também é outro cara que de repente a gente pode derrubar porque hoje tá cegando no e-mail não tem tanto impacto, sabe? Pode ser que ele é um não ia usar como benefício para outras  
**Natan Rodrigues De Oliveira:** Pô, faz sentido,  
**Guilherme Malinski:** pessoas fazerem alguma coisa para migrar paraa PI9. É.  
**Natan Rodrigues De Oliveira:** mas é assim,  
**Guilherme Malinski:** E esse aí já não tá não tá sendo esperado pela esteira nova.  
**Natan Rodrigues De Oliveira:** eu entendo  
**Guilherme Malinski:** Tá. Mas daí eu tenho que falar com a Tati lá, né? Se for um Não tem, cara.  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** Bom, eu acho que essa tela se na minha opinião, né?  
   
 

### 01:01:54

   
**Guilherme Malinski:** Ela é mais importante do que o backoffice. É, eu também acho, sabe? Eu também acho, sabe? Só que o p\*\*\* cara que o aí a gente quer falar na que que você fala saindo  
**Natan Rodrigues De Oliveira:** Se eu esquecer. Não, não. Então, uma coisa que eu ia que eu ia até comentar sobre a assinatura em tela é como como a gente vai est focado, a gente vai est focado na esteira atual ali com outros perfis. Eu não sei se a gente poderia colocar um pouco mais pra frente, porque o o o foco agora em teoria é é este atual, né? Tá todo mundo movido para concluir a esteira atual. Aí só depois que eu entendo que a galera iria pensar na migração paraa nova esteira.  
**Guilherme Malinski:** Ó, eh, eu acho que é um plano interessante a gente concentrar os nossos esforços. A R tá fechando a essa essa parte agora da PI. A gente concentra os esforços nessa parte da CCB Manha e outros perfis e a hora que a gente focando ali, né, o Natan e a e a e a Renata semana que vem e a gente tá, eles estão vendo e aí a gente assim que tiver bem definido e entender, a gente puxa alguém para fazer o spike das telas. Pode ser. Eu vou mandar ali assim que tá galera. O pessoal bateu na porta aqui, daí a gente já vai se falando por lá. Mas a gente vê de certinho, eu vou avisando vocês, tá?  
**Natan Rodrigues De Oliveira:** Fechou, fechou.  
**Maicon Barbosa Fiuza:** Fechou,  
**Renata Dias Batista:** Beleza.  
**Maicon Barbosa Fiuza:** gente.  
**Natan Rodrigues De Oliveira:** Valeu, gente.  
**Maicon Barbosa Fiuza:** Lou.  
   
 

### A transcrição foi encerrada após 01:04:27

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
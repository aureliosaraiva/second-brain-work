# ð Observações  

 mai. 6, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MDZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?usp=drive_web&tab=t.5oa35pnafqtz) 

  
  

### Resumo

Revisão de débitos técnicos com ajustes operacionais e alinhamento do planejamento estratégico da equipe.  
  
**Correções técnicas e assinaturas**  
Implementado ajuste para falhas de pagamento em leilões e corrigido status de assinaturas no painel. O reprocessamento de contratos pendentes foi concluído com sucesso.  
  
**Gestão de épicos técnicos**  
Decidido o fechamento do épico de adequação MFE para evitar contagem desnecessária. Iniciada a automação de documentações pendentes como débito técnico.  
  
**Planejamento estratégico e revisões**  
Reagendada a reunião de planejamento para 15 horas para revisar a visão estratégica e validar alterações de produção. Itens de redesenho seguem em revisão e testes.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Iniciar Documentação: Começar a trabalhar no débito técnico de documentação automática.
  - \[Guilherme Malinski\] Revisar PR: Realizar revisão do Pull Request de documentação automática.
  - \[Natan Rodrigues De Oliveira\] Abrir PRs: Abrir Pull Requests para criação de assinatura e redesenho.
  - \[Natan Rodrigues De Oliveira\] Corrigir Bug: Ajustar erro de produção inserido no novo endpoint de busca por ID de plataforma.
  - \[Natan Rodrigues De Oliveira\] Ajustar Templates: Fazer ajuste no banco de dados para melhorar visibilidade dos templates, registrando BU e produto.
  - \[Guilherme Malinski\] Revisitar Plano: Revisitar o plano para trazer a visão estratégica da equipe e focar em tarefas.
  - \[Guilherme Malinski\] Apresentar Contratos: Apresentar atualizações de contrax para Gabi.
  - \[Guilherme Malinski\] Remarcar Reunião: Remarcar a reunião de planejamento para as 15h00 (3 PM) até 16h00 (4 PM).

  
  

### Detalhes

  - **Ajuste de Pagamento e Reprocessamento de Contrato**: O ajuste de um problema de pagamento que estava falhando e causando o cancelamento de um \*leilão\* foi implementado e o \*code review\* está em andamento, abordando um débito técnico. O ajuste garante que um \*reject\* não cancele mais o \*leilão\* quando o pagamento falha, e o reprocessamento de um contrato parado foi concluído com sucesso ([00:00:00](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.lpdpb85ravue)).
  - **Atualização do Status de Assinatura**: Foi feita uma correção no painel (\*dash\*) para atualizar corretamente o \*status\* da tabela \*signature\*, que antes permanecia como \*ongoing\* mesmo após a assinatura ser concluída. Este ajuste já está em \*stage\* e corrige a base de dados, garantindo que o \*status\* seja atualizado corretamente ([00:03:08](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.j0sllbw51ply)).
  - **\*\*Documentações Automáticas (\*Débito Técnico\*)\*\***: Foi assumido o débito técnico de automatizar as documentações do projeto, conforme solicitado anteriormente. O SPEAKER\_1 puxou o card na parte da manhã e ele será movido para \*Doin\*, e foi solicitada uma revisão do Guilherme Malinski por ser um dos mais interessados no tema ([00:03:08](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.j0sllbw51ply)).
  - **Fechamento do Épico de Adequação MFE**: O épico de invalidez de adequação do MFE pode ser fechado para não ficar contabilizando desnecessariamente. Se houver algum \*bug\* relacionado no futuro, um novo card de \*bug\* será aberto separadamente ([00:04:17](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.yar8ap3zwk2v)).
  - **Adequação Nova Foiame e Reunião de Revisão**: O épico de adequação \*Nova Foiame\* está com a Renata, que planeja realizar uma reunião na parte da tarde para revisar todas as mudanças implementadas. O objetivo é validar as alterações para que possam ser colocadas em produção e integradas à \*master\* ([00:04:17](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.yar8ap3zwk2v)).
  - **Revisão e Testes de Criação de Assinatura e Redesenho**: Natan Rodrigues De Oliveira está revisando e testando dois itens relacionados à criação de assinatura e ao redesenho. Eles pretendem abrir o \*PR\* desses itens hoje para colocá-los em produção, e um dos itens já foi fechado no dia anterior ([00:05:08](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.qbaw8y9felp0)).
  - **\*\*Correção de \*Bug\* e Melhoria de Visibilidade de \*Templates\*\*\***: Foi identificado um \*bug\* inserido em produção, que já foi contornado, mas necessita de um \*fix\* real. Uma melhoria adicional será feita para melhorar a visibilidade dos \*templates\*, que atualmente não possuem um registro claro de qual BU ou quando foram atualizados. O ajuste facilitará a visualização de quais \*templates\* estão em uso e a qual produto eles pertencem, o que também auxiliará na implementação do redesenho ([00:05:08](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.qbaw8y9felp0)).
  - **Reagendamento da Reunião de Planejamento**: Maicon Barbosa Fiuza avisou que se atrasaria para a reunião de planejamento das 14h00 devido à devolução das chaves do antigo apartamento e acompanhamento de vistoria. Guilherme Malinski remarcou o planejamento para as 15h00 às 16h00, o que também ajudará, já que a Renata não está disponível às 14h00 ([00:06:20](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.qxvwr86g5ksg)).
  - **Visão Estratégica do Time**: Guilherme Malinski planeja revisitar a visão estratégica do time e apresentar o foco principal na reunião de planejamento reagendada para mais tarde. Eles também irão trabalhar juntos nas tarefas de \*Contratos\* e trazer novas tarefas pendentes ([00:06:20](https://docs.google.com/document/d/1AgMVN2C-21N0EuWEiYfcWCHW_8vBxPUma1zVHXA2vGo/edit?ouid=108913238464406425154#heading=h.qxvwr86g5ksg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qrsa7l_vhtXz0LSa6tciDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 6 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** Ah. M.  
**Erika Miwa Takahama:** Bom dia,  
**Maicon Barbosa Fiuza:** Dia, gente.  
**Guilherme Malinski:** E aí, galera?  
**Erika Miwa Takahama:** E aí, Yeah.  
**Guilherme Malinski:** Bom dia, M.  
**Natan Rodrigues De Oliveira:** Eh, bora lá. Acho que dá para começar.  
**Guilherme Malinski:** Bora.  
**Natan Rodrigues De Oliveira:** Compartilha  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** aqui, tá? Pequenas revoluções. Temos cards, tem um code review em do ambos com micon. Quer comentar,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** mano?  
**Maicon Barbosa Fiuza:** Como é que tá aquele do drone ali primeiro? Ah, aquele lá é daquele que a gente comentou ontem no final da daily, né, que a gente teve um papo à tarde, que foi aquele ajuste que a gente fez de quando vinha, falhava o pagamento, né, a gente tava dando um reject lá na LAP, né, aí o pessoal já tava cancelando o leitad,  
**Natan Rodrigues De Oliveira:** Так.  
**Maicon Barbosa Fiuza:** a gente subiu esse ajuste para não ocorrer isso mais. E também já fez o reprocessamento ontem mesmo do contrato que tava parado aqui, a gente mandou pra LOL.  
   
 

### 00:03:08

   
**Natan Rodrigues De Oliveira:** Deu tudo certo.  
**Maicon Barbosa Fiuza:** Tudo certo, bordado com sucesso. Ah,  
**Natan Rodrigues De Oliveira:** Вот.  
**Maicon Barbosa Fiuza:** esse do do tá em COD review, eu aproveitei para mandar para corrigir esse cara, porque esse daí ele é do painel lá do dash. Aí eu já fiz o dash ali, tá? Em stage. Deixei até o link ali depois se vocês quiserem dar uma olhadita. Aí como eu vi que a gente não tava atualizando também o status da dessa tabela signature, então mesmo quando tava já tudo assinado ficava em ongoing, eu aproveitei fal, ah, vou implementar esse cara aqui rapidinho e já p aí também para ficar correta a nossa base de dados. Aí eu abri peg também.  
**Natan Rodrigues De Oliveira:** Este aqui, né? Boa. Bora lá. O aí tem um Ah, esse esse sentiu do você ainda não  
**Maicon Barbosa Fiuza:** Não, eu peguei agora de manhã,  
**Natan Rodrigues De Oliveira:** puxou.  
**Maicon Barbosa Fiuza:** mas é aquele lá que a gente tava devendo, tipo, um débito técnico, até o Aurélio tinha comentado, a gente deixar as documentações automáticas ali, né, no nosso projeto.  
   
 

### 00:04:17

   
**Natan Rodrigues De Oliveira:** Manda ele para para Duin.  
**Maicon Barbosa Fiuza:** Pode p do Uhum começar ele agora.  
**Natan Rodrigues De Oliveira:** Fechou. Aí só. Ô Gui, acho que você é o mais interessado aqui nesse cara. Dá um review lá depois.  
**Guilherme Malinski:** Tá bom.  
**Natan Rodrigues De Oliveira:** Acho que vai ser bom. Beleza.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Vamos pro próximo aqui.  
**Guilherme Malinski:** Demorou.  
**Natan Rodrigues De Oliveira:** De equação MFE. Tá invalidez. Esse aqui eu posso fechar, né?  
**Maicon Barbosa Fiuza:** Pode, pode, mano. esqueci de mandar para  
**Natan Rodrigues De Oliveira:** Eh, qualquer coisa, se a gente tiver um bug assim, a gente pode abrir um bug por fora, assim, a gente acho que esses esses épicos aqui a gente fecha até para não ficar contabilizando aqui à toa. Eh, adequação nova foiame tá com a Renata, né? A Renata comentou que vai puxar uma outra reunião pra gente rever, né, todas as mudanças que ela fez hoje à tarde pra gente começar a colocar esses caras em produção, tá?  
   
 

### 00:05:08

   
**Natan Rodrigues De Oliveira:** colocar esses caras para master lá e começar a entregar. Beleza? Eh, criação de assinatura ainda não foi o redesenho? Eh, eu tô eu tô fazendo uma revisão e testes desses dois caras aqui. Eu pretendo abrir o PR deles hoje para colocar em produção. Ontem eu já fechei, não sei se eu fechei esse, mas eu fechei esse daqui ontem. Eh, tá andando. Eu só tô descobrindo algumas coisas do meio do caminho, né? Eu preciso ajustar um bug que eu inseri em produção. Eh, eu eu já contornei, mas eu preciso de um fix real, né, para colocar o novo indep aqui de busca por plataforma ID. Eh, mas tem um outro ponto também de melhoria que eu adicionei aqui, que é a questão dos templates. Os templates eles eles não têm um registro assim muito muito claro de qual BU, de quando que eles foram atualizados, coisas desse tipo. A gente fica meio que a mercê dos últimos documentos que foram inseridos no S3. Aí para melhorar a nossa visibilidade de quais templates estão sendo usados em produção eh em um determinado período e também pra gente poder saber qual produto é aqueles templates.  
   
 

### 00:06:20

   
**Natan Rodrigues De Oliveira:** Só de olhar no banco, eu vou fazer esse ajuste aqui, tá? E também vai facilitar na implementação desse redesenho. Por isso que eu abri um card. Beleza? Eh, no épico não tem não,  
**Guilherme Malinski:** Так.  
**Natan Rodrigues De Oliveira:** gente. De board. É isso. Alguma pergunta, algum  
**Guilherme Malinski:** Acho que não.  
**Natan Rodrigues De Oliveira:** questionamento?  
**Guilherme Malinski:** Aí só na plan depois que a gente vai ter mais tarde, eu dou uma revisitada aqui no para trazer a visão estratégica aqui do time, tá? No que que a gente vai focar. Não consegui apresentar de contrax para Gabi ainda, mas acho que já dá para passar pra gente ir fazendo junto e aí já trazendo as novas tarefas aqui também, tá? Que a gente tem que fazer.  
**Maicon Barbosa Fiuza:** Eita, gente, eu tenho um avisinho ali. Infelizmente às duas eu vou fazer a devolução ali das chaves do meu antigo apartamento e acompanhar a vistoria. Eu acho que eu vou achar chegando um pouquinho atrasado ali nossa freno.  
**Guilherme Malinski:** Dá para eu remarcar para mais tarde ali das 3 às 4. Você acha que dá?  
**Maicon Barbosa Fiuza:** Uhum. Eu acho que eu já consigo chegar  
**Natan Rodrigues De Oliveira:** Boa.  
**Guilherme Malinski:** Orora. Vou marcar  
**Maicon Barbosa Fiuza:** já.  
**Natan Rodrigues De Oliveira:** Eh,  
**Guilherme Malinski:** aqui,  
**Natan Rodrigues De Oliveira:** é porque acho que a Renata também tá off, né? Não sei se ela chegaria as duas também.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Beleza, G.  
**Guilherme Malinski:** Que eu tô vendo aqui a vocês tá suave aqui. Eu vou remarcar aqui paraas das três às 4.  
**Natan Rodrigues De Oliveira:** Valeu.  
**Maicon Barbosa Fiuza:** demais,  
**Guilherme Malinski:** Então,  
**Maicon Barbosa Fiuza:** gente.  
**Natan Rodrigues De Oliveira:** Fechei, gente. Bom dia para vocês. Bom trabalho.  
**Guilherme Malinski:** valeu. Bom almoço aí,  
**Erika Miwa Takahama:** Valeu,  
**Guilherme Malinski:** galera.  
**Natan Rodrigues De Oliveira:** Falou.  
**Erika Miwa Takahama:** pessoal.  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** Ciao. Ciao.  
**Maicon Barbosa Fiuza:** Valeu,  
   
 

### A transcrição foi encerrada após 00:07:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
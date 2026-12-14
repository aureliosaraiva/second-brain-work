# **ð Observações**  

 jul. 6, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MDZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1cbwznTr65vauFE8ejXjZWI2LbZheB3iJlJQLOhWDVkU/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?usp=drive_web&tab=t.was4yeu1grdk) 

  
  

### **Resumo**

Reunião abordou cultura de trabalho remoto, evoluções técnicas em sistemas de contrato e alinhamentos de processos operacionais.  
  
**Cultura de trabalho híbrido**  
A equipe debateu sobre a coesão do time em modelos híbridos e concordou que a escolha de datas flexíveis para encontros presenciais é mais eficiente. O formato atual impacta a colaboração quando a participação não é total.  
  
**Evoluções técnicas e processos**  
Foram implementadas melhorias na resiliência de testes e no fluxo de envio de documentos para evitar retrabalho manual. O sistema de notificações de signatários manterá o padrão atual para garantir a entrega das tarefas em curso.  
  
**Funcionalidades e fluxo comercial**  
A assinatura automática de contratos aguarda assinatura de termo para liberação, mantendo o fluxo atual de CCB. Ficou decidido manter o fluxo conforme o padrão vigente para assegurar a continuidade das operações.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Revisar Notificações: Reverificar o comportamento de notificação dos assinantes para garantir que não haja problemas com a hierarquia de envio.
  - \[Maicon Barbosa Fiuza\] Verificar Assinatura: Verificar se a Júlia Barroso assinou o termo necessário para a funcionalidade de assinatura automática.
  - \[Guilherme Malinski\] Testar Fluxo Cartões: Agendar uma reunião com o time de cartões para realizar testes de ponta a ponta do fluxo de assinatura automática após a conclusão das tarefas em andamento.
  - \[Renato Filippelli\] Converter Spike Idempotência: Converter a especificação técnica de idempotência em uma história de usuário.
  - \[The group\] Realizar Autoavaliação: Realizar a autoavaliação do período até o dia 17.
  - \[Henrique Luiz Sousa\] Acompanhar Aditamento: Participar da reunião das 17 horas para acompanhar as regras de aditamento da Cédula de Crédito Bancário.

  
  

### **Detalhes**

  - **Frequência de encontros presenciais**: O time discutiu a cadência de reuniões presenciais, com Henrique Luiz Sousa informando que o próximo encontro está agendado apenas para setembro ([00:00:11](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.shqrfz3rja3c)). A equipe debateu sobre a cultura de trabalho híbrido, destacando que a produtividade e a coesão do time sofrem impactos negativos quando a participação presencial não é total, dificultando a colaboração ([00:03:43](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.yod81yrhcn72)). Natan Rodrigues De Oliveira citou experiências positivas em empresas como CIT e Log, onde a cultura de trabalho remoto era prioridade, garantindo que mesmo pessoas no escritório interagissem através de computadores individuais para manter a igualdade nas reuniões ([00:04:57](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.ewj1qksqlx3h)). Renata Dias Batista e Natan Rodrigues De Oliveira observaram que a obrigatoriedade de comparecimento em datas específicas pode gerar problemas logísticos de espaço, sendo preferível permitir que times escolham datas próprias para reuniões presenciais ([00:05:42](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.qss5wgsjj7ap)).
  - **Melhorias em validação e resiliência**: Natan Rodrigues De Oliveira apresentou evoluções no ambiente de teste, incluindo o uso de SKS para facilitar a resiliência e processamentos, além de uma DLQ para suportar o processamento de assinatura de envelopes ([00:06:42](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.asgoyiyopgm1)). O objetivo é resolver problemas de processamento de envelopes em vez de documentos individuais para evitar duplicatas, com a implementação servindo de base para desenvolvimentos futuros ([00:08:09](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.bqdui1ukeq8t)).
  - **Implementação do iframe ClickSign V3**: Renata Dias Batista está finalizando os testes para o iframe da versão 3, verificando casos de uso com múltiplos assinantes e diferentes números de telefone. A implementação está quase concluída, restando apenas a confirmação de que os casos de uso conhecidos estão passando corretamente ([00:08:09](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.bqdui1ukeq8t)).
  - **Hierarquia de notificações de signatários**: Foi discutido um problema de hierarquia onde notificadores são disparados com base na prioridade do grupo, o que causa atrasos, pois o garantidor só recebe a notificação após a assinatura do proponente. Embora Henrique Luiz Sousa e Guilherme Malinski tenham questionado a lentidão do processo, Natan Rodrigues De Oliveira e Renata Dias Batista explicaram que a correção exigiria ajustes técnicos ([00:09:10](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.7x6bgx2bqvxi)). Ficou decidido que o fluxo será mantido conforme o padrão atual para garantir a entrega das tarefas em andamento, e uma possível alteração para notificar todos simultaneamente será avaliada após a conclusão das atividades atuais de Renata Dias Batista ([00:11:09](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.9xfbr39gwf1q)).
  - **Ajustes de layout e revisão de telas**: Renata Dias Batista informou que os ajustes de layout das telas estão finalizados e prontos para apresentação a Guilherme Malinski e Érica Miwa Takahama para validação final ([00:13:06](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.9kcmmd3orxr0)).
  - **Envio de documentos para o time do banquinho**: Foi implementada uma solução para enviar todos os documentos do envelope para o sistema do banquinho, visando reduzir o retrabalho manual. Natan Rodrigues De Oliveira esclareceu que essa alteração se aplica apenas ao novo fluxo dentro de "contracts", mantendo o fluxo de crédito consignado inalterado por enquanto, pois o time do banquinho está satisfeito com o recebimento apenas da Cédula de Crédito Bancário (CCB) atual ([00:14:00](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.t52dcstijq7s)). Guilherme Malinski reforçou que, quando o consignado migrar para o novo fluxo de "contracts", os documentos já serão enviados automaticamente ([00:15:05](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.l5s3cs7of7im)).
  - **CCB Mãe e CCB Filha**: Guilherme Malinski explicou que a CCB mãe foi desligada para fluxos que não utilizam cartão, gerando retrabalho manual para o time do banquinho, que precisava vincular o gravame. Como a expansão para novos perfis aumentaria esse retrabalho, o time decidiu ajustar o fluxo para garantir que o banquinho receba todos os documentos necessários, incluindo a CCB mãe, que contém as regras de garantia, e a CCB filha, que detém os dados de risco e valores do contrato ([00:15:46](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.qu4iue8n1zm3)).
  - **Assinatura automática e fluxo de cartões**: Maicon Barbosa Fiuza está trabalhando no ajuste para assinatura automática de contratos, pendente apenas da assinatura do termo por Júlia Barroso para liberar a funcionalidade em produção ([00:18:06](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.saa8pnvo1tqx)). O código está em revisão e a funcionalidade será mantida desligada até a assinatura. Guilherme Malinski solicitou que, após a finalização das tarefas atuais, seja marcada uma agenda com o time de cartões para testar o fluxo de ponta a ponta em ambiente de teste, focando especificamente no cenário de fatura vencida onde a Creditas precisa assinar o contrato ([00:19:02](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.c0t3mqepa8oa)).
  - **Atualizações de board e Webhooks V3**: Renato Filippelli mencionou o progresso na spike de idempotência e a habilitação do ID do envelope em staging. Renata Dias Batista confirmou que a alteração para os Webhooks V3 foi realizada, o suporte à versão V1 foi desativado e o foco agora é monitorar possíveis erros ([00:20:58](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.yy3f5gytdy02)).
  - **Período de autoavaliação**: Henrique Luiz Sousa comunicou que o período de autoavaliação tem início às 14:00 e segue até o dia 17, recomendando que todos iniciem o preenchimento o quanto antes para garantir tranquilidade no processo ([00:22:04](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.24ivmgh0woyo)).
  - **Processo de aditamento de CCB**: Natan Rodrigues De Oliveira informou sobre o acompanhamento do processo de aditamento de CCB, ressaltando a necessidade de garantir conformidade com os padrões decididos para "contracts" ([00:22:04](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.24ivmgh0woyo)). Como o participante estará ausente nos próximos dias, Henrique Luiz Sousa se comprometeu a participar da reunião sobre o tema, agendada para as 17:00 ([00:23:14](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.yefavhbt917r)).
  - **Integração da feature de cartão de crédito e flags V3**: Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira discutiram detalhes técnicos sobre a feature de cartão de crédito, que depende da V3 para o funcionamento da assinatura automática ([00:24:59](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.c6joim3co6qq)). Houve uma breve confusão sobre o uso de flags de controle, que foi esclarecida: existe apenas uma flag em uso para controlar o fluxo V3, e não duas como inicialmente pensado ([00:26:33](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.kv8d74e95lj4)) ([00:29:49](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.n3bpamav6eb1)). A funcionalidade de assinatura automática está configurada para testes iniciais com contas de teste e será ajustada para produção após a conclusão dos testes e a assinatura da representante legal ([00:30:22](https://docs.google.com/document/d/1Z_rYw2-3CnICzKIb-YdBiakGIgw1Q_BLjxVk7tUMmfM/edit?ouid=108913238464406425154#heading=h.x63d2evo2vql)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=WVAy3Ibz87tGADmmZdm2DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:11**

  

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** Hello Oh.

**Renata Dias Batista:** Bom dia,

**Renato Filippelli:** Bom dia, Ja.

**Natan Rodrigues De Oliveira:** Bom dia, Ja.

**Maicon Barbosa Fiuza:** Bom dia,

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Ja.

**Renata Dias Batista:** Bom dia,

**Renato Filippelli:** Que frio. Falei que não ia colocar roupa, mas que eu vou colocar até um

**Natan Rodrigues De Oliveira:** Eu tive que colocar aqui também.

**Renato Filippelli:** fozinho.

**Natan Rodrigues De Oliveira:** Desde manhã eu tô usando. Tá muito frio.

**Henrique Luiz Sousa:** E aí, gente? Bom

**Natan Rodrigues De Oliveira:** Bom

**Renato Filippelli:** Bom

**Maicon Barbosa Fiuza:** Bom dia, Ja.

**Natan Rodrigues De Oliveira:** dia.

**Henrique Luiz Sousa:** dia.

**Renata Dias Batista:** Bia,

**Renato Filippelli:** dia,

**Natan Rodrigues De Oliveira:** Quanto que é o próximo em person, gente?

**Henrique Luiz Sousa:** É só em setembro agora.

**Natan Rodrigues De Oliveira:** Sério? Caramba,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** vida fácil, hein, Henrique? Caramba.

**Henrique Luiz Sousa:** Pô, mereçam um descanso também, né? Quem tá em São Paulo é de boa, né? Até mais gostoso, né?

  
  

### **00:03:43**

  

**Henrique Luiz Sousa:** Mas você curte, ô o Felipell.

**Renato Filippelli:** Cara, eu gosto de ir pro escritório, mas eu não gosto quando é

**Natan Rodrigues De Oliveira:** Tá ligado?

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Tá ligado?

**Henrique Luiz Sousa:** não,

**Renato Filippelli:** obrigatório.

**Henrique Luiz Sousa:** mas uma uma semana assim, sei lá, eu acharia legal se eu tivesse aí em São Paulo ainda, tipo, de presencial, reunir e tal, que aí o acesso é é tranquilo, né? Você pega ali, à pega um metrô ali,

**Natan Rodrigues De Oliveira:** Да.

**Henrique Luiz Sousa:** vai mais sossegado,

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** né? Agora, para quem tá fora assim, tal, ficar longe do da família é mais mais difícil, mas também uma vez uma vez por mês é não é nada que que que seja muito difícil, não. Dá para dá para fazer tranquilo também.

**Renato Filippelli:** Sim. E eu acho que tinha que ir todo mundo, porque é ruim ficar agendas híbridas. A gente crítas não não sabe trabalhar muito bem nisso não.

**Natan Rodrigues De Oliveira:** Eh,

**Renato Filippelli:** Experiências que eu tenho quando eu não fui em algumas, eh, cara, é muito ruim.

**Henrique Luiz Sousa:** Eh, vou falar aqui na naquele que eu passei mal e fui embora.

  
  

### **00:04:57**

  

**Henrique Luiz Sousa:** Eu eu perdi várias reuniões que que aconteceram ali, que o coisas que foram definidas e o Gui foi me falando depois. Eu falou: "Ah, não, a gente já definiu isso aqui." Ah, falando com o Renan ali, a gente já decidiu tal coisa. Falei: "Ah, legal. Obrigado por avisar".

**Natan Rodrigues De Oliveira:** Não, mas assim,

**Henrique Luiz Sousa:** Mas pode falar.

**Natan Rodrigues De Oliveira:** a eu eu mandei Henrique.

**Henrique Luiz Sousa:** Não,

**Natan Rodrigues De Oliveira:** Perdão,

**Henrique Luiz Sousa:** não, não, não.

**Natan Rodrigues De Oliveira:** cara. Acho que não é acho que não é só Creditas não,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** viu? Tem outras empresas que eu também participei que foi bem difícil. Só teve uma que deu certo que foi a CIT, se eu não tô enganado. O pessoal lá era realmente muito focado no remoto. Então, mesmo que tivesse uma pessoa só pelo computador, todo mundo ligava o seu próprio computador e falava diretamente pro computador ali, sabe? Aí era um pouquinho mais

**Henrique Luiz Sousa:** Uhum. Na log funcionava bem também.

  
  

### **00:05:42**

  

**Natan Rodrigues De Oliveira:** tranquilo.

**Henrique Luiz Sousa:** A log, a a cultura deles era remote first, né? Então, se você estava presencial, você tava sempre preocupado ali com o remoto também. Então, funcionava bem, funcionava muito bem.

**Renata Dias Batista:** É

**Natan Rodrigues De Oliveira:** O único problema é que o escritório é pequeno, né? Aí quando vai todo mundo,

**Renata Dias Batista:** is

**Natan Rodrigues De Oliveira:** nossa, é bem chato com relação a lugar.

**Henrique Luiz Sousa:** Verdade. Maon e Renata, vocês chegaram aí alguma vez? Não importa ou não?

**Renata Dias Batista:** não, ainda não.

**Maicon Barbosa Fiuza:** Eu fui fui bem cheinho.

**Renata Dias Batista:** O bom de poder escolher escolher a data é isso,

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** né? Que aí escolhe ali o time só, aí vai todo mundo junto ali e conversa e tal e sem a empresa necessariamente tá tá cheia.

**Natan Rodrigues De Oliveira:** É verdade. F.

**Renata Dias Batista:** Agora quando obriga todo mundo ir numa data só e e aí fica mais complicado mesmo, né? que aí você tem com quem conversar 50 times ao mesmo tempo e aí fica bem complicado. Mas eu já trabalhei com igual o Natal falando CIT,

  
  

### **00:06:42**

  

**Natan Rodrigues De Oliveira:** Угу.

**Renata Dias Batista:** CIT já era assim desde o começo,

**Henrique Luiz Sousa:** Eh,

**Renata Dias Batista:** né? Tem muito time daqui de outros lugares, então eles já estão bem mais acostumados, né? Mas as outras empresas é bem isso aí fica uma pessoa eh em casa e o resto empresa, aí começa a complicar já. M.

**Henrique Luiz Sousa:** é, quando ia todo mundo a gente conseguia, né, chegar eh às vezes pega alguém pegava alguma sala, sentava todo mundo em uma sala ou tentava ir ir reunindo para para ficar perto, né? Era era bacana.

**Natan Rodrigues De Oliveira:** Bora lá. Posso compartilhar aqui hoje?

**Henrique Luiz Sousa:** Bora.

**Natan Rodrigues De Oliveira:** Tamam. Aqui. Vamos lá, gente. Eh, aqui, eh, beleza. Esse, começando por pequenas evoluções, esse card que eu tô levando aqui em stage validation, vou fazer um teste. O pessoal tava, o pessoal de cartões tava testando, usando o nosso ambiente, né? Eu vou fazer um teste agora que mais ou menos resolve aquilo que o time o time se envolveu na sexta-feira com time de components.

  
  

### **00:08:09**

  

**Natan Rodrigues De Oliveira:** Resolve aquele problema de resolver e processar o envelope em vez de documentos pra gente não ter duplicatas, não ter problemas ali. Também tô colocando um SKS para facilitar a questão de resiliência, né, e também reprocessamentos. Vamos ter uma DLQ para suportar o processamento de assinatura do envelope. Beleza?

**Henrique Luiz Sousa:** Sì.

**Natan Rodrigues De Oliveira:** Eh, e eu tô puxando porque vai dar base paraa implementação que eu tô fazendo ali mais para frente. Eh, esse card tá em too. Eu vou pular. Indo pro iframe click sign. Esse aqui é da V3, né, que a gente tá mexendo. Manda lá,

**Renata Dias Batista:** É isso aí. Eu tô fazendo mais alguns testes aqui, só para ver se eu peguei todos os casos de de vários assinantes.

**Natan Rodrigues De Oliveira:** Re.

**Renata Dias Batista:** Então, tá faltando colocar ali eh telefones diferentes, por exemplo, algumas coisinhas, mas eh isso aí já tá quase finalizado também. Só mesmo eh garantir que pelo menos os casos que a gente conhece já estão passando certinho, já estão, né?

**Natan Rodrigues De Oliveira:** Bom demais.

  
  

### **00:09:10**

  

**Renata Dias Batista:** Solo acrescentar

**Natan Rodrigues De Oliveira:** Bom demais. Ah,

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** só tem um ponto para mencionar que eu até queria eu queria falar com o Gui sobre isso. Ô, Gui,

**Guilherme Malinski:** Ne.

**Natan Rodrigues De Oliveira:** a gente tá usando um método aqui para notificar todos os os signers, tá, do envelope. Só que os signers eles vão sendo notificados conforme uma prioridade que o grupo daquele signer tem, né? Eu acho que a R pode falar um pouco mais sobre isso, mas o o que que isso impacta, né? Eh, o garantidor só vai receber a notificação quando o issuer, quando o proposer, quando o nosso cliente de fato assinar, tá? Então a gente tem meio que uma hierarquia de notificações aqui, tá? Eh, queria só confirmar contigo se isso não pode ser um problema, se a gente pode continuar dessa

**Guilherme Malinski:** Cara, pra esteira de hoje.

**Natan Rodrigues De Oliveira:** forma.

**Guilherme Malinski:** Aí, só uma dúvida, Natã. A gente não consegue reverter isso para ser a mesma prioridade do que do signer pro envio

**Natan Rodrigues De Oliveira:** Vai, vai dar um trabalhinho,

  
  

### **00:10:12**

  

**Guilherme Malinski:** para

**Natan Rodrigues De Oliveira:** mas conseguimos. Conseguimos sim.

**Renato Filippelli:** Kom.

**Guilherme Malinski:** tá.

**Henrique Luiz Sousa:** Eu ia perguntar exatamente se isso não deixaria muito lento o processo, né? Porque ia depender de um de uma assinatura para que o outro fosse notificado ainda, né?

**Natan Rodrigues De Oliveira:** É, a gente pegou isso.

**Renata Dias Batista:** É sobre sobre isso,

**Natan Rodrigues De Oliveira:** Manda aí.

**Renata Dias Batista:** eu tinha conversado com o Will lá da Click, ele tinha falado que pode ser colocar todo mundo no mesmo grupo. E aí eu ainda não testei isso, mas é uma das coisas que tá aqui para eu testar também,

**Guilherme Malinski:** Tá.

**Renata Dias Batista:** que aí se não dividir por grupo, talvez já chega para todo mundo junto.

**Natan Rodrigues De Oliveira:** Так.

**Henrique Luiz Sousa:** p\*\*\*\*,

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** eu só diria pra gente tentar fechar o que tá em andamento antes da gente olhar para isso. Pode

**Guilherme Malinski:** não pode ser sim,

**Henrique Luiz Sousa:** seguir.

**Guilherme Malinski:** porque é que isso daí implica nos testes de stage lá já, né? Querendo ou não, que é o que o André tá fazendo pro garantidor, esse cara aí.

  
  

### **00:11:09**

  

**Guilherme Malinski:** É isso, né, Natã?

**Natan Rodrigues De Oliveira:** Exato.

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** Ou não tá.

**Natan Rodrigues De Oliveira:** Exato. Foi esse o comportamento que a gente viu,

**Renato Filippelli:** Так.

**Natan Rodrigues De Oliveira:** só que a gente não tinha esse conhecimento antes. A gente achava que era um erro, mas na verdade é só o comportamento

**Henrique Luiz Sousa:** Tá. Mas aí a gente pode iniciar a primeira versão com esse comportamento e mudar o comportamento logo em

**Natan Rodrigues De Oliveira:** padrão.

**Guilherme Malinski:** Eh,

**Henrique Luiz Sousa:** seguida, né? Ele não vai, ele uma vez que ele, que faz, que ocorra as duas assinaturas, ele consegue testar o fluxo lá, não é?

**Guilherme Malinski:** consegue

**Natan Rodrigues De Oliveira:** Consegue? Consegue sim.

**Henrique Luiz Sousa:** Entendeu? Vamos seguir com eh nesses nesses primeiros dias é assim o o fluxo e a gente altera o fluxo assim que a que a re se liberar ali, que concluir todas as atividades dela.

**Guilherme Malinski:** Não, pode ser, pode ser,

**Henrique Luiz Sousa:** Pode ser.

**Guilherme Malinski:** pode, pode sim.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** A não ser que fique muito ruim, né?

  
  

### **00:12:00**

  

**Henrique Luiz Sousa:** Aí a gente avalia. Mas se se for viável, se for utilizável, eu sugeriria da gente seguir dessa

**Renata Dias Batista:** É,

**Henrique Luiz Sousa:** forma.

**Renata Dias Batista:** mas dá para olhar hoje ainda no eu já finalizei a tela, então tá tranquilo para poder conferir esse aí.

**Henrique Luiz Sousa:** Ah, beleza. Então,

**Natan Rodrigues De Oliveira:** Ô, ô,

**Henrique Luiz Sousa:** maravilha.

**Natan Rodrigues De Oliveira:** só um ponto que eu queria comentar é que essa questão de grupos, ela ela é até interessante conforme a gente a gente distinguir os signers aqui dentro de casa. eh para ficar um pouco mais claro, olhando diretamente para um para um banco de dados, por exemplo, né? Então, será se a gente trocar da notificação para todos pro envelope, a gente trocar por aquela por aquela notificação que já existia de signer a signer? Será que todo mundo já recebe em um mesmo em um mesmo momento, em um mesmo período? Acho que seria interessante ver.

**Renata Dias Batista:** É, também, mas aí tem a questão da gente voltar a a ter os problemas de que tava tendo antes, né, na hora de enviar para todo mundo demorar e tal, mas e o problema é que a documentação cada hora tá, né, um lugarzinho ali tem uma coisa que as outras não têm.

  
  

### **00:13:06**

  

**Renata Dias Batista:** Mas eh pelo que eu vi, a gente pode mandar um grupo só ou mandar defult. Então eu vou conferir isso. E aí não precisa nem mexer no código, por assim dizer muita coisa,

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** sabe?

**Natan Rodrigues De Oliveira:** legal,

**Renata Dias Batista:** de lógica desse treino. Acho que não vai precisar muito não. Só não não instala o

**Natan Rodrigues De Oliveira:** legal. Boa. Perfeito, perfeito.

**Henrique Luiz Sousa:** Beleza.

**Renata Dias Batista:** grupo.

**Natan Rodrigues De Oliveira:** Fechou. Então, indo pro próximo aqui, eh, telas, tem um ajuste de layout

**Renata Dias Batista:** Isso. Esse aí vai ser só eh apresentar ali pro Gui,

**Natan Rodrigues De Oliveira:** aqui.

**Renata Dias Batista:** pra Érica, ver se vocês vão querer alterar mais alguma coisa e tudo. E já tá finalizado. Só testar mesmo com eles.

**Natan Rodrigues De Oliveira:** Boa. Eh, beleza. indo aqui para outros segmentos, eh, a gente tá implementando a questão dos do envio de todos os documentos do envelope lá pro banquinho para não impactar o pessoal ali, né, que eles estão precisando disso.

  
  

### **00:14:00**

  

**Natan Rodrigues De Oliveira:** Eh, essa solução não se aplica para todos os contratos, apenas por novo fluxo dentro de contracts que iria enviar todos os documentos de alta, tá? Então, consignado continua ainda com o único documento que é enviado hoje, que é a própria CCB. A gente até fez uma ponte ali com a com a Isa, né, a coordenadora coordenadora de formalização consignado. O Gui fez a ponte com ela e aparentemente não impacta, tá? Eles por enquanto estão satisfeitos apenas com a CCB. Claro que a gente sabe que tem que mandar todos os documentos, mas vamos priorizar a a velocidade de entrega, né, para não impactar alto, principalmente. Beleza? E também quando consignado passar pelo novo fluxo de contracts usando CCB mãe, eles já vão ter todos os documentos lá do lado deles sem impacto. Beleza? aqui do meu lado é

**Guilherme Malinski:** Calma aí, só uma dúvida, Natã. Então,

**Natan Rodrigues De Oliveira:** isso

**Guilherme Malinski:** esse ajuste de envio de todos os documentos pro banquinho, ele foi dentro aqui da aplicação que usa o novo cont? É isso?

**Natan Rodrigues De Oliveira:** dentro da aplicação que usa novo

  
  

### **00:15:05**

  

**Guilherme Malinski:** É, não sei se eu eu não sei explicar nunca isso, mano.

**Natan Rodrigues De Oliveira:** contract.

**Guilherme Malinski:** Mas tipo assim, tu você acabou de comentar que quando consignar no migrar aqui para utilizar contrax, eles já vão ter o envio de todos os documentos.

**Natan Rodrigues De Oliveira:** Ah,

**Guilherme Malinski:** É uma coisa que Ah,

**Natan Rodrigues De Oliveira:** sim. Exato.

**Guilherme Malinski:** ah, tá.

**Natan Rodrigues De Oliveira:** Exato.

**Guilherme Malinski:** Hoje só não vai ser enviado todos porque eles estão usando outro fluxo de cont. É isso,

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** Aham.

**Guilherme Malinski:** Uma vez que migra já é para funcionar esse esse finalzinho ali também.

**Natan Rodrigues De Oliveira:** Já é para funcionar.

**Guilherme Malinski:** Tá bom, entendi. Beleza.

**Natan Rodrigues De Oliveira:** Beleza. Indo pro próximo aqui. Backoffice ainda não, né?

**Guilherme Malinski:** Aí acho que só rapidinho,

**Natan Rodrigues De Oliveira:** Podemos.

**Guilherme Malinski:** Nat, acho que só para dar um detalhe ali,

**Natan Rodrigues De Oliveira:** Ah,

**Guilherme Malinski:** não sei se a galera pegou um pouco,

**Natan Rodrigues De Oliveira:** claro.

**Guilherme Malinski:** mas a gente acabou desligando a CCB mãe ali na semana passada pros fluxos que não utilizam do cartão, tá?

  
  

### **00:15:46**

  

**Guilherme Malinski:** Porque isso tava gerando um retrabalho manual lá na fila do banquinho, no time do banquinho, na hora de fazer o vínculo do Gravam, no qual eles estavam recebendo a CCB Filhote apenas. E a CCB Filhote não é a que detém a garantia para vincular o Gravam, é a CCB mãe. E a CCB mãe não tava chegando lá, eles estavam tendo que pegar manualmente lá. Como eram poucos os casos, eram do eram acho que 10, 12 no mês ali, alguma coisa do tipo, até menos, se eu não me engano, eles estavam conseguindo lidar com esse fluxo. Esse fluxo era conhecido lá pelo time deles. Porém, agora com a expansão para vários perfis entrarem na estrutura de CCB mãe, independente se tem cartão ou não, esse fluxo vai aumentar e o retrabalho é ser muito grande para ficar pegando manual, tá? Por isso que a gente fez esse ajuste para eles já terem todos os documentos que precisam lá dentro do banquinho e não precisar ficar no retrabalho manual lá de procurar isso. Não sei como que eles estavam procurando, mas da forma que tava. Beleza. Fala aí,

**Renato Filippelli:** dúvida. Eh,

  
  

### **00:16:43**

  

**Guilherme Malinski:** Renato.

**Renato Filippelli:** se a gente invertesse e de não enviar a filha enviar CCB mãe, resolveria ou de fato ter que ser todos os documentos, todos os dois contratos, no caso?

**Guilherme Malinski:** É uma boa pergunta, cara. É.

**Renato Filippelli:** Porque aí eu não sei se o ajuste de trocar ou aí me me ajuda, pessoal. Se a gente fizesse um fix eh paliativo de só de trocar o contrato que a gente tá mandando pro banquinho, eu não sei se a gente manda ou eles que pegam, resolveria essa parte e a gente ia evoluindo aos poucos, né, de mandar todos.

**Natan Rodrigues De Oliveira:** Pô, eu eu acho que eu perguntei isso, mas eu não sei se foi exatamente sobre o documento.

**Guilherme Malinski:** É, eu eu lembro que na agenda que a A gente teve com o Titol, ele falou que só a CCB, a CCB filhote lá que eles recebem é importante porque ela que detém as regras ali do crédito contratado. Eles validam ali também, né, na etapa de formalização do banquinho os dados do contrato e a mãe é mais só para vincular o Gravame, né? Então da agenda que a gente teve com ele lá, era importante as duas ali, né? Mas é mais a mãe por conta do do Gravame e a filha ali para validar dado de risco, se passou alguma coisa despercebida ali, né?

  
  

### **00:18:06**

  

**Guilherme Malinski:** até para até as informações ali, se eu não me engano, que é preenchido ali na tela deles é da filhote, né, para utilizar para ver o Pix, para ver o nome do cliente. Vem tudo da filhote também.

**Renato Filippelli:** Bom, então acho que eles precisam dos dois,

**Guilherme Malinski:** Acho que é,

**Renato Filippelli:** né?

**Guilherme Malinski:** eu tô lembrando um pouco aqui do que a gente falou. Acho que vai na quinta ou na sexta.

**Renato Filippelli:** Beleza. M.

**Natan Rodrigues De Oliveira:** Boa. Prosseguindo aqui então, gente. É assinatura automática. Maon tá contigo.

**Maicon Barbosa Fiuza:** Boa, boa. Tem um invalidation ali. Eu mandei mensagem paraa Júlia Barroso primeiro da semana passada que ela vai ser responsável legal, né, de assinatura. Eu já assinei aqui, mas eu vou dar uma olhada se ela já assinou, senão vou mandar mensagem de novo ali pedindo para ela assinar, porque só assinando o termo ali que libera realmente a parte da assinatura.

**Guilherme Malinski:** M.

**Maicon Barbosa Fiuza:** Mas eu tô aplicando um ajuste ali naquele que eu mandei em code review agora, que é o 168 para poder publicar em prod, né, mas deixar desligada ali essa feature.

  
  

### **00:19:02**

  

**Guilherme Malinski:** Ja.

**Maicon Barbosa Fiuza:** Então dá pra gente passar pra frente e quando ela assinar ligar a feature ali em produção, pro código não ficar parado. Aí eu tô fazendo, terminando ali os dashes ali. Aí terminando o dash fica entregado. Só ficar essa pendência ali de ter essa assinatura do termo, né, que sem ela não vai funcionar em pró.

**Guilherme Malinski:** Oh, Ma. Aí, uma vez que a gente termina essas tarefas aqui, cara, vamos ver de marcar um dia ali com o time de cartões para testar esse fluxo de ponto a ponta ali, tá? Dessa assinatura automática aqui.

**Maicon Barbosa Fiuza:** Mhm.

**Guilherme Malinski:** Aí quando você tiver perto de terminar e perto para ligar em produção esse esse essa feature aqui, eu quero marcar primeiro com eles lá para testar o fluxo de stage, tá? para para ver se tá tudo certinho, se a gente tá usando o representante legal da maneira correta para assinar os contratos, porque vai ser bem específico essa feature aqui por enquanto, que é só pro cenário onde a fatura tá vencida do cartão e aí a gente precisa assinar em nome da Creditas e fazer uma nova CCB filho lá na na mãe, né? Então tem um fluxo bem chato aqui, tá?

  
  

### **00:20:09**

  

**Guilherme Malinski:** Só para garantir que não faltou nada. Beleza?

**Maicon Barbosa Fiuza:** Beleza.

**Guilherme Malinski:** Quando você tiver terminando ali esse essas tarefas que acho que já tá tudo em con de review, mas assim que finalizar ali a assinatura da Júlia e essas tarefas de de review passar ali, só vai faltar o dash. Então acho que só com o dash faltando a gente já consegue marcar uma agenda ali, tá?

**Maicon Barbosa Fiuza:** Perfeito, Gu. Uhum.

**Guilherme Malinski:** Me dá um toque daí.

**Maicon Barbosa Fiuza:** Pode deixar.

**Natan Rodrigues De Oliveira:** Beleza, gente. Mael, eu eu vi eu cheguei a ver o teu PR, eu tenho algumas dúvidas. Eh, podemos fazer um um post dele aqui?

**Maicon Barbosa Fiuza:** Bora, bora. Uhum.

**Natan Rodrigues De Oliveira:** Beleza. Eh, Clix V3. Ah, tem um outro épico aqui, ó. Clix V3. Tem do Renato e da

**Renato Filippelli:** Boa. Tem aquela spike da indepotência,

**Natan Rodrigues De Oliveira:** Renata.

**Renato Filippelli:** eu preciso converter ela em em história, de fato.

  
  

### **00:20:58**

  

**Renato Filippelli:** Acho que eh a gente já revisou esse passo, né? E tem o habilitar ID do enveloping staging. Eu eu fiz isso na sexta, só preciso garantir que tá funcionando para mover para don. E aí, bom, acho que é isso da minha parte, acho que a R vai comentar do dos web hooks,

**Renata Dias Batista:** É, Z Hooks, eh,

**Renato Filippelli:** né?

**Renata Dias Batista:** eu subi a alteração para poder pegar os dois e desliguei o V1. Então, a gente tá recebendo agora só o V3 e aí eu tô só analisando ali se alguém vai reclamar que tá faltando alguma coisa que não

**Renato Filippelli:** Вот.

**Renata Dias Batista:** recebeu e tudo mais. Passei pelos fluxos todos, mas só para garantir mesmo. Mas isso aí então ficaria ali em validation também, se puder mandar para mim.

**Natan Rodrigues De Oliveira:** Mudo sim. É, é isso. Beleza, gente, de board. É isso. Mais algum comentário do do board aqui do andamento das coisas? Beleza. Algum comentário fora de board? Eu tenho.

**Guilherme Malinski:** Não, acho que não.

  
  

### **00:22:04**

  

**Henrique Luiz Sousa:** Eu tenho um e o meu é rapidinho.

**Guilherme Malinski:** Fala aí.

**Natan Rodrigues De Oliveira:** Manda aí,

**Henrique Luiz Sousa:** Eh, acho que a partir das 14 começa o período ali de autoavaliação.

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** Vai até das 14 horas de hoje, né? Vai até o dia 17. Eh, gente, comecem a a olhar paraa autoavaliação de vocês. Não deixem pro pro último dia. É importante a gente separar um tempo para levantar as informações, né? atuação que a gente teve e pensar um pouquinho na nossa atuação no período pra gente fechar com tranquilidade. Lê.

**Natan Rodrigues De Oliveira:** Beleza, gente. Aqui do meu lado era mais para reforçar, eu já tinha mandado ali no canal, né? Mas era mais para reforçar que o PAZ tá tá vendo ali o processo de aditamento do CCB e tal. E aí seria importante a gente acompanhar porque vai ter alteração aqui do nosso lado, que é importante a gente colocar o nosso olhar ali sobre o que que deve ser feito e o que que não pode ser feito de acordo com os padrões que a gente tá decidindo aqui para contracts, tá?

  
  

### **00:23:14**

  

**Natan Rodrigues De Oliveira:** Eh, ele falou que hoje tem um papo às 17, eu não vou participar não, tá? Mas ele falou que tem um papo que vai ser um pouco mais esclarecido ali, as regras, tudo mais. A partir disso ele já ele já falaria com a gente. Eu indiquei os canais certinhos aqui e a gente espera um retorno dele, tá? Mas aí como eu vou est off aí nos próximos dias, eh, provavelmente eu não estarei aqui para participar,

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** só para deixar todo mundo ciente. Beleza?

**Guilherme Malinski:** Beleza.

**Henrique Luiz Sousa:** Beleza. Tem alguém do time nessa agenda?

**Renato Filippelli:** não vou

**Natan Rodrigues De Oliveira:** Das 17.

**Henrique Luiz Sousa:** Não,

**Natan Rodrigues De Oliveira:** Acho que

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** não.

**Henrique Luiz Sousa:** Será que é eh nessa agenda é importante a nossa atuação? Nossa participação?

**Natan Rodrigues De Oliveira:** Eu vou eu vou passar o teu arrobo, então, tá, ô Henrique?

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** Porque eu tô bem focadão aqui nas entregas para fazer até quarta-feira para não deixar coisa para

**Henrique Luiz Sousa:** Beleza.

  
  

### **00:24:15**

  

**Natan Rodrigues De Oliveira:** pras minhas férias, tá?

**Henrique Luiz Sousa:** Fechado. Eh,

**Natan Rodrigues De Oliveira:** Eu vou passar o teu arro,

**Henrique Luiz Sousa:** eu chamo, eu chamo paz aqui. Pode deixar.

**Natan Rodrigues De Oliveira:** tá?

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Fechou? Existo.

**Guilherme Malinski:** Valeu, então galera, bom almoço.

**Natan Rodrigues De Oliveira:** Cheiro para vocês,

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Erika Miwa Takahama:** Alô,

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** pessoal.

**Natan Rodrigues De Oliveira:** bom moço.

**Henrique Luiz Sousa:** Osim.

**Renata Dias Batista:** mais

**Natan Rodrigues De Oliveira:** Fala,

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** meu bom?

**Natan Rodrigues De Oliveira:** Bom demais.

**Maicon Barbosa Fiuza:** Bom demais. Bom demais não, né? Brasil se lascou ontem.

**Natan Rodrigues De Oliveira:** Queira, velho. Ô, fiquei fiquei triston, hein, mano.

**Maicon Barbosa Fiuza:** Não, mano.

**Natan Rodrigues De Oliveira:** Mais uma vez a Europa mostrando pra gente, né,

**Maicon Barbosa Fiuza:** Perdemos.

  
  

### **00:24:59**

  

**Natan Rodrigues De Oliveira:** que a gente não tá bom, que a gente não tá bem, mano. Isso é muito triste. E é f\*\*\* porque todo mundo fica fica batendo no peito, falando: "Ah, é a Zaga que ganhou a Champions League, é não sei que que não sei o que". Mas e aí?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Quando se junta parece que são um monte de p\*\*\*\*

**Maicon Barbosa Fiuza:** Não tá ruim. Você par tá pior.

**Natan Rodrigues De Oliveira:** f\*\*\*. Eh, meu mano Michael, eu queria queria tua ajuda aqui para entender uns pontos,

**Maicon Barbosa Fiuza:** Diga.

**Natan Rodrigues De Oliveira:** mano. Eh,

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** vem cá. A essa feature de cartão de crédito,

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** ela ela é dependente da V3,

**Maicon Barbosa Fiuza:** Cara, da assinatura automática. É,

**Natan Rodrigues De Oliveira:** tá?

**Maicon Barbosa Fiuza:** ela só funciona na V3 porque a gente tem que mandar,

**Natan Rodrigues De Oliveira:** Ela.

**Maicon Barbosa Fiuza:** tem uma chamada específica na V3, né, que a gente adiciona o signer de uma forma diferente lá.

  
  

### **00:25:47**

  

**Maicon Barbosa Fiuza:** Aí nessa chamada a gente coloca,

**Natan Rodrigues De Oliveira:** Aham.

**Maicon Barbosa Fiuza:** faz uma validação lá para mandar ele como auto signature. Aí só funciona na V3. Aí por isso que tem duas fregs nessa nova,

**Natan Rodrigues De Oliveira:** Tak.

**Maicon Barbosa Fiuza:** nesse novo end point que eu coloquei uma de V3, tá ligada? E a outra de eu ativei uma tangle ali de a pode ir lá que essa daí só vou ativar quando a mina assinar lá, né? Aí se tiver desligado essa, mas tiver ligado a V3, ele vai pedir para assinar normalmente que é como tá funcionando hoje,

**Natan Rodrigues De Oliveira:** Tá.

**Maicon Barbosa Fiuza:** que é o Igor tava testando

**Natan Rodrigues De Oliveira:** E e essa t e e essa tangle V3 a gente que vai ter que controlar

**Maicon Barbosa Fiuza:** já

**Natan Rodrigues De Oliveira:** também,

**Maicon Barbosa Fiuza:** essa daí. Vou Aham. Acho sim. Eu vou criar ainda, né? Tem eu tenho que criar ela.

**Natan Rodrigues De Oliveira:** porque então aí eu queria sim.

  
  

### **00:26:33**

  

**Maicon Barbosa Fiuza:** Eu só criei no código. Aí ela tá como fal lá. Perdão. Deixa

**Natan Rodrigues De Oliveira:** Não, não, tipo,

**Maicon Barbosa Fiuza:** falar.

**Natan Rodrigues De Oliveira:** aí eu eu queria ver se você pode usar a flag que já existe hoje, porque a gente tem uma flag que controla entre V1 e V3.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** E aí,

**Maicon Barbosa Fiuza:** Essa daí, mano,

**Natan Rodrigues De Oliveira:** se a gente tiver duas,

**Maicon Barbosa Fiuza:** sabe porque eu fiquei meio assim com essa?

**Natan Rodrigues De Oliveira:** hã,

**Maicon Barbosa Fiuza:** Porque pode funcionar o fluxo de assinatura automática,

**Natan Rodrigues De Oliveira:** Ah.

**Maicon Barbosa Fiuza:** mas não estando ainda com assinatura automática, sabe? Porque o cartão vai entrar agora e vai que nem eu acho que o Igor tava testando hoje, amanhã já vai vencer uma fatura de cartão, né? Aí já vai meio que funcionar esse fluxo de assinato automático, só que a pessoa vai ter que assinar normalmente. Mas pode ir para V3, tá ligado? A minha questão é mais de se a TV TV V3 tiver ligada e eu mergar, eu só vou poder mergear quando a pessoa assinar lá, tá ligado?

  
  

### **00:27:24**

  

**Maicon Barbosa Fiuza:** Era mais para isso que eu fiquei de de ter uma outra flag.

**Natan Rodrigues De Oliveira:** Putz, eu eu eu não entendi. Eu não entendi,

**Maicon Barbosa Fiuza:** Aham. É porque por mais que a que a senatura automática seja dependente da

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** V3, a V3 não é dependente dela, tá ligado? Então, tipo, eu pensei que a V3 pode estar ligada,

**Natan Rodrigues De Oliveira:** Ah, não. Sim.

**Maicon Barbosa Fiuza:** mas a sinal automático pode estar desligada. Aí ele vai pegar os dados lá de amended, que é os defaults lá de cartão,

**Natan Rodrigues De Oliveira:** Perfeito.

**Maicon Barbosa Fiuza:** né, que é uma conta de teste que o pessoal tá usando hoje em dia para assinar. Aí vai para essa conta aí. Só se tiver ligado mesmo, que a ideia é é pegar o os valores que vai colocar, o que tem que colocar no ENV ainda que nem

**Natan Rodrigues De Oliveira:** Não, fechou. Não,

**Maicon Barbosa Fiuza:** coloquei.

**Natan Rodrigues De Oliveira:** mas assim, o que me preocupa é que a gente vai ter duas flags controlando AV3 ou

  
  

### **00:28:15**

  

**Maicon Barbosa Fiuza:** Não, só controla a parte do da forma de montar o

**Natan Rodrigues De Oliveira:** não?

**Maicon Barbosa Fiuza:** o outsigner, mas a parte da V3 continua normal, tá ligado? Ele tá chamando normal. Aí a flag lá até compartilhar aqui, né, pra gente ver no

**Natan Rodrigues De Oliveira:** Tá.

**Maicon Barbosa Fiuza:** detalhe.

**Natan Rodrigues De Oliveira:** Não, porque o a gente já tem uma flag para V3 aí.

**Maicon Barbosa Fiuza:** Isso.

**Natan Rodrigues De Oliveira:** E eu entendi que a gente teria duas,

**Maicon Barbosa Fiuza:** Deixa eu ver aqui.

**Natan Rodrigues De Oliveira:** então,

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** uma para controlar o fluxo de fato entre contar toda vez que a gente ligasse a principal para ter controle do fluxo de assinatura de assinatura não, perdão, do da construção do documento de amendement.

**Maicon Barbosa Fiuza:** Isso aí. Essa daí ela só ficaria ligada mesmo quando liberasse o essa segunda, né, a assinatura automática ali. Mas a mais seria

**Natan Rodrigues De Oliveira:** Não,

**Maicon Barbosa Fiuza:** para

**Natan Rodrigues De Oliveira:** mas aí a gente não consegue reduzir para uma só porque de qualquer forma a gente só vai ligar se

  
  

### **00:29:14**

  

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** a gente puder habilitar.

**Maicon Barbosa Fiuza:** É, eu acho que vai é que dá para deixar ligada,

**Natan Rodrigues De Oliveira:** Deixa eu ver

**Maicon Barbosa Fiuza:** tá ligado? Tipo, é que eu tinha pensado assim, né?

**Natan Rodrigues De Oliveira:** se

**Maicon Barbosa Fiuza:** Como a gente vai ligar a V3 já? É tipo, o cara pode bater na V3, mas ele não vai bater ainda com essa outra aqui, ó.

**Natan Rodrigues De Oliveira:** não, mano. É a mesma. Ô, velho, foi mal,

**Maicon Barbosa Fiuza:** É

**Natan Rodrigues De Oliveira:** eu coisei aqui, mano. É a mesma, é a mes é a mesma flag. Não são duas. São, são duas. Não,

**Maicon Barbosa Fiuza:** aí eu que falando meia hora errada aqui também para ti,

**Natan Rodrigues De Oliveira:** não,

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** não. Mas é a mesma. É a mesma. Tá de boa, tá de boa.

**Maicon Barbosa Fiuza:** De boa.

  
  

### **00:29:49**

  

**Maicon Barbosa Fiuza:** Pega a mesma tle.

**Natan Rodrigues De Oliveira:** Aí, ó. Aqui, aí a flag, a flag da linha 40. Eu tava achando que era uma flag nova,

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** mas não é a é a mesma que a gente já usa para controlar o fluxo V3 ou V1. Então, tá em paz.

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** Tá em paz.

**Maicon Barbosa Fiuza:** Ah. Essa daqui, essa daqui em si é nova, mas essa daqui.

**Natan Rodrigues De Oliveira:** Sim, sim, sim. De boa,

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** de boa.

**Maicon Barbosa Fiuza:** pensou que as duas era nova?

**Natan Rodrigues De Oliveira:** É, é, é.

**Maicon Barbosa Fiuza:** Ah, tá.

**Natan Rodrigues De Oliveira:** Aí eu tava pensando que a gente teria du que que controlar duas flags para uma mesma coisa. Entendeu? Que que eh que no caso seria a V3.

**Maicon Barbosa Fiuza:** Ah, não, não.

**Natan Rodrigues De Oliveira:** Não,

**Maicon Barbosa Fiuza:** Eu também,

**Natan Rodrigues De Oliveira:** de boa,

**Maicon Barbosa Fiuza:** eu também não tinha entendido,

  
  

### **00:30:22**

  

**Natan Rodrigues De Oliveira:** de boa.

**Maicon Barbosa Fiuza:** bicho. Eu tava falando aqui no na modo loucura aqui,

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** ó.

**Natan Rodrigues De Oliveira:** não. Fica em paz. Fi em paz. Aí, só um ponto, cara.

**Maicon Barbosa Fiuza:** Sim.

**Natan Rodrigues De Oliveira:** Eu não vi, eu não vi as configurações de produção lá do auto sign.

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** É assim mesmo. Como que a gente vai

**Maicon Barbosa Fiuza:** Sim, mano. O de prod é que tá acontecendo, né?

**Natan Rodrigues De Oliveira:** pegar?

**Maicon Barbosa Fiuza:** Hoje em dia o pessoal não tem uma pessoa para assinar em PR que vai ser ainda conta de teste de cartão nesse início, né?

**Natan Rodrigues De Oliveira:** Ah, tá, tá.

**Maicon Barbosa Fiuza:** Aí deixa pegar o de prod aqui,

**Natan Rodrigues De Oliveira:** Uhum.

**Maicon Barbosa Fiuza:** né? Essa aqui. Aí vão ser esses dados aqui. Bom bom bom. Credit card. Credit card.

  
  

### **00:30:59**

  

**Maicon Barbosa Fiuza:** Ah, eu posso dar uma melhoradinha, posso deixar invariável já isso, porque quando for ativar depois,

**Natan Rodrigues De Oliveira:** Não, não.

**Maicon Barbosa Fiuza:** é, depois eu abro um pé agitando isso, porque quando a mina assinar aí e tiver tudo certinho para testar,

**Natan Rodrigues De Oliveira:** Aham.

**Maicon Barbosa Fiuza:** aí sim eu vou colocar os dados dela no ENV da vida e vai parar de pegar esses depos

**Natan Rodrigues De Oliveira:** Aham.

**Maicon Barbosa Fiuza:** aí, né? vai pegar o que vinha do

**Natan Rodrigues De Oliveira:** Não, tipo, eh, era mais perguntando para V3,

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** porque se se a gente liga a V3 não vai ter dado ali, né? Mas você falou que isso vai ser para depois, né? Você vai abrir um PR depois e tal.

**Maicon Barbosa Fiuza:** Isso.

**Natan Rodrigues De Oliveira:** Fechou?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Beleza, meu mano. Era mais isso mesmo. Agora tá tudo certinho.

**Maicon Barbosa Fiuza:** Mano, ah, eu que agradeço.

**Natan Rodrigues De Oliveira:** Eu que me confundi aqui também.

  
  

### **00:31:39**

  

**Natan Rodrigues De Oliveira:** Eu vou aprovar aqui,

**Maicon Barbosa Fiuza:** É que é muita coisa valor demais.

**Natan Rodrigues De Oliveira:** tá? Ah, mano. Ô, é muita coisa, velho. É muita coisa.

**Maicon Barbosa Fiuza:** Sim.

**Natan Rodrigues De Oliveira:** E ainda mais eu vou eu vou sair de férias daqui a pouco. Eu tô com cara viado,

**Maicon Barbosa Fiuza:** Cabeça deve tá com cara.

**Natan Rodrigues De Oliveira:** eu tô tentando correr aqui com tudo que eu tenho,

**Maicon Barbosa Fiuza:** Mas bicho,

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** mano, por favor, descanse muito, cara.

**Natan Rodrigues De Oliveira:** Não

**Maicon Barbosa Fiuza:** Esqueça computador.

**Natan Rodrigues De Oliveira:** tá,

**Maicon Barbosa Fiuza:** Joga o computador no meio do mato sentar que depois você busca depois de aí. Não, nem olha o computador, cara.

**Natan Rodrigues De Oliveira:** cara. São vão ser poucos dias,

**Maicon Barbosa Fiuza:** Descansa.

**Natan Rodrigues De Oliveira:** né? Era para ser só a semana que vem, na verdade, cinco dias. Só que aí tem o feriado e eu consegui puxar a sexta-feira.

  
  

### **00:32:10**

  

**Natan Rodrigues De Oliveira:** Então, ganhei mais dois dias aí de graça,

**Maicon Barbosa Fiuza:** Desculpa. Aí, ó.

**Natan Rodrigues De Oliveira:** né? Sem precisar fazer nada.

**Maicon Barbosa Fiuza:** E eu use.

**Natan Rodrigues De Oliveira:** Aí eu tô pensando em pegar três diazinhos, três dias só, mano,

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** para ficar vegetando assim. Eu quero ficar jogando meu fifinha de boa no sofá.

**Maicon Barbosa Fiuza:** Total. Vinga o Brasil, tá? Vinga o Brasil, por

**Natan Rodrigues De Oliveira:** É, pode crer,

**Maicon Barbosa Fiuza:** favor.

**Natan Rodrigues De Oliveira:** pode crer. Eu vou jogar, vou ficar jogando meu fifinha, comendo meu chocolatinho de boa e aí quatro dias eu vou para José dos José dos Campos, não, eh, Campos do Jordão, ali dar um rolezinho de casal,

**Maicon Barbosa Fiuza:** Aí pegar um fiozinho.

**Natan Rodrigues De Oliveira:** tá ligado? Pegar um friozinho,

**Maicon Barbosa Fiuza:** Tem que pegar.

**Natan Rodrigues De Oliveira:** comer um um dizinho, ver umas

**Maicon Barbosa Fiuza:** Sim.

  
  

### **00:32:46**

  

**Natan Rodrigues De Oliveira:** colinantes.

**Maicon Barbosa Fiuza:** Aí, ó. E tu já tu já é casado faz um tempinho, né, bicho?

**Natan Rodrigues De Oliveira:** Já, já,

**Maicon Barbosa Fiuza:** Aí, ó.

**Natan Rodrigues De Oliveira:** já.

**Maicon Barbosa Fiuza:** Tem que tem que fazer un uns datezinhos.

**Natan Rodrigues De Oliveira:** Não tem, pô. Tá doido. É mais que obrigatório, né?

**Maicon Barbosa Fiuza:** Eu passo

**Natan Rodrigues De Oliveira:** Não era só no só no começo ali para impressionar. Tem que manter agora também, não é?

**Maicon Barbosa Fiuza:** 5 anos, quinta-feira agora.

**Natan Rodrigues De Oliveira:** Sério?

**Maicon Barbosa Fiuza:** Aí eu Aham.

**Natan Rodrigues De Oliveira:** Legal. Legal.

**Maicon Barbosa Fiuza:** Aí eu tô vendo assim, falei: "Caraca". E aquele momento assim que a gente nunca se pediu em namoro, né? A gente foi namorando assim aí depois a gente falou: "Pô, vamos inventar uma data a gente inventou, né?" Aí eu tava quase esquecendo a data. Yeah.

  
  

### **A transcrição foi encerrada após 00:33:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
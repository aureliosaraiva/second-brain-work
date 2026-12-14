# **ð Observações**  

 jul. 3, 2026

## **Incidente 26/06 - Passagem de Conhecimento**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [Incidente 26/06 - Passagem de Conhecimento](https://calendar.google.com/calendar/event?eid=NmVzb2RrZWNoM2Ewa3JwdWNxNDRwZzJoNmIgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?usp=drive_web&tab=t.hkq3dj6slyv2) 

  
  

### **Resumo**

A reunião abordou melhorias na resiliência do sistema de contratos e investigou falhas críticas nas notificações SMS.  
  
**Arquitetura e resiliência sistêmica**  
A migração para filas SQS e o controle de fluxo de envelopes aumentarão a estabilidade operacional. A criação de um endpoint para reprocessamento automático de assinaturas foi definida como solução.  
  
**Investigação de falhas SMS**  
Análises técnicas identificaram que a etapa de notificação por SMS é ignorada no fluxo de contratos Auto. A investigação foca no comportamento do Signature Manager quanto ao canal de comunicação.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Implementar fluxo fila: Implementar a lógica de fila e controle de envelope para garantir que o processamento dos contratos ocorra apenas após a conclusão da CCB. Assegurar a entrega correta de todos os documentos ao sistema bancário seguindo o fluxo de integração.
  - \[Gabriel Da Costa Alves Junior\] Atualizar documentação técnica: Incorporar as sugestões de controle de processamento e os requisitos de idempotência nas páginas de documentação técnica. Organizar os registros mapeando quais problemas específicos cada proposta de solução resolve.
  - \[Natan Rodrigues De Oliveira\] Aprimorar Watchdog: Incrementar o monitor de contratos com detalhes adicionais sobre o produto. Tornar a ferramenta mais ativa implementando o reprocessamento automático de contratos identificados como parados.
  - \[Natan Rodrigues De Oliveira\] Implementar melhorias 2 e 7: Utilizar o PR como base para subir as melhorias 2 e 7 no ambiente de desenvolvimento.
  - \[Natan Rodrigues De Oliveira\] Testar melhorias 2 e 7: Iniciar os testes das melhorias 2 e 7 ainda nesta segunda-feira e solicitar o review da equipe.
  - \[Gabriel Da Costa Alves Junior\] Compartilhar link: Enviar o link da pasta de melhorias do fluxo de assinatura no grupo de componentes contracts.
  - \[Samuel Cezar Da Silva Chagas\] Abrir PR: Abrir o pull request contendo o fix sugerido pelo Claudio para resolver o problema de notificação de clientes via SMS.
  - \[Samuel Cezar Da Silva Chagas\] Confirmar volume: Confirmar com a equipe o volume total de contratos que foram afetados pelo problema de notificação via e-mail e SMS.

  
  

### **Detalhes**

  - **Alinhamento sobre o incidente BOP**: Gabriel Da Costa Alves Junior abriu a reunião para discutir as causas do "BOP" ocorrido no final do mês anterior, onde diversos contratos foram impactados e não avançaram para pagamento ou onboarding devido a falhas de sincronização após a assinatura no SGM ([00:09:51](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.img4l1v0pm3r)). Foi criado um material no Confluence contendo sete pontos de melhoria identificados durante o período de incidente (Warroom) ([00:11:35](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.2ms12t63vgrd)).
  - **Proposta de endpoint para reprocessamento de assinaturas**: Gabriel Da Costa Alves Junior apresentou a solução de criar um endpoint para reprocessar assinaturas de CCB pelo número do contrato, facilitando a atualização de status sem a necessidade de manipular manualmente IDs de referência e datas. Esse fluxo consultaria o status atual no SGM e permitiria que o contrato prosseguisse com o evento de atualização automaticamente ([00:13:19](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.2rzgm0frnrwu)). Natan Rodrigues De Oliveira destacou que essa adição é valiosa, pois evita erros manuais e permite a criação de um "watchdog" para monitorar contratos parados ([00:19:45](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.ubjfl9o9sq0x)).
  - **Migração de eventos de domínio para filas SQS**: Gabriel Da Costa Alves Junior propôs substituir os eventos de domínio atuais por uma fila SQS para aumentar a resiliência do sistema BSP Contracts. Atualmente, os eventos são mantidos em memória e perdidos em caso de falhas como quedas de JVM ou falta de memória, impedindo o reprocessamento automático ([00:22:13](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.1q2htdc587of)). O uso de SQS com Dead Letter Queues (DLQ) está alinhado às diretrizes de escalabilidade da Creditas ([00:23:52](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.nr2gxkgy4hkn)).
  - **Prazo e implementação do fluxo de filas**: Natan Rodrigues De Oliveira planeja utilizar essa solução no seu desenvolvimento para enviar documentos ao "banquinho", com entrega prevista para quarta-feira. A estratégia inclui reter o processamento do envelope até que todos os documentos estejam presentes para evitar o processamento prematuro de pagamentos ([00:27:18](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.7vym1x6hrvcq)).
  - **Monitoramento e controle de eventos**: Henrique Luiz Sousa sugeriu a inclusão de um mecanismo para controlar e visualizar o que está sendo processado na fila, incluindo status e número de tentativas, além de garantir a idempotência no processamento desses eventos ([00:31:46](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.iv67nih6umvr)).
  - **Implementação de "gate" para processamento de envelopes**: Gabriel Da Costa Alves Junior identificou que a chegada múltipla de eventos de documentos (como CCB e seguro) para um mesmo contrato gera requisições duplicadas ao "banquinho", causando erros de "bad request" e ativando indevidamente o Circuit Breaker. A solução proposta é implementar um "gate" que aguarda a conclusão do envelope (quando a CCB estiver assinada) antes de disparar o evento de continuidade ([00:33:31](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.507rqcugurph)).
  - **Tratamento de exceções no Circuit Breaker**: Henrique Luiz Sousa questionou se seria possível tratar erros de negócio (ex: contrato já assinado) programaticamente em vez de permitir que o Circuit Breaker seja aberto. Gabriel Da Costa Alves Junior confirmou que essa abordagem, em conjunto com o mecanismo de "gate", evitará chamadas desnecessárias e falhas por duplicação ([00:39:28](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.ys3y27e53cbf)).
  - **Resiliência na criação de aplicações**: Foi discutida a necessidade de resiliência nos passos de criação de aplicações no "banquinho", que atualmente falham quando o Circuit Breaker está aberto. Natan Rodrigues De Oliveira esclareceu que já existe uma fila FIFO (contract processor) para o estado de processamento e sugeriu garantir que os erros sejam propagados até a fila, em vez de serem omitidos pelo código ([00:43:43](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.titn91u0ch9z)) ([00:48:12](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.3hh1g2ixt9tf)).
  - **Melhoria da observabilidade e Watchdog**: Gabriel Da Costa Alves Junior sugeriu melhorar a visibilidade de contratos parados usando um mecanismo de "watchdog". Natan Rodrigues De Oliveira concordou em tornar esse componente mais ativo, capaz de identificar contratos parados por produto e acionar automaticamente o fluxo de reprocessamento, corrigindo a atual limitação de ser apenas passivo ([00:53:01](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.fpucm37fwe28)) ([00:56:22](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.dwfsvx8u4034)).
  - **Otimização do armazenamento e envio de documentos**: Gabriel Da Costa Alves Junior propôs uma alteração no fluxo de envio de arquivos para o "banquinho" para reduzir custos de processamento. A ideia é que o SGM salve os arquivos diretamente na API de Documentos e passe apenas o ID do documento para os demais serviços, eliminando a necessidade de buscar e transmitir arquivos pesados repetidamente ([01:02:52](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.thpvw9ymjdv8)).
  - **Melhoria de desempenho no banco de dados**: Gabriel Da Costa Alves Junior relatou lentidão (1,5 a 2 minutos por chamada) no endpoint de reprocessamento devido a consultas ineficientes ao banco de dados durante altos volumes. A solução proposta é a adição de índices específicos nas coleções de contrato e assinatura para otimizar as consultas e evitar a degradação de performance ([01:06:08](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.6k2qme7nxtun)).
  - **Dependência da Solução Dois e Documentação**: Gabriel informa que existem dependências relacionadas à "solução dois", especificamente a necessidade de implementar a fila no lugar do "event domain", o que é crucial para o "gate" e servirá de base para o desenvolvimento de outras tarefas. Natan solicita que Gabriel envie o link da pasta referente às "melhorias do fluxo de assinatura" no grupo de "componentes contracts" para alinhamento da equipe ([01:08:47](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.lzhtd144efh2)).
  - **Encerramento da Discussão de Desempenho**: Gabriel agradece pela colaboração de todos e expressa a intenção do time de iniciar o trabalho prático para melhorar significativamente o desempenho da aplicação ([01:09:36](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.lpvcfotjfpsb)).
  - **Investigação de Problemas em Notificações SMS**: Samuel levanta um problema onde clientes de contratos "Auto" (Automóvel) não estão sendo notificados para a assinatura, observando que o canal de comunicação está chegando como SMS. Natan esclarece que o fluxo "Auto" sempre utilizou SMS e sugere que o problema possa ter origem em alterações recentes, recomendando que Samuel consulte Maicon e Renata sobre o código ([01:09:36](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.lpvcfotjfpsb)). Samuel planeja abrir uma solicitação de envio de código (Pull Request) com uma sugestão de correção feita por Cláudio, validá-la em ambiente de produção e compartilhá-la para revisão ([01:10:37](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.6jgyafjk0bno)).
  - **Escopo e Impacto das Falhas de Notificação**: Natan questiona se todos os contratos estão sendo afetados, e Samuel observa que o problema ocorre quando o canal de comunicação é SMS, enquanto contratos que chegam como e-mail parecem não ser afetados ([01:10:37](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.6jgyafjk0bno)). Natan ressalta que, atualmente, apenas perfis "ouro" estão sendo processados, limitando o número de contratos afetados, e destaca que o fluxo "Consignado", que possui um volume massivo de 700 contratos por dia, não apresenta erros, o que indica que o problema não é generalizado ([01:11:32](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.4gp3zgmucsn9)).
  - **Verificação da Falha com a Click Sign**: Samuel relata que, ao contatar a Click Sign via Slack, foi informado que não houve sensibilização de notificação da parte da empresa para os exemplos enviados, o que reforça a teoria de que o sistema está ignorando o ponto de notificação quando o canal é SMS. Natan menciona que também verificou a página de status da Click Sign, que indicava funcionamento normal, sem alertas ([01:12:03](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.36aknv8eh0xt)).
  - **Sugestão de Melhoria no Processo**: Natan sugere que seria benéfico para a equipe se a Click Sign pudesse enviar um evento via \*webhook\* quando um assinante fosse notificado, o que facilitaria o acompanhamento dos fluxos de trabalho ([01:12:55](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.mh9s7fp8obmh)).
  - **Reunião de Acompanhamento e Contexto**: A equipe se reúne novamente, trocando saudações e comentando sobre a natureza movimentada da sexta-feira, com diversos problemas técnicos ("BOPE") sendo tratados simultaneamente ([00:01:23](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.upgf192cgksn)).
  - **Análise Técnica no Signature Manager**: Samuel detalha que, no fluxo V1 do "Signature Manager", o sistema está ignorando a etapa de estímulo (notificação) ao cliente quando o canal de comunicação é identificado como SMS. Natan solicita o trecho de código que indica esse comportamento para análise e pede que Samuel verifique, na interface administrativa da Click Sign, se alguma notificação foi registrada para os contratos afetados ([00:03:03](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.z74gg81a5x1k)).
  - **Validação dos Casos e Coordenação**: Samuel e Natan confirmam que os exemplos de notificações bem-sucedidas anteriormente analisados referiam-se a contratos "Consignado", enquanto os problemas atuais são exclusivos de contratos "Auto" com perfil "ouro". Natan instrui Samuel a enviar o trecho de código apontado por Cláudio para os responsáveis pelo "Signature Manager" (SGM) para que possam auxiliar na investigação ([00:05:09](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.77aw3cjl83om)).
  - **Outros Problemas e Relatórios Contábeis**: Henrique menciona estar ocupado com outros problemas técnicos, e a equipe discute brevemente a conciliação dos relatórios contábeis de final de mês ([00:06:03](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.vb5uxcto8f15)). Gabriel observa que, embora o problema seja recorrente, o volume de erros deste mês foi significativamente menor do que em períodos anteriores, e a equipe expressa a expectativa de reduzir essas falhas até a resolução completa ([00:07:40](https://docs.google.com/document/d/1OnNUxTokvWH7GAu7LMGICCa2sqQ3AqpK2wybcI6HqS0/edit?ouid=108913238464406425154#heading=h.o724fupeedsh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5wuOcOk2cHo8uy5FD8URDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 3, 2026

## **Incidente 26/06 - Passagem de Conhecimento - Transcrição**

### **00:01:19**

  

**Maicon Barbosa Fiuza:** E aí, Gabriel? Beleza?

**Gabriel Da Costa Alves Junior:** E aí, Maon, beleza?

  
  

### **00:01:23**

  

**Gabriel Da Costa Alves Junior:** E você?

**Maicon Barbosa Fiuza:** Tô bem também, mano.

**Gabriel Da Costa Alves Junior:** Demais.

**Maicon Barbosa Fiuza:** A gente só conversa quando tem desgraça, né, bicho?

**Gabriel Da Costa Alves Junior:** Só cara, eu gosto de conversar com o povo, mas ultimamente eu assim era bom não conversar tanto porque é

**Maicon Barbosa Fiuza:** Tá triste negócio.

**Gabriel Da Costa Alves Junior:** Ah.

**Natan Rodrigues De Oliveira:** Alô,

**Gabriel Da Costa Alves Junior:** E aí,

**Maicon Barbosa Fiuza:** Hô.

**Samuel Cezar Da Silva Chagas:** Boa tarde,

**Maicon Barbosa Fiuza:** E aí,

**Samuel Cezar Da Silva Chagas:** pessoal.

**Natan Rodrigues De Oliveira:** boa tarde.

**Maicon Barbosa Fiuza:** gente?

**Gabriel Da Costa Alves Junior:** tarde.

**Samuel Cezar Da Silva Chagas:** Beleza?

**Natan Rodrigues De Oliveira:** Estão bem, gente?

**Samuel Cezar Da Silva Chagas:** Tudo bem? Vamos

**Gabriel Da Costa Alves Junior:** É uma cesta típica,

**Maicon Barbosa Fiuza:** Bo

**Gabriel Da Costa Alves Junior:** né, Samuel?

**Samuel Cezar Da Silva Chagas:** típica. Sexta tropa de elite, bope para todo lado. Ô, Natã e Maicel, aproveitando antes da nossa de iniciar de fato aqui a a nossa reunião, eh, tá chovendo de chamados,

  
  

### **00:03:03**

  

**Gabriel Da Costa Alves Junior:** Так.

**Samuel Cezar Da Silva Chagas:** inclusive tem um bope aberto para isso, né? Que os clientes de alta ali estão reclamando que não estão recebendo o estímulo ali para assinar o contrato, o link via e-mail, né? No caso, eu tô vendo aqui agora antes da de entrar aqui, eu tava vendo que ambos estão chegando com communication channel eh igual SMS. E parece que ali dentro do signature manager no fluxo pro fluxo V1, quando communication channel está se tá chegando eh como SMS, ele tá esquipando a parte de estimular a Click Signar o cliente. Não sei se vocês têm esse fluxo aí mais ou menos na cabeça, mas foi o que eu consegui encontrar aqui via cloud até. E todos estão batendo com essa característica, sabe, de estarem chegando com SMS e não estarem sendo notificados. Vocês sabem se faz sentido? Parece que faz sentido essa essa tese ali. Vocês se lembram mais ou menos desse fluxo de notificação ali do cliente?

**Natan Rodrigues De Oliveira:** Cara, se isso tá assim, foi uma alteração recente, tá? Porque até então os contratos estavam sendo notificados.

  
  

### **00:04:23**

  

**Natan Rodrigues De Oliveira:** Eh,

**Gabriel Da Costa Alves Junior:** อ

**Natan Rodrigues De Oliveira:** você tem você tem o recorte do código que o cloud afirmou estar

**Samuel Cezar Da Silva Chagas:** Tem.

**Natan Rodrigues De Oliveira:** assim?

**Samuel Cezar Da Silva Chagas:** Deixa eu, aliás, deixa eu puxar aqui no chat que já ficou bem lá para cima. Deixa eu achar

**Natan Rodrigues De Oliveira:** Beleza. E aí,

**Samuel Cezar Da Silva Chagas:** aqui.

**Natan Rodrigues De Oliveira:** só uma pergunta antes da gente começar aqui. Você tem acesso a Click Sign? Não, eh,

**Samuel Cezar Da Silva Chagas:** A de mim

**Natan Rodrigues De Oliveira:** não, não, não, acho que não precisa ser admir não,

**Samuel Cezar Da Silva Chagas:** não

**Natan Rodrigues De Oliveira:** mas você consegue ver se a gente estimulou,

**Gabriel Da Costa Alves Junior:** Что?

**Natan Rodrigues De Oliveira:** se a gente mandou a notificação pro

**Samuel Cezar Da Silva Chagas:** aqui,

**Natan Rodrigues De Oliveira:** contrato.

**Samuel Cezar Da Silva Chagas:** Tô até com uma tela da Click Sign aberta aqui com um dos

**Maicon Barbosa Fiuza:** Так.

**Samuel Cezar Da Silva Chagas:** casos.

**Natan Rodrigues De Oliveira:** Tá, vai ali em histórico,

**Samuel Cezar Da Silva Chagas:** Ehm

**Natan Rodrigues De Oliveira:** ó.

  
  

### **00:05:09**

  

**Natan Rodrigues De Oliveira:** Eh, operador com e-mail tal adicionou a lista de assinatura. Eh, cara, eu acho que esse é o exemplo que a gente tem, se eu não tô enganado, tá? de notificação. Mas esse daí é esse documento aí é de

**Samuel Cezar Da Silva Chagas:** documento não é de alto.

**Natan Rodrigues De Oliveira:** consignado.

**Samuel Cezar Da Silva Chagas:** Todos os que estão estão tendo esse problema são eh clientes de alto e tem a particularidade também de parece que todos eles são perfil ouro.

**Natan Rodrigues De Oliveira:** Não é só perfil ouro tá passando por

**Samuel Cezar Da Silva Chagas:** Uhum. É.

**Natan Rodrigues De Oliveira:** enquanto,

**Samuel Cezar Da Silva Chagas:** E todo então, OK. Todos são de alto, sim. Não tem consignado. Isso não tá

**Natan Rodrigues De Oliveira:** tá? Faz o seguinte, então.

**Samuel Cezar Da Silva Chagas:** rolando.

**Natan Rodrigues De Oliveira:** Manda manda pro pessoal aqui que eles eles estavam alterando o SGM. Manda o trecho do código que o Cláudio apontou.

**Samuel Cezar Da Silva Chagas:** Beleza, beleza,

  
  

### **00:06:03**

  

**Natan Rodrigues De Oliveira:** Aí a gente dá uma olhada aqui também para ajudar.

**Samuel Cezar Da Silva Chagas:** tranquilo. Eh, na sequência eu já mando aí para vocês para não misturar demais os BOS aqui.

**Natan Rodrigues De Oliveira:** Tá.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Gabriel Da Costa Alves Junior:** Ver se pessoal vem. Henrique, boa tarde.

**Henrique Luiz Sousa:** E gente, boa tarde.

**Samuel Cezar Da Silva Chagas:** Boa

**Henrique Luiz Sousa:** Aí eu entrei em uma em outra outros problemas aqui e acabei

**Samuel Cezar Da Silva Chagas:** tarde.

**Henrique Luiz Sousa:** me perdendo com o tempo.

**Samuel Cezar Da Silva Chagas:** Sexta-feira devia ser proibido da problema, né, Henrique?

**Henrique Luiz Sousa:** Pois é. Pois é.

**Gabriel Da Costa Alves Junior:** Sugeri bloquear aquele canal de bote lá na cesta.

**Henrique Luiz Sousa:** Tá doido. Ah, se fosse um só tava bom, gente.

**Natan Rodrigues De Oliveira:** Ô, mas vocês estão falando que tem mais de um, mas esse mais de um é contracts ou são outros

**Henrique Luiz Sousa:** Não, não. É outros,

**Natan Rodrigues De Oliveira:** assuntos?

**Henrique Luiz Sousa:** outros temas que eu tô olhando aqui

**Natan Rodrigues De Oliveira:** Ah,

**Samuel Cezar Da Silva Chagas:** Não,

  
  

### **00:07:40**

  

**Henrique Luiz Sousa:** também.

**Natan Rodrigues De Oliveira:** tá.

**Samuel Cezar Da Silva Chagas:** os outros são mais relacionados Ah, a conciliação ali do dos relatórios de final de mês passa por contracts, mas não tem eh o BO maior tá sendo esse das notificações mesmo.

**Natan Rodrigues De Oliveira:** Mano, todo mês tem esse problema com relatório contábil, né, cara? Impressionante, mano. E tipo, já faz o quê? Vários anos que tem isso, mano.

**Samuel Cezar Da Silva Chagas:** Ne.

**Gabriel Da Costa Alves Junior:** A a boa notícia é que foi bem menor o volume da nossa

**Natan Rodrigues De Oliveira:** Caramba,

**Samuel Cezar Da Silva Chagas:** Ja.

**Gabriel Da Costa Alves Junior:** responsabilidade esse mês. Messe passado foram centenas, assim,

**Natan Rodrigues De Oliveira:** legal.

**Gabriel Da Costa Alves Junior:** antes até mais, agora foi um volume bem menor e a gente que a gente todos aqui estão tratando, né, de coisas que causam isso.

**Natan Rodrigues De Oliveira:** Uhum.

**Gabriel Da Costa Alves Junior:** Então o intuito é que aconteça cada vez menos. até zerar, se Deus

**Natan Rodrigues De Oliveira:** Que bom, que

**Gabriel Da Costa Alves Junior:** quiser.

**Henrique Luiz Sousa:** Aí

**Natan Rodrigues De Oliveira:** bom.

**Henrique Luiz Sousa:** sim.

**Gabriel Da Costa Alves Junior:** Será que aparece mais alguém,

**Henrique Luiz Sousa:** Hum.

**Gabriel Da Costa Alves Junior:** Henrique?

**Henrique Luiz Sousa:** Acho que a gente pode começar. Eh, o time tá todo aqui, né? Tem o o Lucas e o o Gui que confirmaram que vinham também, mas acho que a gente pode eh de repente até gravar aqui e depois passar. Eles assistem. Boa. Mas vamos lá. Vamos começar então. Tudo bem a gente começar a gravar aqui também? Pera aí que eu

**Gabriel Da Costa Alves Junior:** Essa min internet travar alguma coisa,

**Henrique Luiz Sousa:** quando Quando a transcrição

**Gabriel Da Costa Alves Junior:** vocês me avisam estável aqui. Okay.

**Henrique Luiz Sousa:** tá ativa ali, não deixa pôr a gravação já. M.

  
  

### **A sessão foi encerrada após 00:09:36**

  

### **00:09:51**

  

**Henrique Luiz Sousa:** É, gente, eu não sei fazer mais. Sumiu a opção de gravar, cara. Bom, vamos com a transcrição mesmo,

**Gabriel Da Costa Alves Junior:** Não,

**Henrique Luiz Sousa:** só vai.

**Gabriel Da Costa Alves Junior:** verdade.

**Henrique Luiz Sousa:** Tá bom.

**Gabriel Da Costa Alves Junior:** Para mim também não parece.

**Henrique Luiz Sousa:** É.

**Gabriel Da Costa Alves Junior:** Beleza? Eh, mas o que eu vou conversar aqui, apresentar para vocês, tá tudo documentado, então vai ter material para quem quiser se aprofundar depois, até se a gente for atuar nesses pontos mesmo, já é um, já é uma partida ali, já é uma base ah das ideias, tá? Eh, o intuito dessa reunião é pra gente alinhar, né, as causas que provocaram aquele BOP no final do mês passado, foi que aconteceu durante o fim de semana, entre a noite, madrugada de sexta e amanhã e tarde de sábado, eh onde muitos contratos foram impactados por não ter em alguma das etapas depois da assinatura no SGM, eh, os contratos não foram atualizados, não não avançaram, não seguiram ou pro pagamento do cliente ou pro onboarding desse contrato também. Eh, naquele dia, ah, a gente corrigiu todos esses contratos e depois a gente foi anotando as causas que a gente tinha encontrado, que poderiam ter provocado esses erros, tá?

  
  

### **00:11:35**

  

**Gabriel Da Costa Alves Junior:** foi uma bola de neve, digamos assim, eh, pequenos, algumas alguns, digamos assim, algumas deficiências de resiliência no sistema ou de desempenho, eh, ou, eh, ou duplicidade de algumas coisas foram se acumulando, degradando a experiência, eh, e o desempenho ali também. E no final uma coisa errada acabou assim, a falha em um contrato acabava impactando em vários outros por tabela. Eh, então a gente anotou alguns pontos aqui. Eu criei uma uma pasta no Confluence com uma página para cada um desses pontos que a gente anotou foram sete no total. Eh, então tá aqui disponível para quem puder ver aqui dentro de components. Eu coloquei dentro de spikes, a gente vê se esse é o lugar correto para isso mesmo, mas tá aqui melhorias do fluxo de assinatura a identificados durante o Warhome do dia 27. Nesse dia, já entrando aqui na solução um, ah, nós identificávamos os contratos que estavam com problema e a ação foi foi reprocessada, todos eles, eh, dependendo da etapa que ele tava, mas o de maior volume aqui foi sensibilizar essa assinatura no em document, eh, perdão, em contracts mesmo. muitas vezes não tá tá vacinado nesse GM, mas não está vacinado em em contract.

  
  

### **00:13:19**

  

**Gabriel Da Costa Alves Junior:** Você não tá ensinado em contract, não segue o caminho, por exemplo, para sensibilizar essa assinatura no banquinho e pedir o pagamento. No dia, a gente utilizou bastante um end point que já existe lá eh no no controller de manutenção, que é o retry signature. Vou mostrar aqui. É esse point aqui a gente usou bastante ele. Foram 100 documentos que a gente precisou reprocessar dizendo que eles estavam assinados. Eh, esse end point ele resolve, ele atualiza o documento e e nesse conjunto de documentos permite que o contrato avance, mas vocês podem notar que as essas informações a gente consegue obter elas, mas não tão facilmente para quem ou não tem contexto da das aplicações ou não tem acesso ao metabase, tá? Eh, nele a gente passa o ID de referência do documento, o status que foi todos assinados e quando esse assinatura ocorreu, que geralmente é a data de atualização lá na SGM. Ele funcionou, mas realmente foi uma troca de IDs muito grande. Passa a lista de ID para cá, pega numa base e extrai outra lista de IDs e passa para lá. Eh, então a ideia do Nathan até por um PR, uma um PR que ele abriu, tá fechado agora, mas que ele sugeriu depois, a gente facilitar esse esse reprocessamento caso seja necessário.

  
  

### **00:15:07**

  

**Gabriel Da Costa Alves Junior:** A ideia é que com a com a implementação das outras soluções aqui a seguir, talvez isso não seja mais necessário, não ocorra de novo, mas se ocorrer o end point deveria ser de mais fácil acesso, tá? E de entendimento também. Então, a ideia aqui é ter o end point de reprocessamento da CCB assinada pelo número do contrato, tá? Eh, então que vocês podem aqui é um é um é um resumo do que esse do que ess point fazia. E a ideia principal é ter onde você passa o número do contrato, ele verifique até uma adição no PR que partindo daquele daquela premissa, Natan, uma adição no PR que você fez, eh, a ideia é de ele recupera o contrato, recupera as assinaturas desse contrato, verifica o o status de cada um dos documentos, porque acontece, pessoal, o que importa é CB, mas eh acontece de a gente olhar no no PSP Contracts e ter lá dos três contratos, um tá assinado, dois tá assinado e o outro não tá atualizado ainda. Então mesmo que a se a CCB tivesse assinada é a que vai ser usada para pro gatilho principal, seria interessante manter essa atualização sempre com SGM. Então, nesse end point, a gente poderia recuperar todos os contratos documentos do contrato, eh, verificar quais não tem, quais não estão assinados ainda, consultar no SGM ou e a o status daquele documento.

  
  

### **00:16:55**

  

**Gabriel Da Costa Alves Junior:** Se estiver assinado algum status desatualizado, a gente atualizar a BSP Contracts. E se no caso a CCB for assinada, ele prossegue publicando o evento, hoje é evento no momento, né? Eh, de status de documento atualizado, tá? Então, digamos assim, o contrato tá travado por causa de assinatura, a gente resolve todos elas, atualiza todas elas e permite que o contrato seja. Então isso fica muito mais fácil eh de, por exemplo, um suporte, um N1, N2 atender. Ele não precisa saber desses IDs, dessas datas, porque inclusive a data da assinatura vai ser recuperada automaticamente ou do SGM, ou a que já tá salva na assinatura eh no BSP Contracts para publicar o evento. E o interessante que até a resposta desse desse end point a gente pode deixar um pouco mais estruturada, mais clara. Esse aqui é um exemplo do que eu imaginei para uma resposta. Eu pedi para reprocessar um contrato que tem três documentos para assinar. A CCB, o débito em conta e o prestista. Por exemplo, a CCB não estava assinada ainda, eu reprocessei ela. Eh, débito em conta também não reprocessei.

  
  

### **00:18:18**

  

**Gabriel Da Costa Alves Junior:** E prestamista, por exemplo, ainda não está assinado. Eu posso retornar que ele continua pendente na fonte. Então assim, eu eu dou o retorno de cada um dos documentos que pertencientes ali ao envelope. Eh, isso aqui ele vai depender da solução dois que a gente vai falar logo em seguida, né, que eh já é a troca do domínio, do evento de domínio para fila. Mas isso facilitaria bastante uma próxima atuação se a gente precisar fazer, tá?

**Samuel Cezar Da Silva Chagas:** Acho fica bem mais simples pelo número do contrato, né? Hoje mesmo eu precisei fazer esse end point aí eu até eu demorei a achar ali os reference id a data é um pouquinho custoso mesmo.

**Gabriel Da Costa Alves Junior:** E vamos considerar que se a gente quiser deixar a data correta mesmo, eh, sei lá, são 100 contratos,

**Samuel Cezar Da Silva Chagas:** É.

**Gabriel Da Costa Alves Junior:** todos eles com datas diferentes. Ia ser complicado se a gente não quisesse deixar uma data padrão de assinatura. O que eu gosto sempre de deixar o mais correto possível. Então você teria que tá mais próximo da data que o SGM eh foi assinado. Aí você teria que ter uma cone cada data ia ser diferente, então não daria para padronizar o que aqui vai ser automático.

  
  

### **00:19:45**

  

**Gabriel Da Costa Alves Junior:** Lá na tá mudo.

**Natan Rodrigues De Oliveira:** Essa questão da data realmente é um ponto é um ponto bem crítico, porque se a gente não vai pela data correta, um dos lados perde, né? Ou a gente perde pagando parte do IoF que o cliente tinha que pagar ou o cliente

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** paga mais do que ele tem que pagar de IOF, né? Então, realmente é um ponto importante. Mas assim, cara, eu gostei bastante desse dessa adição que você propôs, porque eh pensando no no fluxo que tá depois no end point, né, no use case, no num service da vida, a gente também pode usar ele para construir um wat dog, né? Eh, se o contrato já tá, sei lá, algumas horas parado em aing signature, a gente pode disparar esse watch Dog, usar esse fluxo que você tá propondo para ir bater no SGM, ver se tá tudo bem e tal. Então, realmente ficou bem completinho,

**Gabriel Da Costa Alves Junior:** Gente perfeito,

**Natan Rodrigues De Oliveira:** cara.

**Gabriel Da Costa Alves Junior:** a gente vai chegar lá.

**Natan Rodrigues De Oliveira:** Ah, boa, boa, boa.

**Gabriel Da Costa Alves Junior:** Muito bom. Perfeito.

  
  

### **00:20:44**

  

**Gabriel Da Costa Alves Junior:** E é isso. A ideia é ser utilizável tanto se a gente precisa bater ou na automação de alguma de algum procedimento aí. E é legal ter essa questão da data porque assim, não realmente assim nem sempre foi claro para mim a importância dessa data de assinatura, mas eu lembro de já ter participado de um outro problema eh que o e o IOF teve um cálculo discrepante ali, porque a diferença das datas era grande. Então, né, pode até causar, essa é uma simples data, mas que pode causar erro de cálculo. Beleza? Esse é o primeiro ponto, pessoal. Então vocês ficam à vontade para sugerir, perguntar qualquer dúvida, tá? Vou passar pro segundo. Todos aqui são importantes, mas esse é o que mais eh ficou evidente pra gente que poderia tá ter melhorado, né? É uma dor que o Natan já citou há um certo tempo que a gente agora tem, espero ter o o o foco talvez de melhorar essa parte que é a substituição de domínio de eventos de domínio por fila, tá? no SQS ali no BSP contracts.

**Samuel Cezar Da Silva Chagas:** Угу.

**Gabriel Da Costa Alves Junior:** Então hoje eh o fluxo é esse que tá desenhado aqui.

  
  

### **00:22:13**

  

**Gabriel Da Costa Alves Junior:** Então a gente recebe um um evento do CAFCA de que o documento mudou de status. No caso, esse evento é publicado pela SGM. Eh, a gente processa, recebe esse evento e depois republica um evento de domínio ali para que todas as ações provenientes dessa assinatura sejam tomadas. Aí quando eu tô falando é tudo que pode travar o contrato dali para frente. Então se a gente tá falando de criação de aplique, não, de de sensibilização de assinatura, de atualização de status, de solicitação de pagamento, tudo isso vem conta que esse evento de domínio seja processado corretamente. E qual que é o ponto? Quando a gente recebe esse evento do SGM, a quando o consumer aqui já recebe e dá o o Acknology, pro Cafa, tá tudo certo e passa a responsabilidade agora pro evento de domínio. Então, se como o evento também tá na memória, qualquer coisa que faça a gente perder esse esse esse evento, eh, a gente não tem resiliência para retrocessar. Então, por exemplo, lá, deu um crash na JVM, eh, não, não sei se aconteceu, mas deu um out of memory aqui. Eh, deu qualquer um outro erro nesse processamento, como aconteceu no sábado e na sexta, a gente não consegue reprocessar automaticamente.

  
  

### **00:23:52**

  

**Gabriel Da Costa Alves Junior:** A solução então é substituir esse esse evento domínio por uma fila SQS ali que a gente já já é o padrão da Creditas Usar quando a gente precisa tratar com coisas assim. Eh, permite a escalabilidade grande, já conhece, né? E além de ter aência, a resiliência dos próprios retrais, tem todo aquele controle, ah, inclusive com DLQ a gente pode ter ali com a Amazon, né? Eh, então a ideia ter essa solução é ter um fluxo assim. Agora eu recebo o evento de do

**Samuel Cezar Da Silva Chagas:** Так.

**Gabriel Da Costa Alves Junior:** SGN e ao invés de eu publicar um outro de domínio, eu coloco na fila. Então aí eu vou ter um outro consumo para essa fila que vai fazer que vai dar prosseguimento com aquilo e se algo falhar nesse momento, eu vou ter uma, eu vou ter além dos retos, vou ter a DQ para poder tratar. Isso segue bastante a diretriz aqui de arquitetura e escalabilidade que a gente tem, eh, que o Renato aqui trouxe pra gente como base, tá? Aqui ilustra bem qual é o fluxo ideal, tá? Então aqui a gente tem a recepção do evento, a gente tem a fila interna SQS, a gente tem processamento daquilo, depois as saídas é o normal que a gente tem trabalhado.

  
  

### **00:25:38**

  

**Gabriel Da Costa Alves Junior:** Então esses esses links também estão estão disponíveis aqui, tá pessoal? Na na documentação. E a gente já tem um um draft que o Natan já adiantou das alterações da aplicação para isso, tá? Então aqui a gente a gente vê, né, a o novo processador da fila, todas as alterações aqui. Eu já dei uma olhada, a gente já tá bem próximo do que a gente precisaria. Eh, eu acho que o que que a gente tem que ter aqui é é tempo e foco para testar isso, talvez de uma forma paralela ali, eh, fazer algum

**Samuel Cezar Da Silva Chagas:** E esse ponto, Gabriel, na teoria, ele sanaria todos aqueles steps que a gente tá vendo aqui nos últimos dias que jogam,

**Gabriel Da Costa Alves Junior:** Ja.

**Samuel Cezar Da Silva Chagas:** vamos dizer assim, um contrato no limbo, por exemplo, a gente recebeu meu evento ali. Hoje é o domain event, né? Se acontece algum erro que não cria application, que não eh às vezes que cria application, mas que não sensibiliza a assinatura lá pro banquinho, todos eles estão nesse interim onde o domain evento, né? creio eu. Eh, essa substituição, na teoria sanaria todos esses três ou quatro gaps que a gente tem de steps que podem jogar um contrato, deixar um contrato no limbo ali.

  
  

### **00:27:18**

  

**Samuel Cezar Da Silva Chagas:** Acho que sim,

**Gabriel Da Costa Alves Junior:** A ideia é essa,

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** é é ter esses erros terminais de processamento em qualquer uma dessas etapas, eles poderiam sim jogar essa mensagem para uma DLQ pra gente retentar ou até poderia ter, vamos supor assim, DLQs de acordo com cada etapa. Eh, mas sim, a ideia é algo acontecer algum erro na mensagem, eu ter como reprocessar e ela não eu não perder ela da memória como tá hoje.

**Natan Rodrigues De Oliveira:** Boa. Ótimo ponto. Eh, gente, só duas coisas aqui para acrescentar. Eh, eu vou ter que, eu acho que eu posso puxar essa solução aí, tá? Porque até quarta-feira eu preciso desenvolver um ponto para mandar todos os documentos pro banquinho, tá? E aí, para isso, eu preciso que os documentos estejam assinados. E aí, pra gente não cair naquela coisa de, ah, primeiro chegou o documento ACB assinado, os outros não chegaram, já vou processar pagamento e tudo mais. Então, acho que seria interessante eu represar ali, como tá no PR, né? Primeiro represa o envelope até todos chegarem,

  
  

### **00:28:23**

  

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** só depois que eu mando a CCB assinada. Eh, mas aí talvez eu possa puxar porque até quarta-feira eu preciso disso em produção. Beleza? Só um, e aí um segundo ponto que eu queria acrescentar aqui. Eh, o Gabriel, eu tava focado em outra coisa aqui, mas não sei se você comentou sobre a questão do do main event e o por ele tá sendo ruim ali com essa questão do cubernetsk, né, que a gente usa hoje. Não sei se tu chegou a tocar nesse ponto,

**Gabriel Da Costa Alves Junior:** Certo?

**Natan Rodrigues De Oliveira:** mas eu posso hã

**Gabriel Da Costa Alves Junior:** Eh, não é,

**Natan Rodrigues De Oliveira:** falar

**Gabriel Da Costa Alves Junior:** talvez não tenha sido o motivo o o o ofensor desse desse desse Warhome que a gente participou,

**Samuel Cezar Da Silva Chagas:** Okay.

**Natan Rodrigues De Oliveira:** não, não.

**Gabriel Da Costa Alves Junior:** mas eu vi eu vi em outros momentos antes até da de ter feito eh melhorias ali no no nos recursos da aplicação, quando a aplicação ela restava, esse erro aqui acontecia mais de pessoas que não recebiam o desembolso porque eh os eventos se

**Natan Rodrigues De Oliveira:** Boa.

**Gabriel Da Costa Alves Junior:** perdiam.

  
  

### **00:29:27**

  

**Natan Rodrigues De Oliveira:** Aí assim, só para explicar aqui pro pessoal, às vezes alguém não tem esse esse contexto, esse conhecimento, né? Mas o essa questão dos domain events aí é um é uma parada meio antiga do Spring, se eu não me engano foi criada lá em 2005, 2007, alguma coisa assim. Só que assim pra era do Cubernetes,

**Gabriel Da Costa Alves Junior:** Uhum.

**Natan Rodrigues De Oliveira:** ela já não é tão interessante assim, porque a ideia do do Cubernetes é justamente você ter réplicas, né, da da suação para você trabalhar em paralelo ou trabalhar com escalabilidade horizontal. E como os pods,

**Gabriel Da Costa Alves Junior:** Mhm.

**Natan Rodrigues De Oliveira:** os contêiners, eles são muito mais efêmeros, vamos se dizer, né? Eles nascem, morrem, nascem, trocam e escalam e morrem de novo. Então essa questão de você ters do Spring traficando na sua, traficando não, perdão, trafegando, eh, trafegando na sua aplicação é bastante ruim porque ele tá em memória, tipo, você não tem uma uma infraestrutura externa para lidar com esses eventos,

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** né, com essas mensagens, como SKS, como CAFC, como Rabbit MQ, tudo mais.

  
  

### **00:30:28**

  

**Natan Rodrigues De Oliveira:** Então, se você faz um deploy, por exemplo, e era uma coisa que a gente tinha lá na antiga BSP, tá? Eu tinha muitos problemas em um ponto específico, tanto do contex quanto do banquinho. E esses problemas aconteciam justamente quando a gente tinha um deploy, porque trocava, né? Eh, matava um pó de e outro. Então, é uns pontos interessantes aí pra gente minimizar também os erros que acontecem. Mas esse erro não foi o causador, né? Como o Gabriel bem falou aqui. A gente vê mais ali na no passo de ativar o contrato, se eu não tô enganado. É ali que a gente tem mais erros dessa questão do event. Mas só pra gente aproveitar a agenda aqui e agregar um pouco mais também.

**Gabriel Da Costa Alves Junior:** Pronto.

**Henrique Luiz Sousa:** Boa. Eh, sobre a proposta de solução, eu gostaria só de acrescentar um ponto que eu acho que é importante que a gente tenha um um mecanismo de controle do que está sendo processado ou não. Então, tudo que a gente mandou para fila, seria importante a gente ter de forma fácil a visualização, né, se aquilo eh tá em que em que status aquilo está, então, pô, tá tá sendo processado, não tá, quantas repentativas eu tive, eh, coisas assim.

  
  

### **00:31:46**

  

**Henrique Luiz Sousa:** E seja fácil pra gente mapear isso e reprocessar, né? Então, eh, uma forma de controlar isso seria importante a gente ter. E outro ponto, eh, é a questão da idem impotência, né, já que a gente já vai mexer nesse fluxo também, que nós tenhamos idem potência aí nos eventos que na no processamento desses eventos que que a gente vai receber, né? Então, acho que vale a gente considerar nessa nessa solução.

**Gabriel Da Costa Alves Junior:** Opa, beleza. Vou vou adicionar as contribuições, pessoal. Obrigada.

**Samuel Cezar Da Silva Chagas:** อ

**Gabriel Da Costa Alves Junior:** Eh, mas é a gente viu é que aparentemente nessa abordagem mais moderna é bastante vantagem trocar eh seja pelo acompanhamento, resiliência, não ter problema, por exemplo, de essa questão dos potes e ter esse controle externo aí para ajudar a gente. já teria atrelado com isso até também já presente no PR que o Nathan no Draft que o Nathan subiu e ele já tocou nesse assunto também. tem uma outra solução que isso aqui sim ele ele contribuiu bastante a falta disso, na verdade contribuiu bastante pro pro último incidente. Natan, pode me corrigir se eu tiver errado, mas eh o a a sugestão é ter um gate, um envelope para para processar, né?

  
  

### **00:33:31**

  

**Gabriel Da Costa Alves Junior:** Coloquei pagamento aqui, mas não processar a assinatura, né? só quando for o documentos, quando for o evento do da CCD. Eh, como eu tinha falado, o SGM ele publica o evento de documento assinado e eh lá tem uma lista de documento. Então, vamos supor no consignado podem ser até três hoje. Pode ser que amanhã tenha, a gente não sabe quantos documentos vão ter, isso pode ser dinâmico. Eh, esse evento chega em contracts, que então processa para cada um dos eventos que chega ele. dispara o mesmo fluxo, que também sensibiliza essa assinatura no banquinho. Só que se chegar três, por exemplo, se chegar três eh eventos, ele vai fazer o mesmo fazia o mesmo processo três vezes. E nos primeiro documento tudo acontecia, certo? No segundo documento, eh, por exemplo, a gente poderia tomar um erro de duplicidade. Ah, vamos supor, chegou o primeiro documento, eu falei que tá assinado e pedi o pagamento em seguida. Chegou segundo o documento, eu estou tentando falar que tá assinado de novo, só que o banquinho não é bobo e fala: "Opa, esse aqui já tá assinado".

  
  

### **00:35:01**

  

**Gabriel Da Costa Alves Junior:** Não tem porque você fazer isso de novo. Ah, isso são erros que tão tão acontecendo. Eram os erros eh de acho que pé de request, alguma coisa assim. o que acabava e e e o que que eu entendi ou pior disso, esses erros eles contavam para pro Circuit Breaker. Então, muitos, muitos eventos chegando, eram mais erros de de de duplicação, por exemplo, e esses erros entravam pra conta do Circuit Baker, acabava abrindo e os próximos que chegavam nem mesmo o primeiro documento ia pro banquinho. Ah, então a gente viu que não tem a necessidade nesse momento de de fazer esse comando mais de uma vez. Aí a ideia aqui é fazer esse gate e somente

**Henrique Luiz Sousa:** Ô, ô, Gabriel, rapidinho,

**Gabriel Da Costa Alves Junior:** processar

**Henrique Luiz Sousa:** vou só uma dúvida no problema. Quando o circuito abria, o que que que acontecia do nosso lado? O que que acontece,

**Gabriel Da Costa Alves Junior:** as requisições,

**Henrique Luiz Sousa:** na verdade?

**Gabriel Da Costa Alves Junior:** as requisições pro banquinho eram negadas.

**Henrique Luiz Sousa:** Tá, a gente não faz a requisição porque o circuito tá aberto e aí a gente não retenta depois também não tem nenhum mecanismo de reprocessar.

  
  

### **00:36:20**

  

**Gabriel Da Costa Alves Junior:** Vou chegar nisso ali.

**Henrique Luiz Sousa:** Ela é simplesmente é boa.

**Gabriel Da Costa Alves Junior:** Tem é tem uma análise desse ponto também. Tem um mecanismo de retentativa, mas o os tempos não estavam batendo. Então ele retenta três vezes, mas em muitos casos o circuito ainda tava fechado, ainda tava aberto quando eu retentava.

**Samuel Cezar Da Silva Chagas:** tava descasado.

**Gabriel Da Costa Alves Junior:** Então os erros, eh, tava descasado. Então, os erros de circuito, eh, pros que aconteciam erro de circuito no primeira sensibilização de assinatura, para esses dava dava o problema lá de não atualizar o banquinho, então não seguir pro desembolso e até o retry também, tá? Então, eh, se não me engano, faltou verificar isso aí, mas ah, até o retry dessas chamadas pro banquinho, eh, então cada, vamos supor, chegavam três três eventos. Desses três, o primeiro era processado, o segundo dava erro por o primeiro já ter sido processado, tentava de novo, dava outro erro, tentava de novo, dava outro erro. a mesma coisa pro terceiro evento, pro terceiro documento. E a ideia até assim que já tá aqui também no draft é a gente ter um gate para disparar só quando for a quando, no caso assim quando o envelope tiver don, ou seja, quando a CC hoje, né, quando a CCB tiver assinada, então ele atualiza atualiza o documento, verifica se o envelope tá tá don,

  
  

### **00:38:02**

  

**Samuel Cezar Da Silva Chagas:** Sì.

**Gabriel Da Costa Alves Junior:** se for o CCB, vai tá até o envelope. tiver estiver don concluído, aí ele aí ele segue para aquele evento ou vila que a gente tinha falado antes. É o represamento que o Natã tinha citado.

**Samuel Cezar Da Silva Chagas:** Hoje só, só para ver se eu não entendi direito, por exemplo, chegou a CCB, a gente sensibiliza ali no banquinho, beleza? Ó, a assinatura da CCB chegou aí em seguida vai chegar ali assinado o

**Gabriel Da Costa Alves Junior:** Mhm.

**Samuel Cezar Da Silva Chagas:** seguro prestamista. A gente tentava sensibilizar de novo, mas como a gente já tinha sensibiliz sensibilizado a CCB, ele dava um bad request por conta disso.

**Gabriel Da Costa Alves Junior:** Sim,

**Samuel Cezar Da Silva Chagas:** Hum.

**Gabriel Da Costa Alves Junior:** foi feito um ajuste,

**Samuel Cezar Da Silva Chagas:** Tá.

**Gabriel Da Costa Alves Junior:** se não me engano, né, Natã, onde considerou qual é dos documentos que eram só incluir a CCB, mas não sei se aquilo foi só paliativo, se vai continuar daquela forma, mas acho que isso aqui seja o ideal mesmo.

**Henrique Luiz Sousa:** Eh, eu tenho uma outra dúvida. No momento em que a gente recebe aquele erro do banquinho ali, né, falando que o contrato já tá lá, que não precisa ser assinado porque já tá assinado, eh, a gente não não deveria ter um um mecanismo de tratamento de

  
  

### **00:39:28**

  

**Henrique Luiz Sousa:** erro para saber lidar com isso e continuar o nosso fluxo. E aí, ao invés de do cir do circuit breaker abrir ali com esse erro, a gente tratar mesmo do eh tratá-lo programaticamente.

**Natan Rodrigues De Oliveira:** No no no no novo fluxo, a gente tem no novo fluxo de contracts, mas consignado, como tá no fluxo anterior,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** ainda ainda não ainda não segue essa resiliência, né? A gente sempre marca ali quando que a criação foi feita da application, quando que foi assinada, se foi solicitada pagamento e a partir dessas flags a gente consegue controlar um possível reprocessamento, né? Mas tudo isso tá num novo fluxo.

**Henrique Luiz Sousa:** Uhum. Tá. Mas eu digo assim, por exemplo, quando a gente bate lá, eh, e a gente pede a solicitação do da assinatura de novo, né, no banquinho, eu imagino que ele deve dar um bad request pra gente, alguma coisa assim, né? Eh, e aí a gente tratar esse esse erro, essa exception para não deixar o circuito abrir e a gente saber lidar com isso, entendeu?

**Gabriel Da Costa Alves Junior:** é o hoje não considerar alguns tipos de exceção pro tanto pro circuit Baker quanto pros retrih e mas ainda assim eu estou

  
  

### **00:40:41**

  

**Henrique Luiz Sousa:** Угу.

**Natan Rodrigues De Oliveira:** M.

**Gabriel Da Costa Alves Junior:** batendo de novo onde eu não precisaria bater. Então, a ideia de ter o gate aqui, isso pode entrar paralelo também, caso a gente até para pro evento ou fila que o gate vai seguir, eh, para servir para isso também, mas nem teria necessidade de bater duas vezes lá, porque aqui eu estou garantindo que o envelope está concluído,

**Henrique Luiz Sousa:** M.

**Gabriel Da Costa Alves Junior:** não um documento específico. Então, por exemplo, se chegou primeiro, se a CCB for a última que chegar, só quando ela for processada que eu vou concluir o envelope, independente de quando for.

**Henrique Luiz Sousa:** Tá, mas aí se a gente tiver um cenário de ter, sei lá, o evento duplicado, alguma coisa assim, e bater duas vezes lá, o erro continua.

**Gabriel Da Costa Alves Junior:** Vai.

**Henrique Luiz Sousa:** a gente muda a solução para para eu entendo que essa mudança reduz o impacto, né? O impacto reduz bastante,

**Gabriel Da Costa Alves Junior:** Mum.

**Henrique Luiz Sousa:** mas ainda o erro pode acontecer. É boa.

**Gabriel Da Costa Alves Junior:** Sim,

**Henrique Luiz Sousa:** Eu eu não sei se seria over também olhar para isso, mas acho que vale a gente considerar, né?

**Gabriel Da Costa Alves Junior:** tá anotando também, Mas são boas observações.

  
  

### **00:42:20**

  

**Gabriel Da Costa Alves Junior:** Eu acho que isso aqui, o Gate mais eh a gente tratar os tipos de erro que que que são retornados para identificar o que é de negócio, o que não é, que é uma uma regra de negócio que não é. Acho que cobre isso aqui

**Henrique Luiz Sousa:** Show.

**Gabriel Da Costa Alves Junior:** completamente.

**Henrique Luiz Sousa:** E aí o o Gate ele eu eu fiquei na dúvida se ele entraria junto com o que o Natan vai puxar. Seria a solução ali que o Natan vai tratar já,

**Samuel Cezar Da Silva Chagas:** Yes.

**Henrique Luiz Sousa:** né?

**Gabriel Da Costa Alves Junior:** aqui já tá no no PR, mas eu trouxe aqui em soluções diferentes porque ao meu ver são assuntos diferentes.

**Henrique Luiz Sousa:** Tá, tá. Вот.

**Gabriel Da Costa Alves Junior:** Até na questão de minha sugestão, minha questão de testes e tudo, validação, eu acho que deveriam ser entregas diferentes aqui. Beleza? Aí se não tiverem mais um ponto. Avançando aqui, a gente tem uma outra solução, eh,

**Henrique Luiz Sousa:** Так.

**Gabriel Da Costa Alves Junior:** que também acontece de vez em quando, que é aqui, após um contrato ser assinado, cont executa state hoje, né, que orquestra quatro passa sequenciais pelo banquinho.

  
  

### **00:43:43**

  

**Gabriel Da Costa Alves Junior:** aqui que a gente já conhece, onde ele eh atualiza aqui os débitos, cria application, assina, pede pagamento. Cada passo tem depotência local pro leg. Eh, mas é mas existe, resumindo aqui, existe um um outro problema. A gente não tem resiliência quando a gente pede a criação dessa application lá no banquinho. O exemplo, circuito tá aberto por uma sensibilização de assinatura de um outro contrato, eu não vou conseguir criar application do próximo. Aconteceu isso. É o é o cenário que o que o Samuel identificou aqueles 200 contratos essa semana, tá? Eh, até são contratos que saíram fora do nosso escopo no dia que a gente estava atuando, porque a gente tava contando com applications criadas, assinadas, mas não desembolsadas. Nesse cenário, nem sequer elas foram criadas, tá? Eh, tem também os retis nesses endos de criação, mas aquilo tava descompassado com circuit breaker também. A ideia daqui, quando a gente fala em resiliência, acho que meio que padrão é também trazer fila para esse para esse para esse passo, tá, pessoal? Eh, hoje hoje a gente tem o retry aqui, que ele tenta três vezes, é exponencial pelos cálculos aqui até no máximo de 3 segundos.

  
  

### **00:45:23**

  

**Gabriel Da Costa Alves Junior:** Eh, mas ó, a análise que a gente fez que o P breaker daquele naquele momento ele abriu para 50% das falhas, né, que tava 5 segundos antes ali do do RF, então tava descompassado e deu os três atrás, falhou a aplicação. Então a gente precisou, como não tinha a alguma estratégia de resiliência ali além do retryve, a gente precisou fazer na mão mesmo pedindo ali a criação da da application e todos aqueles passos de application sem assinatura pede pede pagamento. Então a ideia aqui, ah, e aqui também adicionamos aquele aquele ponto que o B ele não ignera ignora erro de negócio. Então, eh, application, por exemplo, application já existente, eh, o contrato já tá assinado ou o contrato já tá pago. Erros desse sentido, quando eu tentei fazer de novo, eles entram ainda no circuit break. Uma das sugestões é que eles não entrem. É só erros, alguns erros 500 ali, coisas que não são de negócio mesmo, tá? Então a ideia aqui é adicionar primeiro isso aqui não não exatamente paraa criação do application, mas para qualquer coisa que mexe com as chamadas ao kinho, tá? eh adicionar a ignorar algumas exceções na configuração do Secret Breaker.

  
  

### **00:47:04**

  

**Gabriel Da Costa Alves Junior:** Então aqui tem que validar também. Isso aqui são as que eu encontrei, né? Tem que ver todas as que podem ter pra gente adicionar. E tudo que for de conflito, de bad request ou de alguma coisa que eu não consiga processar, talvez eu possa tirar desse circuito e a solução de longo prazo aqui é fila para isso também. Então, tentei criar a aplicação, falhou uma, falhou duas, falhou três, manda para fila e a

**Natan Rodrigues De Oliveira:** Opa, só um só um ponto nisso. a gente tem uma fila para para esses casos aí,

**Gabriel Da Costa Alves Junior:** gente

**Natan Rodrigues De Oliveira:** para pros states. Eh, talvez a gente só esteja escondendo os erros ali com algum ranket, coisa do tipo, tá? Mas eu acho que basta a gente só subir o erro mesmo, porque ele seria reprocessado.

**Gabriel Da Costa Alves Junior:** no failor lá. Não, não, não, no, no, no ranket e não tá dando troll no

**Natan Rodrigues De Oliveira:** É,

**Gabriel Da Costa Alves Junior:** erro.

**Natan Rodrigues De Oliveira:** eu acho que no handle failure a gente a gente omitia, a gente sempre omitia, mas eu acho que eu fiz uma mudança recente para não omitir mais, mas eu não sei se eu subi ou não.

  
  

### **00:48:12**

  

**Natan Rodrigues De Oliveira:** Mas assim, esse é todo state tem uma fila ali por de trás, tá? Acho que o que o que não tá acontecendo é que a gente não tá subindo esse erro até a fila. A gente tá tratando antes, né?

**Gabriel Da Costa Alves Junior:** No caso não tá tratando, né?

**Natan Rodrigues De Oliveira:** É, no não, a gente tá tratando no sentido de de cating, né? A gente tá pegando erro, só que a gente não faz nada, né?

**Henrique Luiz Sousa:** Так.

**Gabriel Da Costa Alves Junior:** Aí o contrato segue,

**Natan Rodrigues De Oliveira:** a gente não lança

**Gabriel Da Costa Alves Junior:** né? né? Por exemplo,

**Natan Rodrigues De Oliveira:** é,

**Gabriel Da Costa Alves Junior:** o contrato seguiria aqui sem um aplication, se o erro fosse aqui nesse

**Natan Rodrigues De Oliveira:** mas bom ponto a tua análise ali do da questão dos erros,

**Samuel Cezar Da Silva Chagas:** Kom.

**Gabriel Da Costa Alves Junior:** passo.

**Natan Rodrigues De Oliveira:** porque realmente a minha opinião é que seja só erro 500 também, tanto pro retrai quanto pro circuit breaker.

**Samuel Cezar Da Silva Chagas:** Eu

**Gabriel Da Costa Alves Junior:** Tá, essa essa questão das filas ali mesmo eu desconhecia essa fila.

**Natan Rodrigues De Oliveira:** Eh,

**Samuel Cezar Da Silva Chagas:** também.

  
  

### **00:49:15**

  

**Natan Rodrigues De Oliveira:** eu acho que é contract processor. É uma fifo. É uma FIFO que tem DLQ, tá?

**Gabriel Da Costa Alves Junior:** Tá, tá bom. E a criação da aplicação é um uma delas.

**Natan Rodrigues De Oliveira:** É, como a a criação da aplicação tá dentro de um state, então naturalmente já vai ter, já vai ser assegurado por essa fila.

**Gabriel Da Costa Alves Junior:** Eh, e no caso eu sei que state, por exemplo, ele é para alto hoje, né? você tinha falado que consignado não passa pro

**Natan Rodrigues De Oliveira:** É só alto.

**Gabriel Da Costa Alves Junior:** sh, então consignado que então por isso que por exemplo os o que a gente tem

**Natan Rodrigues De Oliveira:** Não,

**Gabriel Da Costa Alves Junior:** encontrado mais de de contratos de application não existente são

**Samuel Cezar Da Silva Chagas:** Ja.

**Gabriel Da Costa Alves Junior:** consignad eles mesmos não não já que não estão no estádio,

**Natan Rodrigues De Oliveira:** pode ser que sim.

**Gabriel Da Costa Alves Junior:** não passa o stage não aplicado para isso aqui não tem fila

**Samuel Cezar Da Silva Chagas:** Você

**Natan Rodrigues De Oliveira:** Pode ser que sim. Esse é o novo fluxo do contract. Isso aí consignado ainda não se adaptou ali em algumas coisas.

**Gabriel Da Costa Alves Junior:** Ah, tá

  
  

### **00:50:27**

  

**Natan Rodrigues De Oliveira:** Aí eles meio que passam pelo fluxo próprio,

**Gabriel Da Costa Alves Junior:** bom.

**Natan Rodrigues De Oliveira:** né, que é um fluxo um pouco mais antigo.

**Samuel Cezar Da Silva Chagas:** repete o nome da fila, por favor? Vou anotar ela aqui, ô,

**Natan Rodrigues De Oliveira:** Deixa eu,

**Samuel Cezar Da Silva Chagas:** só para eu procurar ela depois ali,

**Natan Rodrigues De Oliveira:** tá, deixa eu ver aqui. Eu vejo ela

**Samuel Cezar Da Silva Chagas:** tá?

**Natan Rodrigues De Oliveira:** certinho.

**Gabriel Da Costa Alves Junior:** Tá bom, isso muda um pouquinho, talvez não sei se consignado vai passar tão cedo pro pro novo fluxo ou se vai acontecer. Eh, mas o que a gente tem visto é que consignado, isso que tem acontece. Então, ou ele não tá entrando na fila tá faltando alguma coisa, pelo menos flu consignado, já que já que a criação da aplicação é em um outro momento, eh, poderia ter. Então, a gente trata o cat do erro no state e cria fila, talvez para conseguir nada.

**Natan Rodrigues De Oliveira:** Aí eu ah, mas aí eu acho que com aquele com aquela solução do do gate usando SKS também vai ter,

**Gabriel Da Costa Alves Junior:** específico.

**Natan Rodrigues De Oliveira:** porque a gente faz a gente assina e faz a solicitação de pagamento eh por aquele por aquele handler do domain event.

  
  

### **00:51:50**

  

**Natan Rodrigues De Oliveira:** Aí se a gente troca do M20 pelo SKS também já fica segurado ali.

**Gabriel Da Costa Alves Junior:** Tá bom, já tá ali compreendido.

**Natan Rodrigues De Oliveira:** É, pô, essa só essa solução do Gate aí já vai resolver muita coisa, né,

**Gabriel Da Costa Alves Junior:** resolve bastante coisa.

**Natan Rodrigues De Oliveira:** cara? Caramba. Que bom, que bom.

**Gabriel Da Costa Alves Junior:** Gate,

**Natan Rodrigues De Oliveira:** Yeah.

**Gabriel Da Costa Alves Junior:** beleza? É capaz então que essa resiliência na aplicação já seja resolvido, tá pessoal? no com item dois e sete aqui. M.

**Henrique Luiz Sousa:** Eh, só uma sugestão aí na organização. Talvez fique legal se a gente conseguir eh apresentar os eh os problemas e e abaixo e em uma página separada a solução e aí indicar quais os problemas acima cada proposta de solução resolve. Sì.

**Gabriel Da Costa Alves Junior:** É, tá bom. Os problemas eles estão sempre aqui. Contexto e problema, toda documentação tem isso, mas a gente pode sim deixar mais organizado,

**Henrique Luiz Sousa:** Mhm.

**Gabriel Da Costa Alves Junior:** mais fácil de entender. Mas todo cada uma dessas soluções elas vêm já com descrito qual que é o problema, tá?

  
  

### **00:53:01**

  

**Henrique Luiz Sousa:** Mhm.

**Gabriel Da Costa Alves Junior:** Ah, já estamos já passando do tempo, mas vou tentar ser mais velho aqui. Então, eh, teve a solução quatro também, ah, que é aquilo, a gente talvez por desconhecimento aí até agora de algum monitor ou de algum de alguma fila que a gente podia ter consultado, mas eh a gente não tá tendo visibilidade de quando isso acontece. Além de o monitor de muitos erros nobsp eh é um monitor generalista que avisa que pode ter alguma coisa com problema, mas eu acho que dá dá pra gente ser um pouco mais específico aqui de identificar de ter como identificar com tantos contratos estão parados. eram que ficaram 700 contratos nessa nessa atuação mais ou menos e foi difícil ter esse número inclusive sem precisar fazer consultas aí em várias bases ou olhar logs e tudo. Eh, pensando nisso, monitor observalidade, tem uma coisa interessante ali que eu descobri agora no contracts. Aí vocês tiverem mais contexto também, mas eh já existe uma mecânica ali de watch, talvez tenha a ver até com aquele com aqueles com aquela fila, eh que ele verifica quais contratos estão parados em quais status, em qual tempo, tá? Então ali ele ele verifica quais são os estatus que os contratos estão parados e ele tem um tempo ali de SL que deveria ter concluído.

  
  

### **00:54:56**

  

**Gabriel Da Costa Alves Junior:** Isso é como já tá hoje, tá? Então, tem os estatus de draft, agatura, todos esses. Acho que faltam alguns aqui. Ah, e a gente poderia, inclusive trabalhar em cima disso para alertar caso um contrato ele fique mais que um tempo que a gente julga necessário para poder concluir. Já tem hoje um scheduler que faz essa eh essa leitura, tá? Mas eu não achei para que que isso é usado. Se se manda alguma mensagem, se tem monitor, eu não vi. Aí a sugestão. Então são duas. Eh, primeiro, a gente pode definir aqui qual que é a métrica para lançar a para meditir qual que é o número mínimo ali de contratos. parados naquele tempo pra gente considerar um problema. Pode ser qualquer coisa acima de zero. Então, um contrato que tá parado a mais de uma hora, por exemplo, depois de assinado e a assinado, já deveria ter passado para um outro estatus. e talvez ajustar, aí na minha dúvida é, não sei onde está sendo usado hoje, mas ajustar o SLA mais paraas métricas de negócio ali.

  
  

### **00:56:22**

  

**Gabriel Da Costa Alves Junior:** Então, por exemplo, assinado hoje, tá 24 horas, ele aceita que um contrato fique parado. Eu acho muito. É, então se a gente puder ajustar cada estato e ter um tempo limite ali de acelerar para eles, a gente pode fazer essa varredura. é sempre notificar ali no monitor, na besleg e esses contratos. Mas isso são contratos que já ficaram parados na fila assim nesse status por um tempo. um segundo e pode ser até até em conjunto com isso. A gente pode ter monitores aqui, os monitores pela métrica de Watch Dog, mas também a gente pode ter monitor quando a quando a gente agora que a gente tem quando a gente DQ, quando algum algum contrato cai na DQ também, tá? Então, a gente já tem implementado, a gente já tirou o evento de domínio, já colocou FIFA no lugar, já fez o o gate. Mesmo assim um um contrato caiu na DLQ. Se a gente não tiver retrocessamento automático, nesse caso, a gente poderia ter um monitor futuro aí eh para isso. Até te perguntar, Nathan, se esse Watch Dog eh qual é o contexto dele hoje, se ele é funcional, se a gente poderia se basear nele para considerar isso?

  
  

### **00:57:56**

  

**Natan Rodrigues De Oliveira:** Cara, ele ele é sim, mas ele eu acho que ele precisa ser incrementado, tá? Eh, primeira coisa, a gente não consegue mais informações para discriminar o problema, discriminar os contratos. Então, a gente não tem visão do produto, se eu não tô enganado. A gente manda só fortil,

**Gabriel Da Costa Alves Junior:** M.

**Natan Rodrigues De Oliveira:** aí a gente não sabe se é é primeiro empréstimo, se é top, entendeu? Então acho que a gente tem que melhorar ele pelo menos pelas informações ali. Concordo super com você com relação ao tempo.

**Gabriel Da Costa Alves Junior:** Угуm.

**Natan Rodrigues De Oliveira:** E uma outra melhora também que já linca numa outra solução que você trouxe é tornar ele um pouco mais ativo, porque hoje ele é muito passivo, ele só avisa via métricas do Watch Dog STD, STD, né? STD Matrix lá. Eu acho que ele podia ser um pouco mais ativo. Aí quando a gente construir aquele service, us case, enfim, que você propôs ali, eh, ele poderia identificar os contratos e já, né, fazer um reprocessamento ali. Acho que ficaria

**Gabriel Da Costa Alves Junior:** Perfeito.

  
  

### **00:58:57**

  

**Natan Rodrigues De Oliveira:** massa.

**Gabriel Da Costa Alves Junior:** Eh, aqui tá o ponto, um gapzinho até que você falou que hoje tá hardcoded aqui o produto de auto e operação touch low. Então ele não faz distinção.

**Natan Rodrigues De Oliveira:** É,

**Gabriel Da Costa Alves Junior:** Se ele for avisar a gente tudo vai ser alto, mas aí é só adequar isso pros outros produtos aí do

**Natan Rodrigues De Oliveira:** pode crer.

**Gabriel Da Costa Alves Junior:** contrá.

**Natan Rodrigues De Oliveira:** Mas tem um outro ponto também. É que eu acho que ele só olha pra pra nova esteira também, mano.

**Gabriel Da Costa Alves Junior:** Hum.

**Natan Rodrigues De Oliveira:** Porque consignado não tem aqueles outros status lá, weight, não sei o que, signed. Consignado só tem proposed e ativo. Só isso

**Gabriel Da Costa Alves Junior:** Tá. É,

**Natan Rodrigues De Oliveira:** é ruim,

**Gabriel Da Costa Alves Junior:** e acho que são são alguns ajustes,

**Natan Rodrigues De Oliveira:** mas

**Gabriel Da Costa Alves Junior:** mas eu acho que já tem uma boa base. Assim,

**Natan Rodrigues De Oliveira:** Uhum.

**Gabriel Da Costa Alves Junior:** eu gosto dessa dessa abordagem só mesmo e talvez a gente ter monitores instantâneos, mas usar isso aqui como uma métrica geral também até uma ferramenta aí para reprocessamento automático, já que ele já sabe qual estado vai tá a cada

  
  

### **01:00:01**

  

**Natan Rodrigues De Oliveira:** Boa. Exato. Se ele sabe,

**Gabriel Da Costa Alves Junior:** contrato.

**Natan Rodrigues De Oliveira:** ele já conseguiria tratar. Assim como você faz no reprocessá, né? Você sabe qual status,

**Gabriel Da Costa Alves Junior:** Uhum.

**Natan Rodrigues De Oliveira:** então você sabe o que fazer, né? De fato. De fato. E assim, eh, o Watch Dog para mim tem que ser ativo, cara. Ele é aquele aquele cachorrão de eh de um guarda mesmo, né? Ele vê ali alguém se aproximando, ele vai para cima, entendeu? Para tentar resolver aquele problema. Então,

**Gabriel Da Costa Alves Junior:** É what, né?

**Natan Rodrigues De Oliveira:** acho que o Watch Dog tem que ser um pouco ativo,

**Gabriel Da Costa Alves Junior:** What? Tem boa.

**Natan Rodrigues De Oliveira:** é,

**Gabriel Da Costa Alves Junior:** Beleza.

**Natan Rodrigues De Oliveira:** tem que ser um pouco mais ativo aí

**Gabriel Da Costa Alves Junior:** Beleza, pessoal.

**Natan Rodrigues De Oliveira:** também,

**Gabriel Da Costa Alves Junior:** Alguma alguma dúvida sobre esse ponto? Acho tem mais dois aqui para tratar.

  
  

### **01:00:46**

  

**Natan Rodrigues De Oliveira:** cara. Ô, Gabriel, eu só queria propor uma coisa, cara, é que a agenda aqui tá acabando. Eu não sei como é que tá o tempo do pessoal, mas eh antes da gente ir paraas outras duas últimas soluções ali, eu só queria ver contigo se tu descobriu mais algum ponto pra gente tentar enxergar a causa raiz do que aconteceu durante o Warroom. Porque assim, sexta-feira a gente fez um fix, a gente achou que ia resolver, aí não resolveu. Sábado a gente entrou e fez um outro fix, a gente achou que ia resolver, não resolveu. Domingo, se eu não me engano, uns 60 contratos aí caíram no mesmo esquema, né? Você descobriu alguma coisa mais do que a gente viu ali no final de semana?

**Gabriel Da Costa Alves Junior:** Ainda não. para falar a verdade, não não não me debrucei tanto nessa análise,

**Natan Rodrigues De Oliveira:** Beleza.

**Gabriel Da Costa Alves Junior:** além de de esquematizar aqui os que as ideias que a gente já teve que vão mitigar, mas realmente a gente já fez algumas alguns updates,

**Natan Rodrigues De Oliveira:** Uhum.

**Gabriel Da Costa Alves Junior:** então tá menor o volume, mas ainda tá acontecendo.

  
  

### **01:01:45**

  

**Natan Rodrigues De Oliveira:** Tá beleza. Beleza. Fechou. Podemos continuar aí,

**Gabriel Da Costa Alves Junior:** Tem tem, eu vi que aconteceu alguns circuit breaker ainda,

**Natan Rodrigues De Oliveira:** mano?

**Gabriel Da Costa Alves Junior:** tá? eh ontem e hoje. Então, se tiver alguma coisa relacionada,

**Natan Rodrigues De Oliveira:** Caramba.

**Gabriel Da Costa Alves Junior:** talvez é essa questão aqui do gate. Ainda deve tá pegando em

**Natan Rodrigues De Oliveira:** Uhum. Fechou. Fechou.

**Gabriel Da Costa Alves Junior:** alguns.

**Natan Rodrigues De Oliveira:** M.

**Gabriel Da Costa Alves Junior:** Eh, os outros dois pontos aqui, pessoal, são mais em relação a desempenho, tá? Eh, o primeiro deles aqui, vocês sabem que quando a gente sensibiliza a assinatura no banquinho, a gente recupera o arquivo que foi assinado lá do SGM e envia pro SCD eh esse arquivo. Então ele pega, acho não sei se é ou binário ou B64 e envia. E a gente uma indagação que o Natan fez e faz sentido é que esse contrato hoje, o arquivo assinado, ele hoje ele fica em três lugares salvos, tá? Em três lugares.

  
  

### **01:02:52**

  

**Gabriel Da Costa Alves Junior:** Eh, no SGM. Então, o SGM tem um S3 onde ele salva esse arquivo, tem o bucket lá. Eh, quando então depois que ele salva, ele manda pro contracts e contracts salva isso quando for quando é alta, eu acho. Ele salva isso em document e document, a ideia da da API, ela ser esse repositório focal para salvar os documentos, qualquer tipo de documento e é salvo para lá também. E também, né, fica lá na na na Click e salvo e se a gente manda para SCD, provavelmente eles salvam lá também. Eu não sei dizer se no banquinho salva esse documento, mas a gente manda para lá. Então, eh, quando tem momentos de muito volume, a gente viu que é custoso demais ficar recuperando esse documento do SGM para mandar pro banquinho. E acho que o que vale aqui é um estudo até aqui no final. Eu eu coloquei pra gente verificar no banquinho se tem essa necessidade da gente mandar o arquivo ou se a gente poderia mandar o a o ID de referência desse documento salvo em document, tá? Eh, então a mudança desse fluxo em vez de ser exig repassa pro S pro SGM. SGM salva no indocument, manda para contracts.

  
  

### **01:04:27**

  

**Gabriel Da Costa Alves Junior:** Contracts pega do CGM e manda pro banquinho. Ah, o SGM salve direto em document e só document tenha isso, tá? Então ele retorna só esse ID e a gente poderia mandar o ID do documento para scdia recuperar isso lá em docum. Eh, para mim faz sentido a gente não ter esse esse arquivo espalhado, a não ser que até coloquei aqui o algumas coisas que podem justificar você ter isso mais de lugar, que é questão de espelhamento, ter editoria, isolar, isolar domínio, mas eu acho que o domínio de documento. E sei lá, se não tiver nenhum motivo mais especial, para mim faz sentido não salvar isso em mais de um lugar. Aqui tá bem documentado qual que é o fluxo todo, tá? Eh, aí as alterações elas seriam basicamente que morreu eh mover o upload do documento para document pro SGM. Hoje quem faz isso é DSP contracts, mas quem conhece todos os documentos e quem recebe esse primeiro SGM, isso poderia estar lá. Então, SGM, salva em document, eh, PSP, usa o ID só desse documento eh do evento sem buscar o arquivo e manda esse ID para o banquinho. Alguma dúvida sobre esse ponto?

  
  

### **01:06:08**

  

**Gabriel Da Costa Alves Junior:** E por último, mas não menos importante, também nesse naquele momento de estresse, onde eu tava reprocessando aqueles milhares de assinaturas, e a gente notou que degrada demais a a a o desempenho da de BSP contract, principalmente na consulta banco de dados, quando você tem muita coisa acontecendo. Então, numa média de cada chamada para reprocessar a assinatura naquele ind point de retry signat que eu mostrei no primeiro passo, demorava de 1 minuto e meio a 2 minutos. Por isso que demorou aquele dia que eu quis fazer menos, demorou 1 hora e meia para repossessar, porque realmente demorava muito. E pela minha pela leitura análise que a gente fez dos traces, isso é a maioria dos casos aqui são consultas ao banco de dados. né, para pegar as assinaturas do documento. E daí, pelo que eu pude ver lá no no metabase, não tem eh índices que eu acho que seriam importantes ali na tabela, né, na tabela entre contrato e assinatura. Então, a ideia aqui é adicionar o índice nessa nessa collection e nessa para esses campos. a adicionar índice já resolveu bastante coisa lá na SGM. Eu acho que faz sentido fazer aqui também mais pensando enquanto tiver muito volume.

  
  

### **01:07:39**

  

**Gabriel Da Costa Alves Junior:** Foi, foi rápido aqui, mas tá tudo documentado, se vocês quiserem ver, tá, pessoal? E é só isso acho que a gente tem que

**Samuel Cezar Da Silva Chagas:** О.

**Gabriel Da Costa Alves Junior:** fazer aí por prioridade. Eu acho que até posso até refatorar aqui depois depois ter o dois e o sete aqui seriam já resolveria muita coisa. Depois os outros são para casos de borda, assim em momentos quando mesmo assim acontecer e é possível a gente tratar ou deixar que se tratem sozinhos. Esses

**Natan Rodrigues De Oliveira:** Boa. Fechou. Eh, eu vou eu vou usar,

**Gabriel Da Costa Alves Junior:** erros

**Natan Rodrigues De Oliveira:** como você falou bastante do meu PR lá, cara, eu vou usar aquele como base, então, tá? Para subir o 27, porque eu eu preciso dele para resolver um problema que a gente tá tendo aqui com o banquinho, tá? Aí eu acho que ainda hoje, segunda-feira, eu vou começar a testar, tal. Aí eu vou conversando com vocês também lá pelo nosso grupo em conjunto. Aí eu vou pedindo review de todo mundo, eh, tudo mais, principalmente depois dessa call aqui.

  
  

### **01:08:47**

  

**Natan Rodrigues De Oliveira:** Acho que tá todo mundo no, no mesmo plano agora, no mesmo patamar.

**Gabriel Da Costa Alves Junior:** Uhum.

**Natan Rodrigues De Oliveira:** Aí a gente vai trocando ali as ideias. Então,

**Gabriel Da Costa Alves Junior:** Beleza. Até pro pros itens aqui,

**Natan Rodrigues De Oliveira:** fechou.

**Gabriel Da Costa Alves Junior:** eu até coloquei que tem dependência da solução dois, tá?

**Natan Rodrigues De Oliveira:** Ah,

**Gabriel Da Costa Alves Junior:** alguns deles.

**Natan Rodrigues De Oliveira:** legal,

**Gabriel Da Costa Alves Junior:** Eh,

**Natan Rodrigues De Oliveira:** legal.

**Gabriel Da Costa Alves Junior:** a ideia é, se for mexer aqui, vai ter que mexer de novo quando tiver o a fila no lugar do event domínio. Então, realmente seria esse um dos que mais faria diferença junto com o gate

**Natan Rodrigues De Oliveira:** Tá,

**Gabriel Da Costa Alves Junior:** e o que daria base pra gente trabalhar em cima disso e colocar os

**Natan Rodrigues De Oliveira:** boa,

**Gabriel Da Costa Alves Junior:** outros.

**Natan Rodrigues De Oliveira:** boa. Aí, ô Gabriel, você pode mandar o link do dessa pasta aí, melhorias do fluxo de assinatura. Mandar o link lá no componentes contracts, no grupinho que a gente tem. Valeu,

**Gabriel Da Costa Alves Junior:** Mas é isso, pessoal.

  
  

### **01:09:36**

  

**Natan Rodrigues De Oliveira:** mano.

**Gabriel Da Costa Alves Junior:** Eh, obrigado aí pela proteação de todo mundo. Desculpa aí pelo tempo.

**Samuel Cezar Da Silva Chagas:** Show de bola.

**Gabriel Da Costa Alves Junior:** Acho que a gente tem vai botar a mão na massa aí para melhorar bastante desempenho da aplicação.

**Samuel Cezar Da Silva Chagas:** Boa. Ô Natan, até mudando já de assunto,

**Gabriel Da Costa Alves Junior:** Okay.

**Samuel Cezar Da Silva Chagas:** eu mandei ali no nosso grupo ali a o trecho do código que o Cláudio sugeriu, que eu vou ter que sair daqui e já ir ali paraa análise desse BOP de novo. O pessoal já tá me chamando lá. Eh, você sabe me informar se Auto passou a pedir a comunicação via SMS recentemente ou ou isso já é algo?

**Natan Rodrigues De Oliveira:** Não.

**Samuel Cezar Da Silva Chagas:** O Renato Filipele comentou ali que paraa Nova Esteira já funciona SMS. Eu não sei se eles se o problema passou a ocorrer, porque eles passaram a chamar recentemente ou

**Natan Rodrigues De Oliveira:** Não,

**Samuel Cezar Da Silva Chagas:** não.

**Natan Rodrigues De Oliveira:** pior que não. A gente sempre a auto sempre foi SMS, mano.

**Samuel Cezar Da Silva Chagas:** Sempre foi,

  
  

### **01:10:37**

  

**Natan Rodrigues De Oliveira:** Então deve ter,

**Samuel Cezar Da Silva Chagas:** né?

**Natan Rodrigues De Oliveira:** deve ter sido alguma alteração que a gente fez recentemente. Aí assim, quem tava mais mexendo ali era o Marcon e a Renata. Eu acho que você conversando com eles ali, talvez e eles consigam ajudar mais, tá?

**Samuel Cezar Da Silva Chagas:** Uhum. Não, boa. Eu vou eu eu vou ver se eu abro a PR aqui com a sugestão que o que o Cloud deu pro Fix e aí a gente vai validando ali em PROD. Então qualquer coisa daqui a pouco, Mael Renato, eu mando lá para vocês olharem, vocês ver para vocês verem se OK aí. Nesse fluxo que vocês mais mexeram

**Renata Dias Batista:** Não.

**Samuel Cezar Da Silva Chagas:** ali,

**Natan Rodrigues De Oliveira:** Aí, ô Samuel, só uma pergunta. Nenhum contrato de auto foi notificado, mano? Todos estão

**Samuel Cezar Da Silva Chagas:** pelo pelo que eu tô vendo, todos que chegam como SMS estão sendo não estão sendo notificados.

**Natan Rodrigues De Oliveira:** barrados,

**Samuel Cezar Da Silva Chagas:** Os que chegam como communication channel e-mail eh devem estar passando pelo volume ali.

  
  

### **01:11:32**

  

**Samuel Cezar Da Silva Chagas:** Acredito que não seja todos,

**Natan Rodrigues De Oliveira:** né?

**Samuel Cezar Da Silva Chagas:** não, tá? tem um volume grande, mas acho que não chega a ser todos não. Vou confirmar com o

**Natan Rodrigues De Oliveira:** Não é que agora agora a gente só tá passando perfil ouro por aqui.

**Samuel Cezar Da Silva Chagas:** pessoal.

**Natan Rodrigues De Oliveira:** Então realmente não são muitos contratos de auto.

**Samuel Cezar Da Silva Chagas:** Hum.

**Natan Rodrigues De Oliveira:** O que que é massivo mesmo?

**Samuel Cezar Da Silva Chagas:** Tá.

**Natan Rodrigues De Oliveira:** É consignado. Consignado, se eu não me engano, é 700 por dia. Assim, é uma coisa bizarra.

**Samuel Cezar Da Silva Chagas:** É bastante coisa.

**Natan Rodrigues De Oliveira:** E aí, se tivesse dando erro consignado, com certeza o mundo já tá,

**Samuel Cezar Da Silva Chagas:** Ah,

**Natan Rodrigues De Oliveira:** já estaria acabando aqui.

**Samuel Cezar Da Silva Chagas:** já é o consignado,

**Natan Rodrigues De Oliveira:** Não, fechou, mano. Fechou.

**Samuel Cezar Da Silva Chagas:** acredito eu, por default, eles mandam o communication channel como e-mail,

**Natan Rodrigues De Oliveira:** Email.

  
  

### **01:12:03**

  

**Samuel Cezar Da Silva Chagas:** né? Então todos pegam e são notificados sem problema.

**Natan Rodrigues De Oliveira:** É,

**Samuel Cezar Da Silva Chagas:** Como o fluxo ali de dos perfil e perfis ouro tão chegando com

**Natan Rodrigues De Oliveira:** beleza,

**Samuel Cezar Da Silva Chagas:** SMS, tá dando esse xabu

**Natan Rodrigues De Oliveira:** pô. Eu fui até entrar na página de status aqui da Click Sign,

**Samuel Cezar Da Silva Chagas:** ali.

**Natan Rodrigues De Oliveira:** mano, para ver se tem algum shabu. Não, tá tudo

**Samuel Cezar Da Silva Chagas:** Eu eu entrei, eu chamei o Ilda,

**Natan Rodrigues De Oliveira:** verdinho.

**Samuel Cezar Da Silva Chagas:** Clix Sagn na trad ali no no grupo do Slack que a gente tem com eles e ele me falou pros documentos que eu passei para ele como exemplo lá que não chegou nenhuma sensibilização de notificação da nossa parte para eles ali.

**Natan Rodrigues De Oliveira:** Hum.

**Samuel Cezar Da Silva Chagas:** Então eles nem ficaram cientes para notificar aqueles exemplos que eu mandei para ele.

**Natan Rodrigues De Oliveira:** Tá.

**Renata Dias Batista:** อ

**Samuel Cezar Da Silva Chagas:** E aí isso casou com a análise do cloud que o Cloud fez aqui,

**Natan Rodrigues De Oliveira:** Uma

**Samuel Cezar Da Silva Chagas:** que quando é SMS tá esquipando o o ponto em que deve se notificar os clientes.

  
  

### **01:12:55**

  

**Natan Rodrigues De Oliveira:** melhoria que eles poderiam fazer é mandar um evento pra gente no no web hook quando um signer foi notificado. Pô, pra gente ia ser muito bom, mano.

**Samuel Cezar Da Silva Chagas:** Vai ter que sair mandar ali,

**Natan Rodrigues De Oliveira:** Ia ser uma mão na roda.

**Samuel Cezar Da Silva Chagas:** né?

**Natan Rodrigues De Oliveira:** É, ia ser mão na roda pra gente, mas fechou,

**Samuel Cezar Da Silva Chagas:** É não.

**Natan Rodrigues De Oliveira:** mano. Fechou.

**Samuel Cezar Da Silva Chagas:** Beleza, valeu então pessoal.

**Natan Rodrigues De Oliveira:** Beleza. Valeu, gente.

**Gabriel Da Costa Alves Junior:** pessoal.

**Natan Rodrigues De Oliveira:** Valeu, Gabriel. Obrigado aí,

**Samuel Cezar Da Silva Chagas:** Aí o Gabriel,

**Natan Rodrigues De Oliveira:** tá?

**Maicon Barbosa Fiuza:** Че?

**Renata Dias Batista:** Valeu, gente.

**Samuel Cezar Da Silva Chagas:** show de bola.

**Renata Dias Batista:** Obrigadão. Obrigado, Gabriel.

**Natan Rodrigues De Oliveira:** Yeah.

**Renata Dias Batista:** Até mais. M.

  
  

### **A transcrição foi encerrada após 01:13:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
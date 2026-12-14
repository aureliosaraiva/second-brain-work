# **ð Observações**  

 ago. 28, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?usp=drive_web&tab=t.u1zb27kaz0c3) 

  
  

### **Resumo**

Reunião de alinhamento sobre atualizações de APIs e produção com integração de fluxos de experiência do usuário.  
  
**Atualizações de APIs e Produção**  
A equipe validou o progresso das APIs de contratos e a estabilização do widget em produção. A migração das regras de negócio para a unidade de negócios foi confirmada.  
  
**Comunicação e Processos**  
Debateu-se a necessidade de transparência nas mudanças de fluxo entre times internos. Decidiu-se padronizar a mensagem de sucesso dos componentes após alinhamento com a gestão de produto.  
  
**Configuração de Assinaturas e Testes**  
Avaliou-se o uso de testes A/B para a interface de assinaturas visando mitigar riscos de conversão. A viabilidade técnica foi confirmada para rollout progressivo via Flagsmith.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação da remoção de tokens** A equipe iniciou a discussão sobre a possibilidade de remover a necessidade de tokens de assinatura para usuários já autenticados, mas a decisão requer mais análise.

  

## **Alinhada**

  - **Notificação sobre desativação de flag** A equipe decidiu notificar o time de Banking sobre a desativação da flag no canal de comunicação Risk Solution.
  - **Estratégia de rollout para tokens** A equipe definiu o uso de testes AB ou rollout progressivo via Flagsmith para a implementação da mudança de tokens de assinatura.
  - **Padronização da mensagem de sucesso** A equipe decidiu padronizar a mensagem de sucesso para 'Contrato assinado com sucesso' em todos os componentes, removendo referências a desembolso financeiro.

  
  

### **Próximas etapas**

  - \[TA\] Validar cláusula CCD: Verificar com o jurídico da TA se é possível ligar e desligar a nova cláusula de CCD para testes.
  - \[Pricing\] Mapear taxa topup: Mapear a nova taxa para o processo de topup no time de pricing.
  - \[Natan Rodrigues De Oliveira\] Investigar widget: Investigar se mais clientes passam por problemas de reload e verificar com Maicon a habilitação de monitoramento no widget.
  - \[Natan Rodrigues De Oliveira\] Notificar Banking: Notificar o time de Banking no canal Risk Solution sobre a mudança no processo e a data de encerramento do antigo.
  - \[Maicon Barbosa Fiuza\] Enviar histórias: Enviar as histórias de FlagSmith e de renomeação para revisão.
  - \[Maicon Barbosa Fiuza\] Revisar PR: Enviar o PR de active e finish para revisão do time de Banking.
  - \[Maicon Barbosa Fiuza\] Criar evento SNS: Criar um novo evento para a migração da fila de SNS.
  - \[Renata Dias Batista\] Ajustar token: Ajustar o uso do token de assinatura após confirmação de Gui.
  - \[Renata Dias Batista\] Ajustar mensagem sucesso: Realizar alteração na mensagem de sucesso da tela de assinatura de contrato.
  - \[Erika Miwa Takahama\] Validar teste AB: Validar a possibilidade de teste AB ou rollout progressivo para a mudança de tokens com Vitinho e equipe.
  - \[Erika Miwa Takahama\] Alinhar com consignado: Alinhar com Malu a alteração da mensagem de sucesso no fluxo de consignado.

  
  

### **Detalhes**

  - **Alinhamento sobre CCB e Novas APIs**: Renato Filippelli informou que a equipe precisa atualizar uma cláusula na CCB para testes de \*first low\*, aguardando o OK da TA e do jurídico, além de viabilizar a taxa \*tag\* de \*pricing\* para uma janela de 90 dias de \*top-up\* ([00:00:11](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.xtfrvmd63vpo)). Posteriormente, Renato Filippelli detalhou a subida de um \*pull request\* para as novas APIs de contratos, explicando que a regra de negócio migrará para a \*Business Unit\* por meio de \*feature flag\* ([00:23:07](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.76nn0mk6td2x)).
  - **Atualizações de Produção e Métricas do Widget**: Natan Rodrigues De Oliveira relatou que as atualizações de consignado e auto estão em produção, com a \*Flex\* ativada em 100%. Natan Rodrigues De Oliveira destacou que problemas anteriores no \*widget\* da \*Click Sign\* (como redirecionamentos por \*reload\* e quebras na análise de crédito) foram resolvidos ([00:12:12](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.cq13txaozhxh)). Renato Filippelli e Henrique Luiz Sousa discutiram a necessidade de ativar o rastreamento no \*widget\* de benefícios ou \*trust\* para monitorar o comportamento do cliente ([00:13:58](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.a4eus0evxk4e)).
  - **Notificação de Mudanças de Processo para Outros Times**: Renato Filippelli levantou o ponto de que alterações no fluxo de processos devem ser comunicadas ativamente a outros times, sugerindo o envio de avisos nos canais públicos como o \*Risk Solution\* para engajar equipes como \*Banking\* ([00:16:17](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.atas8tac3y7r)). Maicon Barbosa Fiuza argumentou que o time de \*Loan\* não precisa ser notificado especificamente, pois já recebem a versão final atualizada ([00:18:05](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.9knipeq04bnm)).
  - **Atualizações de Tarefas de Desenvolvimento**: Maicon Barbosa Fiuza apresentou o andamento na criação de histórias para o \*Flagsmith\*, renomeações, migração do \*Fog\*, revisão do \*pull request\* para os estados ativo e finalizado, e a conversão da fila do \*SNS\* em um evento ([00:18:53](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.r75ubb1k315e)).
  - **Configuração de Tokens de Assinatura e Testes de Experiência**: Renata Dias Batista informou que a definição sobre qual token utilizar na assinatura está aguardando confirmação de Gui ([00:20:41](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.djifwuut7zhe)). Erika Miwa Takahama relatou que, após conversas com Carol Gansvia (Head of Design), há preocupação com a conversão caso a assinatura mude 100% para a tela, sugerindo um teste A/B ou \*rollout\* progressivo via \*Flagsmith\*, o que Henrique Luiz Sousa confirmou ser tecnicamente viável ([00:24:39](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.z561qx4xh1vs)). Erika Miwa Takahama acrescentou que está conduzindo uma pesquisa e exploração de experiência (\*discover\*) para definir o melhor caminho de assinatura ([00:29:34](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.169db7h0jdi5)).
  - **Padronização da Mensagem de Sucesso nos Componentes**: Erika Miwa Takahama propôs padronizar a mensagem de tela de sucesso em todos os componentes para um formato simples, como "contrato assinado com sucesso", removendo menções específicas sobre o dinheiro cair na conta ([00:30:33](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.e34kcjmr0prk)). Erika Miwa Takahama, Natan Rodrigues De Oliveira, Renata Dias Batista e Henrique Luiz Sousa discutiram o impacto dessa mudança no fluxo de consignado e na linha do tempo do cliente, e Erika Miwa Takahama decidiu alinhar a alteração com Malu (gerente de produto de consignado) antes de prosseguir ([00:31:46](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.g3jmr5u1byvj)) ([00:33:41](https://docs.google.com/document/d/1Zf613MY1U2hHxjonoCn-8MUU0b_On8B17pvB4lpQ0Eg/edit?ouid=108913238464406425154#heading=h.gw0r92juj3l5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ik2Zy6D2zXz00E-YEriMDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 28, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:11**

  

**Renato Filippelli:** Oh. О. อ Ah.

**Maicon Barbosa Fiuza:** E aí, Renato?

**Renato Filippelli:** Так. Tudo bem?

**Maicon Barbosa Fiuza:** Tudo certo você?

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** Yeah.

**Natan Rodrigues De Oliveira:** E aí, ô ô,

**Renato Filippelli:** Ei,

**Natan Rodrigues De Oliveira:** Renato, eu não,

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** eu não vi a reunião, a reunião que teve sobre alinhamento sobre CCB.

**Maicon Barbosa Fiuza:** Sim.

**Natan Rodrigues De Oliveira:** Mãe, por que que vocês decidiram lá?

**Renato Filippelli:** tenho duas respostas. Tô pensando qual que eu te

**Natan Rodrigues De Oliveira:** Vixe,

**Renato Filippelli:** respondo.

**Renata Dias Batista:** Eu acho que são são contrárias tudo e

**Natan Rodrigues De Oliveira:** vixe,

**Renata Dias Batista:** nada.

**Renato Filippelli:** Você quer a opção A ou B? Já escrevi aqui. É sorte.

**Natan Rodrigues De Oliveira:** vai na B que eu tô sentindo

**Renato Filippelli:** Ah,

**Natan Rodrigues De Oliveira:** B.

**Renato Filippelli:** então vou ter que te explicar. Ah, eu ia falar para você olhar o Geminai. Eh, o pessoal precisa atualizar uma cláusula na CCD mãe que já foi feita pelo Felipe para poder ligar em first low.

  
  

### **00:10:53**

  

**Renato Filippelli:** Então, a ideia é que a TA vai ver com o pessoal, com jurídico, se a gente ligar hoje e desligar hoje com essa nova cláusula para fazer o teste, se tá saindo certinho. Eh, o pessoal de pricing tá fazendo aquele esquema lá daquela taxa tag. Então a gente precisa viabilizar isso até uma data muro, que se eu não me engano, são 90 dias que o cliente pode entrar e fazer o processo de top. Acho que em resumo é isso. A gente poderia ligar do nosso lado, ainda está a flag do INBSP contracts, né, que a gente não migrou para as novas APIs o Auto equity. Eh, estamos aguardando o OK da TA. Ela dando OK, a gente liga e verifica se o contrato que sair ali tá com as novas cláusulas. E é texto só, tá?

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** Nessa questão de cláusula é só informando a tag mesmo como texto que pode vir uma tag no quando ele fizer um topup, por exemplo.

**Natan Rodrigues De Oliveira:** Ah, entendi, entendi.

**Renato Filippelli:** Perdão. Mas ainda tem um ajuste para ser feito ali por pricing, pra gente conseguir mapear isso no quando for um top, né?

  
  

### **00:12:12**

  

**Renato Filippelli:** as novas a nova taxa ali.

**Natan Rodrigues De Oliveira:** Fechou.

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** Acho que podemos começar, né?

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** Posso compartilhar aqui hoje? Pera aí, abrir meu gira. Bom, vamos lá, gente. Eh, começando por mim aqui. Ah, esse cara eu já coloquei em produção, tá? Já coloquei os as evidências ali no canal de releases também, tanto para consignado quanto para alto já tá atualizado. Beleza. Esse aqui eu não tô mais participando. Consignado. Esse cara tá em produção. Liguei a Flex 100% hoje de manhã, tá? Tô acompanhando os casos ali. Eh, a gente já tem novidades, tem clientes que, por exemplo, acessaram o widget lá da Click Sign, aconteceu algum reload, não sei por, a gente não tem mais acesso ao RAM, mas aí eles foram eles foram direcionados já pra tela de assinatura, né? Eles não passaram pela primeira tela para solicitar assinatura, dar aquele erro, tudo mais.

  
  

### **00:13:58**

  

**Natan Rodrigues De Oliveira:** Então era um primeiro problema que a gente tava tendo anteriormente, já foi resolvido. Um outro também é que consignar eh o ID ele foi ele foi codificado pensando na nova esteira, então a gente tava eh condicionando a renderização da tela para o status proposed. Aí eu adicionei mais um passo ali que é o credit, o o resultado do credit análises, porque para benefícios, depois que ele coloca o status proposed, ele ainda vai buscar algumas informações. Aí tava quebrando para alguns clientes uma pequena minoria, mas ainda assim quebrava. Esse erro também não tá mais acontecendo. Alguém levantou a mão? Manda aí,

**Renato Filippelli:** B Tô de run não tá ativo.

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** Será que não vale a gente ativar no widget? Justamente pra gente conseguir acompanhar esses casos.

**Natan Rodrigues De Oliveira:** Cara, foi um uma um ponto que o Henrique levantou, mas eu acho que lá no ID a gente reutiliza o data do front end color. E aí, como lá em consignado tá desabilitado, a gente não consegue ver aqui também,

**Renato Filippelli:** Tá. Que que a gente consegue

**Natan Rodrigues De Oliveira:** tá?

  
  

### **00:15:13**

  

**Natan Rodrigues De Oliveira:** Não, assim,

**Renato Filippelli:** fazer?

**Natan Rodrigues De Oliveira:** e foi um cliente só, né, que passou por essa situação de fazer um reload ali, mas ele conseguiu assinar de boa, então não sei se é um problema assim, a gente pode investigar um pouco mais. Eu posso ver ao longo do do dia se mais clientes eh caem nessa nesse

**Renato Filippelli:** Mas na nova

**Henrique Luiz Sousa:** Acho que se for ativar,

**Natan Rodrigues De Oliveira:** problema.

**Henrique Luiz Sousa:** eh, tem que ativar em benefícios,

**Renato Filippelli:** esteira.

**Henrique Luiz Sousa:** né, para conseguir. A gente passou por isso lá em Trust também, quando a gente queria analisar documentoscopia. E aí até não sei se você se lembra, ô Renato,

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** você desativou o de benefícios pra gente conseguir ativar em trust, né? Só que era no nosso MFE, tá? E aí eu acho que CJ W tá usando de forma diferente.

**Natan Rodrigues De Oliveira:** posso ver com Maicon também como é que funciona isso, tá? Se é só habilitar do nosso lado ou se eu realmente tenho que habilitar onde eu tô achando que tem que habilitar, que é no frontang color, seria o leitform.

**Renato Filippelli:** É, acho que tem algumas opções, talvez se não tiver no color ele criar pelo menos por enquanto no contracts porque a gente acho, acho que a gente precisa metrificar um novo fluxo, né?

  
  

### **00:16:17**

  

**Renato Filippelli:** Acho que só vai trazer ganhos aí pra gente identificar o comportamento da do cliente ali.

**Natan Rodrigues De Oliveira:** Beleza, beleza. Eu vou, eu vou falar com o Mate, então. Fechou.

**Renato Filippelli:** Uma

**Natan Rodrigues De Oliveira:** Indo aqui pro próximo migrar, tá? Esse aqui eu vou deixar só para semana que vem, mas novamente ninguém entrou em contato ainda, tá? Aí, enquanto eu tô acompanhando aqui benefícios, eu vou puxar a questão do datad para eu ir fazendo também que tá dentro desse migrar, esse CD aqui. Manda aí,

**Renato Filippelli:** dúvida, mano.

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** Se que a gente tá esperando alguém falar alguma coisa. Não vale a pena a gente falar que a gente mudou algum processo para pro pessoal ficar sabendo? Não sei se foi feito isso.

**Natan Rodrigues De Oliveira:** Então, não,

**Renato Filippelli:** Desculpa.

**Natan Rodrigues De Oliveira:** não foi feito não, mas é que eu acho que ninguém consome, tá?

**Renato Filippelli:** Não, mas é sei lá,

**Natan Rodrigues De Oliveira:** Acho que

**Renato Filippelli:** algum algum canal com eh geralmente no core components,

**Natan Rodrigues De Oliveira:** conseguiu.

  
  

### **00:17:10**

  

**Renato Filippelli:** quando tipo a gente mexe alguma coisa no fluxo, a gente imagina que não tem impacto, a gente pelo menos sinaliza, sabe? pra galera,

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** ah, vou lembrar ali aquilo, putz, deixa eu ver se no meu processo não aconteceu nada, ver de forma mais ativa. Eu não sei com quem a gente poderia sinalizar essa isso que foi feito, mas acho que

**Natan Rodrigues De Oliveira:** Talvez com banking, talvez com banking, tá? Porque eu sei, eu sei que assim,

**Renato Filippelli:** vale.

**Natan Rodrigues De Oliveira:** eh, Pu, orquestrador, LOAN, eles não utilizam, eles não utilizam esse cara. Eh, talvez Banking seria afetado, não sei.

**Renato Filippelli:** É, acho que pelo menos um, só avisando, né, que a gente desativou.

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** A ideia é a gente remover por completo, mas caso analise alguma coisa, reportar até uma data X que a gente de fato Yeah. vai desligar,

**Henrique Luiz Sousa:** Uma boa.

**Natan Rodrigues De Oliveira:** a data do sunset.

**Renato Filippelli:** sabe?

**Natan Rodrigues De Oliveira:** Beleza, eu vou vou fazer então.

**Henrique Luiz Sousa:** Manda no Risk Solution,

  
  

### **00:18:05**

  

**Natan Rodrigues De Oliveira:** Faz sentido.

**Henrique Luiz Sousa:** que é o canal público lá deles.

**Natan Rodrigues De Oliveira:** Tá, tá. Maon, você você tem alguma alguma outra sugestão de time também?

**Renato Filippelli:** Sve.

**Natan Rodrigues De Oliveira:** Você você acha que Loan é um time interessante pra gente notificar?

**Maicon Barbosa Fiuza:** Cara, eu acho que não,

**Natan Rodrigues De Oliveira:** Tá, vou colocar só em

**Maicon Barbosa Fiuza:** porque eles já teriam o para eles já vai a versão final,

**Natan Rodrigues De Oliveira:** ris.

**Maicon Barbosa Fiuza:** né, atualizada. Então, se a gente se atualizasse alguma coisa ali na hora que a gente mandasse para ele, já estaria atualizado,

**Natan Rodrigues De Oliveira:** Boa.

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** E também quando a gente manda informação de participante, a gente manda o ID. Só a gente

**Maicon Barbosa Fiuza:** E é o banquinho que manda pra gente as infos, né? Então,

**Natan Rodrigues De Oliveira:** muda.

**Maicon Barbosa Fiuza:** tipo, teoricamente do lado deles já tá certo.

**Natan Rodrigues De Oliveira:** Beleza,

**Renato Filippelli:** É só pra gente não tentar antecipar alguma coisa que a gente não enxergou,

**Natan Rodrigues De Oliveira:** tranquilo.

  
  

### **00:18:53**

  

**Renato Filippelli:** sabe?

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** Do meu lado é isso. Bora para Maicon. Manda aí,

**Maicon Barbosa Fiuza:** Boa, boa, boa. Após o papo de ontem, eu comecei a a escrever as histórias aí.

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** Acho que não tá aparecendo, mas vou mandar pro Tio depois. Aí eu coloquei a do Flagsmi, coloquei uma história aí também para aquele ponto lá da gente ter que ver em tudo que é lugar que vai ter que trocar com a questão do nome, né, que vai ter que criar ou que vai ter que fazer. Isso. Boa. Essas isso. Essa do renomear e essa do Migarfogo.

**Natan Rodrigues De Oliveira:** Beleza.

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** Mais algum comentário aqui sobre

**Maicon Barbosa Fiuza:** Sim. Tenho. Pode subir um pouquinho,

**Natan Rodrigues De Oliveira:** essa?

**Maicon Barbosa Fiuza:** por favor. Aí, valeu. Aí eu vou mandar agora ali no canal, mas eu abri para review a parte da do active e do finish ali, né?

  
  

### **00:19:54**

  

**Maicon Barbosa Fiuza:** Que é o assignment. Canceled, mas um outro que eu me foge a cabeça agora. Aí eu consegui testar ontem e agora de manhã, né? Eu deixei já no PR lá descrito teste. Vou mandar para review ali, pedir pro pessoal do banquinho também olhar do lado deles. Aí eu aproveitei e puxei a última parte dessa de migração da fila aí, que é a parte do SNS ali também que vai virar um evento, né? É isso daí. Tem que criar um evento novo.

**Natan Rodrigues De Oliveira:** Tá. Deixa

**Maicon Barbosa Fiuza:** Boa,

**Natan Rodrigues De Oliveira:** eu

**Maicon Barbosa Fiuza:** cara. Aí o do endereço tá em Ah, esse daí já foi, já não sei se pode Ah,

**Natan Rodrigues De Oliveira:** fechar.

**Maicon Barbosa Fiuza:** pode fechar. Pode mandar para

**Natan Rodrigues De Oliveira:** Boa.

**Maicon Barbosa Fiuza:** don

**Natan Rodrigues De Oliveira:** Mais um paraa conta.

**Maicon Barbosa Fiuza:** Boa. É

**Renato Filippelli:** Crédito ou

**Maicon Barbosa Fiuza:** isto.

  
  

### **00:20:41**

  

**Renato Filippelli:** débito.

**Natan Rodrigues De Oliveira:** Manda aí, Renata. Pera aí. Aí.

**Renato Filippelli:** Eu acho que você falou um, colocou outro, mas tudo bem. Eu que entendi errado.

**Natan Rodrigues De Oliveira:** Aqui, aqui não tá aparecendo, Renato não.

**Maicon Barbosa Fiuza:** Você falou Renata.

**Natan Rodrigues De Oliveira:** Ah, não, pera aí, Renatar primeiro.

**Renata Dias Batista:** É sempre difícil.

**Natan Rodrigues De Oliveira:** M.

**Renata Dias Batista:** Eh, esse primeiro, deixa eu ver aqui, ã, eh, ajustar o uso do token. Então, esse aí tá esperando o Gui eh confirmar qual que a gente vai usar, se a gente vai usar mesmo aquele que que eu mostrei lá de assinatura na tela ou se a gente vai seguir por algum outro caminho. Então, isso aí tá aguardando. Eh, e aí o de baixo eu acompanhei os meninos ontem fazendo testes. Eh, eles pediram para fazer algumas alterações, coisas pequenas. Eh, por exemplo, na hora de fechar o o step, a gente tava fechando lá depois na tela, eh, de sucesso, quando a pessoa clicava lá, entendi, mas parece que o povo fica apavorado ali, já vai receber o dinheiro, não tá nem aí pra tela de entendido nem nada, passa direto.

  
  

### **00:21:53**

  

**Renata Dias Batista:** Então, o stack ficou aberto. Eh, e é isso aí que eu já tô mexendo. E no mais a o próprio texto ali da tela que eles eh quando tiver UI, a gente ele não esse não vai ser o último passo, né? Então vai ter o passo depois, então faz sentido o texto que tá lá que você já vai receber o dinheiro e tal. E aí parece que eles também já conversaram com a Érica. E aí vai ser essa alteração aqui que eu tô muito esperando exatamente o que que vai precisar fazer para para mexer nela.

**Erika Miwa Takahama:** Eu ia levar esse ponto pro pós dele.

**Natan Rodrigues De Oliveira:** Beleza, fechou. Aí esse daqui do Zend Trend tá rodando também.

**Renata Dias Batista:** Sim, esse já já foi, já testou direitinho, só mesmo essa alteração.

**Natan Rodrigues De Oliveira:** Tá, fechou, Renato. Manda aí.

**Renato Filippelli:** Você falou u é Renato. Não, tu cto, né? Foi mal. Eh, eu subi uma PR hoje falando da lá de baixo, né, do das novas ATIs de contracts. Ã,

**Natan Rodrigues De Oliveira:** Okay.

**Renato Filippelli:** qual que é a ideia?

  
  

### **00:23:07**

  

**Renato Filippelli:** Quando a gente virar de fato para usar a novas AP de contract de Abu precisa enviar os templates, eh, não tem mais a regra de negócio dentro de contracts dizendo se vai usar CCB ban ou não, se vai usar cartão ou não. Isso fica na BU. Me corrigiam se eu tiver falando besteceira. Pessoal, qual que foi a ideia aqui? é a BU de fato fazer esse controle de linha de crédito, né, cartão de crédito, da mesma forma que aconteceu em BSP, só que a gente tá tá trazendo para cá, e de CCB mãe também via feature flag. Então, quando isso subir para a produção, eh, não fica mais a cargo nosso de contracts fazer esse rollout de CCB mãe, por exemplo, subir em prodó só validar em staging o pessoal G Core Components vai fazer outro teste hoje e eu vou pegar insumos com eles lá.

**Natan Rodrigues De Oliveira:** Tá, fechou. Fechou. Mais algum comentário?

**Renato Filippelli:** Não, eu não.

**Natan Rodrigues De Oliveira:** Beleza, gente. De board. Que é isso?

**Erika Miwa Takahama:** Eu tenho, na verdade, dois. Eh, o primeiro daquele dos tokens, eh, uma dúvida, a gente conseguiria fazer um teste AB ou um callout progressivo para mudar essa questão dos tokens para assinatura?

  
  

### **00:24:39**

  

**Erika Miwa Takahama:** Seria uma opção isso,

**Renata Dias Batista:** Acredito que sim, não sei como, mas acho que é assim.

**Erika Miwa Takahama:** tá? Porque eu tava falando com a Carol Gansvia,

**Renata Dias Batista:** comic.

**Erika Miwa Takahama:** a Red aqui de design e aí ela achou um pouco arriscado a gente já

**Renata Dias Batista:** Ча.

**Erika Miwa Takahama:** dar 100% para mudar a assinatura só na tela, assim, porque é uma mudança de experiência, né? E aí pode ser que as pessoas que tenha mais dificuldade ali com tecnologia e tal, tenha mais dificuldade de conseguir configurar a sua própria assinatura na hora e fazer. E aí isso pode ser que, né, dê uma alterada ali na conversão. E aí ela sugeriu, né, pediu para que fosse um teste AB ou uma um rollout progressivo pra gente acompanhar a conversão dessa alteração. Eh, e aí eu falei pro Gui também isso, já mandei para ele e aí ele tá só esperando também a a o input do Vitinho lá pra gente ver se tem algum outro questão, mas esse daí já é um ponto importante pra gente ver se seria possível, tá? Pode

**Henrique Luiz Sousa:** Eh, a gente consegue fazer via FIR Flag, né, lá no Flagmith.

  
  

### **00:25:45**

  

**Henrique Luiz Sousa:** Então, é possível configurar na Fature Flag o percentual que você quer que passe por cada por cada cenário. E uma vez que a gente tem isso eh via API, por exemplo, né, na no nosso código, a gente consegue também do lado do código tratar. Então, vale a análise aí da R, mas pelo menos do lado do Flagsmith é possível,

**Erika Miwa Takahama:** seus boa,

**Henrique Luiz Sousa:** tá?

**Erika Miwa Takahama:** fechou. Eh, e o outro ponto e é sobre a mensagem de sucesso no componente. Eh,

**Renato Filippelli:** Posso causar,

**Erika Miwa Takahama:** a gente tá Pode pode falar,

**Renato Filippelli:** Érica, desculpa, demorei um pouco para reagir.

**Erika Miwa Takahama:** pode falar. M.

**Renato Filippelli:** É, no tema anterior. Eh, falando mais de experiência, não do fluxo completo, né? Na prática, o cliente ele tá autenticado na jornada quando tá no widget, no meu ponto de vista, porque pelo menos lá na esteira de autoecut, ele só chega nessas etapas. E aí falando dos componentes CJ web e o Igit, ele só chega nessas etapas autenticado. Que que isso quer dizer? em teoria, em questão aí, lógico, a gente precisa validar com com os stakeholders, mas eu vejo que a gente não precisa solicitar mais nenhuma confirmação nesse momento.

  
  

### **00:26:58**

  

**Renato Filippelli:** Porque o cliente já autenticou, ele teve acesso ao e-mail dele, ele confirmou, ele tá autenticado no serviço de autenticação da Creditas, né? Então minha provocação é tipo não tentar o mínimo que a gente conseguir coletar para não afetar o cliente é melhor, tá? E acho que a gente pode pensar nessa estratégia, Érica, na hora de falar com os stakeholders.

**Erika Miwa Takahama:** É que eu não sei se eu entendi errado, mas eu pensei que essa o token é para dar a assinatura, né? É para falar, tipo, eu assinei

**Henrique Luiz Sousa:** O token,

**Renato Filippelli:** é uma autenticação que a pessoa tem acesso aos dados que ela informou. Então, tipo, chega no SMS, eh, a pessoa fez o processo todo de originação e formou um telefone, aí ela recebeu SMS, sabe? É meio que um duplo fator de autenticação assim.

**Henrique Luiz Sousa:** É um segundo OTP quase, né? Ela manda assinar, aí ela faz todo o processo de OTP de novo,

**Renato Filippelli:** Exatamente.

**Henrique Luiz Sousa:** que ela recebe o token no e-mail, confirma na tela para ter a assinatura feita.

**Renato Filippelli:** Porque são outros ambientes. Agora, como tá a assinatura em tela, eu acho que a gente consegue cortar isso.

  
  

### **00:28:11**

  

**Erika Miwa Takahama:** É, originalmente eu tinha na tradu isso a ideia de tipo tirar totalmente a questão do token. E aí eu acho que realmente seria ótimo. Mas depois do ponto de que a gente falou na daily lá, eu entendi que isso era uma coisa obrigatória. De alguma forma a gente teria que ter algum tipo de sim do do cliente, né?

**Renata Dias Batista:** Então, eh, tem que ter algum tipo de, eh, de autorização, autenticação do do cliente, tem que ter. Só que lá eles eh na Clix eles têm uma uma opção de assinatura em tela, que é aquela que a gente rejeitou de ter que fazer toda a tela e tudo mais. ele a gente conseguiria seguir por isso que o Renato falou de não pedir assinatura, já que ele já tá autenticado dentro do seu site. Eh, não sei por nessa versão da Widkit, né, do Framework, eles não usam essa opção,

**Henrique Luiz Sousa:** Sì.

**Renata Dias Batista:** mas então teria que existir alguma, a não ser que a gente conversasse lá com a eles liberassem de alguma maneira para essa experiência também. Eu imagino que demore e tudo mais, né? Então tem que ter uma um tipo de autenticação. E aí dos dos menores foi essa que eu vi, mas a gente tem a opção de continuar mandando pelo SMS normal, só que aí a gente vai ter que ver como que a gente vai validar a questão de tá enviando duas vezes.

  
  

### **00:29:34**

  

**Renata Dias Batista:** Então a gente pode, por exemplo, mandar por e-mail ao invés de enviar por SMS também seria para porque o Natão falou que no A não tem esse problema, né?

**Renato Filippelli:** Eu

**Renata Dias Batista:** Então tem ali algumas opções.

**Renato Filippelli:** tentaria separar um pouco,

**Renata Dias Batista:** Isso.

**Renato Filippelli:** na, não, talvez não impactar a entrega por conta disso, mas a gente direcionar os próximos passos, que talvez seria rever esse Yeah. fluxo aí que acho que é mais a minha provocação que eu trouxe que é um pouco maior. Não, acho que não cabe nessa demanda, mas se a gente deixar no radar,

**Erika Miwa Takahama:** Boa. Eh, vai rolar isso,

**Renato Filippelli:** sabe?

**Erika Miwa Takahama:** tá? Eh, a gente, eu e a Carol, a Carol agora é minha manager, não sei se vocês sabem, mas eu a gente tava falando sobre isso, eh, porque foi um pedido do Mazuk de rever essa experiência de assentura de contrato pra gente pensar numa experiência ideal. E aí eu tô fazendo um trabalhinho ali com a Carol de pegar bente, fazer um discover ali, de questão de diretrizes de ex mesmo, qual seria o melhor caminho pra gente?

  
  

### **00:30:33**

  

**Erika Miwa Takahama:** Aí quando a gente tiver esse caminho ali um pouco mais definido, esse essa exploração, eu posso trazer aqui para vocês também. A gente pode pensar. Boa. Vou pro próximo pós, então, pós dele. Eh, a mensagem de sucesso ali do componente do de assinator de contrato, a gente conversou na dele de orquestração e o Renato levantou um ponto de talvez seja o melhor cenário aqui. O ideal é a gente deixar a mensagem padrão para todo mundo, todos os componentes, sem falar sobre a questão de cair o dinheiro na conta, tá? Eh, e aí acho que só um ponto que a gente vai ter que alinhar novamente com consignado essa troca dessa mensagem, porque já tá rodando lá, né, em produção. Eh, mas eu tô sugerindo aqui para deixar algo bem simples, que nem a gente tem nos outros componentes, que é só contrato assinado com sucesso. Eh, e eu queria até ver com você, R, eh, deixa eu compartilhar minha tela mais fácil para eu mostrar. Opinião de todo mundo, na verdade, não só da René. Eh, se faz sentido a gente manter a mesma tela de sucesso que a gente tem nos outros componentes, que é só um iconezinho aqui, só a mensagem e acabou, porque a gente tinha feito toda uma distração e tal,

  
  

### **00:31:46**

  

**Renata Dias Batista:** Угуm.

**Erika Miwa Takahama:** né, para mostrar meio que um final de de jornada, mas tem um ponto de que talvez no futuro tenha alguma jornada que a centura de contrato não seja no final, seja no meio, talvez. Eh, e talvez aí nesse caso seja mais seja melhor a gente fazer uma tela padronizada só com esse esse ícone e a mensagem,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** sabe?

**Renata Dias Batista:** Sim. Dá dá para fazer aqui já. Como já existem outras até mais tranquilo que eu copiar e colar aqui.

**Erika Miwa Takahama:** Boa. Eh, e aí? Ai, pior que o João, ele tá de férias agora. O João é de consignado designer. Eh, Nathan, com quem você tava falando lá na no pessoal de consignado,

**Natan Rodrigues De Oliveira:** Então é com João mesmo.

**Erika Miwa Takahama:** Tom? João, né?

**Natan Rodrigues De Oliveira:** Mas aí agora a Malu,

**Erika Miwa Takahama:** Quem você sabe quem é PM?

**Natan Rodrigues De Oliveira:** agora eu tô falando com ela.

**Erika Miwa Takahama:** Tá, eu vou mandar para ela também esse essa essa alteração para ver se ela vê algum problema lá do lado deles, porque o João também tá de férias essa semana.

  
  

### **00:32:50**

  

**Renato Filippelli:** Talvez. Eh, bom, acho que vale o alinhamento, mas talvez a gente por enquanto ficar com esses dois comportamentos.

**Erika Miwa Takahama:** Só para é mudar só para auto aqui,

**Renato Filippelli:** Yeah. é pro orquestrador, né, vamos dizer assim,

**Erika Miwa Takahama:** né?

**Renato Filippelli:** mas pros fluxos que são geridos pelo orquestrador, que hoje no caso é autocorrecut, mas amanhã pode vir algum outro

**Erika Miwa Takahama:** Pode ser.

**Renato Filippelli:** aí. Eu não sei,

**Erika Miwa Takahama:** Vocês concordam?

**Renato Filippelli:** eu sabe na na que acho que fez os testes, você sabe se a gente é a gente mostra no widget de fato a informação de desembolso, né, depois de assinar. Você lembra disso?

**Renata Dias Batista:** Isso. Hoje tá tá reintelecionando. Uhum.

**Renato Filippelli:** É pra mesma tela que que do

**Renata Dias Batista:** Parece aí. Eu já não sei se Natan, se é paraa mesma.

**Erika Miwa Takahama:** Não.

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** auto?

**Natan Rodrigues De Oliveira:** não vai pra mesma

**Renata Dias Batista:** Não.

**Natan Rodrigues De Oliveira:** não.

**Erika Miwa Takahama:** Eu

  
  

### **00:33:41**

  

**Renata Dias Batista:** Então são do eh o consignado ficou separado mesmo,

**Natan Rodrigues De Oliveira:** consignado.

**Renata Dias Batista:** né?

**Natan Rodrigues De Oliveira:** Vai para uma tela que é própria deles de acompanhamento de

**Erika Miwa Takahama:** não tô com ela aqui.

**Renata Dias Batista:** Tá sim.

**Natan Rodrigues De Oliveira:** pedido.

**Renato Filippelli:** Então ficou mais fácil

**Renata Dias Batista:** M.

**Henrique Luiz Sousa:** É no connado depois que ele assina já vai pra tela deles. Então não exibe a nossa tela de contrato

**Renato Filippelli:** ainda.

**Natan Rodrigues De Oliveira:** Não exibe.

**Henrique Luiz Sousa:** assinado.

**Natan Rodrigues De Oliveira:** Aí quando quando o cliente clica no botão entendi, que é aquele que a a Érica tava mostrando,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** aí sim que vai pra tela deles.

**Henrique Luiz Sousa:** Tá. Então nesse caso, o impacto não tem não teria tanto impacto a gente colocar uma mensagem mais genérica, né? que ele ele clicaria ali, entendi, e iria paraa tela deles de acompanhamento. É

**Renata Dias Batista:** Então,

**Henrique Luiz Sousa:** isso.

**Renata Dias Batista:** mas esse entendia que é a tela que vai mudar, né? Então, mudaria pros dois.

**Renato Filippelli:** É, eu acho que é,

  
  

### **00:34:35**

  

**Renata Dias Batista:** A de sucesso, né? Natã também usa de sucesso.

**Renato Filippelli:** mas não tenho certeza.

**Henrique Luiz Sousa:** Mhm.

**Renato Filippelli:** Não

**Natan Rodrigues De Oliveira:** Exatamente.

**Renato Filippelli:** ten

**Natan Rodrigues De Oliveira:** Ч.

**Erika Miwa Takahama:** que eu tava tentando buscar aqui, mas eu não tô achando a tela deles.

**Renato Filippelli:** vários projetos

**Erika Miwa Takahama:** É muita coisa.

**Henrique Luiz Sousa:** Não seria a última ali em contrato. A última tela

**Erika Miwa Takahama:** É, não, aqui ainda tá com assinatura em tela,

**Henrique Luiz Sousa:** lá.

**Erika Miwa Takahama:** mas ele também não tá eh um direcionamento.

**Henrique Luiz Sousa:** Ah,

**Erika Miwa Takahama:** Eu acho que ele me mandou algum lugar,

**Henrique Luiz Sousa:** tá.

**Erika Miwa Takahama:** acho que ele mandou na Joãozito. Meu Deus.

**Natan Rodrigues De Oliveira:** Se quiser eu posso usar o meu vídeo aqui,

**Renato Filippelli:** Talvez uma melhoria não boa.

**Natan Rodrigues De Oliveira:** tá?

**Erika Miwa Takahama:** Achei.

**Natan Rodrigues De Oliveira:** Achou? Eu vou ver se eu já tenho o

**Erika Miwa Takahama:** Deixa eu ver se eu achei

**Natan Rodrigues De Oliveira:** vídeo aqui na mão.

**Renato Filippelli:** Aí, só uma sugestão, acho que talvez a gente externalizar essas o que que for de contratos numa visão

  
  

### **00:35:28**

  

**Erika Miwa Takahama:** não.

**Renato Filippelli:** única, né? fica mais fácil pra gente.

**Henrique Luiz Sousa:** Ah.

**Renato Filippelli:** Aí os projetos do das das outras, falando de Figma, os projetos das outras BU só clicaria no link de viria pro nosso.

**Erika Miwa Takahama:** É, então a gente tem isso,

**Natan Rodrigues De Oliveira:** Да.

**Erika Miwa Takahama:** é que essa tela em si é de consignado, não é de nenhum outro lugar assim.

**Renato Filippelli:** Ah,

**Erika Miwa Takahama:** E aí, por isso que eu não tinha acesso,

**Natan Rodrigues De Oliveira:** Vocês

**Renato Filippelli:** tá

**Erika Miwa Takahama:** mas eu posso fazer uma visão de consignado ali no no Figma que direciona para esse arquivo certo aqui.

**Renato Filippelli:** boa.

**Erika Miwa Takahama:** Achei,

**Natan Rodrigues De Oliveira:** querem que eu que eu compartilhe o vídeo? Ah, você achou?

**Erika Miwa Takahama:** achei, achei.

**Henrique Luiz Sousa:** И

**Erika Miwa Takahama:** Ele vai,

**Natan Rodrigues De Oliveira:** Tá.

**Erika Miwa Takahama:** quando ele clica em entendi aqui, ele vai para uma timeline deles também que fala sobre o feedback da solicitação mesmo, é porque acho que eles têm um problema lá que acaba demorando pouco e os clientes reclamaram que tem pouca visibilidade e aí eles colocaram esse essa timeline aqui.

  
  

### **00:36:25**

  

**Erika Miwa Takahama:** Mas solicitação e análise. E aí o depósito em conta quando caiu é quase uma hubsa,

**Renato Filippelli:** É,

**Erika Miwa Takahama:** tecnicamente lado

**Renato Filippelli:** mas isso tá no do lado deles, né?

**Erika Miwa Takahama:** deles.

**Renato Filippelli:** Não tá aí do do nosso lado ainda tem aquela telinha lá de antes.

**Erika Miwa Takahama:** Exato.

**Renato Filippelli:** É isso. Volta umas duas aí que é que a gente tá falando de de

**Natan Rodrigues De Oliveira:** Isso, isso, exatamente.

**Erika Miwa Takahama:** É nosso acaba aqui.

**Renato Filippelli:** simplificar.

**Renata Dias Batista:** É, então para eles também vai ficar melhor,

**Erika Miwa Takahama:** Isso.

**Renata Dias Batista:** entendeu? Né? Porque se deu essa confusão é porque eles já estavam realmente esperando ali o o dinheiro logo após essa assinatura,

**Erika Miwa Takahama:** É,

**Renata Dias Batista:** né?

**Erika Miwa Takahama:** é que na verdade não tinha eh previsibilidade quando ia cair para eles. E aí por isso que eles criaram essa timeline,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** né, para dar essa previsibilidade pro cliente. Mas assim, eu também acho que não teria problema, tá, de substituir com, nossa, enrolei toda. Substituir no fluxo de consignado. Mas eu acho que eu só preciso alinhar antes ali com a Malu para ver se tá tudo certo. E aí, não sei se isso pode demorar. Eu acho que não, mas é bom fazer.

**Renata Dias Batista:** Угу.

**Erika Miwa Takahama:** Beleza.

**Renato Filippelli:** Muito bem.

**Erika Miwa Takahama:** Sextou.

**Natan Rodrigues De Oliveira:** Beleza?

**Renato Filippelli:** Bora pessoal

**Henrique Luiz Sousa:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu, pessoal.

**Maicon Barbosa Fiuza:** Valeu,

**Renata Dias Batista:** Mais gente.

  
  

### **A transcrição foi encerrada após 00:38:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
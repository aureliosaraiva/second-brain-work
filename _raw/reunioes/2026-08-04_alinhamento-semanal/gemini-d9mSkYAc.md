# **ð Observações**  

 ago. 4, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjA4MDRUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?usp=drive_web&tab=t.qv4mpsyiqdze) 

  
  

### **Resumo**

A reunião abordou a conformidade do cartão, os desafios operacionais do fluxo de crédito e o adiamento necessário.  
  
**Atraso no lançamento cartão**  
Decisão de adiar o rollout foi tomada devido a instruções incorretas e exigências de conformidade do Programa de Alimentação do Trabalhador. A aceitação em pontos de venda enfrenta disparidades técnicas entre sistemas de pagamento.  
  
**Desafios operacionais e legados**  
Discussões focaram na identificação de documentos de crédito e na complexidade técnica da reestruturação de sistemas legados. Falhas em eventos de migração exigem investigação em contratos antigos.  
  
**Integrações de carteiras digitais**  
Implementação de carteiras digitais enfrenta barreiras de custo, homologação longa e metas de ativação não atingidas. A restrição de tempo entre ativações complementa a complexidade deste projeto.

  
  

### **Próximas etapas**

  - \[Leandro Zacarias\] Consultar Orbital: Solicitar explicação técnica para a Orbital sobre a atualização de tabelas de terminais e sua influência na aceitação de pagamentos em Pontos de Venda.
  - \[O grupo\] Validar Baixa de Gravame: Implementar regra de bloqueio para baixa de gravame em cenários de erro e formalizar procedimento alternativo para o usuário solicitar cancelamento da linha de crédito.
  - \[Rodrigo Silva De Carvalho\] Validar subproduto: Avaliar viabilidade técnica de utilizar subproduto para identificar a finalidade de contratos nas Cédulas de Crédito Bancário.
  - \[Rodrigo Silva De Carvalho\] Investigar topup migration: Investigar a origem de cobranças duplicadas em contratos antigos migrados e verificar se o fluxo operacional de migração causou tais divergências.
  - \[Leandro Zacarias\] Ler mensagem Miram: Analisar as informações enviadas por e-mail sobre o fluxo de migração para esclarecer problemas operacionais em contratos.
  - \[Eduardo Costa\] Documentar calculadora: Documentar levantamentos sobre as responsabilidades das calculadoras de pricing e servicing para apoiar o planejamento estratégico do time.

  
  

### **Detalhes**

  - **Regras do Cartão de Benefícios e Conformidade com o PAT**: Leandro Zacarias relatou que, com base em orientações da Beex e discussões com o pessoal da Ligo, a empresa está se adequando à resolução do Programa de Alimentação do Trabalhador (PAT). A bandeira Mastercard é optante pelo novo regulamento, o que obriga a empresa a seguir as regras, incluindo a separação estrita de buckets (VA e VR) sem possibilidade de uso híbrido, diferentemente de outras bandeiras que permitem maior flexibilidade ([00:00:00](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.u2sgq9spg4nq)).
  - **Experiência do Usuário e Testes do Cartão de Benefícios**: Leandro Zacarias e Leonardo Cruz realizaram testes com o novo cartão, identificando uma disparidade na aceitação entre POS (taxas de sucesso próximas a 100%) e PDVs de grandes redes, como supermercados, onde o cartão é recusado como inválido ([00:01:24](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.hzt4oilrc37f)). O problema persiste devido à falta de conhecimento dos atendentes sobre a opção "voucher" e à configuração inadequada dos sistemas de PDV, que costumam apresentar apenas opções de débito, crédito ou TEF alimentação/refeição ([00:02:49](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.6166w93c31n)).
  - **Status do Plano de Ação para Baixa de Gravame**: Rodrigo Silva De Carvalho e Leandro Zacarias discutiram a meta de concluir as alterações necessárias até sexta-feira. Atualmente, o projeto envolve sete spikes: três concluídos, três em andamento e um pendente. A equipe está implementando uma validação para impedir a baixa do gravame caso o cartão esteja inativo ou a linha de crédito não permita a operação, evitando que o usuário fique sem alternativas e garantindo segurança para a retomada do rollout ([00:04:38](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.7rsdoomr7kf0)).
  - **Identificação de CCBs para Cobrança**: Leandro Zacarias apontou a dificuldade da equipe de cobrança em identificar a finalidade de cada Cédula de Crédito Bancário (CCB) — se para refinanciamento de veículo (auto equity) ou cartão de crédito — ao analisar os documentos manualmente. A sugestão apresentada é incluir essa distinção diretamente na fonte da verdade (LAN), possivelmente utilizando o conceito de subprodutos como "Auto Credit Card" ou "Home Equity", o que facilitaria a montagem do kit de negociação ([00:06:43](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.s9tyr5o54yhy)).
  - **Agendamento de Reunião sobre Identificação de CCBs**: Foi confirmado que Vittor Marcial conduzirá uma conversa na próxima segunda-feira para tratar especificamente da identificação e classificação das CCBs, permitindo que Rodrigo Silva De Carvalho chegue ao encontro com uma proposta técnica mais estruturada ([00:09:47](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.3mqdn0u832qx)).
  - **Desafios do Tombamento de Legado e Reestruturação**: Rodrigo Silva De Carvalho destacou a complexidade do tombamento do legado, incluindo a aplicação "Long Restructuring", que possui regras rígidas (hardcoded) e exige a cobrança de IOF complementar. Há uma discussão técnica sobre a necessidade de manter duas calculadoras distintas (de pricing e de servicing) ou unificá-las, o que envolve desafios de arquitetura e linguagens de programação diferentes, exigindo uma fase de descoberta (discovery) aprofundada antes de qualquer decisão ([00:10:59](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.83g2wm1i1ymw)).
  - **Estratégia de Renegociação e Elegibilidade de Fundo**: Rodrigo Silva De Carvalho mencionou que as regras de elegibilidade de fundo, um ponto defendido por Sérgio, devem ser integradas ao fluxo de recompra. A discussão ainda está embrionária e envolve impactos no caixa da SCD e no programa de otimização de cessão, sendo prudente amadurecer a solução técnica antes de envolver outras lideranças como Margulhes e Érica Tos ([00:13:44](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.hzsz7qei8ukk)).
  - **Contexto Operacional do Fluxo Topup Migration**: Leandro Zacarias explicou que o "Topup Migration" era um fluxo de autoatendimento para o produto consignado privado, onde o sistema identificava contratos ativos e oferecia condições para migrar o cliente para o novo formato no admin ([00:14:58](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.dchj0ghzm8nk)). O procedimento permitia a ativação do contrato no admin e a criação de um novo contrato não consignado, mas envolvia desafios operacionais, como a necessidade de inativação manual do contrato antigo, que pode ter falhado em alguns casos ([00:17:34](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.wxfniggn6l6e)).
  - **Investigação de Erros no Topup Migration**: A equipe identificou falhas potenciais no consumo de eventos Kafka durante o processo de migração, onde a ausência de controle de retentativa ou de compromisso de offset pode ter deixado operações incompletas ([00:18:52](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.vcj9v4peonet)). Rodrigo Silva De Carvalho e Leandro Zacarias alinharam a necessidade de investigar com os times de Miram, Elisa e o pessoal de "Long" para verificar se os eventos foram emitidos mas não processados, com foco especial em contratos antigos (iniciados com A15, A16, CS0 ou CS5) ([00:19:50](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.kfng91tduedk)).
  - **Atraso no Rollout do Cartão de Benefícios**: O envio dos novos cartões foi adiado devido a orientações incorretas nos kits instrucionais e à necessidade de aguardar uma atualização nas tabelas de estabelecimentos POS, procedimento defendido pela Mastercard como essencial para aumentar a aceitação ([00:23:13](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.cjkvuxdtpnyq)). Leandro Zacarias questionou a eficácia dessa atualização, dado que a experiência real em PDVs permanece problemática, e está buscando esclarecimentos técnicos da Orbital sobre o impacto real dessa medida ([00:24:28](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.9jcsxhsidrnj)).
  - **Especificações Técnicas da Atualização de POS**: Rodrigo Silva De Carvalho esclareceu que a carga de tabelas em POS é um processo simples, geralmente realizado via API para baixar dados locais, ou via atualização forçada pelo desenvolvedor do software embarcado ([00:25:35](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.2x2a4dczle07)). Embora o procedimento seja simples, a equipe permanece cautelosa sobre a dependência exclusiva dessa atualização para resolver os problemas de aceitação nos estabelecimentos ([00:26:36](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.kib6r8hl17sp)).
  - **Processo de Ativação e Falhas na Confecção dos Cartões**: A ativação do novo cartão exigirá que o usuário informe os quatro últimos dígitos do cartão anterior, um procedimento que Leandro Zacarias considera problemático em casos de perda ou roubo ([00:26:36](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.kib6r8hl17sp)). Além disso, o rollout foi postergado porque os kits enviados continham instruções erradas, indicando indevidamente que o cartão poderia ser usado na opção "crédito", um erro que, embora tenha causado atraso, evitou problemas maiores de conformidade ([00:27:42](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.lw1x4opewany)).
  - **Integração com Carteiras Digitais (Wallet)**: A implementação de carteiras digitais (Apple e Google) para o cartão de benefícios enfrenta obstáculos de custo e complexidade de homologação, que leva cerca de 90 dias e exige aprovação da bandeira e das detentoras (Apple/Google) ([00:27:42](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.lw1x4opewany)). Existe uma regra restritiva de um intervalo mínimo de 60 dias para ativação entre uma carteira e outra, além da necessidade de atingir 50 ativações para conclusão da homologação no Google, meta ainda não alcançada pela empresa ([00:29:01](https://docs.google.com/document/d/1nHOze6oe4sEVpOarpzI_TtKFdTjD8L4mdG7d9mSkYAc/edit?ouid=108913238464406425154#heading=h.2vcihh7mn0cz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vINkv-tjBlIetoie7Pl3DxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 4, 2026

## **Alinhamento Semanal - Transcrição**

### **00:00:00**

  

**Leandro Zacarias:** Eh, na conversa que a gente teve ontem ali, que teve o Margulhes, teve o Mazuk e o pessoal de Ligo eles trouxeram uma informação que a Beex tem uma resolução que define como funciona o PAT, né? Dentre eles, essas regras de que tem que ter um bucket apartado para VA, um bucket para VR, tem que passar na trilha voucher. Só que isso eh tem uma brecha nessa resolução que ele fala que a bandeira optante pelo novo, né, pelo novo formato, né, pelo regulamento. Então, aparentemente não é obrigatório a bandeira se adequar, mas se a bandeira opta, né, pela resolução, ela tem que se adequar 100%. E e parece que é um existe uma autorregulação. Então a Mastercard ela tem meio que eh ela pode regular essa como ela é um optante, ela regula os clientes dela, né? Quem quem usa a bandeira, como a gente usa a bandeira Mastercard, a gente tem que tem que se adequar. Por isso que a gente tá sujeito à multa da própria Mastercard, porque ela que tá fiscalizando. E aí você vê outros outras bandeiras não tão fazendo não estão fazendo esse movimento, né, que a gente tá fazendo. Você pega, por exemplo, o cartão do iFood, ele ele mesmo ele indica você usar a opção crédito, ele tem bucket híbrido, né, que você pode transferir de de de alimentação para refeição sem nenhuma restrição.

  
  

### **00:01:24**

  

**Leandro Zacarias:** Então, é meio complicado, né, o que a gente tá passando, porque essa regra limita bastante como vai funcionar o nosso cartão, ainda mais essa regra de que o bucket não pode ser híbrido, nem pode ter movimentação. Eh, como vai funcionar pra gente? Por exemplo, Creditas. Eh, aí eles vão aí o time de lig tá avaliando agora o nossos acordos de convenção, né, para ver como que o aqui dentro vai funcionar primeiro, porque a gente não pode simplesmente pegar 50% do do refeição, 50% da alimentação e jogar, né, dividido nos dois buckets. A gente tem tem que seguir alguma alguma regra de convenção. Não sei se futuramente vai ter opção da das pessoas escolher qual vai ser o depósito. Então, tá nesse impasse aí. O que eu tô mandando agora pro paraa orbital é pedindo uma explicação mais técnica de do que que significa na prática eh aguardar a atualização de maquininhas e ou estabelecimentos dentro desse período, se isso vai ser realmente a solução do nosso problema, se a aceitação vai passar a ser maior ou se a gente vai continuar tendo problema mesmo depois desse período. E aí eu tô explicando também a minha experiência, né? A minha experiência em POS é taxa de próxima de 100% de aceitação, principalmente depois que eles resolveram a as questões ali do de autorização do cartão, que eu acho que inicialmente era 0% de taxa, mas quando eles falaram tenta novamente,

  
  

### **00:02:49**

  

**Leandro Zacarias:** eu consegui nas POSs deu certo. E os dois testes que eu fiz, um teste que eu fiz ontem deu certo, dois testes que eu fiz hoje de manhã, um deu certo que foi POS, E o outro deu errado que foi num numa num supermercado que foi no sonda. Então o do sonda se repete. Pão de açúcar, giga, é sempre o mesmo comportamento. Você tenta passar o cartão, ele dá cartão inválido e não tem a opção. O mercado tem a opção lá TEF refeição e TF alimentação, que na apresentação ali do sistema ele mostra como débito. É uma praiação de débito. E no geral é o o complicado é isso.

**Eduardo Costa:** Você

**Leandro Zacarias:** Você fala com com atendente, ah, eu quero opção vcher. Eles fazem cara de interrogação, eles não sabem do que se trata.

**Eduardo Costa:** é o único, você é a única pessoa que tá com cartão já no modelo novo.

**Leandro Zacarias:** Tem eu e o Leonardo Cruz, que é o PM do time de o PM do time de de JEP. Ele também recebeu o cartão, só que eu não sei se ele já tá usando. Acho que era bom depois pegar também qual que é a experiência dele, mas a minha experiência é essa.

  
  

### **00:03:54**

  

**Rodrigo Silva De Carvalho:** E aí, senhores, bom dia.

**Leandro Zacarias:** E aí, bom dia,

**Rodrigo Silva De Carvalho:** Achei que não ia rolar,

**Leandro Zacarias:** Rodrigo.

**Rodrigo Silva De Carvalho:** mas aí eu vi que vocês estavam aqui, falei, deve ser algum BO, melhor ir lá.

**Leandro Zacarias:** Não, eu tava explicando aqui sobre o cartão de benefícios, sobre a o estágio aí que a gente tá o status, né, do do momento que a gente tá passando com os testes do

**Rodrigo Silva De Carvalho:** Ah,

**Leandro Zacarias:** cartão.

**Eduardo Costa:** É, e também a gente falou sobre um assunto de baixo de gravame, que é um tema que a gente tá acompanhando eu e o Zaka,

**Leandro Zacarias:** Uhum.

**Eduardo Costa:** mas a gente tava usando mais para se alinhar sobre alguns assuntos, mas não sei se a gente vai ter

**Leandro Zacarias:** Acho que não envolve tanto ainda, né? O Rodrigo vai envolver. Envolve assim,

**Rodrigo Silva De Carvalho:** só baixa,

**Leandro Zacarias:** você é afetado,

**Rodrigo Silva De Carvalho:** né?

**Eduardo Costa:** Eh,

**Leandro Zacarias:** né? Você é afetado,

**Rodrigo Silva De Carvalho:** É.

**Leandro Zacarias:** mas a gente vai fazer.

**Rodrigo Silva De Carvalho:** A baixa de fato é aquela data que a galera tá falando aí de que conclui tudo até

  
  

### **00:04:38**

  

**Leandro Zacarias:** Eh, é,

**Rodrigo Silva De Carvalho:** dia 10.

**Leandro Zacarias:** mudou um pouco. Eh, acho que a data, inclusive, era duas semanas, seria agora, né, sexta-feira.

**Rodrigo Silva De Carvalho:** É

**Leandro Zacarias:** Só que o que que eu trouxe pro time ali é,

**Rodrigo Silva De Carvalho:** isso.

**Leandro Zacarias:** eu acho improvável, eu fui bem realista, que a gente consiga concluir todas aquelas mudanças, né, daquele plano B até sexta, até porque os spikes que estão rolando estão em andamento ainda. São são, se não me engano, são sete spikes, tem três concluídos e tem três em andamento e um pendente.

**Rodrigo Silva De Carvalho:** Mhm.

**Leandro Zacarias:** E aí o que eu trouxe para eles hoje de manhã é o seguinte, a gente precisa de uma solução rápida pra gente garantir que a baixa do Gravam dentro daqueles requisitos, né, de linha de crédito ativa, cartão ativo, linha de crédito cartão inativo, a gente não consiga dar baixa no gravam, pelo menos em peça a baixa do gravando. E deu um erro, né? Se mesmo que não tenha uma alternativa ali pro usuário, ele vai ficar um pouco vendido naquele momento, que ele, pô, deu erro, o que que eu faço? Acho que a gente vai criar, fazer essa validação, impedir, criar um, criar algum manual, algum procedimento do tipo, ah, você vai ter que entrar no site da Pomelo ou abrir um ticket pro time de cartão de crédito pra gente cancelar a linha de crédito e aí

  
  

### **00:05:44**

  

**Leandro Zacarias:** a pessoa tenta novamente e consegue e isso isso funcionar tanto pro fluxo automático quanto pro manual. Então acho que a gente vai conseguir entregar até sexta.

**Rodrigo Silva De Carvalho:** Mhm.

**Leandro Zacarias:** Isso é uma solução um pouco mais simples, mas aí a gente segue com a pioridade da solução

**Rodrigo Silva De Carvalho:** Ja. Só só para não gerar outro problema,

**Leandro Zacarias:** ideal.

**Rodrigo Silva De Carvalho:** né? Dar a baixa com cartão ativo e não conseguir cobrar,

**Leandro Zacarias:** Exato. É isso. É isso. A gente assim é impedir impedir que a operação seja concluída,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** né? Não vai dar baixa porque não vai conseguir atender o a necessidade do cliente ali, o pedido dele,

**Rodrigo Silva De Carvalho:** Uhum.

**Leandro Zacarias:** mas também não vai criar um problema maior. Exatamente.

**Rodrigo Silva De Carvalho:** E aí com isso a gente vai abrir o a torneira para receber

**Leandro Zacarias:** É, eu acho que com isso a gente tem segurança para retomar o o rollout.

**Rodrigo Silva De Carvalho:** mais.

**Leandro Zacarias:** em paralelo já seguir com a solução ali ideal que que envolve a mudança em todos os sistemas que a gente mapeou. Eh, aí um outro tema, Rodrigo, que eu acho que envolve você, que eu queria aproveitar também aqui esse momento, é sobre collections, sobre retomada.

  
  

### **00:06:43**

  

**Leandro Zacarias:** Eh, a gente teve um papo ontem ali com o pessoal de negociação e cobrança e eles trouxeram algumas a a necessidade de alguma de alguma identificação na nessas CCBs. E pelo que eu vinha discutindo ali com o time há um bom tempo, é que a minha percepção como usuário das APIs, usuário do sistema, é que não é fácil, não, não é fácil entender se aquele, se aquela CCB específica trata-se de um financiamento de auto equity ou de um cartão de crédito. Quando você abre a CCB, o conteúdo do CCB, você vê lá a finalidade do crédito, você percebe, pô, essa CCB aqui, a finalidade do crédito é pagamento de fatura de cartão de crédito em atraso ou é um um empréstimo, né, com com o veículo em garantia. Só que é inviável para eles, né, terem que abrir todas as CCBs e ficar olhando qual a finalidade para poder montar o kit de cobrança lá,

**Rodrigo Silva De Carvalho:** Угу.

**Leandro Zacarias:** o kit de negociação. Aí a minha visão é que essa informação, essa flag que indique se é um cartão de crédito ou se é uma CCB de financiamento, deveria estar lá na fonte da verdade que é LAN. Eh, aí eu não sei qual flag que a gente poderia usar, se poderia usar o conceito de subproduto igual tem pro para consignado.

  
  

### **00:07:52**

  

**Rodrigo Silva De Carvalho:** Угу.

**Leandro Zacarias:** Eu eu entendo que sim, eu não sei qual a complexidade, mas eu até perguntei ontem pra Gabi, a garantia é sempre atelada a o cartão é sempre atelado a um tipo específico de garantia. Não vai existir um cartão, por exemplo, que tem duas garantias, um automóvel e um home home equity. Ou vai ser um home equity ou vai ser um auto equity. Então a gente poderia criar um tipo, um subproduto do tipo credit card. Auto equity, Auto Credit Car, home equity. Não seria, não sei se isso seria viável.

**Rodrigo Silva De Carvalho:** Eh, o inim do cartão é sempre ou será sempre na contratação de um novo crédito? Ou eu tenho um contratativo, isso, visão de médio prazo,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** tá? Eh,

**Leandro Zacarias:** Tá.

**Rodrigo Silva De Carvalho:** eu tenho um contrato ativo, eu posso entrar lá e solicitar um cartão se eu for elegível a

**Leandro Zacarias:** Por enquanto, é,

**Rodrigo Silva De Carvalho:** ele.

**Leandro Zacarias:** acho que por enquanto só na esteira de contratação,

**Rodrigo Silva De Carvalho:** Sou na

**Leandro Zacarias:** mas eu entendo que futuramente pode ser oferecido para quem já tem contrato

**Rodrigo Silva De Carvalho:** originação.

  
  

### **00:08:48**

  

**Leandro Zacarias:** ativo, desde que tenha uma, na verdade, nem contrato ativo, né, uma linha de crédito ativa, né? Se ele tem uma linha de crédito aberta, a gente poderia oferecer qualquer produto, inclusive cartão de crédito.

**Rodrigo Silva De Carvalho:** desde que esteja no arranjo novo, né?

**Leandro Zacarias:** É isso,

**Rodrigo Silva De Carvalho:** CB.

**Leandro Zacarias:** desde que esteja apto ali para Luan Group, né? CB ativa,

**Rodrigo Silva De Carvalho:** Sim. Eh,

**Leandro Zacarias:** mas hoje não.

**Rodrigo Silva De Carvalho:** eu eu consigo discutir ali com o time, mas eu não vejo também complexidade em trabalharmos com o

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** subproduto.

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** Eu só preciso ver que o subproduto hoje ele determina um pouco como são gerados os knabes para fazer a intenção de venda. das sessões em teoria não muda muita coisa,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** mas eu eu dou um p time aqui,

**Leandro Zacarias:** Tá bom.

**Rodrigo Silva De Carvalho:** eu consigo validar porque em teoria é uma informação simples de ser retornada inclusive e é

**Leandro Zacarias:** Tá bom. Aham.

**Rodrigo Silva De Carvalho:** um menu a mais. É

**Leandro Zacarias:** Perfeito. Eh,

**Rodrigo Silva De Carvalho:** isso.

  
  

### **00:09:47**

  

**Leandro Zacarias:** inclusive o Vittor Marcial vai puxar uma conversa sobre isso aí. Bom que você já tá mais por dentro, talvez você já chegue lá com uma algo mais próximo de uma solução.

**Rodrigo Silva De Carvalho:** Boa.

**Leandro Zacarias:** Boa.

**Eduardo Costa:** Ele marcou já para segunda-feira que

**Rodrigo Silva De Carvalho:** Fechado.

**Eduardo Costa:** vem.

**Leandro Zacarias:** Tá bom. É fechado. Pensei que fosse mais urgente, mas não não vou reclamar também não,

**Rodrigo Silva De Carvalho:** É, se se fica paraa segunda que

**Leandro Zacarias:** porque tem tanto assunto. Opa, segunda é melhor.

**Rodrigo Silva De Carvalho:** vem.

**Leandro Zacarias:** Para mim é

**Rodrigo Silva De Carvalho:** Tem um tema que o Marcelo vai puxar agora, Eduardo.

**Leandro Zacarias:** melhor.

**Rodrigo Silva De Carvalho:** A gente tava até em conversa agora falando sobre isso, que é assim, de acordo com aquele cronograma que a gente estabeleceu para INR, a gente passa a olhar agora o tombamento do legado que envolve todas as renegociações, né, todas as reestruturações ali que existiam. E é um negócio gigantesco assim que a gente vai ter que olhar para long restructuring hoje, que é uma aplicação à parte com regras hardcoded, entre outras coisas, que por si só vai puxar IOF complementar, que hoje não é cobrado e é um tema que precisa ser resolvido.

  
  

### **00:10:59**

  

**Rodrigo Silva De Carvalho:** E ainda existe a grande discussão sobre ter duas calculadoras, né, que é a calculadora de pricing e a calculadora de service. e que em algum momento a gente precisa definir. Existe a necessidade real duas calculadoras, são propósitos completamente diferentes ou faz sentido a gente ter uma única calculadora trabalhando em oferta e em cálculo de cobrança em valor presente? O meu pedido para ele foi, como a gente já tá em via de colocar isso pro time e e para mim tá muito incipiente ainda, tem muita discussão para acontecer, desenho de solução para ser construída e tudo mais, acho que faz sentido ele já começar a entrar nesse tema. sabendo que ele é uma prioridade, começar a desbravar todas essas frentes de criar um desenho complementar, aquele desenho de arquitetura que você já tinha feito, pra gente entender como é que isso vai se se desdobrar assim para dentro do time. vai começar a desidratar. long restructuring, a calculadora, de fato, são duas e a gente vai passar a consumir a calculadora de servicing e não trazer para pring. Enfim, tem uma grande discussão aí para acontecer. Ele deve começar a fazer isso agora já e aí ele deve te envolver nessas discussões para para fechar ali um desenho final.

  
  

### **00:12:12**

  

**Rodrigo Silva De Carvalho:** E aí o que me assusta só é o que a gente eh talvez negligência nossa aqui mesmo, minha inclusive sobre ter deixado o roadmap paraa frente para pros executivos com aquele prazo de um mês, mas eu acho que o mês é muito pouco a gente conseguir fazer essa estratégia aí de tombamento do legado.

**Eduardo Costa:** É, tem é bastante coisa mesmo. E eu acho que vai ser até um pouco complicado pra gente em relação esse assunto, Marcelo, mesmo, porque tem muito tema ali de reestruturação, esses componentes de lon reestruturação, são coisas novas que a gente não tem tanto domínio. É, e sobre esse assunto de calculadora, teve algumas conversas sobre isso há alguns meses atrás, mas pensando agora, eu acho que eu sinto falta de a gente ter documentado, sabe, o levantamento que a gente fez sobre a responsabilidade por causa da calculadora, o que de fato era diferente, porque na época a gente conversou e aí meio que entendeu que tem coisas que são em comum, só que tem coisas que são totalmente diferentes, assim, que uma calculadora nunca vai usar da outra, mas ainda assim acho que tem a discussão sobre unificar. Tem uma dificuldade que service hoje tá em outra linguagem, né? Então isso é mais difícil para você reaproveitar coisas ou até mesmo unificar. Mas eh realmente acho que o quanto antes começar a fazer esse discovery maior é vai ser bom porque tem muita coisa para ver.

  
  

### **00:13:44**

  

**Rodrigo Silva De Carvalho:** É,

**Eduardo Costa:** Eu vou conversar com ele hoje,

**Rodrigo Silva De Carvalho:** tem boa,

**Eduardo Costa:** Marcelo.

**Rodrigo Silva De Carvalho:** porque tem uma perna final lá também que são as regras de elegibilidade de fundo. Toda vez que a gente fala sobre uma renegociação, isso naturalmente entra na discussão. A gente vai limitar a a renegociação, né, para um cliente final de acordo com o que o fundo coloca como premissa. senão que é o grande push do Sérgio, a gente precisa colocar isso dentro de um fluxo de recompra e aí isso sensibiliza o caixa da SCD que vai de encontro ao programa de de otimização de sessão e e desembolso. Então é uma espiral assim para você discutir em que caminho de fato a gente vai seguir como estratégia da companhia, eu entendo, para depois entender que tipo de solução técnica a gente vai adotar para para ter dentro dessa esteira nova. Então, pode ser que tenham discussões envolvendo Margulhos, ainda envolvendo a Érica Tos, enfim, tem uma galera aí. Mas acho que a discussão técnica ainda tá tão embrionária que se a gente for falar com eles, eles vão nos fazer várias perguntas, questionamentos ali e aí não vai ser tão produtivo.

**Leandro Zacarias:** Yeah.

  
  

### **00:14:58**

  

**Rodrigo Silva De Carvalho:** F. Faça sentido a gente amadurecer um pouco a solução técnica e depois ter essa conversa.

**Eduardo Costa:** Beleza.

**Rodrigo Silva De Carvalho:** E aproveitando vocês aqui que tem mais tempo, alguém conhece aí algum fluxo operacional chamado top immigration? E o que que é

**Leandro Zacarias:** Pap migration.

**Rodrigo Silva De Carvalho:** isso?

**Leandro Zacarias:** Boa. Isso aí é do consignado, né? Isso no início do consignado, quando a gente tinha clientes ainda no consignado privado, eh, a gente tinha um fluxo onde o cliente entrava na na jornada do consignado e a gente identificava que ele tinha um contrato ativo no privado. a gente oferecia para ele uma uma nova condição, geralmente com desconto, onde ele tinha a possibilidade de migrar aquele contrato dele pro novo formato.

**Rodrigo Silva De Carvalho:** Então ele tinha um contrato naquelas condições antigas de convênio com as empresas e aí ia jogar ele para dentro do

**Leandro Zacarias:** É no admin. Uhum. Isso.

**Rodrigo Silva De Carvalho:** consignante do econ.

**Leandro Zacarias:** Isso. A gente ativava o contrato do admin e criava um novo contrato não consignado e ficava com essa marcação de top mag.

**Rodrigo Silva De Carvalho:** Entendi. E aí isso se resume a a ver esse cara na data prév e você passa esse passarem a ser pela data prévia.

  
  

### **00:16:27**

  

**Rodrigo Silva De Carvalho:** É

**Leandro Zacarias:** Isso, isso aí geralmente envolvia uma condução melhor ou um não sei,

**Rodrigo Silva De Carvalho:** isso.

**Leandro Zacarias:** não lembro se tinha troco ou não, mas pelo nome Top deveria, acho que tinha tinha como ocupar, né, a margem dele ali com um valor maior.

**Rodrigo Silva De Carvalho:** Então, inclusive isso era condicional.

**Leandro Zacarias:** Eu

**Rodrigo Silva De Carvalho:** Para ele fazer esse topup immigration, ele tinha que tomar um crédito adicional.

**Leandro Zacarias:** não não tenho certeza, eu preciso de relembrar. Isso aí foi bem no início do do produto,

**Rodrigo Silva De Carvalho:** Entendi.

**Leandro Zacarias:** mas eu vou eu eu sondo ali com a galera se a gente se eles lembram ali

**Rodrigo Silva De Carvalho:** M.

**Leandro Zacarias:** se se tinha se tinha essa condicional do troco ou não, ou somente de uma taxa mais atrativa. É porque teveig tem vários teve vários tipos de imigração. Teve migração com desconto, onde existiu um desconto na taxa. Teve a migração que a gente tinha um sistema até apartado que era Jornada Express, que era uma migração ali mais acelerada que mas acho que todos ficaram com essa mesma marcação, todos ficaram como top migration, independente do do formato, né, que foi feita a

  
  

### **00:17:34**

  

**Rodrigo Silva De Carvalho:** Entendi.

**Leandro Zacarias:** migração.

**Rodrigo Silva De Carvalho:** Mas é algum fluxo que a operação tem acesso ou era só uma tratativa feita pela engenharia?

**Leandro Zacarias:** Era um fluxo onde o próprio usuário eh seguia. Não tinha,

**Rodrigo Silva De Carvalho:** Era outro

**Leandro Zacarias:** não era um fluxo operacional, era al auto atendimento.

**Rodrigo Silva De Carvalho:** atendimento.

**Leandro Zacarias:** O, é porque quando ele entrava no fluxo na jornada da logo no início Tá? A primeira verificação que a gente fazia era existe um contrato ativo. Se existisse a gente já forçava esse fluxo por um fluxo de imigração. A gente eu vou ver se acho que eu devo ter aqui o Figma que mostra essa jornada especificamente como funcionava a jornada de imigração, porque a a

**Rodrigo Silva De Carvalho:** Boa.

**Leandro Zacarias:** dúvida

**Rodrigo Silva De Carvalho:** Porque a gente migrou alguns contratos lá do admin para dentro do servicing para fazer aquelas

**Leandro Zacarias:** Uhum. Aham.

**Rodrigo Silva De Carvalho:** validações e a Miram trouxe uma, levantou uma lebre cabeluda aqui de que a gente tá fazendo cobrança duplicada de alguns contratos e aí surgiu o questionamento se tinha sido feito via esse fluxo.

**Leandro Zacarias:** Tá. É, inclusive esse fluxo aí quando era feito via top migration, a última a última perninha ali que era inativar o contrato lá no adminualmente, se eu não me engano, alguém deveria ir lá e inativar.

  
  

### **00:18:52**

  

**Leandro Zacarias:** Então, a chance de ter um erro operacional aí de que não inativou esse contrato não deve ser tão

**Rodrigo Silva De Carvalho:** Mas a gente chegou a discutir inclusive porque essa inativação do lado do admin,

**Leandro Zacarias:** pequeno.

**Rodrigo Silva De Carvalho:** ela é feita via evento hoje, né? a gente sinaliza que migrou e aí vocês consomem um evento e dá baixa nesse cara no de mim.

**Leandro Zacarias:** Uhum,

**Rodrigo Silva De Carvalho:** Em teoria, isso deveria ter

**Leandro Zacarias:** entendi.

**Rodrigo Silva De Carvalho:** acontecido.

**Leandro Zacarias:** É, pode ser alguma falha então no consumo do evento, né?

**Rodrigo Silva De Carvalho:** Eh, eu vou falar com a Mira e com a Elisea,

**Leandro Zacarias:** Eh, isso, isso inclusive,

**Rodrigo Silva De Carvalho:** mas como eu não tinha contexto do que era esse operacional aí,

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** topup

**Leandro Zacarias:** Tá. É, inclusive essa esse tipo de de procedimento,

**Rodrigo Silva De Carvalho:** migration,

**Leandro Zacarias:** né, onde é baseado em um evento Cafca e não tem uma um controle, né, de de retentativa ou ou offset não é,

**Rodrigo Silva De Carvalho:** um acompanhamento, alguma coisa

**Leandro Zacarias:** né, não tem um um controle do comite do offset para poder avançar ou não. Vira e mexe esse tipo de coisa acontece, né?

  
  

### **00:19:50**

  

**Leandro Zacarias:** O offset avança com operações incompletas,

**Rodrigo Silva De Carvalho:** É, é o grande problema que tinha ali,

**Leandro Zacarias:** aí fica para trás.

**Rodrigo Silva De Carvalho:** inclusive de atualização entre Servicing e o recupera.

**Leandro Zacarias:** Uhum. Boa. É, tem que entender então acho que o volume, né? E e e tentar encontrar no próprio RIDES. A gente consegue consultar se o evento foi emitido, né? Que acho que que geralmente a gente confirma que sim, né? O evento foi emitido,

**Rodrigo Silva De Carvalho:** Sim,

**Leandro Zacarias:** mas ele não foi processado.

**Rodrigo Silva De Carvalho:** não foi consumido.

**Leandro Zacarias:** É, não fic

**Rodrigo Silva De Carvalho:** É estranho seu contratos recentes, cara. São tipo os

**Leandro Zacarias:** comum.

**Rodrigo Silva De Carvalho:** contratos que começam com A16, A15, A29, são contratos de antigo, do consignado antigo.

**Leandro Zacarias:** Qual a pergunta?

**Rodrigo Silva De Carvalho:** Os contratos começam com Ah.

**Leandro Zacarias:** A com a é sim, são contatos de mim. contato. Tem, tem um contrato CS, né? CS5. CS. Teve teve teve tem o CS0, tem o CS5 e tem o o A. O que começa com A, ele nasceu no admin.

  
  

### **00:21:11**

  

**Rodrigo Silva De Carvalho:** Entendi. Bom, eu vou entender um pouco mais aqui com

**Leandro Zacarias:** O CSER foram contratos que já nasceram no admin,

**Rodrigo Silva De Carvalho:** eles.

**Leandro Zacarias:** mas que já que já eram integrados em service, que teve esse período também que nasciam no admin, mas ia para service. Aí depois tem um CS5 que aí já é consignado o trabalhador. O CSER ainda era privado.

**Rodrigo Silva De Carvalho:** Beleza. Beleza. Se você conseguir achar o Miro e compartilhar, boa. Dou uma olhada aqui, mas eu vou falar ter essa conversa com a Miram, com a Elisa e puxar o time de long ali para ver se se a gente gatilhou alguma coisa na migração. Eu não me lembro desse tema ter surgido em nenhuma das discussões ali sobre nas nossas touch points de migração do admin. Nem sabia que esse fluxo existia. Mas beleza, qualquer coisa precisar de ajuda de alguém lá, eu te dou um

**Leandro Zacarias:** Tá bom. Inclusive, esse esse fluxo de imigração existe até hoje.

**Rodrigo Silva De Carvalho:** toque.

**Leandro Zacarias:** Se se um cliente que tem um contrato privado entra no fluxo e a gente identifica ali um contrato ativo, ele vai ainda vai existir.

  
  

### **00:22:19**

  

**Leandro Zacarias:** Então deve ter coisa nova, né, acontecendo ainda. Talvez um volume muito,

**Rodrigo Silva De Carvalho:** Muita coincidência esse cara tem entrado na jornada ao mesmo tempo que a gente migrou ele para ser,

**Leandro Zacarias:** o volume é bem menor agora. Hã,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** pode será, é,

**Rodrigo Silva De Carvalho:** Mas pode ter acontecido,

**Leandro Zacarias:** existe uma possibilidade, pode ter.

**Rodrigo Silva De Carvalho:** tá bom?

**Leandro Zacarias:** Ou o cara tinha um contrato,

**Rodrigo Silva De Carvalho:** Beleza.

**Leandro Zacarias:** fez a migração e ele entrou de novo e fez outro. Não sei, pode acontecer se a gente nãoar ativar o contrato, né, ele vai sempre identificar um contrato ativo lá,

**Rodrigo Silva De Carvalho:** Sim.

**Leandro Zacarias:** tá? É, depois eu acho que eu eu tenho uma mensagem da Milan aqui com um texto enorme que eu não li ainda. Pode ser que seja sobre isso. Aí depois que eu ler eu consigo.

**Rodrigo Silva De Carvalho:** Provavelmente foi a mensagem que ela me mandou de manhã.

**Leandro Zacarias:** Tá, tá bom. É, não, eu não consegui parar para ler ainda,

**Rodrigo Silva De Carvalho:** enorme.

**Leandro Zacarias:** responder para ela lá que é quando virar filme eu assisto.

  
  

### **00:23:13**

  

**Rodrigo Silva De Carvalho:** Eu gravo um gravo um episódio aí de podcast daqui a

**Leandro Zacarias:** Não é o podcast que a gente

**Eduardo Costa:** Essa frase é boa,

**Leandro Zacarias:** ouve é qual do

**Eduardo Costa:** hein?

**Rodrigo Silva De Carvalho:** pouco.

**Eduardo Costa:** Fuil

**Leandro Zacarias:** filme? no virar filme assim,

**Eduardo Costa:** assim.

**Leandro Zacarias:** mas que é jogar no ali no no notebook RM e pedir para ele tirar um podcast, né, que você

**Rodrigo Silva De Carvalho:** Exato.

**Leandro Zacarias:** escuta.

**Rodrigo Silva De Carvalho:** É mais fácil.

**Leandro Zacarias:** É que eu não consegui realmente parar porque desde então é reunião e outras trades ali com Mazuk por conta do tema lá do cartão de benefícios. Ele tá bem em cima desse tema.

**Rodrigo Silva De Carvalho:** É, eu vi a atualização de vocês ontem no BPM,

**Leandro Zacarias:** Ага.

**Rodrigo Silva De Carvalho:** inclusive eu já fiz a minha atualização de endereço porque chegou para mim Oh.

**Leandro Zacarias:** Ага.

**Rodrigo Silva De Carvalho:** O.

**Leandro Zacarias:** notificação.

**Rodrigo Silva De Carvalho:** no WhatsApp. E aí,

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** quando que vai ser disparado os novos

**Leandro Zacarias:** Tá perfeito.

**Rodrigo Silva De Carvalho:** cartões?

**Leandro Zacarias:** A gente tava planejando de disparar a partir de segunda-feira, porque a gente tem uma informação da Mastercard que eles comentaram que o cartão só vai ter aceitação, a maior a aceitação maior depois que eles concluírem a uma um procedimento que eles estão chamando de atualização de tabelas de estabelecimentos de de POS.

  
  

### **00:24:28**

  

**Leandro Zacarias:** Enquanto não concluir essa atualização, existe o risco do da atualização ser negada ao cartão como cartão inválido, porque a maquininha ali não tá preparada ainda para aceitar o o tipo de transação, né, que a gente faz. Só que a gente não tá confiando muito nessa informação, porque a minha experiência com o cartão em em POS é é melhor. Não é 100%, mas é melhor. Tipo, geralmente ele aceito. Só que a minha experiência em PDV, tipo grandes redes, supermercados, eh McDonald's, esse tipo de coisa onde é um PDV, não funciona. E quando eu falo que eu quero passar na opção voucher, geralmente o atendente faz cara de interrogação, ele não sabe do que se trata porque não tem essa opção no PDV.

**Rodrigo Silva De Carvalho:** M.

**Leandro Zacarias:** Geralmente a opção do PDV é TEF refeição, TF alimentação, débito, né, e crédito. E aí eles geralmente eles tentam passar o TEF, não dá certo, tenta débito, não dá certo. O crédito eu nem tento porque o crédito fatalmente vai passar na no no opção pré-pago, né, que no que é o teste que já que a gente já desde o início conseguiu ter sucesso, que é a modalidade mais próxima do que a gente tem hoje, né, no nosso cartão.

  
  

### **00:25:35**

  

**Rodrigo Silva De Carvalho:** Sim. Qual é a bandeira mesmo do nosso master?

**Leandro Zacarias:** Então, mastercard,

**Rodrigo Silva De Carvalho:** Master,

**Leandro Zacarias:** é,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** é. E aí o que eu tô questionando agora para orbital é para que eles falem pra gente tecnicamente que procedimento é esse, como ele vai funcionar, se ele afeta somente POS ou se afeta PDVs também.

**Rodrigo Silva De Carvalho:** É, carga de tabela em POS é um negócio extremamente simples, cara.

**Leandro Zacarias:** É,

**Rodrigo Silva De Carvalho:** A gente fazia isso em 2016,

**Leandro Zacarias:** né?

**Rodrigo Silva De Carvalho:** quando eu trabalhava com isso aí. É,

**Leandro Zacarias:** Entendi.

**Rodrigo Silva De Carvalho:** ele faz uma requisição para uma API e baixa a tabela local no POS.

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** Simples assim. Agora, como a Mastercard tá inferindo que essa carga tem que acontecer,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** é que eu não sei como é que é feito hoje em dia.

**Leandro Zacarias:** Tá. É o inclusive eu acho que do a essa questão do POS deve ser simples, até porque o o usuário do POS no geral vai ser um usuário menos técnico, né? Porque às vezes ele tá num numa barraquinha de cachorro quente e o cara não vai saber fazer um procedimento muito complexo, né?

  
  

### **00:26:36**

  

**Rodrigo Silva De Carvalho:** É, dá para forçar manual. Existe lá atualização de tabela, mas o quem desenvolve o software embarcado pode mandar uma atualização de versão e que força essa atualização de tabela também. É um negócio relativamente

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** simples.

**Leandro Zacarias:** Tá.

**Rodrigo Silva De Carvalho:** Beleza, então vai segurar, né? e os cartões.

**Leandro Zacarias:** É tudo indica que sim. Yeah.

**Rodrigo Silva De Carvalho:** O cartão antigo só vai ser inativado quando ativar o novo. Simples

**Leandro Zacarias:** Quando isso quando quando vocês quando a gente realmente emitir o

**Rodrigo Silva De Carvalho:** assim.

**Leandro Zacarias:** cartão, você vai entrar no próprio aplicativo e ativar o cartão novo, informando ali os quatro últimos dígitos do do primeiro cartão, porque esse cartão novo, ele tem dois números,

**Rodrigo Silva De Carvalho:** Mhm.

**Leandro Zacarias:** ele vai ter o número do pré-pago e o número do ve. Inclusive, a gente tá discutindo se essa como essa jornada de ativação de desbloqueio ficou a mesma pro bloqueio. Ele pede também o quatro dígitos. E quando a pessoa perde o cartão ou é ou é roubada, como que ela vai bloquear o cartão se ela tem que lembrar os quatro últimos dígitos.

  
  

### **00:27:42**

  

**Leandro Zacarias:** Não faz sentido.

**Rodrigo Silva De Carvalho:** Sim,

**Leandro Zacarias:** Então, mas acho que a jornada de desbloqueio, OK, né? porque tá com cartão em mãos,

**Rodrigo Silva De Carvalho:** sim.

**Leandro Zacarias:** mas esse é simples, vai ser um procedimento simples. E aí um inclusive a gente postergou a um envio desses cartões por um por um erro na confecção dos kits, né, que venham as instruções. Nas instruções ele falava de você pode usa o seu cartão na opção crédito, tava errado. E aí isso atrasou o envio e acho que foi até bom, porque senão a gente teria um problema maior.

**Rodrigo Silva De Carvalho:** É, e segurar o rollout de cartão físico é um problema.

**Leandro Zacarias:** É.

**Rodrigo Silva De Carvalho:** Tem alguma discussão de de evoluir para wallet ou ainda

**Leandro Zacarias:** Eh, desse cartão,

**Rodrigo Silva De Carvalho:** não?

**Leandro Zacarias:** eu acho que não por conta do custo. Se bem que agora o cartão de crédito já tá na wallet, né, tanto da Apple quanto da do Android. Aí não sei o que que se se é muito complexo colocar também o cartão de benefícios. Não, não sei se o custo é outro, se é o mesmo

**Rodrigo Silva De Carvalho:** Depende de quem tá homologado,

  
  

### **00:29:01**

  

**Leandro Zacarias:** custo.

**Rodrigo Silva De Carvalho:** né? Quem que tá homologado como com conta nas wallets, é a fintec ou a scd?

**Leandro Zacarias:** Entendi. Eu não sei te

**Rodrigo Silva De Carvalho:** que o cartão de crédito tá na SD,

**Leandro Zacarias:** responder.

**Rodrigo Silva De Carvalho:** né? o benefício, perdão.

**Leandro Zacarias:** Eh, o benefício tá no SD por

**Rodrigo Silva De Carvalho:** Aí pode ser que tem que passar por uma nova homologação.

**Leandro Zacarias:** conta do Entendi.

**Rodrigo Silva De Carvalho:** É,

**Leandro Zacarias:** por causa das questões do do Banco Central e 100 e

**Rodrigo Silva De Carvalho:** exato.

**Leandro Zacarias:** outros reguladores aí, né? Tá, eu sei que também tem um custo relativamente alto, né, por para você ter para você ativar um cartão,

**Rodrigo Silva De Carvalho:** Hein?

**Leandro Zacarias:** né? Uhum.

**Rodrigo Silva De Carvalho:** Inclusive a homologação é cara também e tem prazo,

**Leandro Zacarias:** É.

**Rodrigo Silva De Carvalho:** né? 90 dias.

**Leandro Zacarias:** Hum. Senão você tem que pagar de novo.

**Rodrigo Silva De Carvalho:** É porque tem a homologação é junto com a bandeira. Você faz com a bandeira e com a a detentura das lojas,

  
  

### **00:29:54**

  

**Leandro Zacarias:** Entendi.

**Rodrigo Silva De Carvalho:** né,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** que é Apple ou a Google.

**Leandro Zacarias:** Ah.

**Rodrigo Silva De Carvalho:** Yeah.

**Leandro Zacarias:** Aham. Eu sei que a do a da a do Google a gente já tá ativ tá homologado, mas para concluir mesmo a gente tem que ter 50 ativações, né? De cartão. A gente não teve nenhuma até agora de de Android,

**Rodrigo Silva De Carvalho:** Nenhuma ainda.

**Leandro Zacarias:** não, só de

**Rodrigo Silva De Carvalho:** Ah, tá, entendi.

**Leandro Zacarias:** Apple.

**Rodrigo Silva De Carvalho:** Eles tinham uma premissa de colocar o intervalo mínimo de 60 dias de ativação entre uma carteira e outra.

**Leandro Zacarias:** Hum,

**Rodrigo Silva De Carvalho:** Não sei se eles trouxeram isso para vocês, mas tinha.

**Leandro Zacarias:** entendi.

**Rodrigo Silva De Carvalho:** Se você ativasse da Apple,

**Leandro Zacarias:** Humum.

**Rodrigo Silva De Carvalho:** tinha que esperar 60 dias para ativar da Google,

**Leandro Zacarias:** Você não pode fazer as duas.

**Rodrigo Silva De Carvalho:** mesmo que já estivesse homologado.

**Leandro Zacarias:** É mesmo.

**Rodrigo Silva De Carvalho:** Exato.

**Leandro Zacarias:** Mas é uma regra deles entre eles.

**Rodrigo Silva De Carvalho:** Entre eles.

**Leandro Zacarias:** Entendi.

**Rodrigo Silva De Carvalho:** Isso

**Leandro Zacarias:** É porque geralmente a pessoa que vai ativar ou é em uma carteira ou outra, né? Ele não tem os dois, né? Muito raro, né? Deve ter,

**Rodrigo Silva De Carvalho:** dificilmente.

**Leandro Zacarias:** mas é mais raro. Uhum.

**Rodrigo Silva De Carvalho:** Dificilmente.

**Leandro Zacarias:** Pô, então é isso,

**Rodrigo Silva De Carvalho:** Beleza,

**Leandro Zacarias:** gente.

**Rodrigo Silva De Carvalho:** vou dar um correr atrás desse tema aqui sobre top up migration e entender aqui que beu.

**Leandro Zacarias:** Tá bom,

**Rodrigo Silva De Carvalho:** Qualquer coisa eu dou um ping aí.

**Leandro Zacarias:** beleza. Eu vou ler lá o e-mail da aí também se tiver alguma novidade eu te falo.

**Rodrigo Silva De Carvalho:** Bele, fechou.

**Leandro Zacarias:** Valeu, gente.

**Rodrigo Silva De Carvalho:** Valeu pessoal,

**Leandro Zacarias:** Bom dia.

**Rodrigo Silva De Carvalho:** até mais. Falou.

**Eduardo Costa:** Valeu,

**Rodrigo Silva De Carvalho:** M.

**Eduardo Costa:** até

  
  

### **A transcrição foi encerrada após 00:31:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
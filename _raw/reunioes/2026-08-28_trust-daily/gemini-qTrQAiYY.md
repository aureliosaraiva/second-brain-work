# **ð Observações**  

 ago. 28, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjhUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?usp=drive_web&tab=t.8ys02dn7f2t7) 

  
  

### **Resumo**

Revisão de tarefas técnicas, análise de métricas operacionais e alinhamento estratégico sobre parcerias e melhorias de UX.  
  
**Status técnico e observabilidade**  
A equipe revisou tarefas de atomicidade e implementou melhorias na observabilidade de erros de documentos. A métrica de finalização de ingestão atingiu 93,3%, superando significativamente o desempenho do Serasa.  
  
**Responsividade e padronização**  
Foram aplicadas correções de interface em dispositivos móveis e padronizadas ações de experiência de desenvolvimento. A equipe priorizou o refinamento da contagem de erros para maior precisão nos relatórios.  
  
**Testes e alinhamento estratégico**  
Definiu-se o início de testes em produção com a Único para a próxima semana. O grupo debateu o envio de melhorias de UX para o Serasa, visando otimizar a experiência comparativa.

  
  

### **Decisões**

## **Alinhada**

  - **Refinamento da contagem de erros de usuário** A lógica de contagem de erros será refinada para não contabilizar como falha ações comportamentais do usuário, como abrir e fechar a câmera sem realizar a captura.
  - **Distinção de erros em relatórios de conversão** A estratégia de relatórios de conversão será ajustada para distinguir claramente entre erros técnicos de infraestrutura e erros causados pelo usuário.
  - **Início de testes em produção com Unico** Os testes em produção com a Unico para o fluxo de recuperação de conta (account recovery) foram agendados para início na próxima semana.
  - **Envio de melhorias de UX para Serasa** A equipe compilará os mapeamentos de melhorias de experiência (UX) para enviar formalmente à Serasa via e-mail e WhatsApp.
  - **Estruturação dos monitores de observabilidade** A arquitetura dos monitores de observabilidade será refatorada para separar passos comuns de passos específicos de cada provedor, evitando acoplamento indevido.

  
  

### **Próximas etapas**

  - \[Thiago\] Finalizar PR: Finalizar o PR de atomicidade na parte de atualização do documento no CR e analisar potenciais atrasos.
  - \[Luiz Morais\] Preparar PR: Preparar o PR para o scroll automático da tela quando o arquivo for grande e o botão de upload não estiver visível em telas pequenas.
  - \[Luiz Morais\] Finalizar PR: Finalizar o PR do monitor que captura erros em documentos app no microfrontend.
  - \[Luiz Morais\] Compartilhar Dashboard: Enviar o dashboard do DataDog para Erika para acompanhamento de métricas e erros.
  - \[Erika Miwa Takahama\] Compilar Melhorias: Compilar uma lista de melhorias de experiência de usuário com base no documento da Rafa e em outros mapeamentos feitos para enviar à Serasa.
  - \[Gustavo Akira Uekita\] Revisar Expiração: Revisar a documentação de expiração de dados da Serasa para identificar inconsistências nas métricas reportadas.

  
  

### **Detalhes**

  - **Tarefa de Atomicidade do Thiago**: Gustavo Akira Uekita iniciou a revisão das tarefas da equipe compartilhando a tela. Foi discutido o PR aberto por Thiago para implementar atomicidade na parte de atualização de documentos com os campos do CR ([00:06:03](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.xp0qwrqb8uyz)). Luiz Morais analisou o PR, recomendou testes end-to-end e um merge para a segunda-feira, embora a análise sobre mudanças de comportamento ou atrasos adicionais no fluxo ainda estivesse em andamento. Como há uma flag de proteção, o risco de subida é menor, recomendando-se cautela apenas para ligar a flag ([00:07:38](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.78fqxhr2mg83)).
  - **Melhorias de Observabilidade e Registro de Rejeição**: Luiz Morais destacou que o run e o Datadog estão com excelente observabilidade, permitindo monitorar telas, formato de PDF inválido e arquivos acima de 10 megabytes ([00:07:38](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.78fqxhr2mg83)). Luiz Morais aplicou uma melhoria para registrar o motivo de rejeição por observabilidade, separando validações de documentos incorretos (como um documento que não é CNH) de erros reais de infraestrutura ou aplicação, deixando os dados mais limpos e sem ruído ([00:09:03](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.7w6bfdgm3kfm)).
  - **Métricas, Volumetria e Comparativo com o Serasa**: O time analisou os dados do Datadog, observando que a volumetria atual ainda está baixa. Nos últimos dados da CAF, foram registradas 15 ingestões criadas e 14 concluídas, com uma média de 2 tentativas por ingestão e uma taxa de finalização de 93,3%, um índice cerca de 30% superior ao do Serasa, que fica em torno de 66% ([00:10:19](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.40eixurpjf0p)) ([00:15:51](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.4gaowa20fled)). Gustavo Akira Uekita e Luiz Morais apontaram que a experiência do usuário da CAF é superior à do Serasa, pois a CAF oferece instruções claras na captura manual para orientar sobre o que está errado, evitando tentativas sem feedback, diferentemente do Serasa que apresenta erros genéricos ([00:17:18](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.x4uu8ji0huqn)).
  - **Ajustes de Responsividade e Interface em Dispositivos Móveis**: Luiz Morais relatou a correção de um problema em que a câmera abria com imagem esticada devido a uma resolução de 9 por 16 (1080 por 1920), aplicando uma melhoria de responsividade ([00:11:59](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.m4ccd720t9lf)). Além disso, Luiz Morais enviou um PR para corrigir barras de navegação em alguns celulares que encobriam o botão de captura da câmera ([00:13:24](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.oausd54x9h75)). Também foi abordado um problema em telas pequenas onde o erro de arquivo grande ficava abaixo da dobra da tela, gerando a impressão de travamento e recarregamento desnecessário; para resolver isso, Luiz Morais preparou um PR para realizar o scroll automático até o erro ([00:14:41](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.k5b2ecrctpnz)).
  - **Monitoramento de Erros e Refinamento de Tentativas**: Luiz Morais e Gustavo Akira Uekita discutiram a necessidade de refinar a contagem de erros para que ações inofensivas, como abrir e fechar a câmera, não consumam tentativas ([00:19:33](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.5mf20lqlradm)). O grupo também debateu a separação em relatórios entre erros técnicos de infraestrutura e erros causados por tentativas de uso ou testes de fraude, buscando relatórios de conversão mais precisos que reflitam a eficiência real da esteira ([00:21:28](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.tq02995w50vg)).
  - **Atualizações das Tarefas de Gustavo Akira Uekita**: Gustavo Akira Uekita relatou a conclusão da adoção das novas actions de experiência de desenvolvimento (dev experience), padronizando os processos e salvando o resumidor de autofill necessário ([00:24:10](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.29mzqwhjomc2)). Gustavo Akira Uekita identificou a necessidade de tratar o resultado de detalhes devido a um bug em código antigo de 2022 e iniciou um spike para separar as políticas de biometria e documentoscopia, alinhando com o time de desenvolvimento (Eduardo) sobre nomes e integrações ([00:25:17](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.hcp4eetog72q)).
  - **Testes com a Único e Reunião com o Serasa**: Foi combinado com a empresa Único o início dos testes em produção na próxima semana para o fluxo de account recovery, focando em medir taxas de conclusão e aprovação, enquanto o fluxo de top auto equity ficou postergado. Adicionalmente, ocorreu a menção a uma reunião técnica agendada para a tarde com o Serasa, motivada pela redução no faturamento deles decorrente da migração de volume para a CAF e Único ([00:26:45](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.i9806p7ws8uh)).
  - **Avaliação da Experiência do Serasa e Envio de Melhorias**: Erika Miwa Takahama, Gustavo Akira Uekita e Luiz Morais conversaram sobre os canais de comunicação com o Serasa (e-mail e WhatsApp) para envio de melhorias de experiência, destacando que o volume de uso do Serasa caiu drasticamente devido à preferência pela CAF ([00:28:50](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.temg1vv0yrni)). Erika Miwa Takahama relembrou um documento com sugestões de melhorias de UX levantado anteriormente por Rafa e mencionou a intenção de verificar o que já foi enviado por Gabriel cerca de 15 dias atrás para consolidar um novo compilado ([00:30:35](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.pe1sxjmdfd1k)). Luiz Morais criticou a interface do Serasa por conter muitas telas, textos longos e poluição visual, contrapondo-a com a limpeza e objetividade das mensagens da CAF ([00:32:00](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.muc8arb9vxtz)).
  - **Monitoramento, Acoplamento de Monitores e Métricas de Expiração**: Gustavo Akira Uekita revisou comentários sobre um monitor criado por Luiz Morais, solicitando a separação de passos comuns e passos específicos da CAF e do Serasa para evitar acoplamento excessivo com provedores específicos ([00:33:47](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.ve3to8oe6qzn)). Por fim, Luiz Morais questionou métricas de tempo de expiração do Serasa ao notar discrepâncias numéricas em um mês com 81 mil criações e poucas expirações por tempo, ao que Gustavo Akira Uekita esclareceu que a maioria das expirações ocorre por tentativas e que há métricas que podem apresentar lacunas de envio ([00:36:21](https://docs.google.com/document/d/1jKiooEHjfExX_toDHLMaJJpg-vw2oWtTc2JqTrQAiYY/edit?ouid=108913238464406425154#heading=h.lscrndxsuu8o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jWpZC4kQTq2-v9aI7PdxDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 28, 2026

## **\[Trust\] Daily - Transcrição**

### **00:03:53**

  

**Erika Miwa Takahama:** Bom dia.

**Gustavo Akira Uekita:** Bom dia, Erika, tudo bem?

**Erika Miwa Takahama:** Tudo bom você?

**Gustavo Akira Uekita:** B

**Erika Miwa Takahama:** É isso. Estou

**Gustavo Akira Uekita:** seestou, mas o dinheiro não tá feio hoje, pelo menos.

**Erika Miwa Takahama:** tá uma delícia. Eu gostaria de estar lá fora vivendo do que tá aqui dentro trabalhando, mas tudo bem.

**Gustavo Akira Uekita:** Det t

**Erika Miwa Takahama:** Enquanto escorre uma lágrima

**Gustavo Akira Uekita:** ai mesmo sentiment. Nossa, queria tá lá fora tomando

**Erika Miwa Takahama:** é a praia assim,

**Gustavo Akira Uekita:** sol

**Erika Miwa Takahama:** na praia, no meio do inverno. Inverno a gente tá inverno ou primavera, eu nem sei mais.

**Gustavo Akira Uekita:** também. Não sei mais. Sei que daqui a pouquinho chega o verão também.

**Erika Miwa Takahama:** Vou mudar.

**Gustavo Akira Uekita:** aqui.

**Erika Miwa Takahama:** É quando muda a estação

**Gustavo Akira Uekita:** Ah, não que deixa fazer muita diferença não, né?

**Erika Miwa Takahama:** é já começou usando,

**Gustavo Akira Uekita:** Porque eu nem faço

**Erika Miwa Takahama:** desgraçado. Ó,

  
  

### **00:04:57**

  

**Gustavo Akira Uekita:** ideia.

**Erika Miwa Takahama:** outro 20 de março, calma, 22 de setembro vai vir a primavera. Então,

**Gustavo Akira Uekita:** Nossa.

**Erika Miwa Takahama:** a gente tá no inverno ainda.

**Gustavo Akira Uekita:** É, caraca, esse inverno tá estranho.

**Erika Miwa Takahama:** É, então tô com sol, né?

**Gustavo Akira Uekita:** P sol meio quente,

**Erika Miwa Takahama:** Ai,

**Gustavo Akira Uekita:** né? Nossa senhora.

**Erika Miwa Takahama:** ai.

**Gustavo Akira Uekita:** Nossa, hoje hoje, hoje eu tava vendo, né, falando assim, não, aá não vai roubar todos os empregos.

**Erika Miwa Takahama:** Ja.

**Gustavo Akira Uekita:** Eu tava lá, hoje eu vi uma notícia sobre o MHS, o que é um protocolo basicamente para aí a controlar coisas físicas, né,

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** boazinho.

**Erika Miwa Takahama:** revolução das máquinas.

**Gustavo Akira Uekita:** Próximo passo Skynet.

**Luiz Morais:** P

**Erika Miwa Takahama:** Bom dia.

**Gustavo Akira Uekita:** P

**Erika Miwa Takahama:** Vocês viram aquele robô que na exposição tentou bater num cara?

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** Ai gente, eu juro,

**Gustavo Akira Uekita:** vi

  
  

### **00:06:03**

  

**Erika Miwa Takahama:** não dá. Eu é isso.

**Luiz Morais:** Labu,

**Erika Miwa Takahama:** Revolução das máquinas.

**Gustavo Akira Uekita:** revolução das máquinas

**Erika Miwa Takahama:** Revolta.

**Gustavo Akira Uekita:** revolta.

**Erika Miwa Takahama:** Por isso tem que agradecer, gente, viu? Pedir, por favor, gastar tokens.

**Gustavo Akira Uekita:** Não, gente, gastar tu.

**Luiz Morais:** por favor, não deu bom dia. Tá

**Erika Miwa Takahama:** errado.

**Luiz Morais:** errado.

**Gustavo Akira Uekita:** pelo menos um olá,

**Luiz Morais:** Quem quem quem foi agressivo,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** que criticou aí tá ferrado.

**Gustavo Akira Uekita:** Será que o Gui vem? Porque o Thiago não vem, o Henrique não vem.

**Luiz Morais:** Pelo horário, começou. Quem é chega

**Erika Miwa Takahama:** É, ele não confirmou também.

**Gustavo Akira Uekita:** Então bora lá, bora compartilhar minha tela aqui. Começando da direita pra esquerda. O Thigo falou que ele tá com PR aberto para fazer a atomicidade na parte de update do documentando com o pessoal de 10 os campos do CR. Beleza? Isso é da parte do Thago Luiz.

  
  

### **00:07:38**

  

**Luiz Morais:** Esse do Thaago aí eu não encontrei um, né, na verdade, nada para apontar. Recomendei um teste end e também recomendei fazer o m da segunda-feira,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** mas eu confesso que eu ainda tô aqui olhando aqui as mudanças de comportamento que vai ter. Porque tem umas mudanças aqui. Tô entendendo aqui se tem algum. É

**Gustavo Akira Uekita:** tô analisando também,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** eu tô revendo o fluxo se tem algum tipo de delay adicional, Mas eh, por enquanto eu não encontrei nada.

**Luiz Morais:** Eu também não,

**Gustavo Akira Uekita:** Se eu encontrar eu coloco lá no

**Luiz Morais:** mas também não não tô seguro que tá que tá

**Gustavo Akira Uekita:** PR. Eh, eh, mas como tem a flag protegendo,

**Luiz Morais:** se

**Gustavo Akira Uekita:** eu tenho menos insegurança de subir. Sendo bem sincero isso. Eu tomaria cuidado só para ligar flag, mas aí é detalhe.

**Luiz Morais:** é boa. Eh, pra coluna de dona, por favor. Ontem eu acho que tá mais no topo, né? Botar os últimos. Pronto. Tem observando o run, inclusive o nosso run tá muito bom, dá para ver tudo, tudo, tudo.

  
  

### **00:09:03**

  

**Luiz Morais:** E são telas nossas, né? Você tem noção até se ele colocar o formato inválido que a gente tem esse alerta lá, formato de de PDF inválido, PDF acima de de 10 MB, tudo tem observabilidade. Eh, então, observando o run, eu vi algumas coisas já aqui. A gente precisa atacar essa primeira, essa primeira aí, esse daí, ó, registrar motivo de rejeição por observabilidade. Então tava tava tendo os runs de erro, só que não era erro, era tipo, por exemplo, ops, isso não é uma frente da CNH. Então, para deixar a observabilidade mais limpa, com menos ruído, eu eu pesquisei na documentação e vi que dava pra gente pegar os tipos de de de erro que não era assim, que era na verdade uma validação deles pra gente separar de erro de infra mesmo, erro de de aplicação. Apliquei essa melhoria aí, já mandei esse PR, já tá em dono. Teve outra também que já está em dono. Pode

**Erika Miwa Takahama:** Eh,

**Luiz Morais:** falar.

**Erika Miwa Takahama:** sobre a outra das métricas, eh, isso vai tá no data do doog,

**Luiz Morais:** Sim, dá para ver tudo. A pessoa mandou um documento que não era CNH,

  
  

### **00:10:19**

  

**Erika Miwa Takahama:** tá?

**Luiz Morais:** o documento que ele escolheu já aparece lá. É, é muito legal essas telas.

**Erika Miwa Takahama:** Nossa, tô animadíssima agora para ver essas aos.

**Luiz Morais:** Nossa, eu vou,

**Erika Miwa Takahama:** Eh,

**Luiz Morais:** você vai ver a última como vai ser legal. Vai você dá uma oportunidade de melhoria

**Erika Miwa Takahama:** nossa, sim,

**Luiz Morais:** enorme.

**Erika Miwa Takahama:** só precisamos de mais tempo de dado. S dias é muito pouco. Eh,

**Luiz Morais:** A valetria tá baixa.

**Erika Miwa Takahama:** mas aí é

**Luiz Morais:** A volumetria tá baixa.

**Gustavo Akira Uekita:** A vet tá baixíssimo.

**Erika Miwa Takahama:** f\*\*\*.

**Luiz Morais:** É, dá para ver muita coisa

**Gustavo Akira Uekita:** Mesmo assim aqueles mesmo assim eu tô sendo bem chato com monitores,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** porque até falo pelo isso eu coloquei mais comentário lá, cara.

**Luiz Morais:** Eu coloquei um monitor assim, vou deixar apitar em qualquer erro aí,

**Gustavo Akira Uekita:** Aí eu falei assim:

**Luiz Morais:** porque a volumetria tá baixa.

**Gustavo Akira Uekita:** "Não dá,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** não dá,

**Luiz Morais:** que falou:"Não,

  
  

### **00:11:05**

  

**Gustavo Akira Uekita:** pelo amor de Deus,

**Luiz Morais:** não, pelo amor de

**Gustavo Akira Uekita:** não.

**Erika Miwa Takahama:** Eh, esse daqui vai ser eh só consegue na certa,

**Luiz Morais:** Deus.

**Erika Miwa Takahama:** né? Esse certa, né?

**Gustavo Akira Uekita:** Isso só na

**Erika Miwa Takahama:** É certa com esse daqui. A a serado,

**Gustavo Akira Uekita:** certo.

**Erika Miwa Takahama:** a gente tem alguma coisa parecida com isso?

**Gustavo Akira Uekita:** Então, a serasa

**Luiz Morais:** Meio que o o é porque o run roda no autopilot, na maioria das telas, a gente não tem controle. Aí, eh, tipo, é um oceano, um tiro no escuro. Aí o o run pode pegar ou não, a depender do entre o run e o serasa, como ele entende o serasa sozinho. Nesse caso da C, nós sabemos, por exemplo, que lá quando ele sobe o upload na volta, ele pode ter problemas. Então, né, a gente coloca uma escuta, digamos ali naquele ponto.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** Então, além de a gente ter isso,

**Gustavo Akira Uekita:** a gente tem controle.

**Luiz Morais:** a gente tem outro controle e ao colocar isso, a gente consegue V, né?

  
  

### **00:11:59**

  

**Luiz Morais:** Ele não grava todas, mas ele grava a actions, que são tipo a a tela da pessoa inteira o que ele tá fazendo. E quando dá erro, até agora, todos os erros ele tem gravado a o o vídeo da tela. Então, é muito bom.

**Erika Miwa Takahama:** M.

**Luiz Morais:** Eu vou até falar um último aqui depois só para misturar os assuntos para para entender como está poderoso. Essa segunda aí eu verifiquei pelo run também. que na tela lá a pessoa abria quando a câmera era aí eu abri aí vi que tava esticado. Depois eu fui lá abrir em document, vi que a resolução era 9 por 16, que é 1080 por 1920. A tela ficou HD. Nesses casos tava bem esticado, a pessoa tinha que dar um scroll bem grande. Aí eu apliquei uma melhoria melhoria para ter essa responsabilidade aí. É porque você pode ter problemas em algumas tipo de celulares. Já meiei também essa daí. Essa daí eu tô deixando essa tesque aí, mas o meg que eu fiz ontem dela foi de aquele painel para acompanhar incluir uma tabela para entender melhor o caso. Será os outros a diferença entre criadas, iniciadas, finalizadas, o percentual de finalização das que são criadas.

  
  

### **00:13:24**

  

**Luiz Morais:** Eh, então mandei mais um P sobre essa daí também. Eu deixei ela nessa coluna porque eu tô mandando várias coisas aí para não ficar criando muitas tescas. Eh, essa de resolver resolver tela branca tá em bloqueio, deixei para para ver depois para poder focar na cá. Nessa de validação em produção, eu mandei mais um. Deix eu ver aqui que eu mandei bastante ontem, mas importante compartilhar celulares aqui, ó. navegação. Ah, boa. Eu acho que eu não fico a criar a tesca aí, mas eu tenho um PR aberto também que eu vi no run alguns no run foi no teste alguns celulares são aqueles que t o uma barra embaixo com uma barra de navegação. Tem celulares que t que que reduz a safe area.

**Gustavo Akira Uekita:** Tipo safari.

**Luiz Morais:** É, ele, essa barrinha ficava por cima do botão de apertar para tirar a câmera. Aí, o botão aparecia pouco. Aí mandei um PR para isso também. Se ainda está em cor de rev. Não tô achando. Acho que eu mandei foi dentro do dessa tesca aí de teste em produção. Depois achei outra oportunidade também que foi o seguinte.

  
  

### **00:14:41**

  

**Luiz Morais:** Vendo um run de erro, eu vi que o erro era porque o arquivo tava grande. Só que o que aconteceu? A tela da pessoa era pequena, só dava para ver o botão lá de upload. Quando ele subiu, o erro ficou abaixo, então ele não percebeu.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Acho ele entendeu que a tela tinha travado. Foi o que ele fez? Deu, recarregou a tela, queimou uma tentativa, tentou de novo. Na segunda vez ele teve a curiosidade de dar scroll e aí que ele viu o erro. Só que se não ter essa curiosidade, ele vai ficar retentando, retentando, retentando por não entender que foi um erro achando que travou. Então eu já tô nessa nesse daqui, eu tô tratando ele ainda, né? preparar o PR que quando a tela ela for pequena e acontecer isso, ele dá o scroll automático para que aí o ex do EVA apareça e ele entenda o que aconteceu para ele corrigir. Tô mandando essa outra aí também que já é uma oportunidade devido esse run maravilhoso aí e devido a gente poder observar muita coisa, né? Eu tô mandando mais essa daí. Além disso, tem um monitor que eu criei PR lá, tá em revisão.

  
  

### **00:15:51**

  

**Luiz Morais:** Aqui ele até fez o comentário que ele falou para ele vai pegar qualquer erro em documentos app no microfrontendo. Qualquer erro que der lá ele vai aptar a partir de X. Foram cinco PR. Eu falei que ia focar no benefit deform lá, mas não consegui focar fazer esses PRs aí. Então é isso, vou terminar esse TR, até a próxima dele já para finalizar por estar a conversa falando, já estendo muito, vou finalizar esse Dr. aí, vou continuar observando pra gente não perder leitades. Mas só antes de liberar a palavra, eh, de ontem, no último dia aqui no DataD, ele já teve 15 ingestões criadas, 14 já concluíram. Eu só tenho um que o pessoal tá tentando aí. A média de tentativas é duas tentativas por cada por cada eh ingestão, mas é porque tem alguns que t mais, a maioria passa de primeira e o percentual de finalização em relação às que foram criadas tá melhor do que todos os de todos os SDC. Então, 93.3 pessoas que iniciam, elas terminam a captura. Eu sei que a noção Serasa é 30% abaixo, 66. Então tá muito bom. Eu acho que é devido a IX que lá tá mais fluida, tá?

  
  

### **00:17:18**

  

**Luiz Morais:** A tá explicando direitinho o que ele fazer, como fazer, né? A ax tá bem melhor e também a gente podendo observar melhor, a gente já vai tratando algumas coisas para pra gente reclinando cada vez mais. Ou seja, o CAF já tá 30% mais finalização do que o Cadá.

**Gustavo Akira Uekita:** É, lembrando que é um fluxo pequeno, obviamente.

**Luiz Morais:** Lembrando que é um fluxo pequeno, a gente

**Gustavo Akira Uekita:** Temos temos a questão de volume também.

**Luiz Morais:** precisa

**Gustavo Akira Uekita:** na hora que a gente colocar em benefícios, eu acho que vai ser bem interessante. H, em relação à parte da própria CAF,

**Luiz Morais:** Ne.

**Gustavo Akira Uekita:** ser melhor que o Serado, eh, muitas das vezes quando a gente tá fazendo as telas assim, realmente a nossa experiência do próprio Yeah. CF é muito melhor que o Serasa porque a do Cerasa tem vários pontos de não ter muito feedback, principalmente quando você vai pra captura manual. Captura manual não será Z um erro genérico e que o cliente normalmente fica perdido. Na própria CAF, a captura manual tem a parte de instruções, ou seja, você tenta tirar a foto, ela te fala o que exatamente tá errado. Então isso já melhora bastante pro cliente.

  
  

### **00:18:25**

  

**Gustavo Akira Uekita:** Por exemplo, eu vi um run ontem que o cliente tentou umas duas vezes errado, depois com as instruções ele conseguiu consertar para tirar a foto. Então realmente melhora essa parte de funcionamento. Se fosse no serado ele ficaria perdido como a gente inúmeros clientes já ficaram eh já vi cliente com 15 erros de tentativa de voto porque o Serasa não deu instruções direito.

**Luiz Morais:** É, eu acho que o SDK do Casa captura o carro captura melhor, o Cerasa fica procurando a pessoa com aquela Aquela bolinha chata, horrível.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Quando do carro você passou ali com

**Gustavo Akira Uekita:** E mesmo com a bolinha, quando vai para manual,

**Luiz Morais:** pouquinho

**Gustavo Akira Uekita:** é o clique é fácil, você ele te explica o que que tá errado, você consegue tirar rapidinho. E bem melhor que a experiência, meu amigo. Graças a Deus. Veio caf.

**Luiz Morais:** graças a Deus, ainda temos muita oportunidade de melhor esses erros que acontece que muitas coisas não são erros. Ver, tá?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** E, por exemplo, ele ele por curiosidade vai lá, abre a câmera e fecha.

  
  

### **00:19:33**

  

**Luiz Morais:** Aí pela nossa arquitetura é um erro, perde tentativa,

**Gustavo Akira Uekita:** Mas não é um erro.

**Luiz Morais:** mas a gente pode refinar isso daí. No seras a gente não

**Gustavo Akira Uekita:** A gente pode faz, é, no caso a gente não pode, mas aqui a gente pode, a gente pode falar,

**Luiz Morais:** pode

**Gustavo Akira Uekita:** fazer com que ele só vá pra tela de início de novo e não computabilize, porque é a mesma coisa da biometria. Biometria a gente não considera algumas coisas porque senão é o cliente vai queimar captura que nem que nem queima água assim, não dá.

**Luiz Morais:** tiver mais volume, a gente vai entender o percentual real, mas eu sinto que ainda vai ser melhor do que isso. Por quê? Porque aqui com a volumetria pequena em 10 um erro de 10 é 10%, né? Uma volumetria grande,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** eu sinto que isso vai reduzir bastante.

**Gustavo Akira Uekita:** para mim vai ter a mesma o mesmo efeito da Único.

**Luiz Morais:** Melhor ainda.

**Gustavo Akira Uekita:** Vai ser 0.05% de erro.

**Luiz Morais:** É, tô feliz. Bem isso,

**Gustavo Akira Uekita:** Vai ser,

**Luiz Morais:** cara.

  
  

### **00:20:27**

  

**Luiz Morais:** Acho que vai ficar por aí mesmo. Tô bem animado.

**Gustavo Akira Uekita:** vai ser que nem aquele, vai ficar só aquelas, aqueles casos que,

**Luiz Morais:** Quant

**Gustavo Akira Uekita:** que nem o Gabriel falou que é tipo o próprio SDK não permite porque não ia fazer, não ia dar

**Luiz Morais:** é você que já estamos falando muito hoje,

**Gustavo Akira Uekita:** conta.

**Luiz Morais:** mas isso aí juntando com a orquestração, com a melhoria que a gente pode fazer na orquestração. Por exemplo, hoje se dá um erro, a pessoa perde uma tentativa e aí ela tem que só na próxima que ela vai pro outro, né?

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Na verdade, o é a próxima captura da pessoa, né? Ou sua ou a próxima ou ela perde a a ingestão

**Gustavo Akira Uekita:** Essa depende muito.

**Luiz Morais:** inteira.

**Gustavo Akira Uekita:** Ela perde a biometra inteiras, dependendo de como

**Luiz Morais:** É isso daí a gente já pode melhorar para que,

**Gustavo Akira Uekita:** for.

**Luiz Morais:** tipo assim, no próprio reporte da ocorrência lá já mude o provid para que na próxima captura ela já corrija isso. Então a gente vai ter menos perdas ainda. Estamos

**Gustavo Akira Uekita:** A gente só tem que saber o tipo de erro a partir do provider, tá?

  
  

### **00:21:28**

  

**Gustavo Akira Uekita:** Porque dependendo do reporte de ocorrência do erro em si,

**Luiz Morais:** combinando.

**Gustavo Akira Uekita:** a gente estaria penalizando um provider que não necessariamente está não está saudável, mas sim que o cliente, por exemplo, podia ter tirado a foto no escuro.

**Luiz Morais:** É, isso, é um tradeof,

**Gustavo Akira Uekita:** Isso isso acontece

**Luiz Morais:** mas tem melhoria pra gente ficar lá em 99% de

**Gustavo Akira Uekita:** mesmo.

**Luiz Morais:** de aproveitamento, né?

**Gustavo Akira Uekita:** 99% é mentira por causa que, vamos ser sinceros, vai ter erro do próprio cliente,

**Luiz Morais:** Quem sabe é mais no sentido de

**Gustavo Akira Uekita:** não tem como a gente resolver isso. Mas os 95, 94,

**Luiz Morais:** erro,

**Gustavo Akira Uekita:** tá bom?

**Luiz Morais:** erro de infra mesmo, erro técnico, né?

**Gustavo Akira Uekita:** E não, erro técnico a gente consegue diminuir até uns 99,

**Luiz Morais:** Eu acho que a gente poderia a gente poderia também melhorar essa esses relatórios

**Gustavo Akira Uekita:** mas

**Luiz Morais:** para erro do cliente não considerar erro.

**Gustavo Akira Uekita:** é

**Luiz Morais:** Por exemplo, o cliente manda um arquivo,

**Gustavo Akira Uekita:** não

**Luiz Morais:** eh, manda um um arquivo, manda um documento

  
  

### **00:22:25**

  

**Gustavo Akira Uekita:** é e eh não dá por causa que é muita boa fé.

**Luiz Morais:** diferente.

**Gustavo Akira Uekita:** Penso assim, eh, a gente tem a questão do cliente realmente ter algum tipo de dificuldade, etc., mas a gente também tem a questão do fraudador tentar fazer testes do nosso sistema. A gente não pode ser tão permissível a ponto de qualquer erro do cliente a gente não

**Luiz Morais:** É verdade. É, ele não falou a gente desconsiderar,

**Gustavo Akira Uekita:** considerar,

**Luiz Morais:** eu falo tipo assim, a gente no relatório a gente distinguir,

**Gustavo Akira Uekita:** tá?

**Luiz Morais:** né,

**Gustavo Akira Uekita:** Sim. Não, beleza. Distinguir,

**Luiz Morais:** para que relatório de eficiência,

**Gustavo Akira Uekita:** beleza. Desconsiderar não dá.

**Luiz Morais:** conversão, etc. Aí a gente tenha claramente,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** olha, exceto esses aqui que é normal, aceitável, não tem como tratar, né? Os erros reais de técnico são esses.

**Gustavo Akira Uekita:** não,

**Luiz Morais:** Mas a gente vai chegar aí, já tá chegando ao estado da arte já

**Gustavo Akira Uekita:** eu gostaria para eh eu gosto de ter um relatório de conversão para

  
  

### **00:23:15**

  

**Luiz Morais:** praticamente.

**Gustavo Akira Uekita:** eu saber também a questão da esteira, né? querendo ou não, a gente no final das contas é o maior ponto nosso é a conversão, independente do que for os erros técnicos, né,

**Luiz Morais:** Eita\!

**Gustavo Akira Uekita:** que os erros técnicos vão existir.

**Luiz Morais:** Permita puxar. Desculpa, quer me permita puxar a tela aí rapidinho. Tá mostrando mais nada. Ai, tu falar do teu, né? Ô, foi mal, né? Porque bateu um negócio tão animador aqui, ó. 100% de finalização, ó. Tá caço congelou para vocês.

**Erika Miwa Takahama:** Não tô vendo.

**Luiz Morais:** Aqui congelou.

**Erika Miwa Takahama:** Caramba.

**Luiz Morais:** A Kira tá parada,

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** ó.

**Erika Miwa Takahama:** é verdade.

**Luiz Morais:** sem 100% de de finalização no último dia.

**Erika Miwa Takahama:** Caramba,

**Luiz Morais:** É a Akira que tá com enrelado ou é o

**Erika Miwa Takahama:** não,

**Luiz Morais:** meu?

**Erika Miwa Takahama:** eu tô vendo. Você normal. Acho que ele que travou mesmo.

  
  

### **00:24:10**

  

**Erika Miwa Takahama:** Ele ficou muito em choque por

**Luiz Morais:** É,

**Erika Miwa Takahama:** isso.

**Luiz Morais:** rapaz, que coisa legal, ó. 100% aqui das ingestões criadas são

**Erika Miwa Takahama:** Caramba. Nossa, vai ser muito bom.

**Luiz Morais:** finalizadas. A Akira voltou agora. Aqui não apareceu comercial de internet lenta. Olha aqui,

**Gustavo Akira Uekita:** Cara,

**Luiz Morais:** ó. Desculpa aí,

**Gustavo Akira Uekita:** é que quando ele começ a minha internet quando o Elu começou a streamar ela

**Luiz Morais:** ó.

**Gustavo Akira Uekita:** fez assim, ó.

**Erika Miwa Takahama:** Muita informação. Não.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Ó,

**Gustavo Akira Uekita:** não,

**Luiz Morais:** rapidinho.

**Gustavo Akira Uekita:** a minha internet não gosta de dois

**Luiz Morais:** Olha,

**Gustavo Akira Uekita:** streamers.

**Luiz Morais:** 100% das ingestões criadas finalizadas no último dia da CAF. Que coisa legal. Vou printar isso aqui. Beleza. Desculpa aí tirar a tela.

**Gustavo Akira Uekita:** Boa. Eh, a questão das minhas tarefas, basicamente eu terminei o terminei de já usar action, né, novas actions de dev experience, então a gente já tá no novo padrão, a gente não a gente vai pegar todas as atualizações que tiverem, melhorias, etc.

  
  

### **00:25:17**

  

**Gustavo Akira Uekita:** sem necessariamente a gente tá fora do padrão que nem antes e a gente fazendo manutenção numa action que não serviria mais. E também já estou salvando resumidor lá de autofim preciso. Eh, eu descobri, na verdade, que a gente precisa fazer essa parte do resulto de detils por causa de um pug, porque o código é antigo, ele tá desde 2022 assim. Nem o pessoal de Altofim sabe porque tá assim. Então eu tô analisando isso. Minha internet de Alô, alô. Tá ouvindo? É que vocês travaram para mim. Beleza. Hoje o hoje a apresentaçã hoje o Google Meeting tá me ajudando. Eh, em relação a o estou fazendo o spike das políticas, né, tanto da política de biometria quanto da política de documentoscopia para fazer a separação. Eh, essas políticas já estão separadas, só tô conversando com o time de 10 em relação a alguns pontos, como por exemplo, nome da política. o qual ID, exatamente, como fazer essas integrações e também que a questão da do nome da da análise, mas aí é outros outros problemas.

  
  

### **00:26:45**

  

**Gustavo Akira Uekita:** Provavelmente a gente vai fazer uns três iners, quatro iners de lá dentro de 10.

**Luiz Morais:** Manda o PR pergunta depois.

**Gustavo Akira Uekita:** me Mas eu já tô conversando com o Eduardo. Agora não dá mais. Tá certo que eu posso, mas assim, melhor não.

**Luiz Morais:** Funciona bem demais isso aí, cara.

**Gustavo Akira Uekita:** Mais algum ponto, pessoal?

**Luiz Morais:** Dois não.

**Gustavo Akira Uekita:** Boa. Ã,

**Luiz Morais:** Ceta aqui.

**Gustavo Akira Uekita:** semana que ficou combinado com a único de a gente começar semana que vem os testes em produção da parte da UNICUEP. Aí eu vou começar a medir as pode de conclusão, aprovação, rejeição, etc. Eh, só do fluxo de account recovery, tá bom? O fluxo de top auto equity vai ficar para depois quando o time de motores fizer as mudanças necessárias. E é som o pessoal de pessoal da Único, tá? vai tá de férias, a gente vai estar com customers diferentes semana que vem, tá? Não é a tecla, é a esqueci o nome dela, ela mandou o ar lá para a gente perguntar caso seja necessário.

  
  

### **00:28:07**

  

**Luiz Morais:** Aquela reunião que será já aconteceu? É

**Gustavo Akira Uekita:** Não vai acontecer hoje à tarde,

**Luiz Morais:** ho

**Gustavo Akira Uekita:** mas até agora eu não recebi reunir, não recebi nenhum

**Erika Miwa Takahama:** reunião do quê?

**Gustavo Akira Uekita:** invite.

**Luiz Morais:** fatura de xeragem chegando menor lá. Tem mais de preocupação já

**Erika Miwa Takahama:** Eles que pediram para agendar.

**Gustavo Akira Uekita:** Aham.

**Erika Miwa Takahama:** Ixe.

**Gustavo Akira Uekita:** reunião técnica.

**Luiz Morais:** para oferecer melhoria já, né?

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** É outra vantagem na contingência,

**Erika Miwa Takahama:** agora que tá tirando o dinheiro do bolso deles,

**Gustavo Akira Uekita:** Eh,

**Erika Miwa Takahama:** eles querem ver melhoria, né? Massa.

**Luiz Morais:** a a faturinha chegando menor

**Gustavo Akira Uekita:** agora estão

**Erika Miwa Takahama:** É. Eh,

**Luiz Morais:** lá.

**Gustavo Akira Uekita:** interessados.

**Erika Miwa Takahama:** até deixa eu aproveitar esse esse tópico. Eh, se a gente quiser mandar melhorias de experiência para eles, para Serasa, como que a gente faria?

**Luiz Morais:** Agora é a hora.

**Gustavo Akira Uekita:** Ã,

  
  

### **00:28:50**

  

**Erika Miwa Takahama:** Ah.

**Gustavo Akira Uekita:** temos, a gente tem dois canais.

**Luiz Morais:** Браво.

**Gustavo Akira Uekita:** A gente tem o e-mail que a gente pode mandar e eles fazem a parte de suporte, a parte de análise de melhorias, tanto que já teve melhoria para caramba que eles se ajeitaram, mas tudo bem. E também a gente tem o WhatsApp.

**Erika Miwa Takahama:** Agora não pode. Tá, tá faltando dinheiro lá deles. A gente não tá dando dinheiro mais.

**Gustavo Akira Uekita:** a gente diminuiu bastante flux porque assim a único tá quase 100% no nossas teas de biometria

**Erika Miwa Takahama:** É, eu tava vendo o volume assim da dos dois,

**Gustavo Akira Uekita:** e

**Erika Miwa Takahama:** assim, a Serasa tá pouquíssima assim.

**Gustavo Akira Uekita:** é quando tem ainda eh a da parte da da parte da de documentoscopia daqui a pouquinho vai diminuir também porque a gente vai colocar a caixa. Então,

**Erika Miwa Takahama:** Quem mandou ser ruim?

**Gustavo Akira Uekita:** ai,

**Erika Miwa Takahama:** Eles

**Gustavo Akira Uekita:** eu tô falando isso há tanto tempo para já tô assim, gente, assim, não querendo falar mal da experiência de vocês,

**Erika Miwa Takahama:** tá falando mal,

  
  

### **00:29:48**

  

**Gustavo Akira Uekita:** mas assim,

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** eu não tô conseguindo, eu não tô conseguindo fazer a captura. Eu falo isso desde o, falo isso desde o começo que a gente começou a testar esse SDK. M.

**Erika Miwa Takahama:** Ne. Tô com

**Gustavo Akira Uekita:** Muito ruim.

**Luiz Morais:** quendo falar mal, mas não tá prestando.

**Erika Miwa Takahama:** aí.

**Gustavo Akira Uekita:** Não tá pressando não. Não tô falando do seu trabalho, não. Não tô querendo falar nada, mas eu não consegui fazer a captura automática.

**Luiz Morais:** No.

**Erika Miwa Takahama:** Eh, então é por e-mail.

**Gustavo Akira Uekita:** Ã,

**Erika Miwa Takahama:** Se falou que tinha outro canal,

**Gustavo Akira Uekita:** é e-mail e WhatsApp.

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** A gente normalmente manda no e-mail primeiro e cobra pelo

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** WhatsApp.

**Erika Miwa Takahama:** Eh, porque lembra que a Rafa tinha levantado um documento com várias melhorias da experiência?

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** Eu me devendo de listar quais eram da Serasa pra gente tentar mandar para eles para tentar resolver algumas coisas.

  
  

### **00:30:35**

  

**Erika Miwa Takahama:** Eh, eh,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** e aí eu vou tentar fazer isso, incluir outras coisas que eu tinha mapeado também antes de melhorias, quando eu entrei aqui na equipe, eh, e eu nunca mandei para Serasa. Acho que é bom a gente já fazer um

**Gustavo Akira Uekita:** Ah, sim.

**Erika Miwa Takahama:** compilado.

**Gustavo Akira Uekita:** A gente a gente mandou, né, junto com o time de components, um compilado também.

**Erika Miwa Takahama:** Ah, boa. Faz

**Gustavo Akira Uekita:** Oh,

**Erika Miwa Takahama:** tempo.

**Gustavo Akira Uekita:** uma boa pergunta, Luiz. Você lembra que eu deixa eu verificar

**Luiz Morais:** Gabriel mandou ultimamente,

**Gustavo Akira Uekita:** aqui.

**Luiz Morais:** acho que faz uns 15 dias. Gabriel mandou o de ano

**Gustavo Akira Uekita:** Eh,

**Erika Miwa Takahama:** Será que Put,

**Gustavo Akira Uekita:** é,

**Luiz Morais:** mesmo.

**Gustavo Akira Uekita:** é uns 15 dias.

**Erika Miwa Takahama:** talvez tenha coisa então já que foi mandada para eles.

**Luiz Morais:** É bom olhar o que foi.

**Gustavo Akira Uekita:** É, faz uns 15 dias mesmo.

**Erika Miwa Takahama:** Eh,

  
  

### **00:31:15**

  

**Luiz Morais:** Agora eu acho que era mais usabilidade por problemas que dava.

**Erika Miwa Takahama:** ah,

**Gustavo Akira Uekita:** É documentoscopia.

**Luiz Morais:** Não foi nada de melhoria de melhoria

**Erika Miwa Takahama:** tá.

**Gustavo Akira Uekita:** É,

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** era mais coisa.

**Erika Miwa Takahama:** eu acho que o Ronaldo comentou.

**Luiz Morais:** de

**Erika Miwa Takahama:** Vocês têm a lista do que foi mandado para eles? Eu não sei se o Ronaldo compartilhou

**Gustavo Akira Uekita:** Temos,

**Luiz Morais:** e-mail.

**Erika Miwa Takahama:** comigo.

**Gustavo Akira Uekita:** a gente tem, a gente manda para

**Erika Miwa Takahama:** Boa. Porque aí eu já vejo,

**Gustavo Akira Uekita:** você.

**Erika Miwa Takahama:** talvez tem coisa que já foi até mandado e eles só não

**Luiz Morais:** Agora é um feedback do que eu

**Erika Miwa Takahama:** fizeram.

**Luiz Morais:** percebi a capela deles e tudo eles fazem naquela tela, cara. Se dá, por exemplo, eh, por exemplo, o documento tá errado, por exemplo, se não é uma CNH, na mesma tela lá eles colocam a foto e aí já toda a mensagem no mesmo feedback. O serasa vai para um monte de tela diferente e é um monte de texto para ler.

  
  

### **00:32:00**

  

**Luiz Morais:** Tem um parágrafo às vezes com três ou quatro linhas para ler. As pessoas não leem mais. E a carpa é muito objetiva. A mensagem dela é bem curtinha e ela não muda muito em muitas telas. Elas basicamente é a mesma tela lá. Lá OK, tudo OK, carregando. Ah, concluído. Ops, isso não é uma CNH. Muito curtinha as mensagens dela, não fica mudando muito a tela. A própria tela dela já é bem mais limpa, bem mais clean, eh, e o Cerasa tem muitos elementos visuais, muita mensagem, muito texto. Então, acho que tem oportunidade de melhoria de XX, não sei se vocês vão querer porque pode ter muita mudança, né? Mas se eles se enxugarem mais, até mesmo menos telas, é menos código para quebrar,

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** Obrigado.

**Gustavo Akira Uekita:** vão ter que fazer porque pelo amor de Deus às vezes é muita é muito texto sendo bem sincero

**Luiz Morais:** coisa para quebrar.

**Gustavo Akira Uekita:** de serasa além de ter uma poluição visual muito grande e tirar tirar o foco do cliente.

**Luiz Morais:** e bem mais pesado.

**Gustavo Akira Uekita:** Gente,

**Luiz Morais:** O bandle é menor do

  
  

### **00:33:00**

  

**Erika Miwa Takahama:** É, eh, mas vou sair, pessoal. Eu preciso ir para outra.

**Luiz Morais:** do

**Erika Miwa Takahama:** Mas eh senhor pedir, Luí, se você conseguir me mandar o dash que você mostrou ali,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** eh, por favor, que eu tô tentando fazer uma skill aqui para ficar acompanhando também esses runs do data doog, para ver se a gente consegue ficar mapeando eh problemas na nossa experiência.

**Luiz Morais:** Eu vou te mandar no privado.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** Eu tava printando aquele de 100%, aí na hora caiu uma nova captura.

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** pendente a caiu do 100% não pode.

**Gustavo Akira Uekita:** O 100% foi

**Erika Miwa Takahama:** triste.

**Gustavo Akira Uekita:** embora,

**Luiz Morais:** Aí vou esperar aqui fechar essa captura porque mandar bonito aqui%.

**Gustavo Akira Uekita:** cara.

**Luiz Morais:** Não é possível.

**Gustavo Akira Uekita:** Espera fechar. Fecha dois dias 100% e mostra os dois dias.

**Erika Miwa Takahama:** É isso.

**Gustavo Akira Uekita:** Vai ser lindo.

**Erika Miwa Takahama:** Boa. Valeu, pessoal.

**Luiz Morais:** Valeu, valeu.

**Gustavo Akira Uekita:** Valeu, Luiz.

  
  

### **00:33:47**

  

**Gustavo Akira Uekita:** Eh, a parte do monitor lá, eu só escrevi mais dois comentários, que é em relação a uma tag que a gente sempre coloca, que é a tag de squat e o texto em relação ao próprio monitor, porque tava muito atrelada a CAF em si. Aí eu pedi para dividir os dois, né? Tipo, coloca os passos comuns e passos serasa passos COF,

**Luiz Morais:** Boa boa.

**Gustavo Akira Uekita:** porque senão vai ficar muito confuso o monitor e também o monitor não pode ser tão tão atrelado a um provider específico se ele não for de um provider. Se ele fosse só da CAF, beleza, não tem problema.

**Luiz Morais:** documento certo.

**Gustavo Akira Uekita:** Se for, se for geral, é melhor de ficar dividindo para não ter esse tipo de eh acoplamento com provedor. Beleza? Mas no geral um um ótimo monitor no geral. É uma coisa ou outra de refino, mas eh os monitores que a gente teve viveram de refino até hoje para chegar no Ocur que a gente tá agora é

**Luiz Morais:** que não tinha que Tinha documento Z,

**Gustavo Akira Uekita:** lindo.

**Luiz Morais:** não tinha esse do novo, né? Depois até biomiria por enquanto, como tá muito pouco erro, que dá pra gente ter um geral assim,

  
  

### **00:35:05**

  

**Gustavo Akira Uekita:** Não vai pegar.

**Luiz Morais:** né? Se a gente pegar erro específico de bai,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** a gente vai ter, nunca vai aptar.

**Gustavo Akira Uekita:** é que o fluxo é pequeno. Quando a gente tiver um fluxo maior, a gente coloca

**Luiz Morais:** É, basicamente não vai ser um monitor de incidente,

**Gustavo Akira Uekita:** específico.

**Luiz Morais:** mas um monitor para alertar ali, mas trazer em sites mesmo, por exemplo, os cruzeiros maiores oportunidades mais é nessa área, porque ele é muito estável, né?

**Gustavo Akira Uekita:** Ah, não. Sendo bem sincero, nenhum dos nenhum dos monitores que tá sendo criado agora é monitor de incendente mesmo. é um monitor mais de acompanhamento, é o, né? Se for pensar,

**Luiz Morais:** É na cap,

**Gustavo Akira Uekita:** ã,

**Luiz Morais:** ó. Zero capturas perdidas por tentativas. Até a Serasa também só teve de duas de de 2000. Tá, tá muito bom esse aqui.

**Gustavo Akira Uekita:** sim. O problema da Ser que ela teve muito problema em relação Ah, eh, instruções, a captura aqui, a análise, tem questões. E quando for migrar e depois tem que ver a questão de migrar a parte de documentos.

  
  

### **00:36:21**

  

**Gustavo Akira Uekita:** Quando você tiver migrando benefícios, cara, verifica se o documentoscopia manager vai, a documentoscopia digital tá se comportando de maneira OK com a CAFTA, que isso em si é um grandissíssimo e é uma parte grande que a gente testou com a manager, a não deveria ter nenhum problema, tá?

**Luiz Morais:** Uhum. E vem cá. O tempo de inspiração do Serasa tá quanto?

**Gustavo Akira Uekita:** Ó,

**Luiz Morais:** Quanto quantos meses aqui? Porque num mês só teve 18.

**Gustavo Akira Uekita:** putz, depende, cara, depende muito.

**Luiz Morais:** Um mês de inspiração.

**Gustavo Akira Uekita:** Mas inspiração e expiração por tempo é muito raro também, tá? Só para eh contextualizar. Maioria das nossas inspirações são por tentativas. E aspirações por tempo é muito raro, porque primeiro as inspirações por tempo normalmente elas têm o mesmo todas as ingestões, biometrias t o tempo da proposta, então varia de um sistema para outro, mas por exemplo, benefícios é uma semana, home, home, home utiliza documentoscopia de auto é um dia.

**Luiz Morais:** Agora eu eu não tô entendendo. É o seguinte, ó. Serasa, último mês, 81.000 criadas, 54.000 completas, 30.000 não completaram, mas só teve 18 inspirações.

  
  

### **00:37:55**

  

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Então, tem 30.000, aproximadamente 30.000, que tem um mês, segundo esse número, essa métrica aqui, tiver errado, e que não inspiraram 30.000 a mais de um mês sem inspirar. Será que tá eh certo mesmo? Será que eles mandam período de um mês

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** inspiração?

**Gustavo Akira Uekita:** o que que acontece? Ah, eu lembrei de um ponto. Isso era um, Esse era um ponto. Eh, expirings, às vezes não tava mandando o a métrica em si.

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** Mas assim,

**Luiz Morais:** Ah, entendi.

**Gustavo Akira Uekita:** mas é fácil de analisar

**Luiz Morais:** Tava computando, né? É, precisa ver que tem algum erro

**Gustavo Akira Uekita:** também.

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** É muito detalhe, mas eu acho que tem até uma tarefa para isso. Mais algum ponto, Luiz?

**Luiz Morais:** Não, só isso. Valeu, bom final de semana aíar mais.

**Gustavo Akira Uekita:** Valeu, Luiz. Se a gente não se vê um bom final de semana, bom trabalho.

**Luiz Morais:** Valeu.

**Gustavo Akira Uekita:** Ciao.

**Luiz Morais:** V.

**Gustavo Akira Uekita:** Ciao.

**Luiz Morais:** Ja.

  
  

### **A transcrição foi encerrada após 00:39:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
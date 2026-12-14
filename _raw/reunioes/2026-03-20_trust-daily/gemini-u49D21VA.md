# ð Observações  

 20 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjBUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.jvl43k6mkxnh) 

  

### Resumo

A equipe demonstrou alta produtividade com a finalização de tarefas complexas, incluindo refatoração de código e implementação de *polling* para a CAF, com foco em testes em *staging* e resoluções de inconsistências de mapeamento para otimizar o fluxo de biometria.  
  
**Produtividade e Atualizações Técnicas**  
A equipe concluiu tarefas desafiadoras, como a refatoração de *callback* e a centralização da resolução de *provider* no orquestrador, onde também foi corrigido um *bug* de ID de evento para contabilizar múltiplos processamentos. Gustavo Akira Uekita também implementou a criação de transação no OALF e as chamadas necessárias para processar *CBC results* polimórficos.  
  
**Testes e Implementação da CAF**  
Thiago Lobo Da Silva corrigiu a *self-invocation* e planeja finalizar o *teste integrado em staging* até o fim do dia, enquanto Luiz Morais subiu *endpoints* de simulação para auxiliar nos testes. A implementação inicial da CAF começou, com o conselho de focar na lógica de escolha do provedor baseada no tipo de documento.  
  
**Questões de Documentação e Retentativas**  
Gustavo Akira Uekita levantou a necessidade de o *SDK* da Serasa diferenciar captura de comprovante de residência e renda, e ele irá mapear os códigos de erro da CAF para auxiliar na criação de mensagens. A equipe discutiu a possibilidade de priorizar a evolução das retentativas em casos de falha de análise, revertendo a rejeição incorreta para aumentar a conversão.

### Detalhes

  - **Conclusão de Tarefas e Produtividade da Equipe**: A equipe está sendo produtiva e várias tarefas difíceis foram concluídas ou estão em andamento. Gustavo Akira Uekita e Thiago Lobo Da Silva finalizaram as atividades mais desafiadoras, incluindo a refatoração do \*callback\* e outras implementações que exigiam menos esforço, focadas em leitura e documentação ([00:00:00](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.b0l87zb1vzoz)). Gustavo Akira Uekita precisa enviar um e-mail sobre alguns pontos, lembrando-se de que a comunicação com Serasa é rápida, embora existam interações em horários e dias incomuns, como sábados e domingos ([00:01:57](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.zbv53yfdqvk3)).
  - **Atualizações de Progresso de Luiz Morais**: Luiz Morais finalizou a tarefa de centralizar a resolução e mapeamento do \*provider\* no orquestrador, que envolve uma refatoração da parte de biometria. Ele também corrigiu um problema de consistência de mapeamento e um \*bug\* em que o \*snapshot\* processado estava sempre com o valor "um" devido a um ID de evento incorreto, implementando um ID aleatório para contabilizar múltiplos processamentos ([00:05:11](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.nubu0oc5eisw)). Luiz Morais também iniciou a tarefa de \*teste em produção\*, planejando enviar um \*endpoint\* para produção para gerar um evento de erro e testar o \*fallback\* de um \*provider\* para Serasa ([00:06:33](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.b7o46fz9072l)).
  - **Atualizações de Progresso de Gustavo Akira Uekita**: Gustavo Akira Uekita concluiu a implementação da criação de transação no OALF e adicionou as chamadas necessárias para isso. A funcionalidade de processamento de \*callbacks\* (\*CBC results\*) foi atualizada para suportar um objeto polimórfico, permitindo o processamento tanto da CAF quanto de Serasa, embora a implementação da CAF ainda esteja em andamento. Ele também implementou a lógica de \*polling\* para a CAF, que será uma opção após o tempo de \*callback\* expirar, de forma semelhante ao que é feito para BR Scan ([00:08:13](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.a2mzgqqvxii8)).
  - **Ajustes de Versionamento de URLs e PR em Aberto**: Gustavo Akira Uekita está fazendo um ajuste para adicionar versionamento nas URLs do OALF, pois a \*base URL\* atual das transações não inclui versionamento. Ele já abriu um \*Pull Request\* (PR) para essa alteração e irá atualizar a descrição da atividade em breve ([00:09:36](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.jknu86csahbe)).
  - **\*\*Conclusões sobre o Orquestrador e Testes em \*Staging\*\*\***: Thiago Lobo Da Silva reportou que a correção do \*self-invocation\* foi concluída, separando-a em um \*helper\* e um arquivo independente para melhor gestão das métricas no orquestrador ([00:09:36](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.jknu86csahbe)). Em relação ao orquestrador, as métricas observadas são boas, e eles planejam finalizar a tarefa de realizar \*teste integrado em staging\* até o final do dia. Luiz Morais mencionou que subiu \*endpoints\* de simulação de eventos para \*staging\* que podem auxiliar Thiago Lobo Da Silva na geração de insumos para os testes ([00:11:15](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.r8uuekcpgy4l)).
  - **Início da Implementação da CAF e Critérios de Escolha do Provedor**: Thiago Lobo Da Silva começou a trabalhar na tarefa da CAF, focando inicialmente na compreensão do contexto, e planeja testar e subir o PR após o almoço ([00:11:15](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.r8uuekcpgy4l)). Gustavo Akira Uekita aconselhou Thiago Lobo Da Silva a implementar a lógica de escolha do provedor (CAF) conforme descrito na tarefa, diferenciando a partir do tipo de documento, pois antecipar demais os cenários, como adicionar a Serasa como segundo provedor, seria prematuro ([00:12:34](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.qy87e4uri1f5)).
  - **Participação no Foundation Open House**: A equipe planeja participar do evento \*Foundation Open House\*, que é visto como importante para entender os próximos passos e mudanças que podem afetá-los, como as mudanças no \*Open Element\* e outros tópicos como Núcleo, Créditos e Infraestrutura ([00:13:49](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.86yjl7as2xmk)). O evento sintetiza as discussões de um mês em uma única reunião e permite perguntas e respostas ([00:14:44](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.riwuwuplfuh9)).
  - **Questões sobre o SDK da Serasa e Diferenciação de Documentos**: Gustavo Akira Uekita compartilhou que mostrou o \*SDK\* da Serasa para Erika Miwa Takahama e levantou a questão de que o \*SDK\* não diferencia a captura de comprovante de residência e comprovante de renda. Ele enviará um e-mail para a Serasa perguntando sobre isso, pois a equipe precisa dessa distinção para garantir a autenticidade e salvar o tipo de documento corretamente no sistema ([00:14:44](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.riwuwuplfuh9)). O tipo genérico \*attachments\* é usado no \*backend\* para enviar documentos, o que implica que a Serasa confia no seu detector para identificar o tipo ([00:16:06](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.6t73tc2m3z4a)).
  - **Mapeamento de Erros e Documentação da CAF**: Gustavo Akira Uekita deve mapear os códigos de erro do \*backend\* da CAF (que são códigos como 3003, 3004, etc.) para auxiliar Erika Miwa Takahama na criação das mensagens de erro e cópias para os cenários de erro do usuário ([00:16:06](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.6t73tc2m3z4a)). Ele também se comprometeu a atualizar a documentação da CAF, que atualmente está confusa com links para versões antigas e novas no mesmo local ([00:16:59](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.37dnx83b8n16)).
  - **Discussão sobre Rejeição de Análise e Retentativas**: Foi discutida a possibilidade de reverter a rejeição de análise (em casos como "não passiva de análise" do Serasa, onde a foto não pôde ser analisada) para permitir mais uma ingestão ou tentativa por parte do cliente. A rejeição atual é incorreta, pois o cliente não está sendo rejeitado, mas sim o processamento da foto, o que leva à parada da esteira (\*pipeline\*) e faz o cliente pensar que foi reprovado ([00:18:07](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.8t3ai99ynjct)).
  - **Priorização da Evolução das Retentativas**: A equipe considerou a possibilidade de priorizar essa evolução, que permite retentativas em caso de falha de análise (como baixa qualidade da foto), pois isso pode aumentar a conversão. Gustavo Akira Uekita planeja calcular as perdas mensais de benefícios devido a esses erros para determinar se o volume é significativo o suficiente para justificar a priorização da implementação ([00:19:06](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.2ysjhb5eww4v)). Os limites de retentativas internas da CAF são de cinco a seis tentativas no \*SDK\*, o que é considerado alto, mas se o cliente insistir em um local com pouca luz, eles não podem fazer nada ([00:19:50](https://docs.google.com/document/d/17Ww_Wy8oSD3xZ5OuoOd-QlStkdu9wANgaz8u49D21VA/edit?ouid=108913238464406425154#heading=h.x50jx5mcdcpl)).

### Próximas etapas sugeridas

  - Gustavo Akira Uekita irá atualizar a documentação e mostrar aos colegas qual é a documentação correta da CAF, pois há duas versões no mesmo lugar.
  - Gustavo Akira Uekita irá mapear os erros do backend (pós-captura) e enviar para Erika Miwa Takahama para que ela possa pensar nos cenários e mensagens de erro para o usuário.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Ea-FojmxLjlLNuTVNiJDDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Opa, beleza. Limpando o negócio do computador aqui.  
**Gustavo Akira Uekita:** Test.  
**Thiago Lobo Da Silva:** Nossa, tá bem no finco aqui.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** de limpo.  
**Gustavo Akira Uekita:** E praticamente terminou o né rápido,  
**Thiago Lobo Da Silva:** É isso aí. Rápido, hein?  
**Gustavo Akira Uekita:** graças a Deus. Ah, estamos caf também  
**Thiago Lobo Da Silva:** É,  
**Gustavo Akira Uekita:** tecnicamente  
**Thiago Lobo Da Silva:** time tá produtivo.  
**Gustavo Akira Uekita:** caf caf. O único problema da café é a tarefa mais difícil. É o que eu é o que eu fiz antes, né? Que era a refatoração lá do callback, porque é difícil para caramba para testar aquilo. Depois eu te mostro como testa, mas é chatinho. Bom de Érica.  
**Erika Miwa Takahama:** Buenos dias.  
**Gustavo Akira Uekita:** E a tarefa que você tá fazendo agora, Thaago, são as duas tarefas,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** eram as duas tarefas mais difíceis que tinha.  
**Thiago Lobo Da Silva:** Tá bom.  
**Gustavo Akira Uekita:** O resto era o resto era só fazer ler a documentação implementar.  
   
 

### 00:01:57

   
**Gustavo Akira Uekita:** Então, tipo, não era tão difícil.  
**Thiago Lobo Da Silva:** Да.  
**Gustavo Akira Uekita:** Nossa, eu esqueci de mandar o e-mail ontem para para certo perguntando sobre aqueles pontos.  
**Erika Miwa Takahama:** Tranquilo.  
**Gustavo Akira Uekita:** Vou mandar hoje  
**Erika Miwa Takahama:** Eles são rápidos para responder.  
**Gustavo Akira Uekita:** só rápido.  
**Erika Miwa Takahama:** Ó, postamos assim.  
**Gustavo Akira Uekita:** Se não forem rápidos também eu tenho WhatsApp do  
**Erika Miwa Takahama:** Meu Deus do céu.  
**Gustavo Akira Uekita:** pessoal. Não, já aprendi que se eu faço isso,  
**Erika Miwa Takahama:** Coitada.  
**Gustavo Akira Uekita:** eles fazem isso também comigo.  
**Erika Miwa Takahama:** Ah, é tudo que vai volta, né?  
**Gustavo Akira Uekita:** Tanto que volta.  
**Erika Miwa Takahama:** Verdade.  
**Gustavo Akira Uekita:** Às vezes nem tinha ido e já voltava.  
**Luiz Morais:** Bom dia,  
**Erika Miwa Takahama:** Não, mas se Bom dia.  
**Gustavo Akira Uekita:** Jesus.  
**Luiz Morais:** pessoal.  
**Erika Miwa Takahama:** Se eles mandaram pra gente, aí a gente pode mandar para eles também. O negócio é tem que ser igual  
**Gustavo Akira Uekita:** Sei. Ah,  
**Erika Miwa Takahama:** aqui.  
**Gustavo Akira Uekita:** aconteceu isso com ceros quando a gente estava implementando documentoscopia, se eu não me engano, eles est eles me mandaram uma vez uma mensagem no sábado, eu tava cortando cabelo, era sábado, quase meio-dia, eu cortando cabelo,  
   
 

### 00:02:57

   
**Erika Miwa Takahama:** Nossa,  
**Gustavo Akira Uekita:** eu tava assim, o sabe o Rosman Luiz, o o cara responsável pela técnica do Seras, ele ele me mandou mensagem assim: "Como tá ainda a implementação?  
**Erika Miwa Takahama:** vixe,  
**Gustavo Akira Uekita:** Segunda-feira eu te respondo.  
**Erika Miwa Takahama:** pior que agora que eu tô no e-mail do de Trus aqui, eh, esses e-mails que vem da Serasa, eu vi que chegou um domingo, eu acho. Aí eu falei: "Jesus, amado, o que que a tá fazendo de domingo trabalhando? Achei um absurdo.  
**Luiz Morais:** Ele só, ele só terminam as coisas no reveon, no carnaval,  
**Erika Miwa Takahama:** Eu  
**Luiz Morais:** no domingo, quando marca só marca no pósferiado. Acho que é porque eles estratégia para se acabar o prazo no feriado, o pessoal não tá ligando muito para isso. Se a gente atrasar, ninguém nem vê. M.  
**Erika Miwa Takahama:** acho que eles têm os dias contrários da gente, então eles trabalham de final de semana, devem descansar, sei lá, segunda, terça. Não é possível. Galera é louca.  
**Gustavo Akira Uekita:** Ah, 100% maluco.  
   
 

### 00:04:08

   
**Gustavo Akira Uekita:** Graças a Deus a gente parou com as implementaçõas implementação será que se não existe. A pior coisa é quando eles tm seu WhatsApp, pessoal.  
**Erika Miwa Takahama:** Nossa,  
**Gustavo Akira Uekita:** Quando eles tem seu WhatsApp, pessoal, eles é uma tristeza.  
**Erika Miwa Takahama:** a nossa gente. Não, nem passem telefone de WhatsApp de vocês, não para eles, para ninguém, nenhum fornecedor assim.  
**Gustavo Akira Uekita:** Ah, não. Aqui tem um grupo no WhatsApp. Seira  
**Erika Miwa Takahama:** Meu Deus do céu. Usa.  
**Gustavo Akira Uekita:** trust.  
**Erika Miwa Takahama:** Não tem como criar um número fake? Não tem como fazer número fake, né? Tipo fazer WhatsApp business. Faz uma conta separada e só coloca o business para nesse grupo.  
**Gustavo Akira Uekita:** É, essa é estratégia.  
**Erika Miwa Takahama:** Desquisa aí.  
**Gustavo Akira Uekita:** Mas já estamos lá mesmo na L.  
**Erika Miwa Takahama:** É triste.  
**Gustavo Akira Uekita:** Vamos ver.  
**Erika Miwa Takahama:** Nossa, gente, eu nem acredito que finalmente é a sexta. Meu Deus, essa semana foi  
**Gustavo Akira Uekita:** Graças.  
   
 

### 00:05:11

   
**Erika Miwa Takahama:** eterna,  
**Thiago Lobo Da Silva:** Nossa,  
**Gustavo Akira Uekita:** Graças.  
**Erika Miwa Takahama:** difícil.  
**Gustavo Akira Uekita:** Graças a Deus.  
**Erika Miwa Takahama:** Graças a Deus.  
**Gustavo Akira Uekita:** É sexta-feira.  
**Erika Miwa Takahama:** Acabou, gente.  
**Henrique Luiz Sousa:** Gente, bom dia.  
**Gustavo Akira Uekita:** Bom dia. Deus.  
**Erika Miwa Takahama:** Bom dia.  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** Nossa,  
**Erika Miwa Takahama:** Que deu para fazer até agora.  
**Gustavo Akira Uekita:** tudo bem?  
**Erika Miwa Takahama:** É isso. Se não deu é para semana que vem agora.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** bom dia. A já que não tem assunto, vamos conversar começar, né?  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** É, ontem foi da esquerda pra direita, hoje da direita pra esquerda. Ah, eu mandei ontem, eu peguei ontem essa daqui, consegui finalizar, eh,  
**Thiago Lobo Da Silva:** Ah.  
**Luiz Morais:** centralizar resolução e mapeamento do provide no orquestrador. Recaturaçãozinha, que é uma parte que tava fora dentro do domínio de biometria. Ah, a consistência de mapeamento também, aquilo que falei ontem que tinha um cenário que poderia entrar com a Laumi e mesmo com Serasa IDF, por exemplo, mesmo sem fall e mapear para Alaumi.  
   
 

### 00:06:33

   
**Luiz Morais:** E tinha aquela questão que o snapshot estava, esse outro card também, terceiro card, que o processado estava sempre um. Eh, corrigi também era o ID, tinha uma ID em potênciazinha, aí ele tava considerando o o ID  
**Henrique Luiz Sousa:** Obrigado. Continuo.  
**Gustavo Akira Uekita:** Да.  
**Luiz Morais:** do evento do ID da biometria como o ID. E aí, como ela não mudava, poderia ter mais de um evento, ele acabava computando apenas um. Aí eu coloquei um ID aleatório, ele tem a ida em potência, mas agora ele processa mais do que um, contabiliza mais do que do que um erro, mais do que um processamento. Eh, terminei essa terceira aí e puxei essa do teste em produção. Eu estou pensando em enviar um end point pra produção para ele gerar o evento de erro para que o provider, o snapshot provider fique com o erro rate acima do threshold. E aí eu faço uma biometria real mesmo e ele deve fazer um fallback do único para o CERA. No fluxo específico, Trustperou data prév para não afetar as Bus. Eh, da minha parte é isso.  
**Gustavo Akira Uekita:** Beleza. Da minha parte eu já terminei a a implementação do para fazer a parte do create transaction do OALF.  
   
 

### 00:08:13

   
**Gustavo Akira Uekita:** Também as duas atividades já tão em don, que é essas duas aí de baixo, né, que é adicionar a chamada de OLF e a chamada de criação de transação. Eh, lá em cima o também foi para don ajustar processo CBC results, que na verdade é o nosso processamento de callbacks. Agora ele tá sem levar em consideração somente o Serasa. Agora tá levando em consideração um objeto polmórfico, né? Então ele vai poder tanto a CAF quanto será serem processados. Ah, só não tá pronto da CAF, né, pessoal? Mas aí a gente tá implementando. Eh, e também a tarefa de cima que era implementar o get registry análisis result, que na verdade é só para fazer a parte de get transactions do ping, né? Ele vai fazer a parte do, quando for fazer a parte do polling, vai chamar o get registry. Aí ele vai lá, pega a transação, manda para CAF, pega os resultados e atualiza. Eh, a o pollen é uma das nossas opções para CAF depois de um certo tempo, né? Porque ainda porque primeiro vai a gente vai esperar o tempo de callback, depois a gente vai começar a fazer o pól, como a gente faz para BR Scan, beleza?  
   
 

### 00:09:36

   
**Gustavo Akira Uekita:** Só para deixar bem claro, porque senão vai que vocês acham, vai que é o polem eh das partes em don isso. Eh, eu tô fazendo só uma um ajuste que é adicionar o versionamento das URS da URLs dá certo por causa que o base URL, na verdade ele tá sem o base URL do OF é o mesmo que o das transações, só que ele não tem versionamento. o OALF,  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** somente as partes de transação. Então eu tô só adicionando versionamento nas ORS, já tô abrindo PR já, na verdade, acabei de abrir o PR e já já eu mando para já eu coloco da descrição do da atividade. da minha parte.  
**Thiago Lobo Da Silva:** Olá. Eh, acho que ontem teve a correção do self invocation ali, né? Ah, foi uma discussão bastante legal que a gente teve ali sobre chamar o self proxy ali, né? dentro por causa das métricas dentro do orquestrador. A gente separou isso basicamente no num helper ali e num fall separado, né? Num numa arquivo independente. Ã, e pode sair daí esse de realizar teste integrado em staging.  
   
 

### 00:11:15

   
**Thiago Lobo Da Silva:** Acho que se for dá para finalizar isso hoje, né? Final do dia a gente termina os testes aí. Mas em relação ao orquestrador também, eh, a gente tem observado boas bons números, né, boas métricas, não tem nada de acontecendo demais, mas dá pra gente coletar mais coisas aí até o final do dia.  
**Luiz Morais:** Thagão, eu subi ontem só para este uns end points que ele simula várias eh tipo eventos quando mandar evento de processamento de erro, etc. E a acompanhando lá pelo dashboard pode te ajudar a gerar insumos para isso daqui também, viu? Foi no finalzinho do dia, por isso não compartilhei ainda.  
**Thiago Lobo Da Silva:** Boa, boa. Aí eu até posso virar uns prints aí e gerar um resumo, mas aí no final do dia acho que essa tarefa também tá finalizada. Eh, aí esse da CAF eu peguei ontem, basicamente fui entender o contexto desse cara aí, né, que eu que eu aqui já tá tá mandando bastante. Eh, consegui fazer um a instrução aqui e acho que depois do almoço aí consigo testar e com ajuda de vocês também, porque tem mais contexto e subir o pé, mas a gente vai se comunicando no chat lá.  
**Luiz Morais:** Boa.  
   
 

### 00:12:34

   
**Luiz Morais:** Eu precisei criar bastante simulações para poder aquele do processamento  
**Thiago Lobo Da Silva:** impedimento.  
**Luiz Morais:** lá.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** E aí eu vou até colocar no chat, se vocês quiserem. Vou deixar uma britzinha.  
**Thiago Lobo Da Silva:** Beleza. Boa. No mais é isso, impedimentos também.  
**Gustavo Akira Uekita:** Eh, essa da escolha do provedor, cara, eh, implementar ela baseado no que tá escrito na tarefa mesmo, tá? Eh, eu até ia falar pra gente conversar sobre para ter algumas ter alguns insightes, principalmente em relação a o que que a gente ia fazer caso a gente já implementasse a certa como segundo segundo provedor de documentoscopia, mas eu acho que é antecipar demais. Então eu acho que é OK a gente fazer como tá escrindo na tarefa de diferenciar a partir do do tipo de  
**Thiago Lobo Da Silva:** Beleza?  
**Gustavo Akira Uekita:** documento.  
**Thiago Lobo Da Silva:** Até porque depois se for para fazer alguma potação automática fica mais fácil também, né,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** de fazer em cima desse cara.  
**Gustavo Akira Uekita:** Sim.  
**Thiago Lobo Da Silva:** Beleza?  
**Gustavo Akira Uekita:** Ó os dedos, pessoal.  
**Thiago Lobo Da Silva:** Hoje a gente tem,  
   
 

### 00:13:49

   
**Gustavo Akira Uekita:** Ш.  
**Thiago Lobo Da Silva:** acho que todo mundo aqui vai participar, né? talvez do Foundation Open House. Eu não participei desse evento antes. Se ele teve,  
**Gustavo Akira Uekita:** É bem legal. O pessoal de Fation falando quais são, quais são os próximos passos, o que que eles estão fazendo. É bom.  
**Thiago Lobo Da Silva:** não é legal.  
**Gustavo Akira Uekita:** É, eu participei do último,  
**Thiago Lobo Da Silva:** Acho acho que tá de férias na  
**Gustavo Akira Uekita:** foi bem legal.  
**Luiz Morais:** No último teve o open tava de fé.  
**Thiago Lobo Da Silva:** ótimo.  
**Luiz Morais:** mudanças no open element que muda na muda algumas coisas lá no data do aí  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** algumas coisas impacta a gente. É, acho que é importante a gente ficar por dentro, né?  
**Thiago Lobo Da Silva:** Legal.  
**Gustavo Akira Uekita:** Sim.  
**Thiago Lobo Da Silva:** Acho acho que vamos falar do núcleo e do Credditos também.  
**Luiz Morais:** Ífra.  
**Thiago Lobo Da Silva:** Legal.  
**Gustavo Akira Uekita:** Sim. Times falaram muita coisa. Na verdade também eles abrem para perguntas,  
**Luiz Morais:** É, foi  
**Gustavo Akira Uekita:** é bastante coisa,  
   
 

### 00:14:44

   
**Luiz Morais:** muito  
**Gustavo Akira Uekita:** como é uma mãofle, né? Então eles já sintetizam um mês em uma reunião.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Ã, pessoal, só tem alguns pontos, é só dois, na verdade. Ontem eu conversei com a Érica, com em relação, mostrei para ela a demo de dar certo de do SDK, né? Como funciona, quais são as telas. Eh, e também eu ia mandar um e-mail hoje, ontem eu esqueci, mas eu vou mandar hoje sobre a sobre uma parte em que eles não têm lá diferenciando nos tipos lá dentro do SDK para captura de paraa captura de documentos de comprovante de residência e comprovante de renda. Eles não diferenciam na hora de eu abrir o SDK. Então eu não sei se eles fazem a diferenciação na hora de, por exemplo, ah, eu coloquei lá N, né, para capturar qualquer tipo de documento. Eu não sei se eles conseguem identificar isso na hora da STK. Então, tipo, eu vou mandar um e-mail perguntando sobre isso, vou explicar quais são os pontos acreditas que a gente quer saber qual o tipo de documento tá enviando pra gente ter certeza que não é uma fraude, comprovante de renda, comprovante de residência, tanto pra gente também ter dentro da nosso de document salvo como tipo de documento.  
   
 

### 00:16:06

   
**Gustavo Akira Uekita:** Aí a gente consegue ter uma distinção maior, né?  
**Luiz Morais:** Já que eles confiam tanto no detector deles? Manda lá o que você quiser e a gente diz o que  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** é.  
**Gustavo Akira Uekita:** é literalmente isso, na verdade. Eh, tem um tipo chamado attachments, que é o que a gente usa lá no backend para mandar para eles.  
**Luiz Morais:** Confiantes, hein?  
**Gustavo Akira Uekita:** A gente pode mandar lá a dobrinha e literalmente a gente pode mandar um JPG a  
**Luiz Morais:** Nesse caso,  
**Gustavo Akira Uekita:** dobrinha no document.  
**Luiz Morais:** a gente pode pegar depois, né, e atualizar no no no retorno.  
**Gustavo Akira Uekita:** Podemos também.  
**Henrique Luiz Sousa:** Eles devem responder alguma coisa  
**Gustavo Akira Uekita:** Sim, deve ser alguma coisa disso.  
**Henrique Luiz Sousa:** desconhecido.  
**Gustavo Akira Uekita:** Tem lá os códigos de erros gigantescos que eles têm. Tipo, eles têm lá 3003, 3004, 3005, um monte de código de erros. Depois eu tenho que mapear aquilo,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** mas tem eles tm lá todos os códigos de erro, tipo, são possíveis.  
**Henrique Luiz Sousa:** Tá.  
   
 

### 00:16:59

   
**Gustavo Akira Uekita:** Eh, depois eu até mostro a documentação para os meninos, que eu não sei se tá muito claro lá na documentação, por causa que tinha alguns links que iam pra antiga documentação da CAF, depois ia pra nova documentação da CAF e nesse meio tempo eu me confundi um pouco. Então eu vou atualizar tanto a documentação quanto mostrar para eles o que que qual é a documentação certa, porque tem duas partes, tem a documentação nova e a velha.  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** Tá no mesmo lugar ainda para ajudar. CF consegue dar umas dor de cabeça. Pode falar, Erica.  
**Erika Miwa Takahama:** Só eu pedir para quando você, não sei se você vai fazer isso agora ou depois, o mapeamento dos erros que você comentou, só porque também vai me ajudar, né, se a gente tiver já feito, eh, vai me ajudar para poder fazer o cenário de erros do usuário, né, as mensagens, cóp certinhos. Eh, e aí se você tiver e consegue me mandar,  
**Gustavo Akira Uekita:** Uhum.  
**Erika Miwa Takahama:** se não tiver agora, tudo bem. Quando você mapear e eu começo a pensar nos cenários.  
**Gustavo Akira Uekita:** Eh, esses cenários que eu tô falando, são cenários de back end, são cenários pós captura.  
   
 

### 00:18:07

   
**Gustavo Akira Uekita:** Eu não sei se a gente pode ter alguns casos em que a gente fez a captura, a gente manda um erro pro cliente, ele tenta de novo a captura, que seria um das evoluções de trusth, que que seria a parte de,  
**Erika Miwa Takahama:** Mhm.  
**Gustavo Akira Uekita:** por exemplo, hoje em dia a gente tem a não passivas, né, que por exemplo o cara fez lá a captura em documentoscopia, ã, deu não passiva de análise no Serasa. devolvem pra gente que não foi pass de análise e a gente considera aquilo rejeitado. Só que tecnicamente não é um rejeitado. Não é que o não é o que o Serasa rejeitou o cliente, né?  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** Ele só falou que ele não conseguiu analisar a foto.  
**Erika Miwa Takahama:** Entendi.  
**Gustavo Akira Uekita:** Isso deveria montar mais uma ingestão ou mais uma tentativa pelo menos pro  
**Henrique Luiz Sousa:** Так.  
**Gustavo Akira Uekita:** cliente. Eh, tanto que esse é um dos é um dos cards  
**Luiz Morais:** É, pode parar a esteira, né?  
**Gustavo Akira Uekita:** abertos.  
**Luiz Morais:** Estopa a esteira. Aí a pessoa pensa que tá registado, sendo que ele ainda poderia eh terceito.  
   
 

### 00:19:06

   
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** continuar,  
**Gustavo Akira Uekita:** Tentar,  
**Erika Miwa Takahama:** tentar de continuar.  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** É, seria interessante se a gente conseguisse fazer isso.  
**Luiz Morais:** É.  
**Erika Miwa Takahama:** Não sei se a gente caberia numa nessa versão, né, da primeira entrega, mas seria interessante a gente ter alguma coisa disso.  
**Gustavo Akira Uekita:** É, é que são eh são eh possíveis evoluções, né, que a gente que a gente tem.  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** Eh, está tudo mapeado, tá, pessoal? Então, tipo, a gente não vai perder de vista. É, é só uma questão de priorização também,  
**Luiz Morais:** Como isso impacta na esteira?  
**Gustavo Akira Uekita:** porque  
**Luiz Morais:** Talvez fosse o caso de priorizar, né? Isso pode aumentar a conversão, né? seja um  
**Gustavo Akira Uekita:** Sim, é assim, é que eu eu vou calcular,  
**Luiz Morais:** pouquinho  
**Gustavo Akira Uekita:** na verdade,  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** porque quanto a gente perde em benefícios, que aí pelo menos a gente tem uma noção do quanto que a gente perde com  
**Luiz Morais:** bom.  
**Henrique Luiz Sousa:** É, com números fica muito mais fácil a gente pensar em priorizar isso.  
   
 

### 00:19:50

   
**Gustavo Akira Uekita:** isso,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** porque aí a gente pode ir lá calcular por mês,  
**Luiz Morais:** certo.  
**Erika Miwa Takahama:** Acertei.  
**Gustavo Akira Uekita:** por exemplo, quantas a gente tá perdendo e aí a gente pode verificar se é algo impactante mesmo ou sei lá, são cinco clientes a cada mês, aí não vale a pena.  
**Erika Miwa Takahama:** É isso.  
**Luiz Morais:** Considerando aqui por essa causa, por, por exemplo, qualidade ruim da da foto que foi tirada lá,  
**Erika Miwa Takahama:** Concordo.  
**Luiz Morais:** alguma coisa assim, pode ser até um número grande,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** é, mas pelo menos o SD cada certa deixa umas umas anotações bem bonitinha lá, tipo, por favor, fala para cheque se você está num lugar iluminado para tirar a foto.  
**Erika Miwa Takahama:** Importante naquela parte quando d tava dando um erro, né, e mostrava de ah vai para um lugar iluminado e tal. E aquele lá também tem limite de retentativas, tem, né?  
**Gustavo Akira Uekita:** Tem tem é um limite tentativas internas da própria COF, mas eu acho que são cinco ou seis,  
**Erika Miwa Takahama:** Perfeito.  
**Gustavo Akira Uekita:** então é bastante proente ficar tipo a para um lugar mais iluminado.  
   
 

### 00:21:01

   
**Gustavo Akira Uekita:** Se o cara tentar seis vezes no mesmo lugar, aí não tem o que fazer também.  
**Erika Miwa Takahama:** Aí ele não quer o empréstimo.  
**Gustavo Akira Uekita:** Aí também a pessoa tá um pouquinho de má vontade, né? Mas pelos pelo menos pela pelas vezes que a gente viu, o pessoal de, por exemplo, pessoal que passa por benefícios é um pessoal bem residente.  
**Erika Miwa Takahama:** Meu  
**Gustavo Akira Uekita:** Eu vi uma vez que o cliente tentou eh tava numa sessão de 5 horas tentando, tipo,  
**Erika Miwa Takahama:** Deus, que  
**Luiz Morais:** A mesma coisa.  
**Gustavo Akira Uekita:** tinha um Aham.  
**Erika Miwa Takahama:** absurdo.  
**Luiz Morais:** Amo.  
**Gustavo Akira Uekita:** Tipo, ele tava em documentoscopando, aí ele pausava umas meia hora,  
**Luiz Morais:** Okay.  
**Gustavo Akira Uekita:** depois voltava,  
**Erika Miwa Takahama:** Meu  
**Gustavo Akira Uekita:** depois tentava de novo.  
**Erika Miwa Takahama:** Deus,  
**Gustavo Akira Uekita:** Aí eu tava assim, cara, isso é resiliente, porque eu já teria desistido.  
**Erika Miwa Takahama:** tá precisando dinheiro.  
**Henrique Luiz Sousa:** comportamento bem estranho, na verdade,  
**Gustavo Akira Uekita:** Sim,  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** eu eu eu eu falei assim,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** benefício, eu acho que isso aqui é uma frase, pessoal.  
**Erika Miwa Takahama:** M.  
**Luiz Morais:** Ah.  
**Henrique Luiz Sousa:** É, boa. Então, valeu, gente. Bom dia para todos aí. Bom final de semana.  
   
 

### A transcrição foi encerrada após 00:22:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
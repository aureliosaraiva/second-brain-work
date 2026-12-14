# ð Observações  

 9 de abr. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MDlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.1dyxejby1s5g) 

  

### Resumo

O encontro da equipe revisou a visibilidade de contratos cancelados, atualizações de desenvolvimento e focou na reestruturação do fluxo Kanban e estratégia de migração de telas.  
  
**Discussão de Contratos Cancelados**  
Foi identificado que a visualização de contratos cancelados no portal é crucial para rastrear o histórico de alterações e monitorar métricas de alteração pós-geração. Maicon afirmou que, embora o status seja atualizado internamente, um painel de fácil visualização ainda não está disponível.  
  
**Ajuste do Fluxo Kanban**  
A equipe concordou em reordenar as colunas do Kanban, movendo a validação em ‘stage’ antes da revisão de código (Code Review), para garantir que os testes ocorram antes do merge na main. Essa mudança visa evitar retrabalho, já que a cultura de validação com stakeholders é fraca.  
  
**Estratégia de Migração de Telas**  
A equipe decidiu dividir a experiência de telas para migração em duas partes independentes, revisão de contrato e assinatura, para facilitar a orquestração por Business Owner. O link de edição na tela de resumo será parametrizado para ser habilitado ou desabilitado por produto.

### Detalhes

  - **Visibilidade de Contratos Cancelados**: Guilherme Malinski perguntou se seria possível visualizar contratos cancelados no portal de operações para ter um histórico completo. Maicon Barbosa Fiuza afirmou que o status de cancelado é atualizado internamente, mas indicou que não havia um painel de fácil visualização disponível ([00:00:00](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.9gewbramt8vi)). Erika Miwa Takahama e Guilherme Malinski concordaram que ter o conteúdo do contrato cancelado disponível é importante para rastrear o histórico de alterações e como uma métrica para acompanhar quantos contratos sofrem alteração após a geração ([00:01:18](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.4nr9lz6rd399)).
  - **Ajustes de Fluxo e Cultura de Validação**: Renata Dias Batista introduziu a discussão sobre a adequação do MFE (Micro Frontend) e questões de fluxo de trabalho. Natan Rodrigues De Oliveira informou que estava rodando o agente em paralelo para subir o quanto antes as adequações solicitadas por Renato, as quais eram pequenas. Em seguida, Renata Dias Batista detalhou o progresso na validação de webhooks para o iframe, mencionando que os testes passaram, mas que chamadas reais são necessárias para verificar o banco de dados e garantir que tudo está funcionando corretamente ([00:05:17](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.5685af76co2a)).
  - **Migração de Componentes e Desenvolvimento em Andamento**: Natan Rodrigues De Oliveira atualizou sobre a migração de componentes, mencionando que fecharam alguns hoje e que o que está pendente está sendo implementado. Eles notaram que o MFE antigo continuará a ser usado pela nova esteira Autoequity, sugerindo que há tempo para implementar a migração com calma. Maicon Barbosa Fiuza discutiu o desenvolvimento da funcionalidade de cancelamento de contrato, que está em fase de testes no ambiente 'stage' (rascunho) ([00:06:33](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.qhigen800avb)).
  - **Discussão e Ajuste do Fluxo de Trabalho Kanban (Board)**: O time discutiu o uso e a definição das colunas do board Kanban, especificamente 'validation' e 'ready to deploy' ([00:07:46](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.xdxtx4f2c42g)). Natan Rodrigues De Oliveira explicou que a equipe não tem uma cultura de validação com stakeholders, herdada do BSP, o que causa confusão no fluxo atual ([00:09:47](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.p49ao09e2cuy)). Henrique Luiz Sousa compartilhou a prática de sua equipe em Trust, onde a coluna 'validation' é usada para acompanhar a entrega em produção, garantindo que tudo está bem antes de fechar a tarefa ([00:10:39](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.xpqe388fw7u5)).
  - **Reorganização das Colunas do Kanban**: O time propôs e concordou em reajustar a ordem das colunas para colocar a validação em ‘stage’ antes da revisão de código (Code Review) ([00:11:56](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.ni1kjwx73ef0)). Natan Rodrigues De Oliveira argumentou que a validação e os testes em ‘stage’ deveriam ocorrer antes do Code Review, pois após o Code Review, o próximo passo é o merge na \*main\* ([00:13:09](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.6bzta0pzom25)). A nova ordem sugerida (doing, validação em stage, code review, acompanhamento pós deploy) evitaria retrabalho no ciclo de revisão de código, já que a equipe geralmente não represa as PRs ([00:14:14](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.k2kgi2mg308f)).
  - **Visão Estratégica da Migração de Telas**: Natan Rodrigues De Oliveira comunicou a necessidade de antecipar demandas futuras relacionadas à migração, propondo que a experiência de telas seja quebrada em duas partes independentes: revisão de contrato e assinatura. A quebra visa facilitar a orquestração pela Business Owner (BO) ou por um orquestrador, atendendo à necessidade de flexibilidade para outras iniciativas ([00:16:04](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.fe5f94trbnkq)). Erika Miwa Takahama e Henrique Luiz Sousa concordaram com a divisão, especialmente considerando o futuro requisito de edição na tela de resumo para algumas BU (como Autoequity) ([00:18:30](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.8zap3o8ifh9)) ([00:20:43](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.p6ffdf6umjl9)).
  - **Detalhamento da Tela de Resumo e Edição**: Henrique Luiz Sousa sugeriu parametrizar o link de edição na tela de resumo para redirecionar o cliente para qualquer etapa da jornada desejada. Erika Miwa Takahama confirmou que essa era a proposta que a equipe já tinha discutido, na qual a tela de resumo teria uma estrutura visual padronizada, mas com o botão de "editar condições" parametrizável para ser habilitado ou desabilitado conforme o produto (por exemplo, habilitado para Autoequity e desabilitado para consignado) ([00:20:43](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.p6ffdf6umjl9)). A equipe concordou que essa abordagem facilitaria a manutenção e o uso ([00:22:32](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.eidmprl1xy5a)).
  - **Necessidade de Endpoint para Listagem de Contratos por CNPJ**: Henrique Luiz Sousa compartilhou um novo pedido de automação de fluxo (formalização) do Otávio, que precisa de um \*endpoint\* para listar o volume de contratos de um CNPJ ([00:22:32](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.eidmprl1xy5a)). Henrique Luiz Sousa expressou desconforto em criar um \*endpoint\* desse tipo em \*contracts\* por receio de criar gargalos, e planeja discutir o problema em mais detalhes com Otávio e Eduardo Costa ([00:23:56](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.cga9m3e4zp9l)) ([00:26:04](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.1qdzbhx9owop)). Natan Rodrigues De Oliveira alertou para a necessidade de precaução com automações que possam acessar dados indevidamente e sugeriu considerar uma \*query\* no Metabase como alternativa, pois o \*backend\* (MongoDB) pode sofrer problemas de performance semelhantes ([00:25:00](https://docs.google.com/document/d/11zfLqiOfKdh5iA5nFyFCqpHtyI38UEslMj7hv-V_LfY/edit?ouid=108913238464406425154#heading=h.kspp4nha02fp)).

### Próximas etapas sugeridas

  - \[Natan Rodrigues De Oliveira\] Compartilhar Proposta: Enviar o texto final e link do diagrama Draw.IO para revisão da equipe. A proposta detalha a migração do widget e a divisão das telas (revisão/assinatura).
  - \[O grupo\] Revisar Proposta: Analisar o texto e o esquema de diagrama compartilhados por Natan. Avaliar a nova arquitetura para migração e divisão de experiência.
  - \[Henrique Luiz Sousa\] Investigar Endpoint: Conversar em detalhes com Otávio e Eduardo Costa sobre a necessidade de um endpoint para listar contratos por CNPJ. Compartilhar o problema com a equipe e discutir caminhos de solução.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rGFmKo6ci9306mOmw_H5DxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, Michael? De boa,  
**Maicon Barbosa Fiuza:** De boa, mano.  
**Guilherme Malinski:** mano.  
**Maicon Barbosa Fiuza:** Não,  
**Guilherme Malinski:** Tirar uma dúvida. Você sabe se quando a gente gera um contrato e cancela ele, se eu consigo visualizar esse contrato que já foi cancelado? M.  
**Maicon Barbosa Fiuza:** cara, eu acho que fica atualizado aqui do nosso lado o status dele cancelado, mas eu não acho que tem algum dash,  
**Erika Miwa Takahama:** Ok.  
**Maicon Barbosa Fiuza:** alguma coisa hoje em dia que fica mais fácil de ver, tá ligado? Bom dia, Erica.  
**Guilherme Malinski:** Entendi. Porque a gente tá trabalhando lá no portal de operações de como que vai ficar e aí a Érica desenhou um histórico assim dos contratos para ser visualizados, sabe?  
**Maicon Barbosa Fiuza:** Mhm.  
**Guilherme Malinski:** E aí eu eu fiquei pensando se depois que a gente cancela um, se ele dá para ver o conteúdo do contrato que foi cancelado anteriormente. Eu acho que não, né?  
**Maicon Barbosa Fiuza:** É que o ele fica salvo aqui.  
**Erika Miwa Takahama:** É porque é comentar isso,  
**Maicon Barbosa Fiuza:** A desculpa, cara.  
**Erika Miwa Takahama:** porque o contrato tecnicamente tá salvo,  
   
 

### 00:01:18

   
**Maicon Barbosa Fiuza:** Uhum. Uhum.  
**Erika Miwa Takahama:** né?  
**Maicon Barbosa Fiuza:** Acho de para ter um getzinho ali que a gente se só dá um search pelos que estão com status de cancelled. Aí fica o status todo que tá aqui.  
**Erika Miwa Takahama:** Mas aí, Gui, eu não sei se é relevante ver o contrato  
**Guilherme Malinski:** Não, eu acho,  
**Erika Miwa Takahama:** cancelado.  
**Guilherme Malinski:** eu acho legal que daí dá para ter o histórico, né? Quantas vezes foi gerado, cancelado? Eu acho legal ter,  
**Erika Miwa Takahama:** É, eu pensei isso em questão de edição assim,  
**Guilherme Malinski:** mas não tem hoje.  
**Erika Miwa Takahama:** né? Tipo, ah, eu editei aqui as condições,  
**Guilherme Malinski:** Uhum.  
**Erika Miwa Takahama:** depois eu editei o nome, eu consigo ver aqui que foi  
**Guilherme Malinski:** E é uma métrica legal que hoje a gente não tem, eu acho, sabe? Pra gente acompanhar também,  
**Erika Miwa Takahama:** editado.  
**Guilherme Malinski:** né? Quantos contratos estão sofrendo alteração depois que foi gerado. Isso é legal de acompanhar. Por isso que eu achei legal, mas eu só não sabia se tinha como.  
   
 

### 00:02:02

   
**Guilherme Malinski:** Mas se dá, show de bola. melhor ainda.  
**Erika Miwa Takahama:** Então, posso deixar,  
**Guilherme Malinski:** Uhum. Eu gostei.  
**Erika Miwa Takahama:** tá?  
**Guilherme Malinski:** Pode deixar assim.  
**Erika Miwa Takahama:** Beleza.  
**Guilherme Malinski:** Gostei bastante. Boa, galera. Tem que pular para outra, tá? Pera aí. Só para tirar essa dúvida aí. Eu já hoje eu não consigo participar.  
**Maicon Barbosa Fiuza:** Beleza.  
**Guilherme Malinski:** Valeu, galera. M.  
**Renata Dias Batista:** Ei gente, bom dia. Cheguei. Vocês estavam conversando, não gosto de atrapalhar  
**Erika Miwa Takahama:** Bom dia, Yeah.  
**Renata Dias Batista:** não.  
**Natan Rodrigues De Oliveira:** Bom dia, gente. Mesma coisa aqui, tá? Faço das palavras da Renata as minhas.  
**Maicon Barbosa Fiuza:** Bom dia,  
**Renata Dias Batista:** Minha mãe me ensinou que quanto um burro fala, o outro abaixo a orelha. É louco.  
**Erika Miwa Takahama:** Nunca ouvi esse ditado antes. Eh, inovador.  
   
 

### 00:03:01

   
**Maicon Barbosa Fiuza:** Nico.  
**Natan Rodrigues De Oliveira:** Так.  
**Renata Dias Batista:** Eu tô é bastante perplexa, porque eu vi na internet esses dias que as pessoas não cumprimentam com joia. Oi, joia, tudo bem? Joia, oi, joia e etc. Eu faço isso com todo mundo, joia? Aí parece que é só em Minas que a gente usa isso, sabe? E aí eu, OK?  
**Erika Miwa Takahama:** Nossa,  
**Renata Dias Batista:** Eu ainda tô perplexa que ninguém tá indiferente.  
**Erika Miwa Takahama:** eu eu não uso joia,  
**Renata Dias Batista:** Povo não usar  
**Erika Miwa Takahama:** mas eu ouvi muito joia,  
**Renata Dias Batista:** joia.  
**Erika Miwa Takahama:** realmente. Eu acho que só nunca me adaptei para usar.  
**Renata Dias Batista:** Eh, pelo menos achou totalmente estranho, né? Porque todo mundo na internet tava não, nunca vi isso. Joia, joia para mim é colar, não sei o quê. E zoando bastante o joia.  
**Erika Miwa Takahama:** Mas não tem o bão.  
**Renata Dias Batista:** Bom, a gente quase não fala, tem muita gente que fala,  
**Maicon Barbosa Fiuza:** M.  
   
 

### 00:04:14

   
**Renata Dias Batista:** mas eu eu fui no joia, não sei porquê. Tem o bom também.  
**Erika Miwa Takahama:** Eu acho que eu já eu uso mais bando do que joia. Так.  
**Renata Dias Batista:** É isso mesmo. Aí eu tava lá com Deus. Com Deus também parece todo povo não fala tchau com Deus. Eu falo com Deus. A com Deus. Eu falei assim, não, a gente fala tchau com Deus porque faz mais sentido, né? Aí eu tava percebendo, não é só com Deus mesmo. Vai sem tchau nem nada. Gente, que coisa estranha.  
**Erika Miwa Takahama:** Outra que eu nunca uso.  
**Renata Dias Batista:** A gente tá tão acostumado aqui.  
**Erika Miwa Takahama:** Sim, também eu nem falo com Deus.  
**Renata Dias Batista:** Todo mundo fala com Deus.  
**Erika Miwa Takahama:** Eu só falo tchau.  
**Renata Dias Batista:** Todo mundo é com Deus.  
**Erika Miwa Takahama:** Agora toda final daily a gente vai falar com Deus. M.  
**Renata Dias Batista:** A gente é que precisa, né? Tem semana que é difícil. Deixa eu começar a compartilhar aqui.  
   
 

### 00:05:17

   
**Renata Dias Batista:** Ã, aqui adequa essa primeira mesmo é adequação do MFE. Tem uma aqui com o Natão.  
**Natan Rodrigues De Oliveira:** Oi, gente, perdão, perdão. Eh, vamos lá, tá? Esse daí é o contr o contrato. Esse aí é o car, o a solicitação que o Renato abriu hoje ali no grupo, né? Ele comentou pra gente se adequar ali melhor com a com os retornos. Então, eu criei esse card, coloquei ali uma descrição eh rapidamente do que precisa ser feita, perdão. Aí eu tô rodando o agente aqui em paralelo para tentar subir isso aí o quanto antes, tá? Como é uma coisa bem pequena, a gente já resolve isso aí, beleza?  
**Renata Dias Batista:** Beleza. Ã, aqui do iframe, eh, eu tô na parte de validation do dos webbooks. Então, eh, eu preciso agora chamar mesmo. fiz os testes, eh, passaram todos, mas eu queria mesmo chamar e tal para poder conferir questões de de bancos, precisar alterar alguma coisa, inserir algum campo. Eh, então essa validação vai demorar um pouquinho mais, acredito que é hoje, amanhã, mas quando a gente finalizar essa, essas outras aqui a gente vai conseguir testar também.  
   
 

### 00:06:33

   
**Renata Dias Batista:** Então vai ser um um bônus aí para poder garantir que tá tudo funcionando certinho. Ã aqui com a criação das telas, a gente ainda não começou esse eh migrar os componentes para iditão com o Natal.  
**Natan Rodrigues De Oliveira:** Boa. Esse daí eu fechei alguns hoje. O Mateus Alcova aprovou ali. Eh, esse daí o que tá indindo eu tô implementando agora, tá? E é isso. Eh, só tem algumas coisas. Eu vou comentar ali no final do daily eh, pra gente pensar um pouco mais sobre essa, essa migração, muito porque a gente, eu entendo que a gente não vai ser requisitado para entregar o quanto antes, né? Porque eu entendo que quem vai utilizar, eu acho que vai ser, vão ser os próximos produtos, os próximos perfis, uma vez que a autoequity nova esteira vai utilizar o nosso MFE antigo, tá? Mas eu comento no final da dele para não atrapalhar tanto aí. Yeah.  
**Renata Dias Batista:** Eh, aqui tem a fit cancelamento do contrato com o Nico.  
**Maicon Barbosa Fiuza:** Boa. Esse cara eu abri em stage, abri em draft ali o PR dele.  
   
 

### 00:07:46

   
**Maicon Barbosa Fiuza:** Aí eu tô testando stage. Pedi um help ali pro Danduto para gerar um lead ali para que chegue até a parte de assinatura para que eu consiga cancelar ele, né? ee tá aqui do nosso lado. Aí eu por enquanto eu tô testando o caso ali de um que já tá num estado terminal ali, né, que já foi assinado ou cancelado, né, que aí a gente tem que retornar essa mensagem aqui do nosso lado. Aí tô seguindo os testes desse cara e daqui a pouco eu libero ele ali já com a os testes documentados ali, tudo bonitinho para review.  
**Renata Dias Batista:** Beleza, de boa de ter mais alguma coisa específica? Eu queria só antes do Nathan falar ali, eh, questionar um pouquinho do Bard. Quando a gente tava lá em BSP, a gente usava muito validation, justamente depois de review aqui, né, que a gente acaba, não sei se a gente não tem uma fila muito grande, eh, esse read to deploy aqui e aí eu nunca vi nenhum aqui, mas esse esse pelo menos eu, né, entendo que seria pronto para subir em prod. É isso mesmo. Depois testar em PROD e a gente acaba usando em stage.  
   
 

### 00:08:57

   
**Renata Dias Batista:** Fiqu na dúvida com isso hoje.  
**Erika Miwa Takahama:** Esse validation, ele deveria ser validação de outras pessoas, não? Eu acho que era para ser stakeholders. Posso estou posso estar muito enganada, mas eu acho que o intuito dela era para ser  
**Renata Dias Batista:** É,  
**Erika Miwa Takahama:** isso.  
**Renata Dias Batista:** a gente usava como fosse teste mesmo, sabe? Então,  
**Maicon Barbosa Fiuza:** Eh  
**Renata Dias Batista:** a gente faz os testes normais e e vai testando a gente mesmo no ambiente.  
**Erika Miwa Takahama:** Ah, tá.  
**Renata Dias Batista:** Então, como não tem normalmente, né, alguém para testar,  
**Maicon Barbosa Fiuza:** Tem o que,  
**Renata Dias Batista:** eh, não tem o dono ali do produto,  
**Maicon Barbosa Fiuza:** né?  
**Renata Dias Batista:** a gente acaba testando ali. Eh, a gente faz isso em stage e depois em produção. Então, eh, aí eu f assim, vem aqui, aí depois volto para cá e volto para cá, não sei. Ou fica aqui duas vezes.  
**Erika Miwa Takahama:** É, é que eu concordo para Perdão,  
**Natan Rodrigues De Oliveira:** Es um pode ir,  
**Maicon Barbosa Fiuza:** Talvez.  
**Erika Miwa Takahama:** pode falar.  
**Natan Rodrigues De Oliveira:** gente.  
   
 

### 00:09:47

   
**Maicon Barbosa Fiuza:** É,  
**Natan Rodrigues De Oliveira:** Perdão.  
**Maicon Barbosa Fiuza:** talvez inverter ali, né, os dois, o do ficar depois do validation, né?  
**Renata Dias Batista:** É, não sei. M.  
**Natan Rodrigues De Oliveira:** Esse é um um ponto que eu até que eu queria colocar aqui, é porque assim, a gente não tem a cultura de validar com stakeholder aqui. A gente herdou isso de BSP. Eh, eu não sei se faz sentido aqui também se a gente, né, eh, teria uma agenda para fazer isso ou deveria repassar obrigatoriamente antes de colocar em produção com com Érica, com o Henrique, com o Gui, principalmente. Eh, mas eu acho que falta isso, né? Acho que essa confusão é mais por conta disso. A gente não tem essa cultura de validar com o stakeholder.  
**Renata Dias Batista:** Mas aí também precisaria de algum teste, né, específico. Algumas vezes, eu diria que a maioria das vezes entrava ali nos testes que a gente precisa voltar e fazer alguma coisa, né?  
**Natan Rodrigues De Oliveira:** né? Então, como que eu faço? O doing? Para mim é tudo praticamente. O doing eu faço a implementação,  
   
 

### 00:10:39

   
**Renata Dias Batista:** Então,  
**Natan Rodrigues De Oliveira:** os testes local e os testes em stage. Aí só depois que eu abro pra code review. Aí de code review, basicamente eu pulo direto para Dani ou quando é uma subida que talvez tenha algum impacto em produção que eu quero ficar olhando,  
**Henrique Luiz Sousa:** Так.  
**Natan Rodrigues De Oliveira:** aí sim eu deixo em em eh na coluna de validation, por exemplo, né? Porque aí eu fico acompanhando ali por uns 15, 20 minutos o data do Dog. Aí eu deixo ele em validation antes de fechar de fato, né,  
**Renata Dias Batista:** Угу.  
**Natan Rodrigues De Oliveira:** para não impactar métricas ali. Mas é assim que eu uso justamente porque a gente não tem cultura de de nada assim, a gente que desenvolve, a gente que teste e a gente que entrega.  
**Henrique Luiz Sousa:** Eh, vou compartilhar com vocês o que a gente faz lá em Trust, por exemplo, né? a gente lá utiliza essa coluna validation, exatamente para fazer esse acompanhamento da entrega. Então, sempre que nós entregamos introdução, eh, e aí pode ser podem ser casos diferentes, mas lá a gente acompanha eh a essa entrega, né? Então, normalmente por por métricas e por logs, né?  
   
 

### 00:11:56

   
**Henrique Luiz Sousa:** E a gente só fecha depois que a gente garante que tá tudo bem em produção. O que foi isso?  
**Renata Dias Batista:** Entendi.  
**Erika Miwa Takahama:** Eh,  
**Henrique Luiz Sousa:** Stage pode faltar uma coluna a mais,  
**Renata Dias Batista:** Ne.  
**Erika Miwa Takahama:** eu acho que é só complementar,  
**Henrique Luiz Sousa:** né? Fala  
**Erika Miwa Takahama:** na verdade, o ponto do Nathan, que eu acho que e eu acho super relevante ter talvez essa coluna também para eu  
**Henrique Luiz Sousa:** aí,  
**Erika Miwa Takahama:** conseguir validar quando é alguma coisa de fronte, conseguir testar assim. Eu acho que eu acabo sendo um dos stakeholders aqui, né, para poder fazer essa validação, eh, já que não tem quear. Eh, então eu acho que é válido, sim, mas eu entendo também o ponto desse da Renata, assim de tipo, não sei se faz sentido ter alguma coisa no stage, né? Eu acho que não sei, válido para vocês entenderem também, mas eh eu acho interessante ter sim essa validation.  
**Henrique Luiz Sousa:** Legal. A gente pode criar mais uma coluna. Que que vocês acham? A gente adiciona depois do code review stage invalidation.  
**Renata Dias Batista:** É, acho que para mim faz sentido que aí separa um pouco do desenvolvimento mesmo, sabe?  
   
 

### 00:13:09

   
**Renata Dias Batista:** Em si para métrica e tudo mais.  
**Henrique Luiz Sousa:** Uhum. Ou deveria, é, ou ela deveria ser antes do code review, a gente fazer a validação em staging antes de de levar a revisão de código,  
**Natan Rodrigues De Oliveira:** É isso que eu ia,  
**Henrique Luiz Sousa:** levar pro time revisão.  
**Natan Rodrigues De Oliveira:** é isso que eu ia colocar, porque eu acho que o, o code review ele seria interessante. Como a gente não trabalha com feature brand, né, com com releases, coisas desse tipo, a gente já coloca as nossas feature brand direto na main. Eu acho interessante a pessoa primeiro validar, testar em stage, aí valida com Érica, por exemplo, se for se for algo no fronte, valida com Henrique, com eh Gui, se for alguma mudança importante ali no back, tal, aí depois que validado, testado, aí sim a pessoa coloca para code review, porque depois o code review já é o merge eh lá na M, tá? Então, após o code review, a gente só tem a aquele período de valida de acompanhamento pós deploy e o deploy ensina.  
**Renata Dias Batista:** É, acho que faz mais sentido, porque essa minha agora, por exemplo, pode ser que se que gere mais código e aí eu vou ter que voltar pro review de novo.  
   
 

### 00:14:14

   
**Renata Dias Batista:** Então, evita esse ciclo, né? Isso. Então, antes de quando te rever hoje faz mais sentido  
**Natan Rodrigues De Oliveira:** É,  
**Maicon Barbosa Fiuza:** Uma boa, gente. Fechadíssimo.  
**Renata Dias Batista:** mesmo.  
**Maicon Barbosa Fiuza:** Uma ideia.  
**Natan Rodrigues De Oliveira:** boa. Então, fechou doing, eh, validação, stage, não sei, e acompanhamento pós deploy e depois o Dani, uma coisa assim, porque aquele aquele red to deploy, não sei se a gente tem o costume de  
**Renata Dias Batista:** É igual eu falei,  
**Natan Rodrigues De Oliveira:** usar.  
**Renata Dias Batista:** a gente não tem uma fila grande, a gente tá esperando que não tenha uma fila muito grande aqui, né?  
**Natan Rodrigues De Oliveira:** É,  
**Henrique Luiz Sousa:** Em geral, a gente não tem a necessidade de represar, né, a as as PRs,  
**Natan Rodrigues De Oliveira:** é.  
**Henrique Luiz Sousa:** né? A gente sempre faz a entrega e já faz o merge e já faz o delivery, né?  
**Erika Miwa Takahama:** Mas,  
**Henrique Luiz Sousa:** Eh,  
**Erika Miwa Takahama:** por exemplo, quando tem tesques interligadas, assim, dependência uma com a outra, não acaba parando na no red de deploy ou as  
**Henrique Luiz Sousa:** Eh,  
   
 

### 00:15:11

   
**Erika Miwa Takahama:** tescas não são interligadas  
**Renata Dias Batista:** É, é difícil porque a gente tenta quebrar para não ter essa,  
**Erika Miwa Takahama:** independentes.  
**Renata Dias Batista:** essa validação assim. Tem algumas que é impossível,  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Erika Miwa Takahama:** Tá,  
**Renata Dias Batista:** mas pelo menos aqui a gente nunca pegou nenhuma  
**Erika Miwa Takahama:** entendi.  
**Renata Dias Batista:** assim.  
**Natan Rodrigues De Oliveira:** Aí,  
**Renata Dias Batista:** Bom, então é isso. com a palavra.  
**Natan Rodrigues De Oliveira:** deixa eu mostrar.  
**Renata Dias Batista:** O Nat pode voltar lá  
**Natan Rodrigues De Oliveira:** Beleza, gente.  
**Henrique Luiz Sousa:** Eh  
**Natan Rodrigues De Oliveira:** É muito rápido. Eu não queria atrapalhar tanto aqui vocês, mas só com essa questão da migração. Inclusive, eu tava escrevendo um textão ali para postar no no nosso canal de Prodtech. Eu vou postar. Eh, eu tô eu tô pensando muito sobre como que vai ficar ali os nossos widgets, muito por conta do que eu já comentei. Eu acho que os nossos as nossas entregas para agora não vão utilizar esse esse novo, esse novo widget, né, que eu tô fazendo a migração.  
   
 

### 00:16:04

   
**Natan Rodrigues De Oliveira:** Eu entendo que vai ser só ali para top pra frente. Então, estamos falando aí de final de Q2, temos um tempinho, né, para fazer essa implementação com calma. E muito por conta disso, eu já tô pensando em como que seria o nosso estado final, aonde que a gente quer chegar chegar com as nossas telas, né? E aí com as conversas que eu que eu tive até com vocês mesmo, os inputs que eu peguei de vocês, eh eu entendi que seria interessante a gente separar um pouco, quebrar a nossa experiência em duas, né? A experiência de revisão de contrato e a experiência de assinatura. Atualmente a nossa experiência de assinatura é só uma tela falando vai pro vai pro teu e-mail que vai chegar lá, mas a gente vai ter toda a implementação do iframe daqui a pouco com a Renata. Então eu tô pensando muito nessa quebra, né? E deixar essas coisas independentes. O que que é ser independente? Ser orquestrado, basicamente pela BO ou pelo orquestrador, né? Uma vez que a gente tem isso, a gente ganha algumas flexibilidades. Umas uma delas é a gente cumprir já com a necessidade que outro outras iniciativas estão trazendo pra gente ou estão comentando com a gente, que é a gente receber, a gente não mais ter a regra de decidir o que que vai, como que vai ser montado o documento, como que vai, como que os assinantes vão, pera aí.  
   
 

### 00:17:21

   
**Natan Rodrigues De Oliveira:** Quais assinantes vão assinar? Pera aí. Não, todos os assinantes vão assinar, mas quais os assinantes vão assinar quais documentos e em quais canais, entendeu? E aí pra gente não ficar se preocupando com regras de negócio aqui dentro de contracts, eu já tô pensando nisso, tá? Aí eu montei mais ou menos um esquema ali no draw IO, lá no nosso draw IO de contracts. Eu vou compartilhar ali no canal de vocês. Eu coloquei uma a problemática, coloquei um contexto, coloquei uma proposta e fiz um desenho mais ou menos de diagrama ali de como que seria uma proposta minha, uma primeira proposta minha, tá? Aí eu queria que vocês só dessem uma revisada, ver se faz sentido. Eh, euô eu tô compartilhando com todo mundo muito porque a minha visão sobre orquestrador, sobre lapusa, tá? Eu ainda não tenho uma visão ali concreta de como o pessoal pensa em como deveria ser essas plataformas, entendeu? Por isso que eu tô pedindo ajuda de vocês. Mas aí eu tô esquematizando isso. Isso não tá bloqueando o meu desenvolvimento, não tá, porque isso vai entrar de fato com iframe, que aí sim a gente vai ter duas coisas ali independentes e complexas.  
   
 

### 00:18:30

   
**Natan Rodrigues De Oliveira:** por isso não tá impactando o desenvolvimento, mas eu já tô pensando nisso muito pra gente poder eh antecipar algumas demandas que eu sinto que vão vir aí paraa frente eh para para nós, tá? Então é isso, só mais um aviso mesmo e aí vocês dão uma olhada ali no que eu rascunhei, tá?  
**Erika Miwa Takahama:** Eh, eu acho que só é um ponto eh que surgiu em alguns dos e aí,  
**Natan Rodrigues De Oliveira:** Hum.  
**Erika Miwa Takahama:** Henrique me complemente se eu estiver falando desteira. Eh, mas a gente falou exatamente sobre essa tela de resumo, né? E como no futuro a gente quer que ela tenha uma possibilidade de edição para algumas BU, eh, por exemplo, em autecisa, né? que eh a pessoa teria queeditar as condições ali e aí voltaria tudo pro fluxo.  
**Natan Rodrigues De Oliveira:** C  
**Erika Miwa Takahama:** Eh, então eu acho que faz sentido sim ser dividido, porque justamente vai cair nesses casos onde vai ter que ter alguma coisa muito específica ali de edição no resumo e vai precisar ser muito mais complexo, né? E aí tem até uma outra conversa relacionada a isso que a gente nem sabe se vai ficar a nossa responsabilidade essa  
**Natan Rodrigues De Oliveira:** Угуm.  
**Erika Miwa Takahama:** edição de do resumo da da da revisão ali dos dados, né?  
   
 

### 00:19:38

   
**Erika Miwa Takahama:** Eh, então talvez isso passe para outra equipe. Então, outro ponto ainda mais importante pra gente tentar dividir isso assim, sabe? Vai ser eh muito bom esse trabalho que você tá fazendo.  
**Natan Rodrigues De Oliveira:** Tá legal. E, e é exatamente esse tipo de input que eu queria, porque eu não tô eu ainda não tô com uma visão concreta do que é realmente esperado pro futuro, né? E como vocês têm essas discussões estratégicas aí, eu acho que vai ser interessante. Mas então, acho que vai combinar bastante com o que eu pensei ali, muito porque eh quando o cliente clicar no botão de confirmar a revisão, né, tipo eh concordo, aceito as condições de contrato, aí sim que a gente vai emitir aqui, eu tô pensando, aí sim que a gente emitiria o evento de, ó, contrato foi gerado com sucesso, agora a gente tá esperando a assinatura. Aí só depois a BU entraria com um processo de assinatura indicando quem são os os assinantes, os documentos e os canais para cada um, entendeu? Então acho que fica muito mais flexível e, pô, isso super daria certo pra gente fazer aqui do lado do nosso lado essa revisão. Achei massa, Henrique, cadê?  
   
 

### 00:20:43

   
**Henrique Luiz Sousa:** Legal. Eh, eu concordo também. E só com relação à à tela de resumo, tava pensando aqui, talvez a gente possa até parametrizar a o link da edição, né? E aí, de repente o nosso componente exibe a tela de resumo, mas quando o cliente clicar em editar, a gente redireciona para esse link parametrizado na hora do do componente. Aí pode voltar para qualquer etapa da jornada com com esse link que parametriz.  
**Erika Miwa Takahama:** É exatamente isso que a gente tava falando. Eh, eu também, eu e o Raul e o Gui,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** a gente tava pensando naqui na tela de resumo, a estrutura dela ser a mesma. Eh, aqui tem algumas alterações, né, do que tem hoje, assim. Eh, mas isso aqui seria visualização de autoe equity, que teria menos informações. E aí, eh, a gente deixaria só um botão de editar condições e aí aqui voltaria para tela de edição, que seria de a mesma de offer, só que com algumas coisas diferentes, né? Eh, e aí seria parametrizável, a gente tira esse aqui para consignado porque não precisa de edição e aí deixaria habilitado para  
   
 

### 00:21:49

   
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** autoept.  
**Henrique Luiz Sousa:** Sì.  
**Erika Miwa Takahama:** Essa a proposta que a gente queria trazer, mas o confesso que eu não sei o que que que deu assim, sabe? Se foi decidido, porque a gente teve aquela conversa no Sc na sexta passada, retrasada, não lembro. Eh, e aí ficou um pouco assim de tipo, será que deveria ser a gente? Deveria ser outra pessoa,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** outra equipe? Então, não sei, mas essa era a ideia que a gente tinha para  
**Henrique Luiz Sousa:** Mas e aí para aproveitar a tela que nós já temos,  
**Erika Miwa Takahama:** isso.  
**Henrique Luiz Sousa:** acho que não seria difícil a gente receber esse parâmetro ao RL, né, e fazer o redirect da do botãozinho editar ali para pra tela que que  
**Erika Miwa Takahama:** Pois é,  
**Henrique Luiz Sousa:** quiser.  
**Erika Miwa Takahama:** essa era a minha ideia assim também.  
**Natan Rodrigues De Oliveira:** Não legal,  
**Erika Miwa Takahama:** Acho que funcionaria muito mais fácil,  
**Henrique Luiz Sousa:** Uhum. Não,  
**Erika Miwa Takahama:** mas é,  
**Henrique Luiz Sousa:** legal.  
**Erika Miwa Takahama:** a gente vai discutindo.  
**Natan Rodrigues De Oliveira:** gente.  
   
 

### 00:22:32

   
**Natan Rodrigues De Oliveira:** Então, bom, bom demais. Então, acho que a gente tá alinhado e essa visão de tornar as coisas realmente independentes ali e orquestráveis, acho que vai de encontro com que vocês estão discutindo aí em cima no upstream. Beleza? Tá, eu vou eu vou escrever o textinho, então, terminar aqui, vou mandar o link do drawo. Eu acho que toda a equipe tá. Se não tiver eu coloco lá no naquele nosso arro, tá? Aí todo mundo dá um bizu. Valeu, gente.  
**Henrique Luiz Sousa:** Valeu. Eu tenho um ponto rápido também.  
**Erika Miwa Takahama:** Оп. M.  
**Renata Dias Batista:** Так.  
**Henrique Luiz Sousa:** O Al Otávio lhe procurou aqui. Eles estão automatizando um fluxo eh acho que é de formalização para permitir que ocorra de forma mais rápida ali o o envio ali, a análise dos contratos, né? E ele trouxe a necessidade, do nosso lado, de um end point, que ele pudesse que ele pudesse listar quantos contratos um CNPJ teve, né? E aí é uma necessidade ali relacionada ao consignado, né? Então tem a pessoa que toma o empréstimo e tem a empresa que é que é um participante, né?  
   
 

### 00:23:56

   
**Henrique Luiz Sousa:** E eles queriam saber o volume de contratos desse CNPJ. Aí eu comecei uma a a entender um pouquinho melhor ali o fluxo com ele, mas confesso que eu não gosto muito de de criar esse end point dentro de contracts, né? É uma é um pedido para criar gargalos aqui do nosso lado, mas eles têm esse problema. Aí eu vou bater um papo um pouco mais detalhado ainda com ele, entender um pouquinho mais e depois eu divido com vocês o problema e a gente bater um papo sobre caminhos de solução para isso também.  
**Natan Rodrigues De Oliveira:** Beleza. Só um contexto aí, ô Henrique. Eh, esse esse esse o\*\*\*\*\* eu acho que ele é de BPA, né? Uma coisa assim,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** eh, BP,  
**Henrique Luiz Sousa:** é.  
**Natan Rodrigues De Oliveira:** né? Uma coisa assim. Eh, não. Então,  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** esse esses assuntos eles já chegaram lá em BSP, eh, tanto quanto a gente tava e até mesmo agora.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** A Miriam, inclusive, queria uma reunião comigo e com o TAP para discutir algumas coisas um pouco mais eh um  
   
 

### 00:25:00

   
**Henrique Luiz Sousa:** Uhum. Aham.  
**Natan Rodrigues De Oliveira:** pouco mais de dentro ali do do banquinho, principalmente, porque o Gabriel tava de férias. Mas qual que é o ponto? A gente já tem um processo de automação,  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** de aprovação de contratos lá no lá em banking. Inclusive a gente vê o resultado da política de assinatura que contracts dispara, né? E aí, como lá tem um histórico de do pessoal automatizar algumas coisas, sem falar conosco, acessar tip links e fazer algumas caquitas, eh, a gente tem que tomar bastante precaução, tá,  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** com com esse ponto. Mas beleza, como aqui aqui do nosso lado não tem questão de pagamento, né, só mesmo uma visualização, a gente pode até pensar numa query do metabase, assim, se ficar OK para eles, né, muito mais fácil do que trabalhar com end point.  
**Henrique Luiz Sousa:** Uhum. Eh, ele tinha comentado que tinha alguma questão de performance ali, né? Eu não não sei bem se era no Metabase. Eu tinha sugerido até ele ir pro Ridesh ali, pra plataforma de de replicação, né?  
   
 

### 00:26:04

   
**Henrique Luiz Sousa:** Mas eh essa questão de performance seria um problema para eles. E ele falou que a rolometria não é muito em média do acho que são os 200 contratos por dia, né? Mas pode crescer bastante, pode no futuro virar um problema, né?  
**Natan Rodrigues De Oliveira:** Sim. Não. Então, mas essa essa mesma latência que ele sofre no metabase,  
**Henrique Luiz Sousa:** Mas  
**Natan Rodrigues De Oliveira:** a gente também sofriria no backend, porque a gente usa mongo e o nosso mongo não foi construído ali com muitos índices.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Acho que esse é o ponto principal e até seria difícil,  
**Henrique Luiz Sousa:** Sim.  
**Natan Rodrigues De Oliveira:** né, fazer um índice dentro de um de uma de uma coluna que tem um Jason B ali dentro, né, tem uma estrutura complexa, tal, que é o que a gente usa  
**Henrique Luiz Sousa:** Uhum. Sim, sim.  
**Natan Rodrigues De Oliveira:** geralmente.  
**Henrique Luiz Sousa:** É, eh, aí só tem um ponto. Eles estão usando N8 N, né? Eu não sei se se eles teriam já conector para pro metabase e tal,  
**Natan Rodrigues De Oliveira:** Hum.  
**Henrique Luiz Sousa:** mas boa, boa. Acho que pode ser um caminho sim.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Beleza. Aí eu vou bater um papo ainda com ele, com o Eduardo Costa também e eu compartilho, na abro uma trad. Valeu, gente.  
**Natan Rodrigues De Oliveira:** Valeu, gente. Falou. Okay.  
**Renata Dias Batista:** Tem mais, gente.  
**Maicon Barbosa Fiuza:** Valeu,  
**Erika Miwa Takahama:** Valeu, pessoal. Yeah.  
   
 

### A transcrição foi encerrada após 00:27:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
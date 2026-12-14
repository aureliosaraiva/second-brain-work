# **ð Observações**  

 dez. 9, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMTBUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?usp=drive_web&tab=t.zbnims76fll4) 

  
  

### **Resumo**

Revisão de crédito alinhou regras temporárias com isolamento de lógica no backend e exclusão do orquestrador.  
  
**Tratamento Temporário de Grey Zone**  
Processamento da análise de crédito aplicará temporariamente a regra de identificar leads para reclassificá-los. Abordagem permite prosseguir sem alterar o orquestrador imediatamente.  
  
**Abordagem Intermediária de Liberação**  
Microorquestração completa ficará reservada para o novo step, mantendo apenas a regra de Grey Zone. Validação de backoffice existente foi removida para seguir rota padrão.  
  
**Centralização da Lógica de Crédito**  
Regras foram centralizadas em classe dedicada para reutilização sem exigir alterações em múltiplos locais. Tarefa anterior será cancelada para ajustes na análise.

  
  

### **Decisões**

## **Alinhada**

  - **Tratamento de Greyzone para leads remanescentes** A step atual de análise de crédito adotará temporariamente a regra para tratar leads já aprovados que passaram anteriormente pela mesa como Greyzone.
  - **Adiamento da adequação do orquestrador** A adaptação do orquestrador para a nova step automática de crédito foi postergada para uma iniciativa posterior.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Ajustar análise de crédito: Implementar a lógica de análise de Grayzone na etapa de análise de crédito, garantindo que o sistema identifique se o lead já passou pela mesa de crédito anteriormente e retorne o status de Grayzone, mesmo se a política retornar aprovado.
  - \[Gustavo Bertolino\] Atualizar status do subrecurso: Alterar o status do subrecurso de análise de crédito para Grayzone quando a condição de Grayzone remanescente for detectada.
  - \[Gustavo Bertolino\] Gerenciar tarefas: Cancelar a tarefa atual de flexibilização da regra de análise de crédito e criar uma nova tarefa refletindo as mudanças combinadas.
  - \[Gustavo Bertolino\] Atualizar equipe: Comunicar a equipe sobre as mudanças na estratégia de análise de crédito e a nova abordagem para o status de Grayzone.
  - \[Vinicius Rodrigues\] Desenvolver nova etapa de análise: Implementar a nova etapa de análise de crédito automática, incluindo as regras de alçada e os dados do BACEN.

  
  

### **Detalhes**

**Tratamento Temporário de Grey Zone na Análise de Crédito**: Gustavo Bertolino e Vinicius Rodrigues discutiram se deveriam incorporar a mudança de status para Grey Zone diretamente no step de análise de crédito e no subrecurso, ou se Gustavo Bertolino continuaria forçando a verificação de abertura de mesas de crédito no fluxo. Vinicius Rodrigues explicou que o orquestrador deve ser indiferente a essa lógica, propondo que o processamento da análise de crédito aplique temporariamente a regra de identificar leads que já passaram pela mesa anteriormente e reclassificá-los como Grey Zone. Como o orquestrador já sabe reagir ao resultado de Grey Zone direcionando o lead para a mesa de crédito, essa abordagem permite que Gustavo Bertolino prossiga sem alterar o orquestrador imediatamente ([00:00:24](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.lxhy3kf8cz4y)).

-----

**Abordagem Intermediária para Liberação de Renda e Validação de Backoffice**: Vinicius Rodrigues apresentou uma alternativa intermediária na qual a microorquestração completa fica reservada para o novo step, mantendo apenas a regra simples de Grey Zone remanescente no step atual de análise de crédito. Isso permite que Gustavo Bertolino libere a renda enquanto Vinicius Rodrigues cuida das regras de alçada e de dados do BaaS em um novo step. Consequentemente, Gustavo Bertolino concordou em remover a validação de backoffice existente, permitindo que seu fluxo siga a rota padrão de derivação para a mesa, com a lógica de proposal no backend verificando o histórico de passagens pelo backoffice independentemente do status ([00:02:38](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.vy04mjcn259u)).

-----

**Isolamento de Regras e Prevenção de Precedentes na Regra de Crédito**: Gustavo Bertolino concordou com o caminho proposto porque evita dependências em relação à mudança para o step automático e às regras de alçada, que Vinicius Rodrigues resolverá separadamente ([00:04:31](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.r93j2779r9mq)). Vinicius Rodrigues ressaltou que a discussão surgiu de uma tentativa inicial de flexibilizar a regra de análise de crédito, o que poderia abrir um precedente indesejado para forçar limites no meio do fluxo ([00:05:30](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.2hyvvbvb53md)). Em vez disso, o fluxo deve se adaptar às restrições impostas pelo recurso, o que significa que Gustavo Bertolino atualizará o step de análise de crédito para detectar Grey Zones remanescentes, alterando o status de aprovação para Grey Zone e atualizando o status do recurso de análise de crédito da LAP para preparar a atuação da mesa ([00:04:31](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.r93j2779r9mq)).

-----

**Divisão de Tarefas e Exclusão de Adaptações no Orquestrador para o PR Atual**: Gustavo Bertolino confirmou que implementará a conversão para Grey Zone e a atualização do status do recurso de análise de crédito, enquanto Vinicius Rodrigues desenvolve o novo step automático contendo as regras de alçada e de dados do BaaS ([00:06:30](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.rbjb1t7x5hg8)). Em relação à adaptação do orquestrador para aguardar o step automático, Vinicius Rodrigues e Gustavo Bertolino concordaram em excluí-la do PR atual, visto que a regra mais simples de Gustavo Bertolino será concluída antes. Gustavo Bertolino pontuou que separar essa alteração evita complicações com change IDs e garante um rollout mais seguro ([00:07:28](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.kcmxzff7uft8)).

-----

**Centralização da Lógica de Crédito em Classe Dedicada**: Vinicius Rodrigues recomendou centralizar todas as regras de crédito em um método ou classe dedicada para que o fluxo principal e outras chains, como a edição de placa, possam reutilizar a mesma lógica de crédito sem exigir alterações em múltiplos locais ([00:08:28](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.qidbgul0zbps)). Gustavo Bertolino confirmou que essa refatoração já foi concluída em um PR anterior, no qual todo o bloco de análise de crédito com derivação para a mesa foi extraído de um método privado do workflow principal para uma classe pública dedicada, mantendo o change ID original ([00:09:30](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.fmf6wk7lrryb)) ([00:11:18](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.qwo0m7l1i6u1)). Vinicius Rodrigues validou a arquitetura, e Gustavo Bertolino encerrou afirmando que cancelará a tarefa anterior, criará uma nova para os ajustes na análise de crédito, atualizará o lado do orquestrador e alinhará com a equipe ([00:12:03](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?ouid=108913238464406425154#heading=h.3o9cfspsz7nt)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=z787FljD4QpC1WSfWQgJDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 9, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:24**

  

**Gustavo Bertolino:** E aí, Vine?

**Vinicius Rodrigues:** Opa, e aí, tudo bem?

**Gustavo Bertolino:** Beleza? Eh, que que que você acha ali da estratégia, cara, de já colocar o GRON ali para pro step de crédito análises, a mudança ali do status do subrecurso? E aí do meu lado, eu poderia continuar forçando pra mesa com aquela mesma verificação se teve algum alguma abertura de de mesas de crédito em algum momento do fluxo e aí se teve ele forçaria pra mesa. Ou eu poderia olhar, Ou eu poderia também olhar o status de Grayzone pro step automático ali.

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** Aí,

**Vinicius Rodrigues:** A ideia era que o orquestrador fosse indiferente disso,

**Gustavo Bertolino:** porque Угу.

**Vinicius Rodrigues:** porque se a se a gente levar para dentro da step credit análise a lógica de verificar se o le já passou pela mesa anteriormente e para então responder com Grezonen, porque na verdade a regra é essa, né? Como a política ela não vai, ela não vai ser adequada agora para responder Greyzone, se ela já respondeu Greyzone anteriormente, como é feito na esteira antiga, a própria política já tem essa lógica.

  
  

### **00:01:36**

  

**Vinicius Rodrigues:** Aí a gente combinou de trazer isso pro nosso lado. Então o que que a gente pode fazer? Quando a gente for processar o resultado da da análise de crédito, a gente vai ter que aplicar essa regra temporariamente, que é ele foi aprovado, mas eu vi aqui que ele já passou pela mesa anteriormente. Então, na verdade não é um aprovado, é um GR zone. Eu interpreto como Greyzone. Então, o orquestrador hoje ele hoje ele já sabe reagir ao ao GR de análise de crédito. Que que ele faz? Ele, opa, deu GRON. Eu vou aqui pela pelo pela na direção de levar o lead paraa mesa de crédito. Então pro Então para você teria indiferente,

**Gustavo Bertolino:** Verdade. Entendi.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** indiferente.

**Vinicius Rodrigues:** Exato. E aí o orquestrador não precisa saber disso. A step já a gente adiciona aí sobre o rollout, né? Eh, inicialmente eu tava propondo ali de já do seu fluxo já se basear na nova step de de análise de crédito, só que aí você teria que esperar meu teria que esperar eu eu implementar fazer tudo para você então conseguir liberar renda.

  
  

### **00:02:38**

  

**Vinicius Rodrigues:** Mas e aí a alternativa intermediária é eu dei a a microorquestração completa vai ficar só para nove stepen tudo que a gente falou hoje cedo, né?

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Mas a regrinha, essa regrinha só do GRON remanescente, que é o lead que já passou pro GR Zone antes, tudo bem a gente fazer isso na na step de credit análisis, nesse step atual, porque a regra é simples. E o orquestrador não precisa mudar porque ele já sabe reagir a Grzone. E aí eu ganho. Aí fazendo isso, você já libera renda e eu já eu já em contrapartida já tô olhando para essa mini orquestração que a gente vai fazer na nova step, né, que também vai ter a regrinha de de grisone remanescente. Mas além disso tem todas as outras regras, né, que é o alçada e que é a regra de alçada basicamente que é o que que também precisa do

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** barcar baseado nessa dívida. Mas enfim,

**Gustavo Bertolino:** Não é, entendi. Porque se for assim, eu retiro aquela validação lá de se já teve step de backoffice e aí o meu fluxo ele seguiria o mesmo fluxo de derivação pra mesa que existe hoje lá para para uma primeira para uma

  
  

### **00:03:40**

  

**Vinicius Rodrigues:** isso e inclusive a lótica que a gente pode levar pro pro

**Gustavo Bertolino:** primeira passada, né?

**Vinicius Rodrigues:** backend pode ser similar que você tava pensando em fazer no orquestrador, que é esse lead já passou pela step de backoffice, cara? dependente do status. Se se pingou um step backf ali no na no no histórico, eu sei que ele passou pela mesa. E essa essa regra já ela já ela já é forte naturalmente, né? Porque ela se até ela só nasce nesse contexto que o L teve que passar pela mesa de crédito.

**Gustavo Bertolino:** Mas aí o backend você fala que absorveria seria proposal. Eh,

**Vinicius Rodrigues:** O eh propos é porque só é

**Gustavo Bertolino:** proposal, né? Porque depois a gente vai ter uma outra discussão que é a se vai ficar em long futuramente, né?

**Vinicius Rodrigues:** é mas é daí eu acho que esse escopo é

**Gustavo Bertolino:** Aí é outro escopo.

**Vinicius Rodrigues:** exato

**Gustavo Bertolino:** Beleza, cara. Acho que podemos seguir assim. Então eu acho que é o melhor caminho,

**Vinicius Rodrigues:** isso.

  
  

### **00:04:31**

  

**Gustavo Bertolino:** porque aí eu não fico esperando a sua a sua a gente não fica preso a questão de mudar o step para automático lá, porque eu acho que isso aqui vai dificultar,

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** então melhor tirar fora. E aí a questão da alçada, a gente também não fica preso a isso, porque aí você resolve isso separadamente,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Vou seguir minha vida aqui sozinho. Inclusive você pode absorver essa questão da step de create análisis, né, dela saber olhar GRON remanescente, que é uma regra muito simples, né? Você só tem que garantir que depois que você trata o resultado da análise de crédito, que você ainda tem que antes antes de aprovar olhar para essa questão. Pô, na verdade é um aprovado, mas é um grayzone porque já passou pela mesa e aí muda tudo, né? Porque o você vai, em vez de você atualizar o status da de cratis para para proved, você atualiza para greayon, porque agora é um grayzone, a gente interpretou como grayzone e o recurso cred análise da LAP, ele também vai assumir o status grezone, que aí já prepara ele pra mesa assumir, né?

  
  

### **00:05:30**

  

**Vinicius Rodrigues:** Porque hoje eh a questão começou justamente por isso. Eu vi sua tesca ali que tava tentando flexibilizar a regra do credit análisis. Eu falei:

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** "Opa, mas aí acho que não é legal esse esse sobrecurso conhecer step. Então tem alguma coisa errada no nosso fluxo que a gente tá precisando flexibilizar a regra aqui porque a gente não conseguiu fazer isso do nosso lado e aí a gente precisou mexer na outra ponta. Então a gente garante isso, né, que a gente não precisa alterar nada no credit análisis, no no recurso, porque a gente vai orquestrar o nosso fluxo para atender as regras que ele impõe, né, que é você uma vez uma vez aprovado você não mexe mais. Aí se você entender, se você entende que é um GRON na verdade, então lá atrás você já assume o status de Grayzone. Mas você não pode inferir isso no meio do caminho e forçar o Grayzone no recurso porque você flexibilizou a regra, sabe? E aí isso pode criar um precedente da de pessoas forçarem isso sempre que quiserem alterar o algum limitador.

  
  

### **00:06:30**

  

**Gustavo Bertolino:** Hum. Tá. Então, deixa eu entender. Eu vou ter que fazer essa parte do do de tornar gray zone ali, só pra gente ter essa esse step de crash análisis como como um indicador ali de que de fato deu greayone, por mais que ele tenha voltado eh a prova de da política.

**Vinicius Rodrigues:** Exado.

**Gustavo Bertolino:** E eu também vou mudar o status do recurso credit análise, certo?

**Vinicius Rodrigues:** Isso,

**Gustavo Bertolino:** Pronto.

**Vinicius Rodrigues:** isso,

**Gustavo Bertolino:** Aí isso vou tocar enquanto você toca a questão da alçada com o novo step.

**Vinicius Rodrigues:** isso. Eu vou fazer a exato.

**Gustavo Bertolino:** Tá, tá, entendi.

**Vinicius Rodrigues:** Eu vou eu vou vou pegar a as regras que já existem na step atual, levar e aí replicar pr para essa nova step, né, que é a que tem o sufixo automático, com a diferença que ela vai ter esse esse detalhe a mais do da alçada e é da alçada, né, porque é só isso que falta no nesse step atual, alçada e dados do bassen. Eu

**Gustavo Bertolino:** Tá. E aquele aquela adaptação no orquestrador, então, de ele já ficar esperando ali o automático.

  
  

### **00:07:28**

  

**Gustavo Bertolino:** Fora?

**Vinicius Rodrigues:** isso isso e como como você vai terminar a sua muito mais muito mais bem não bem antes, né? Mas você vai terminar antes porque a regra mais simples. Eh, a gente deixa para essa iniciativa a adequação do do orquestrador, né? saber fazer o rollout entre a step antiga e a step nova,

**Gustavo Bertolino:** É porque não,

**Vinicius Rodrigues:** porque a gente vai lá

**Gustavo Bertolino:** porque aí acho que seria interessante até deixar separado do dos peres de agora eh mesmo que seja só um refector, porque ele ele inevitavelmente vai precisar de um change aí de novo ali, né? Eu acho que seria o mais seguro,

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Sim, sim.

**Gustavo Bertolino:** Então, talvez nem vale a pena colocar nesse PR de agora,

**Vinicius Rodrigues:** Ah, não,

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** não, não. Também concordo que não precisa. Mas no seu,

**Gustavo Bertolino:** Tá.

**Vinicius Rodrigues:** no teu per no teu perde agora você já tá eh Eh,

**Gustavo Bertolino:** É, eu já tava pelo menos preparando alguma coisa ali, né? Do tipo, ah, ali no execute proposal, onde tem a lógica ali do de startar o aquele aquela cadeia de crédito, né?

  
  

### **00:08:28**

  

**Gustavo Bertolino:** ou do com backoffice ou sem o backoffice, que éí que que que é quando deriva direto para proposal planeia uma preparação, sabe? Do tipo, ah, eh, vai ter os dois steps e aí vai ter um um vai ter um controle por change ID ali,

**Vinicius Rodrigues:** Hum. É,

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** é, eu acho que isso não precisa, mas a centralizar as regras de crédito num método, numa chain, eu acho que já já ajuda, porque aí sua o fluxo principal vai chamar esse esse mesmo método. essa mesma, esse esse mesmo recurso e a tua chain também. E outras chains que vão nascer,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** como a de edição de placa, também vai chamar esse mesmo esse mesmo método de crédito, né? Porque senão o que que eu vou ter que fazer? Se a gente não centralizar, eh, eu vou ter que eu vou ter que eh mudar a a o orquestrador principal. Eu também vou ter que mudar sua chain, porque ela também trabalha com crédito e outras chains que podem surgir, né? Então é legal a gente centralizar tudo num lugar só.

  
  

### **00:09:30**

  

**Gustavo Bertolino:** É porque assim, ó, já tem já tem extraído para um uma classe à parte essa eh esse bloco todo aqui de de análise de crédito com com a derivação paraa mesa. Ô, ô, Vini, veja só aí. Você tá falando de fazer uma uma separação, uma extração ainda mais ampla disso aqui,

**Vinicius Rodrigues:** Isso é porque essa aí, ó, deixa eu, deixa eu, deixa eu lembrar essa aí.

**Gustavo Bertolino:** ó. Porque aí, só para te recapitular, esse crédit análise com backoffice, que é justamente a a cadeia de de derivação paraa mesa, ela ela estava antes no workflow principal como método privado. Aí o que que eu fiz?

**Vinicius Rodrigues:** Perfeita.

**Gustavo Bertolino:** E um dos PRs aqui, eu eu fiz esse refactor, que é basicamente tirar ele daqui da como método privado aqui do workflow principal e passar a a fazer ele morar numa classe eh dedicada onde ele tenha onde ele passe a ser público, sabe? O método aqui principal.

**Vinicius Rodrigues:** Mhm. Não,

**Gustavo Bertolino:** Então isso já foi feito. Aí o que você tá dizendo é fazer um um passo um passo além aqui da dessa dessa extração.

  
  

### **00:10:37**

  

**Vinicius Rodrigues:** não, não é. Então, é porque eu achei que esse do backoffice era só ele era só a parte da cadeia que reagia ao GRone. Mas é, mas não é só isso, né?

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** É tudo não.

**Gustavo Bertolino:** ó, é tudo,

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** ó.

**Vinicius Rodrigues:** Ah, não.

**Gustavo Bertolino:** Tá vendo?

**Vinicius Rodrigues:** Ótimo. Mas aí sua chamando esse método.

**Gustavo Bertolino:** Minha já chama quando precisa,

**Vinicius Rodrigues:** Ah, não. Perfeito.

**Gustavo Bertolino:** quando quando precisa fazer a quando for quando for reanálise por alterar o a situação lá,

**Vinicius Rodrigues:** Ah, não.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Ótimo. Então, então já tá um passo adiante.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Essa é a centralização que a gente tava discutindo hoje mais cedo.

**Gustavo Bertolino:** Pronto. Pronto,

**Vinicius Rodrigues:** Tudo de creche tá aqui.

**Gustavo Bertolino:** vin certificar com você,

**Vinicius Rodrigues:** Fechou. Ah,

**Gustavo Bertolino:** com você,

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** porque assim, eh, essa extração e essa separação já fiz em um dos perrs meus que foram pra frente,

**Vinicius Rodrigues:** Boa,

  
  

### **00:11:18**

  

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** boa. Legal.

**Gustavo Bertolino:** já meio que antecipando esses cenários, tipo outras cadeias vão precisar reutilizar também a a cadeia de de crédito com com mesa, sabe?

**Vinicius Rodrigues:** Perfeito. Não. Ótimo. É isso aí,

**Gustavo Bertolino:** Pronto, pronto,

**Vinicius Rodrigues:** cara.

**Gustavo Bertolino:** perfeito.

**Vinicius Rodrigues:** E aí, então lá no aqui no flow principal. Ah, tá atrás desse team Jadia aí ainda, né? Não, mas tipo, não tem problema não. É só, é só porque o Rollout precisava dele ali, não. Beleza. Mas foi tu que adicionou esse aí?

**Gustavo Bertolino:** É esse do backoffice

**Vinicius Rodrigues:** Esse ID.

**Gustavo Bertolino:** aqui

**Vinicius Rodrigues:** Isso. Esse aqui, ó. Esse tinid da linha 352 ou ele já existia?

**Gustavo Bertolino:** não, eu acho que já existia. Foi,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** foi o É o justamente o que você colocou para controlar.

**Vinicius Rodrigues:** eh, agora sim.

**Gustavo Bertolino:** a nova cadeia de de derivação paraa mesa,

**Vinicius Rodrigues:** Isso. Ah, não.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Perfeito. É isso aí.

  
  

### **00:12:03**

  

**Gustavo Bertolino:** Porque você que fez essa cadeia,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** só que ela tava como tava tudo encapsulado aqui dentro do próprio workflow principal. Aí que que eu fiz?

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Eu mantive o change ID para não ter quebra aqui, né?

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** E aí extraí todo esse método aqui de esse bloco, né, de análise de crédito com a derivação paraa mesa, tudo para uma para uma classe pública,

**Vinicius Rodrigues:** p\*\*\*\*. É isso aí.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** É isso aí. Perfeito.

**Gustavo Bertolino:** Pronto.

**Vinicius Rodrigues:** Não. Beleza. Boa. Fechou.

**Gustavo Bertolino:** Tá. Fechou, cara. Eu vou criar a tarefinha lá, então, de mudar essa lógica lá no Credit Análisis. Eh, já só atacando ali a questão de eh sa ele ele entender quando teve uma uma derivação paraa mesa e tendo eu já retorno o Grey Zone para esse status, por mais que tenha voltado a proveed da política, mudo também o status do do subrecurso e aí vou atacar,

**Vinicius Rodrigues:** sobre recurso,

**Gustavo Bertolino:** vou ajustar também aqui o o a cadeia aqui do lado do orquestrador,

**Vinicius Rodrigues:** não. Boa. Perfeito.

**Gustavo Bertolino:** beleza?

**Vinicius Rodrigues:** Daí aí só aí essa tesca que que foi a que eu te indaguei ali, tu vai alterar tu vai alterar a descrição ou vai ou vai cancelar?

**Gustavo Bertolino:** Ah, eu vou vou cancelar e vou criar outra para não pro até para não se perder ali,

**Vinicius Rodrigues:** É. Boa.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** É verdade.

**Gustavo Bertolino:** E aí vou vou atualizar o pessoal lá também para eles ficarem na mesma página.

**Vinicius Rodrigues:** Vamos, fechou. Valeu,

**Gustavo Bertolino:** Beleza, V?

**Vinicius Rodrigues:** pô. Valeu, G.

**Gustavo Bertolino:** Valeu,

**Vinicius Rodrigues:** Até mais.

**Gustavo Bertolino:** cara. Até mais.

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** Yeah.

  
  

### **A transcrição foi encerrada após 00:13:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
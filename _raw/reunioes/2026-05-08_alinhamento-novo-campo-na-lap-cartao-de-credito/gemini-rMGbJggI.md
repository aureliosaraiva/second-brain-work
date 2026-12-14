# ð Observações  

 mai. 8, 2026

## Alinhamento - novo campo na LAP (cartão de crédito)

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [André Nery](mailto:andre.nery@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Alinhamento - novo campo na LAP (cartão de crédito)](https://calendar.google.com/calendar/event?eid=NmIwNjY3OTY0czJvOWp1Yzg4MWpmdTd1NnYgYW5kcmUubmVyeUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?usp=drive_web&tab=t.cpi4o1fy4s9m) 

  
  

### Resumo

Reunião definiu nova estrutura de dados via atributos distintos para garantir elegibilidade de cartão e latência.  
  
**Problemas de elegibilidade Lap**  
Discussão identificou falhas na persistência de dados de elegibilidade causando erros de sincronia no contrato. Decisão foi criar 3 atributos separados na Lap para opt-in, pré-elegibilidade e elegibilidade final.  
  
**Otimização de latência sistêmica**  
Processos lentos de verificação como KYC impactavam a experiência do usuário na esteira. Equipe acordou que a remoção do KYC reduzirá significativamente o tempo de resposta do sistema.  
  
**Orquestração e ajustes técnicos**  
Definido que a execução da política final será acionável via endpoint. Ajustes na integração com Transunion serão necessários para acomodar os novos campos definidos na estrutura da Lap.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Criar Atributos: Definir e criar 3 novos atributos na LAP (Opt-in, pré-elegibilidade, resultado final de elegibilidade).
  - \[Aurelio Saraiva\] Enviar Proposta: Enviar proposta de estrutura de atributos para criação.
  - \[Aurelio Saraiva\] Criar Tarefa: Criar tarefa no orquestrador para definir ordem de execução da política final.
  - \[André Nery, Anderson Goncalves Alves\] Discutir QYC: Levar o tópico de rodar QYC (Know Your Customer) para discussão em equipe.
  - \[André Nery\] Falar com Marcelinho: Conversar com Marcelinho na segunda-feira para detalhar complexidade e eventos necessários para agilização.

  
  

### Detalhes

  - **Discussão da Elegibilidade de Cartão de Crédito em Lap**: André Nery iniciou a discussão sobre a necessidade de adicionar um novo campo na \*Low Application\* (Lap) para persistir o resultado da elegibilidade de cartão de crédito. O campo de elegibilidade existente está sendo usado em dois momentos: para motores (política AC) e para armazenar o resultado da elegibilidade para uso posterior, o que está causando problemas de sincronia, especialmente quando o contrato é gerado antes do resultado final da política. A solução proposta é evitar quebrar o contrato para "motores" e, ao mesmo tempo, persistir o resultado da elegibilidade para o processo da \*Business Service Provider\* (BSP) e a lógica de cartão de crédito.
  - **\*\*Diferenciação entre \*Opt-in\* e Elegibilidade\*\***: Aurelio Saraiva buscou esclarecer a diferença entre a aceitação do cliente (\*opt-in\*) e o resultado da elegibilidade do cartão. Ana Lucia esclareceu que a elegibilidade é um pré-requisito para mostrar a oferta na tela ([00:01:36](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.2y4uxipk8us)), embora André Nery tenha afirmado que, atualmente, a oferta é liberada para todos, e o filtro de elegibilidade ocorre posteriormente, para determinar se o cliente pode ou não ter o termo de adesão ([00:02:38](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.dcxfh838fa4w)).
  - **Distinção entre Pré-Elegibilidade e Elegibilidade Final**: Foi confirmado que existem múltiplas verificações de elegibilidade, sendo uma pré-elegibilidade inicial (que atualmente verifica a idade do veículo dentro da política AC) e uma elegibilidade final. Ana Lucia detalhou que a elegibilidade final, que garante 100% de certeza sobre o cartão, só ocorre após a conclusão da jornada do \*auto equity\* e a execução de várias políticas, incluindo a política de contrato e a política final de cartão ([00:04:56](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.3ehn221gvum5)). Eduardo Costa e Aurelio Saraiva concordaram que, pelo que entenderam, existem duas elegibilidades que precisam ser salvas em locais distintos e usadas em momentos diferentes do fluxo ([00:05:58](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.kply01myu5k9)).
  - **Necessidade de Três Parâmetros para Contrato**: A discussão levou à conclusão de que três critérios devem ser verdadeiros (\*true\*) antes de emitir o contrato de cartão para o cliente: o \*opt-in\* do cliente, a pré-elegibilidade inicial e a elegibilidade final (obtida antes da emissão do contrato) ([00:07:17](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.5813lt3u6adm)). A leitura de um único parâmetro de elegibilidade resultou em problemas, como o envio do \*BSP Contracts\* antes que o resultado da elegibilidade assíncrona estivesse disponível, o que levou à emissão de contratos de cartão para clientes não elegíveis ([00:05:58](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.kply01myu5k9)).
  - **Riscos e Tempo de Execução da Política Final**: Aurelio Saraiva levantou preocupações sobre o tempo de execução da política final antes de enviar o contrato para o BSP, questionando a duração e a probabilidade de travamento, o que poderia bloquear o cliente na esteira do \*auto equity\* ([00:07:17](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.5813lt3u6adm)). André Nery explicou que, atualmente, são realizadas outras análises, incluindo o \*Know Your Customer\* (KYC) e a criação de pessoa na Pomelo, e que a aprovação no KYC da Pomelo é usada para marcar a elegibilidade como verdadeira ou falsa ([00:08:22](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.4p4x9jqoidan)). O tempo médio de resposta com o KYC e outras etapas era de 15 a 20 segundos, mas poderia levar até dois dias se caísse em uma "zona cinzenta" (\*gray zone\*) ([00:09:21](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.18nnvzn9erxk)).
  - **Proposta para Reduzir a Latência**: Ana Lucia sugeriu que, se a equipe estiver disposta a remover o KYC da esteira inicial e assumir o risco (para evitar o cancelamento posterior de contratos), a própria criação do usuário na Pomelo também poderia ser removida desse momento, o que reduziria significativamente o tempo de impacto e a latência de 20 segundos mencionada por Aurelio Saraiva. André Nery concordou que a remoção do KYC reduziria consideravelmente o tempo, já que a criação de pessoa era rápida, e o KYC era o principal fator de demora ([00:10:22](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.sd63y1b86m7k)).
  - **Definição de Novos Atributos na Lap e Orquestração**: Aurelio Saraiva propôs a criação de três novos atributos na Lap para salvar o \*opt-in\*, a pré-elegibilidade e o resultado final ([00:11:37](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.m9nufasfxx8g)). Foi estabelecido que o resultado da execução da política final deve ser um processo "acionável" (\*triggable\*) pelo lado da Lap, e não rodar automaticamente, permitindo que a execução seja orquestrada e movimentada para momentos diferentes no fluxo ([00:12:47](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.qc88vq882uta)). André Nery confirmou que já existe um \*endpoint\* disponível para acionar a elegibilidade, e que a remoção do KYC e da criação de pessoa faria com que o sistema apenas chamasse a política e emitisse os eventos necessários ([00:13:59](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.cbq2zm5xjfur)).
  - **Integração de Dados com a Transunion**: Eduardo Costa apontou que as três novas informações de elegibilidade e \*opt-in\* exigirão que a Transunion altere o contrato do \*driver\*, pois o contrato atual não pode representar as três informações separadamente. Aurelio Saraiva questionou a necessidade de acionar a Transunion a cada novo campo na Lap, sugerindo a criação de "pacotões" de campos para requisitar as mudanças ([00:19:35](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.rvodbv4b4elk)).
  - **Uso e Remoção do Process ID na Lap**: Eduardo Costa e André Nery discutiram o uso da lista de \*process IDs\* atualmente existente no nó de cartão de crédito na Lap ([00:16:20](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.pc8vqeb4mi8e)). André Nery e Anderson Goncalves Alves afirmaram que essa lista não está sendo utilizada pelo lado do cartão de crédito, sendo usada apenas para fins de auditoria e vinculação de processos internos da equipe de cartão ([00:21:07](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.n2nw1tm3kxop)). A remoção da lista da Lap foi levantada, já que não é usada pelo fluxo da aplicação ([00:22:23](https://docs.google.com/document/d/1LCsBM2GWNzraag_VVc4FlOIHIwFB2ptAARBrMGbJggI/edit?ouid=108913238464406425154#heading=h.yb85m5eu8u19)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9rk7sTI7Eh2uLiE774SqDxIROAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 8 de mai. de 2026

## Alinhamento - novo campo na LAP (cartão de crédito) - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Aí a gente depois eles já acompanhe.  
**André Nery:** Beleza.  
**Aurelio Saraiva:** Ло.  
**Ana Lucia:** T  
**André Nery:** Oi, Nelu, tudo bom? Boa. Marquei essa agenda porque eu eu abri lá no no canal, né, a discussão sobre adicionarmos mais um campo ali na Lap, né, para para persistirmos a política ali de o resultado da elegibilidade do cartão de présto, né, pra gente conseguir fazer a geração de contrato e tudo mais. Porque hoje, atualmente, aquele campo de eleg tá sendo utilizado em dois momentos. ou para motores quando roda a política C e ele tem uma pré-elegibilidade lá que é elegível ao cartão e por necessidade do time de motores, eles encontraram naquele campo eh eles colocaram lá naquele campo o resultado dessa elegidade para utilizar mais à frente das políticas. Mas contudo aqui mais à frente este quando a gente chega lá no contrato, a gente faz o o a jornada no contrato, a gente tem um um probleminha ali de de sincronia, porque às vezes quando chegar na BSP ainda a política não rodou, mas como tá populado ali como true, eh o contato segue à frente sem o resultado da elegibilidade de fato. Aí a gente estava discutindo aqui também com o time e tudo mais, uma forma da gente tentar não quebrar o contrato, né, como tá para motores e e a gente persisti fato o resultado da eletividade que a gente fez ali para pr pra BSP e para toda a nossa lógica a seguir ali em cartão de crédito.  
   
 

### 00:01:36

   
**André Nery:** Aí eu queria teria com você também a tipo a complexidade do mais e qual caminho a gente poderia seguir também.  
**Aurelio Saraiva:** Tá. Deixa eu ver se eu entendi. Eh, a gente tem duas informações eh relacionadas a cartão ali, né? Uma é o team do cliente dele aceitar ou não o cartão. É isso? Não, eu eu tenho essa opção de rejeitar essa opção, né? Me confirma também na Lu, né? Ou seja, independente.  
**André Nery:** E  
**Aurelio Saraiva:** Eh, e a outra opção é eu tenho o resultado da elegibilidade, né? Então eu posso ter divergência aqui. Então o cliente pode talvez ter dado optim, não sei se é o cenário aqui, tá? Mas o cliente pode ter dado optim, mas ele não tá marcado como não elegível, né? ou  
**Ana Lucia:** Na verdade,  
**Aurelio Saraiva:** hã,  
**Ana Lucia:** eu entendo que não.  
**Aurelio Saraiva:** não.  
**Ana Lucia:** A eligibilidade, me corrige aí, André, se eu entendi errado. Ela é inclusive um pré-requisito para mostrar ou não na tela de oferta o a questão do cartão, certo?  
   
 

### 00:02:38

   
**André Nery:** Hoje não,  
**Ana Lucia:** Ah,  
**André Nery:** hoje a oferta a gente liberou, a ideia é a gente liberar para todo mundo ver o cartão e aí na elegibilidade a gente fazer o filtro se ele de fato  
**Ana Lucia:** não.  
**André Nery:** merece ou não ou merece ou não, se ele pode ou não ali ter o termo de adesão e e futuramente contratar o cartão.  
**Ana Lucia:** Não,  
**André Nery:** M.  
**Ana Lucia:** mas o que eu tô dizendo assim, ó, na hora de montar a tela de oferta tem políticas que rodam. Se eu não me engano, na AC tem um critério de cartão que tá rodando lá dentro, que é o que coste o iselegá. Certo? Eu fiquei com a impressão de que, aí talvez o Anderson consiga ajudar a gente, mas que um critério para montar a informação de cartão na tela de oferta é se o cliente isegible, que hoje a única coisa que ele tá olhando é a idade do veículo na política, porque Autoecity aceita até 17 anos o veículo e para cartão só 15. Então, se a pessoa coloca no leador um veículo que tem entre 15 e 17 anos, ele avança em autot, mas ele já não é elegível a cartão. É isso ou não?  
**André Nery:** Boa.  
**Ana Lucia:** Ou a gente não tá olhando pro elegible na hora de trazer essa informação mesmo?  
   
 

### 00:03:59

   
**André Nery:** Não estamos olhando eh pelo até que eu tinha conversado com a Gabi, a ideia era mostrar para todo mundo mesmo e na política de elegibilidade lá de fato de cartão de crédito, que ia aí aí sim a gente mandava o contrato ali se o cliente poderia assinar o termo de adesão do cartão ou  
**Ana Lucia:** É que nesse caso o L não é elegível,  
**André Nery:** não.  
**Ana Lucia:** entendeu? Então a gente nem deveria mostrar porque se o veículo dele tem entre 15 e 17 anos, ele não é elegível.  
**André Nery:** Uhum.  
**Ana Lucia:** Mas beleza, o fato é, temos este momento que a gente tem um retorno de uma  
**Aurelio Saraiva:** M.  
**Ana Lucia:** pré-elibilidade de cartão que tá rodando dentro da AC, certo? E é um parâmetro. O cliente segue na ele vê lá. Outra coisa é o optin, tá, Orlio?  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** O optin é outro parâmetro.  
**Aurelio Saraiva:** Sim. Optim. Só isso. Optin opt é o primeiro parâmetro da tela de oferta e é o resultado da elegibilidade é outra informação.  
**Ana Lucia:** Isso. A elegibilidade sai da C.  
**Aurelio Saraiva:** M.  
**Ana Lucia:** Outra coisa, o cliente aceitou, não aceitou.  
   
 

### 00:04:56

   
**Ana Lucia:** Aí o cliente passa a jornada toda de auto equity, fecha a pasta, né? Fecha lá, né, a pasta, né, Andra? Fechou a pasta, roda uma política que roda hoje, que eu não lembro o nome, acho que é política de contrato,  
**André Nery:** Isso.  
**Ana Lucia:** que verifica até se o perfil do cliente é ouro ou não e etc. Depois roda política de cartão. Quando roda a política de cartão é que a gente tem 100% de certeza de que aquele cliente vai sair com um cartão ou não. É só nesse momento.  
**Aurelio Saraiva:** Tá. Então eu tenho, pera aí, eu tenho opt in,  
**Eduardo Costa:** Ok.  
**Aurelio Saraiva:** tá? Optin, opt out. Eu tenho eh elegibilidade e eu tenho resultado se o cartão foi liberado ou não foi liberado.  
**Ana Lucia:** é uma pré-elibilidade e uma elegibilidade de A elegibilidade mesmo tá rolando lá no  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** final,  
**Aurelio Saraiva:** Vai rolar no final?  
**Ana Lucia:** mas é como se fosse uma pré-elegibilidade.  
**Aurelio Saraiva:** Sim. Assim, assim, assim como a política de contrato,  
**Ana Lucia:** M.  
**Aurelio Saraiva:** né? Ou seja, na verdade é, eu rodei a C, né, com uma com uma análise do cliente, mas eu só vou rodar por contrato no final.  
   
 

### 00:05:58

   
**Aurelio Saraiva:** Então eu tenho três momentos aqui em tá. Eh, Edor, deixa o Edu falar primeiro  
**Eduardo Costa:** Não,  
**Aurelio Saraiva:** aí.  
**Eduardo Costa:** eu eu ia comentar algo parecido, que pelo que eu entendi, a gente tem duas elegibilidades, né? E a gente precisa ter isso salvo em lugares diferentes, porque isso é usado em momentos diferentes e afeta o fluxo. E aí hoje do jeito que tá lá no contrato tá um pouco confuso, o jeito que tá sendo salvo e tudo mais. Acho que por isso a discussão de rediscutir isso.  
**Ana Lucia:** Que que tá acontecendo? a gente lê o único, a gente tem só um parâmetro de elegibilidade. Então o cliente entra, a gente roda a C, fala true. Só que se ele percorre e depois na outra política esse esse critério fse pode acontecer e aconteceu nos nossos testes até em  
**Aurelio Saraiva:** Угуm.  
**Ana Lucia:** produção de a gente já ter disparado o BSP Contracts e aí BSP Contracts ainda tá com status doelible through do primeiro porque o segundo ainda é assíncrono, não chegou o resultado. E aí a pessoa que não era para sair com um contrato de cartão, sai com um contrato de cartão na lista de documento de Besp. Yeah.  
**Aurelio Saraiva:** Tá, entendi.  
   
 

### 00:07:17

   
**Aurelio Saraiva:** A gente vai precisar dessa informação para gerar o contrato. O contrato já vai ter informação no cartão.  
**Ana Lucia:** Aí a ideia dos meninos é separar, né,  
**Aurelio Saraiva:** политика.  
**Ana Lucia:** André? pelo que eu entendi, a gente ter do eh trê, na verdade hoje tem dois, o opt in opt out, o isable e na verdade quebrar em três, porque aí quando chega na política de quando chega na emissão do contrato, o is elegible do começo tem que ser true, o optin tem que ser true. E a elegibilidade final antes da emissão do contrato também tem que ser true. Se esses três parâmetros tiverem true, eu mando o contrato de cartão pro cliente. Sen não eu não mco.  
**Aurelio Saraiva:** Tá aqui. Aí, beleza. Aí tem uma uma outra dúvida. Então, tecnicamente, a gente tem que executar uma política antes de mandar paraa BSP o contract, certo? Eh, quanto tempo essa política ela leva para para rodar? Eh, qual que é a probabilidade de travar,  
**André Nery:** Ой.  
**Aurelio Saraiva:** né? Por que que eu pergunto isso, né? Porque senão a gente vai ter ali na, por exemplo, imagina sua esteira, tá?  
   
 

### 00:08:22

   
**Aurelio Saraiva:** Eu tô liberando para todo mundo, tá? Aí a última etapa da de da esteira é dados de bancário, basicamente, tá? Eh, aí depois de aceita etapa de dados bancários, né, passou o dados bancários, validou ali, eu vou ter que rodar uma política e esperar o resultado antes de seguir de cliente, ou seja, eu ter que bloquear o cliente até essa etapa, né? Só pra gente saber os riscos aqui de disso, né? Se já provavelmente já foi mapeado, né? Mas eu só queria entender, né?  
**André Nery:** Sim, hoje hoje fazemos ainda umas outras análises que é além do da política de fato que chamamos de motores, que é o QIC, a criação de pers lá na Pomela e tudo mais para ir depois que tudo isso der certo, aí a gente popula lá o campo de elég, então é uma junção assim. Então, se deu certo lá na Pomelo, se foi aprovado no QIC da Pomelo, a gente vai lá e e aí marca como elegible, true ou false.  
**Aurelio Saraiva:** Tá. E se a Palmelo, se a Palmelo tiver fora do ar,  
**André Nery:** Então,  
   
 

### 00:09:21

   
**Aurelio Saraiva:** o que que eu faço? Eu sigo com a esteira de normal.  
**André Nery:** isso. Então o se ele tiver fora, a gente é o que o tá ali com a ideia de tirar ele dessa parte do da parte  
**Aurelio Saraiva:** Угуm.  
**André Nery:** da da parte da elegibilidade e aí seguir só com a criação de persona, de fato de elegibilidade de cartão pra gente não ter um ter não demorar tanto ali paraa resposta popular. Geralmente ali, tipo para para em média ali para para pich e tudo mais era de 15 a 20 segundos. Então, porque acho que tem uma resposta, acho que até Pomelo também falou que que para retornar ali sobre o que o IC com o que o IC incluído era uns 15 segundos por aí, mas eles poderiam demorar até dois dias também se caísse num greay zone.  
**Anderson Goncalves Alves:** M.  
**Aurelio Saraiva:** Tá. Legal.  
**André Nery:** Então,  
**Aurelio Saraiva:** Não, legal. B, bom saber isso aí. Bom, assim, eh, só pra gente depois mapear, tá, na Lu aí para um ponto mais assim, eh, vale a pena colocar ali, né? Mas eh ainda assim 20 segundos parece bastante coisa, tá?  
   
 

### 00:10:22

   
**Aurelio Saraiva:** Eh, para executar isso pode bloquear toda a esteira de de autocket, né? O le time pode ser alto, né? E aí a gente precisa pensar o que que a gente faz nos casos de de fall depois aí,  
**André Nery:** Mas  
**Aurelio Saraiva:** né? e até time out de desse tipo de  
**André Nery:** é, mas esperamos que eh tirando o QYC, esse tempo possa reduzir bastante,  
**Aurelio Saraiva:** situação.  
**André Nery:** porque o o maior tempo que demorava ali era o QYC, porque a criação de person era rápida, para pomero e tudo mais E o que eu que demorava um pouquinho mais de tempo para ter resposta. Tirando essa fluxo e fazendo em um outro momento, ele fica mais rápido aí. Então não geria tanto impacto assim.  
**Aurelio Saraiva:** A gente fez depois com atividade, sabe? A gente precisa levar isso. É bem crítico esse ponto.  
**Ana Lucia:** Além do que o IC, eu acho que vale a gente depois lá, André e Anderson, levar pro time pra gente conversar, porque o grande ganho de rodar o QYC ainda no momento que o cliente tava na esteira de autoer, na verdade, o grande ganho de de adiantar as coisas com a pomelo era o QYC, para evitar da gente gerar um contrato, o cliente assinar e depois quando a gente criar esse usuário na Pomela e rodar o QIC lá, eles negarem nesse cliente e a gente ter que cancelar esse contrato de cartão.  
   
 

### 00:11:37

   
**Ana Lucia:** E aí os as implicações jurídicas que isso poderia dar a gente ter falado que ele já tem o cartão,  
**Aurelio Saraiva:** Угуm.  
**Ana Lucia:** mas a gente não consegue criar o cartão para ele e tudo mais. Mas uma vez que a gente já tá pensando em tirar o que o IC e assumir esse risco, pelo menos nos primeiros até a gente ver, a própria criação do usuário poderia sair também do lado da Pomelo, porque a gente só tá criando esse usuário na Pomelo para poder rodar o QYC. Se a gente não vai rodar o QC, eu não preciso criar o usuário nesse momento. Então eu tiraria duas coisas que reduziria o tempo de impacto aqui no que o Aurélio tá falando.  
**Aurelio Saraiva:** Tá? Eh, beleza.  
**André Nery:** M. Yeah.  
**Aurelio Saraiva:** Vamos lá pro ponto, tá? Eh, vamos fazer o seguinte, então. V dentro da lap, então vamos criar o os três atributos ali, tá? um para salvar o, um para salvar a pré-elibilidade e outro para salvar o resultado final ali, tá? Eh, e aí eu já mando lá na na descri uma uma proposta da estrutura de para criar lá, tá? Aí um outro detalhe é que eh estava salvando a informação da política ali, tá?  
   
 

### 00:12:47

   
**Aurelio Saraiva:** Eh, a gente tem que ver, tecnicamente a gente não precisa salvar informações da política. Tá? As políticas elas são recuperáveis, né? Eh, se for preciso em qualquer momento. O que a gente só precisa ver do lado de vocês é o que que vocês estão mandando de externo ID para executar política, que precisa ser a LAP, o Lapidi, né? Então, se for o Lapedi, a gente consegue rastrear e a gente vai aparecer em todo momento, tá? Tanto para eh para todas as políticas que você executar, tá? Aí isso já vai vincular automaticamente aquela operação. O último ponto é que eh a execução dessa desta política final que cria personina pomelo ali assim, eh a gente precisa que isso seja eh trigável pelo nosso lado, ou seja, não pode rodar automaticamente, tá? Então assim, aí a gente vai precisar que você disponibilize algum end point na estrutura de cartão, tá? Que a gente vai passar lá pedir, coisa assim e assim e aí começa todo o fluxo do lado de vocês ali para rodar essa política e fazer esse processo, tá? Por quê? Porque a gente precisa orquestrar isso aí no no orquestrador.  
   
 

### 00:13:59

   
**Aurelio Saraiva:** Eu vou ter que criar uma tarefinha lá que eu vou dizer, ó, em que momento, né, a gente vai executar isso aqui, porque isso vai permitir com que a gente brinque de movimentar essa essa execução para momento diferente e experimentar situações diferentes ali, tá? Aí só esse ponto aí,  
**André Nery:** Boa. Esse boa esse ponto é sobre ali a nova experiência de auto,  
**Aurelio Saraiva:** tranquilo.  
**André Nery:** né, para trigar ali noquestrador de de LAN, né?  
**Aurelio Saraiva:** Isso. Aham.  
**André Nery:** Boa. Eu já tinha conversado com o Marcelinho sobre isso ontem e hoje de manhã eu conversei com ele e hoje temos esse ind point que  
**Aurelio Saraiva:** Угу.  
**André Nery:** disponibiliza que é um point ali de process e tudo mais que aciona elegibilidade. Então se retirarmos o ali o o que o IC e o e o e o person que é que é um step que a gente colocou, a gente fez um esquema e colocou esses steps para el desrodarem assincronamente. Então, se a gente removermos, ele só vai chamar a política e aí vai e já vai emitir os eventos ali que era necessário pr para pr para seguir, porque a gente já faz o update na LAP e aí a gente poderia já emitir o evento ali que o Marc falou que seria necessário emitir um evento.  
   
 

### 00:15:05

   
**Aurelio Saraiva:** Ah, fechou então.  
**Ana Lucia:** Ah, mas eu pera aí,  
**Eduardo Costa:** Yeah.  
**Ana Lucia:** me perdi nesse ponto se a gente tá É porque eu tô entendendo que tem duas formas da  
**Aurelio Saraiva:** B  
**Ana Lucia:** gente dar o start da criação das coisas na no fornecedor referente a cartão. Hoje tá, hoje a gente tá reagindo a um evento da BU para lá dentro.  
**André Nery:** Não, hoje autoec chama ump de criticar em autofi. Aí ele chama para gente rodar a a elegibilidade.  
**Ana Lucia:** Pronto. Aí no tio B da Nova Esteira, tua proposta, Oral, como é que é?  
**Aurelio Saraiva:** Acho que é a mesma ali continua igual ali.  
**Ana Lucia:** Ah, tá.  
**Aurelio Saraiva:** Eu tava imaginando que é que esse processo de que vai ser rodava magicamente dentro de de da estrutura de cartão, né? Não,  
**Ana Lucia:** Ah,  
**Aurelio Saraiva:** só pra gente garantir que a gente consegue chamar eh definir a ordem de execução no orquestrador,  
**Ana Lucia:** então tá.  
**Aurelio Saraiva:** né?  
**André Nery:** Perfeito. Então, o fluxo, como a gente desenhou hoje, estruturou, já atende a a nova esteira. Então, é só ligar. Eu acho que a única coisa que eu tava até conversando com eles é eh emitir o evento que eles precisam ali para fechar o step da LAP relacionada à credit card.  
   
 

### 00:16:20

   
**André Nery:** Então, então acho que tu vou conversar segunda-feira com Marcelinho para ver o a complexidade, quais são os eventos, pra gente já tentar agilizar isso ao máximo possível.  
**Aurelio Saraiva:** Tá legal.  
**Eduardo Costa:** Ô André, ali na entidade de low application que você tava sugerindo, eh, por que que hoje a estrutura do processos que também teria uma elegibilidade, eu entendo que a última elegibilidade, né, a mais garantida. Por que que hoje é uma lista? A gente pode ter várias interações ali de análise. Ele pode ter mais um processo.  
**André Nery:** Não tenho contexto sobre, foi o Sérgio que que estruturou, mas ali a gente faz um o no caso seria para ser uma lista de ids deles, do que rodou ali. Então a gente coloca ali o ID do process, se eu não me engano, que que deu o resultado da elegibilidade e tudo mais. E se fosse necessário acrescentar algum outro ID ali para de cartão de crédito tudo mais e aí você incrementando. Não sei se é isso, mas eu posso dar uma olhada, uma pesquisada. A gente coloquei um bad, aí eu te passo  
**Eduardo Costa:** Tá, eu não lembro hoje se tá como um objeto ou uma lista. Eu tinha lido, eu ter dito que era uma lista, mas talvez acho que é uma análise única,  
   
 

### 00:17:32

   
**Anderson Goncalves Alves:** Assim,  
**Eduardo Costa:** né?  
**Anderson Goncalves Alves:** pelo que eu que eu vi da estrutura de process, ele é uma lista também aqui para dentro aqui dentro de criat car,  
**Eduardo Costa:** É. M.  
**Anderson Goncalves Alves:** mas porque dentro do processo, a gente pode estruturar vários processos, né? A gente pode ter processos em paralelos ou processos que são dependentes, tá? Então, Sérgio criou isso justamente pra gente conseguir controlar eh dependendo do formato que a gente quiser, a gente consegue eh alinhar os processos e determinar como eles são dependentes entre eles. Mas eu acho que essa estrutura acabou indo para lá também, né?  
**Aurelio Saraiva:** Eh, qual estrutura de Não,  
**Anderson Goncalves Alves:** De process.  
**Aurelio Saraiva:** não,  
**Anderson Goncalves Alves:** Essa de process.  
**Aurelio Saraiva:** de process a gente não vai colocar na lap, né? Esse daí, tá? Por quê? Porque esse negócio é muito interno dentro do de cartão,  
**Anderson Goncalves Alves:** Ah,  
**Aurelio Saraiva:** sabe? Não faz muito sentido. E aí salvar também a política ali também na Láp também não faz muito sentido, porque a gente também consegue recuperar, né?  
   
 

### 00:18:29

   
**Aurelio Saraiva:** A gente só precisa garantir que as políticas sejam sejam sempre usado o externo edído da lap.  
**Anderson Goncalves Alves:** mas hoje ela tá indo nesse formato,  
**Aurelio Saraiva:** Aí a gente tem uma estabilidade,  
**Anderson Goncalves Alves:** né? Hoje ela tá indo nesse formato de process, certo?  
**Aurelio Saraiva:** isso não internamente dentro de dentro de de cartão, né? E a estrutura de cartão tem o seu tem o seu próprio workflow, né?  
**Anderson Goncalves Alves:** Sim.  
**Eduardo Costa:** Aqui em Low Application já tem hoje uma lista de processos dentro de um credit card.  
**Anderson Goncalves Alves:** Então eu acho que é isso, tá replicado.  
**Eduardo Costa:** Aí a gente pode ver se continua ou não, porque tá tá dentro do controle aqui do que a gente tá usando, né?  
**Aurelio Saraiva:** E aí, ôedo? Eh, esses novos campos aí, a gente vai ter que avisar transôion para criar ou já tá automático?  
**Eduardo Costa:** Eh, isso você tá dizendo o quê? Pro driver da application.  
**Aurelio Saraiva:** Eh, porque se eles consultou essa informação através do da Lication,  
**Eduardo Costa:** É que assim,  
**Aurelio Saraiva:** né?  
**Eduardo Costa:** a gente tá dizendo que são três informações diferentes, né, que é o inin, o primeiro nível de elegibilidade e o segundo.  
   
 

### 00:19:35

   
**Eduardo Costa:** Hoje no contrato que foi definido com a Transunion, eu não tenho como representar as três informações. Então, se tiver que apresentar um atributo novo, sim, a gente vai ter que pedir para eles mudarem o contrato do  
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** driver.  
**Aurelio Saraiva:** a gente vai ter que acionar transô para cada vez que a gente colocar um campo novo na Lápis.  
**Eduardo Costa:** Sim.  
**Aurelio Saraiva:** E a gente já colocou vários desde da criação. A gente vai ter que fazer tipo pacotão ali assim,  
**Ana Lucia:** อ  
**Aurelio Saraiva:** tipo a cada a cada quarta de semana abrir uma requisição para eles. Olha, tá aqui um uma lista de  
**Eduardo Costa:** Eh,  
**André Nery:** Pedi pro Cláudio abrir em tempos em tempos.  
**Aurelio Saraiva:** campos.  
**André Nery:** Boa noite.  
**Eduardo Costa:** É. Tem uma delas que sim, acho que o primeiro nível de elegibilidade, mas eu não sei as demais. Assim, tá sendo usado hoje, né? Mas é Uhum. Aleluja.  
**Aurelio Saraiva:** de política já. Eles conseguem saber isso já. Não precisa a gente passar  
**Ana Lucia:** É, então é isso que eu fico só,  
**Aurelio Saraiva:** isso.  
**Ana Lucia:** entendeu?  
   
 

### 00:21:07

   
**Ana Lucia:** No máximo é um optim porque tudo bem, é uma ação do cliente na tela, mas o resto como já é rola em política, eu fico assim,  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** que que a gente precisa que eles via cheguem mais, enfim. M.  
**Eduardo Costa:** é que hoje uma política ela não consegue acessar um resultado anterior que ela teve. Ou vai ter que ser enviado ou ela vai ter que consultar num driver. Ela não, por mais que ela mesma tomou a decisão num outra política, ela não, não consegue reaproveitar isso.  
**André Nery:** Boa. O Edo já falou que que eu ia comentar sobre. Beleza? Então, ficou combinado que a gente vai ter que adicionar um novo campo ali no no nó de cred para essa elegibilidade.  
**Eduardo Costa:** Esse o que tem hoje lá que é uma lista de processos e grava um processid. Isso tá sendo usado hoje na L  
**André Nery:** Do lado de cartão de crédito. Não utilizamos.  
**Eduardo Costa:** application ali não usa.  
**André Nery:** Não utilizamos. Você você sabe, Anderson?  
**Anderson Goncalves Alves:** Tava escrevendo uma coisa aqui quando eu tô falando, não peguei. Qualquer  
**André Nery:** O process ID que a gente precise ali na lap,  
**Anderson Goncalves Alves:** dúvida?  
**André Nery:** ela tá sendo utilizado em algum fluxo?  
   
 

### 00:22:23

   
**Anderson Goncalves Alves:** Ah, não. Eu acho que só dentro a gente usa ela só dentro do nosso contexto de cartão.  
**André Nery:** Boa e a gente já tem nas nossas bases, né? A gente já consegue recuperar.  
**Anderson Goncalves Alves:** Isso.  
**André Nery:** Então na lápis acho que ficou ali mais questão de de auditoria mesmo,  
**Anderson Goncalves Alves:** Essas vários para vincular,  
**André Nery:** mas não Uhum.  
**Anderson Goncalves Alves:** né? Para amarrar.  
**Eduardo Costa:** É,  
**Ana Lucia:** Ô André,  
**Eduardo Costa:** mas para saber se a gente quiser tirar a lista.  
**Ana Lucia:** eu eu voltei aqui para te roubar. Eu entrei na outra agenda e foi só nós estamos esperando o André aqui e tal.  
**André Nery:** Oh, caramba.  
**Anderson Goncalves Alves:** contestação. É  
**André Nery:** Beleza,  
**Anderson Goncalves Alves:** verdade.  
**André Nery:** eu vou entrar Anders. Depois eu atualizo com você do da conversa.  
**Anderson Goncalves Alves:** Tá bom. A gente conversa linha assim,  
**Aurelio Saraiva:** Beleza,  
**André Nery:** Senhores,  
**Aurelio Saraiva:** eu respondo na trad lá também.  
**André Nery:** muito obrigado.  
**Aurelio Saraiva:** Valeu, gente.  
**Anderson Goncalves Alves:** gente. Até mais. M.  
   
 

### A transcrição foi encerrada após 00:23:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
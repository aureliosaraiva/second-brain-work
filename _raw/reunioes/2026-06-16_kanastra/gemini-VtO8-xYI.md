# ð Observações  

 jun. 16, 2026

## Kanastra

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Leonardo Luciano Da Silva](mailto:leonardo.silva1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com)

Anexos [Kanastra](https://calendar.google.com/calendar/event?eid=NGNqbzQ0NmQxcjg3NGY3bHVscXQ0dGIxY2IgZmFiaW8ubWFyZ3VsaWVzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?usp=drive_web&tab=t.4fmli8rf8ekp) 

  
  

### Resumo

Reunião de otimização operacional focada na automação via API e na eliminação de processos manuais ineficientes.  
  
**Otimização da operação contratual**  
O objetivo é implementar um fluxo contínuo via API para evitar invalidações completas por erros individuais. A transição elimina a dependência de fotos estáticas defasadas e reduz o trabalho manual.  
  
**Automação e processos internos**  
A equipe planeja migrar fluxos de planilhas para sistemas integrados e mitigar inconsistências internas. A automação das despesas contábeis é prioritária para corrigir falhas significativas de faturamento.  
  
**Implementação e cronograma técnico**  
A operação automatizada com certificados digitais em nuvem será implementada gradualmente até o final de agosto, priorizando a integração com o fundo Canastra. Integrações complexas como Bbank exigirão desenvolvimentos adicionais.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Analisar fluxos: Estudar o mapeamento BPMN no Miro e a documentação detalhada dos processos de funding e sessão.
  - \[Fabio Margulies\] Agendar reuniao Canastra: Verificar a agenda de Aurelio Saraiva e marcar uma conversa com Daniel Bast da Canastra antes das 16 horas.
  - \[Aurelio Saraiva\] Preparar perguntas: Elaborar questionamentos sobre as APIs e os fluxos de longo prazo para a reuniao de alinhamento com a Canastra.
  - \[O grupo\] Apresentar plano Ricardo: Desenvolver e apresentar um plano ao Ricardo com as solucoes para os 10 problemas identificados na integracao com NBank.

  
  

### Detalhes

  - **Objetivos e Escopo da Operação de Sessão**: Fabio Margulies apresentou o desejo de otimizar a operação de sessão de contratos da Creditas, visando reduzir o trabalho manual e a necessidade de realizar trocas constantes de arquivos. O objetivo central é implementar um fluxo onde erros em contratos individuais não invalidem a sessão completa, permitindo o prosseguimento dos demais contratos e garantindo retornos mais claros sobre as falhas ([00:02:11](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.8q6dcs5exneu)).
  - **Problemas com o Fluxo Atual de "Snapshot"**: Fabio Margulies detalhou um problema recorrente relacionado à "foto" das parcelas tirada às 9:30 da manhã. Como pagamentos ou renegociações podem ocorrer após esse horário sem a devida conciliação imediata, os dados da sessão tornam-se inconsistentes com a realidade do contrato, gerando retrabalho ([00:03:18](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.n2mzpvnyj8lu)).
  - **Integração Direta e Automatização**: A equipe debateu a necessidade de estabelecer uma conexão direta via API com os fundos. O intuito é garantir que pagamentos e renegociações sejam processados instantaneamente, eliminando a dependência de processos manuais e o risco de confiar em dados desatualizados no momento da sessão ([00:04:24](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.qo6h0xpl1dkh)).
  - **Gestão de Despesas e Auditoria**: O fluxo de despesas contábeis é tratado como um processo separado da sessão de contratos, porém, ambos dependem de dados consistentes. Fabio Margulies relatou que erros em consultas complexas manuais resultaram anteriormente em cobranças de valores 20% a 30% menores do que o devido, reforçando a urgência de automatizar a apuração dessas despesas ([00:05:20](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.oqwqpv2gc3fq)).
  - **Automação da Estratégia de Seleção**: Aurelio Saraiva e Fabio Margulies discutiram a criação de um "cockpit" de controle onde as regras de estratégia são definidas, permitindo que o sistema realize a seleção dos contratos de forma automática. Rafael Macedo complementou que, atualmente, a seleção já é realizada de forma automática e aleatória, sem interferência humana direta na escolha dos contratos ([00:07:22](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.ijsmc4jrqkma)).
  - **Mapeamento de Processos**: Leonardo Luciano Da Silva informou que existe uma documentação detalhada dos fluxos, incluindo mapeamentos em BPMN dentro do Miro e documentos SIPOC criados em setembro e outubro do ano anterior. Embora não cubram todos os ciclos infinitos de erros, estes documentos detalham as etapas de cada processo ([00:10:31](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.wh6n9ot23c81)) ([00:21:19](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.o7a6uuu9t35g)).
  - **Visão de Futuro e Fluxo Contínuo**: A equipe almeja uma operação contínua via API, onde a comunicação de contratos e parcelas ocorra contrato a contrato, em vez de depender de envios em lote. Essa abordagem permitiria maior flexibilidade e minimizaria o impacto de erros, tornando o processo mais resiliente ([00:11:31](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.7uergkk44vo6)) ([00:26:09](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.oqt58fjf1na)).
  - **Cronograma de Implementação e Rollout**: O planejamento prevê que o fluxo automatizado, incluindo a assinatura de termos via certificados digitais A1 em nuvem, esteja operacional até o final de agosto. O lançamento será realizado de forma gradual, fundo a fundo, priorizando a Canastra como o primeiro parceiro ([00:13:17](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.ive2hyvnusee)) ([00:27:12](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.oux8tcq565zy)).
  - **Complexidade da Integração com Bbank**: O processo com o Bbank é considerado um caso especial e mais complexo do que com outros administradores, como a Canastra ou o Daycoval. Foi identificado que o Bbank requer desenvolvimentos internos para comandos de sessão e governança, sendo necessários resolver 10 problemas prioritários antes de avançar nessa integração específica ([00:14:20](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.a7qkkxhxndfe)).
  - **Inconsistências em Processos Internos**: Leonardo Luciano Da Silva pontuou que, embora a integração externa seja relevante, cerca de 20% a 25% dos desafios advêm de processos internos que operam à margem das ferramentas oficiais. Problemas como calculadoras de serviço que não refletem a alocação correta de principal e juros, erros no cálculo de IPCA e a falta de registro do motivo de baixas em contrato precisam ser sanados internamente ([00:18:29](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.rsni3h4rgqhp)).
  - **Dependência de Planilhas**: Uma análise revelou que 50% do esforço do time é dedicado à manipulação de planilhas para gerenciar fluxos determinísticos. A migração desses processos para ferramentas sistêmicas é um fator chave para reduzir a manualidade ([00:24:39](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.3yrv59qz5w7b)).
  - **Próximos Passos e Alinhamento com a Canastra**: Fabio Margulies se comprometeu a agendar uma reunião com Daniel, da área de estruturação da Canastra, e com a equipe de tecnologia para discutir o plano de longo prazo. O objetivo é que essa reunião prepare o terreno para a apresentação de um plano evoluído ao Sérgio, marcada para sexta-feira, dia 26, às 8:30 ([00:29:10](https://docs.google.com/document/d/16d6Gnn7bheVBNiXDGp1Ervc4iVAAU89ag1AVtO8-xYI/edit?ouid=108913238464406425154#heading=h.liascmhheoda)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=oY2E2O6D_9cYj2RleST7DxIXOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 16, 2026

## Kanastra - Transcrição

### 00:01:13

  

**Aurelio Saraiva:** É margir.

**Fabio Margulies:** Meu controle tá muito lento aí. Agora

**Aurelio Saraiva:** É. E agora te

**Fabio Margulies:** foi.

**Aurelio Saraiva:** vejo.

**Fabio Margulies:** Esperar um minuto que chamei o Léo e o Rafa e tem muito conhecimento ali do do negócio.

**Aurelio Saraiva:** Uhum.

**Fabio Margulies:** Acho que eles podem ajudar.

**Aurelio Saraiva:** Legal. Eu tô reunindo o máximo de informação aqui já, tá? E para começar a desenhar, tá? Mas eu ainda tenho dúvida algum alguns fluxos, tá?

**Fabio Margulies:** É, não, vamos lá. E acho que bom dia, Rafa. E o Rafa ontem ele também tava falando com a Canácia sobre um pouco sobre os próximos passos. Rafa, desculpa, não consegui. Minha filha ligaram da escola que ela tava com febre, eu fui correndo para para um socorro, tá?

**Rafael Macedo:** Pode ficar tranquilo,

**Fabio Margulies:** que ela tá a

**Rafael Macedo:** Fábio. Não foi nada. Eita,

**Fabio Margulies:** cotite.

**Rafael Macedo:** o Ort é ruim,

**Aurelio Saraiva:** Eh,

**Rafael Macedo:** cara.

  
  

### 00:02:11

  

**Rafael Macedo:** Essa época aí.

**Aurelio Saraiva:** entendo, Fábio.

**Fabio Margulies:** Tá, tá, tá, Cotite. Mas o, mas vamos, vamos começando, Aurélio, acho que acho que o ponto aqui,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** confesso que nem sei exatamente o que que a gente deveria fazer eh aqui dentro da Creditas. Eu acho que o sonho é a gente ter uma operação com menos erros, sem necessidade de tratamento manual para executar sessão, para executar eh baixa, para executar renegociação, porque a gente fica fazendo troca de arquivos, né, para para tudo. Eh, ter retornos claros, né, do dos erros que aconteceram. Eh, de repente até quando a gente faz uma sessão, se um contrato tiver com erro, eh, a gente não tem que invalidar a sessão, sabe? a gente pensar alguma alternativa de que aquele contrato sai fora, né, e todo o resto permanece, porque senão p trabalho enorme, às vezes você vai, você perde tempo para tudo isso. E acho que um dos problemas que a gente tem aqui que acontece, não sei se isso ficou claro no material lá que você foi jogando na IA,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** mas é a ordem que a gente executa as coisas.

  
  

### 00:03:18

  

**Fabio Margulies:** Vou dar um exemplo, tá? Hoje, 9:30 da manhã, a gente vai lá e tira uma foto das parcelas que a gente quer fazer sessão. Mas algumas dessas parcelas talvez recebam pagamento, receberam pagamento ontem e ainda não foi conciliado ou tá no meio de uma renegociação e

**Aurelio Saraiva:** Угу.

**Fabio Margulies:** o reflexo tá acontecendo agora. Então, quando você vai fazer a sessão dessa parcela, tipo, ele já não condiz com aquilo que você tirou na foto, né? Eh, mas ao mesmo tempo a gente não pode ficar esperando o mundo perfeito porque a gente tem horários rigorosos para conseguir executar sessões. A gente tem que começar isso de manhã, senão não dá certo. Então, entendo eu aqui que se a gente tem uma conexão direta com qualquer fundo, com qualquer lugar e uma pagamento aconteceu ontem, a gente já sabe que aquela parcela foi paga ontem, né? O o financeiro vai acontecer hoje. Eh, como que a gente consegue baixar aquela parcela já o mais rápido possível? Porque eu e aí Rafa, pode me ajudar aqui, mas a gente é com o financeiro no dia seguinte, mas para ter certeza, certo? Porque se o Itaú falou que pagou, pagou, né?

  
  

### 00:04:24

  

**Fabio Margulies:** Ou não.

**Rafael Macedo:** É isso.

**Fabio Margulies:** É isso,

**Rafael Macedo:** Não, não muda,

**Fabio Margulies:** né?

**Rafael Macedo:** não muda.

**Fabio Margulies:** Não muda. Então, pô,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** ontem a gente já poderia já ter baixado essa parcela. Eh, putz, a renegociação, se o cliente pediu, será que a gente deveria então travar aquele contrato especificamente para concluir a renegociação antes da sessão? Então, será que a gente criar? Eu não sei se é melhor, tá? Depois a gente tem que pensar. a gente cria um bloque para esses contrários estão em processo de renegociação para que eles de fato não possam ir. Eh, então acho que é é são algumas coisas aí. Não sei o que que você viu das APIs que eles compartilharam.

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** Eh, ah, já tem bloque. Eh, eh, não sei, não sei o que que você tá pensando por aí, mas acho que é o ponto. É, hoje a gente tem uma atividade manual muito grande, tá? E, e, e, e é uma dor grande e além da atividade manual muito grande, a gente fica fazendo cross check o tempo inteiro por não confiar 100% naquilo que tá aparecendo para ser cedido, tá?

  
  

### 00:05:20

  

**Fabio Margulies:** inclusive, eh,

**Aurelio Saraiva:** Entendi.

**Fabio Margulies:** então é meio isso, o contexto, não sei se tem mais algum ponto,

**Aurelio Saraiva:** Não, legal. Eh, e aí só deixa rapidinho, ô Margolim,

**Fabio Margulies:** mas

**Aurelio Saraiva:** eh, e aquele ponto que a gente tava conversando em reunião com a canasta sobre, eh, despesa, ele entra aqui na na estrutura de fundo, aquela parte contábil de despesa ou só pra gente, isso aí é outro contexto. Isso não faz parte da parte de sessão em

**Fabio Margulies:** não faz,

**Aurelio Saraiva:** si.

**Fabio Margulies:** não faz parte de sessão, mas aí Rafa, me ajuda que é quem conhece no detalhe isso. Entendo que a gente precisa ter dados muito consistentes,

**Aurelio Saraiva:** Угу.

**Fabio Margulies:** operações que funcionem muito bem para que a gente consiga apurar de uma maneira bem melhor essas despesas. É um processo que vai rolar apartado, tá? Eh, isso assim, é simplesmente ter uma ferramentinha ali que você joga a despesa, sabe? Então, óbvio, a gente pode aprimorar se a gente tem que acontece aí, não sei se quais são todas essas despesas, são só referente agentes de cobrança ou se tem outras despesas, sei lá, às vezes tem reembolso que tem que ser feito, né?

  
  

### 00:06:26

  

**Fabio Margulies:** Se a gente tiver uma ferramenta um pouco melhor para fazer essa comunicação entre fundos, eh, imagino que isso já funcionaria. Mas quando a gente cobra o serviço de agente de cobrança, né, que a gente tem uma cobrança por boleto pago, parcela em atraso, um monte de coisa, se a gente tem dados consistentes, a gente poderia gerar isso de uma forma totalmente automatizada,

**Aurelio Saraiva:** Ah,

**Fabio Margulies:** que hoje é um Deus nos acuda,

**Aurelio Saraiva:** legal.

**Fabio Margulies:** porque fica coisa fora de querer roda na querer vai atrás, analisa o número, manda, ih, tá errado, não sei o quê. Eh, inclusive a gente tava cobrando tipo quanto? 20, 30% abaixo do que deveria, porque tava tinha um erro na query, juro, é uma query complexa para conseguir pegar e agora a gente teve que chamar ajuda de ideia para conseguir, entendeu? Então, n eh tem um monte de particularidades, mas entendo que isso é uma é uma é a parte de tudo que a gente tá falando. a gente tem um processo muito mais consistente,

**Aurelio Saraiva:** Uhum.

**Fabio Margulies:** isso tudo vai ser facilitado e a gente vai ter tempo para conseguir tratar e depois a gente evolui.

**Aurelio Saraiva:** Não, perfeito.

  
  

### 00:07:22

  

**Aurelio Saraiva:** Mais pra gente separar aqui para eu também não misturar os assuntos, né? Ou seja, é parte de sessão, é fluxo de de parcelas, né? Eh, despesa é um fluxo à parte, mas que ele funcionaria melhor se o nosso fluxo aqui tivesse mais redondo, né? Tá? Eh, eu acho que uma agulha eh você definiu ali no começo, né? A gente um pouco do do que a gente queria, né? Eu acho que a gente pode definir isso como talvez baseline, né? talvez do desse projeto que é como é que eu deixo todo esse processo de fund o mais automatizado possível, né? Onde talvez eu tenha ali o processo de eh humano somente para selecionar o que que eu vou quero vender, né? Em vez de eu entrar nos detalhes do eh em vez talvez de eu entrar no detalhe, né, do fluxo pós seleção, né? Tá, mudou.

**Fabio Margulies:** Eu fico feliz esse sendo do começo,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** porque o que vai ser vendido é tudo a gente define na estratégia, joga o que que a gente quer vender. E de fato assim, a estratégia ainda por enquanto é feito por humano, não sei até quando, que é o time do Luca Jampetri.

  
  

### 00:08:36

  

**Fabio Margulies:** Eh, mas a gente joga a regra e a seleção é automática. Tá. É, é, é, é bem isso, mas é, é esse o caminho. Or, vai lá,

**Rafael Macedo:** Não, só é adicionar que a seleção,

**Fabio Margulies:** Rafa.

**Rafael Macedo:** além de ser automática, ela também é aleatória, tá bom? Então não depende de nenhum humano escolher qual contrato deve ser encaminhado, tá bom?

**Aurelio Saraiva:** Ah, sim. Não, mas eh o que eu digo é que é que a gente tem a opção de Winqu, né, que a gente se leu só no filme, né? Me retorna, por exemplo, eh,

**Rafael Macedo:** Isso.

**Aurelio Saraiva:** 200 contrato, no máximo, um contrato de 100 milhões de autocket com ágil, sem ágil, né? Tem aquelas opções lá,

**Rafael Macedo:** É

**Aurelio Saraiva:** né, para para fazer a sessão, né?

**Rafael Macedo:** isso.

**Fabio Margulies:** É, a gente deveria colocar, a gente deveria colocar a estratégia e um agente vai lá e faz tudo isso no o

**Aurelio Saraiva:** Então,

**Fabio Margulies:** o mundo ideal. Você tem um cockpit ali, você tem um um fronte, você fala assim: "Preciso mandar essa semana 200 milhões de em contratos de auto para tal lugar, vindo de coloca as regras todas que ele vai fazendo." Mas,

  
  

### 00:09:36

  

**Fabio Margulies:** mas é, mas a ideia é essa,

**Aurelio Saraiva:** legal.

**Fabio Margulies:** Auréliia.

**Aurelio Saraiva:** Beleza. Eh, como é que a gente pode fazer para pegar um um fluxo hoje assim pra gente ver? OK, o contrato acabou de fazer um board, né, em FINOPs, né, e, OK, ele tá lá disponível para fazer fazer uma sessão, né? Eh, a gente tem algum documento dá para explicar como é que funciona todo esse fluxo até o processo de sessão? Porque eu sei o a parte macro, OK? a gente vai lá no GREC, né, seleciona os contratos, né, mas e depois manda o arquivo lá para eh pro fundo, né? Mas assim, as particularidades eu não conheço no detalhe,

**Fabio Margulies:** Onde,

**Aurelio Saraiva:** eu queria entrar um pouquinho mais a fundo nesses nesses workflow aí, né, mesmo que eles sejam manuais nesse momento, né,

**Fabio Margulies:** onde gera,

**Aurelio Saraiva:** onde gera,

**Fabio Margulies:** como que gera, como que manda,

**Aurelio Saraiva:** o que que a gente faz de checagem,

**Fabio Margulies:** por onde manda, se se faz check no meio do caminho,

**Aurelio Saraiva:** né?

  
  

### 00:10:31

  

**Fabio Margulies:** se tem, então por por onde passa. Não sei se a gente tem, a gente tem um desenho desse, eh, Léo.

**Leonardo Luciano Da Silva:** Eh, senhori, a gente tem um mapeamento que a gente fez eh no ano passado, em outubro, em setembro e outubro, com todas os fluxos etapa a etapa, tanto eh transcrito naquele material que compartilhei com você, como em BPMN também, em caixinhas, assim, eh, dentro do Miro, né? Eh, aí, eh, desenhado exatamente o fluxo de cada etapa. Única coisa que não tá ali é que como é um fluxo com bastante exceções e erros,

**Fabio Margulies:** Ah.

**Leonardo Luciano Da Silva:** a gente não está mensurado os loopings infinitos de erros, assim, só tá a os erros de forma mais sintética.

**Aurelio Saraiva:** Uhum.

**Fabio Margulies:** Acho que se compartilhar ajuda o desenho.

**Aurelio Saraiva:** Eh, sim.

**Fabio Margulies:** Aurélio,

**Aurelio Saraiva:** Eu você tinha compartilhado esse aí, eu cousei vários materiais,

**Leonardo Luciano Da Silva:** Sim,

**Aurelio Saraiva:** não sei se eu peguei esse daí, tá?

**Leonardo Luciano Da Silva:** sim. Eu tenho, eu compartilhei contigo eh todo esse mapeamento e também o meu mandou.

  
  

### 00:11:31

  

**Fabio Margulies:** que abrir o nível aqui, Léo,

**Leonardo Luciano Da Silva:** Tô tava até pegando aqui já.

**Fabio Margulies:** abre aqui. E aí, Aurel? Só, só colocando uma cerejinha do bolo aqui.

**Leonardo Luciano Da Silva:** Eh,

**Fabio Margulies:** De repente eu acho que às vezes é bom a gente mirar onde a gente quer chegar, mas, por exemplo, saindo da ECD, o meu sonho é assim, o contrato foi originado, imediatamente ele já vai pro fundo. Se a gente tá conectado por API, você vai mandando. Que a gente ia falar lá do fluxo invertido, não precisa inverter o fluxo. Se você vai mandando e a cada meia hora você recebe o Pix, você não consome caixa.

**Aurelio Saraiva:** Uhum.

**Fabio Margulies:** A gente precisaria o quê? de 1 milhão, 2 milhões de caixa, né? Se for pensar seja

**Aurelio Saraiva:** Sim. É, você tava na minha outras perguntas que eu ia comentar aqui também eu tenho uma tinha uma listinha de perguntas,

**Fabio Margulies:** aí.

**Aurelio Saraiva:** né? Se é eh o quanto que a gente consegue fragmentar o fluxo, né? É tipo de trabalhos aí, né?

  
  

### 00:12:22

  

**Aurelio Saraiva:** Tipo, eu posso mandar contratos em 10 em 10, em cinco em cinco, né? Porque para mim isso talvez isso minimizaria invalidação de sessão, sabe, grandes, né? Eu vou lá fazer uma sessão grande, aí deu um contrato que deu problema, tem que validar a sessão, tem que refazer ela e fazer o teu processo. Agora só tenho processos menores, né? Eh, eu tenho isso de forma contínua,

**Fabio Margulies:** conectado por API.

**Aurelio Saraiva:** né?

**Fabio Margulies:** Eu entendo que sim, se a gente fizer isso, porque você vai mandando aí as únicas pendências são automatizar as assinaturas dos

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** termos e que com a IDt que a gente tá implementando, isso vai ser automatizado, tá? Então não vai ter que ficar ninguém fupando ali para fazer para para assinar.

**Leonardo Luciano Da Silva:** Já vai nascer assim,

**Fabio Margulies:** E depois as liquidações quê?

**Leonardo Luciano Da Silva:** Fábio. Já vai, já vai nascer

**Fabio Margulies:** Não, provavelmente não.

**Leonardo Luciano Da Silva:** assim.

**Fabio Margulies:** Todo mundo vai precisar ter certificado A1. Vai ter gente que vai querer ainda fazer na mão para ter certeza que tá funcionando antes de parametrizar automação.

  
  

### 00:13:17

  

**Fabio Margulies:** Mas isso deveria ser muito rápido. Então em agosto a gente já deveria estar funcionando assim até final de agosto.

**Leonardo Luciano Da Silva:** Perfeito.

**Fabio Margulies:** E e aí depois tem que combinar com os administradores e com a bbank só a porque a gente vai vai aos poucos se plugando, né, por API não vai ser com todo mundo, né? Acho que a gente vai ter que fazer no rollout a eh fundo a fundo. Idealmente vai ser primeiro com a canasta, mas a gente tem que combinando com eles de ir fazendo eh as liquidações financeiras de tempos em

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** tempos. Não tô falando pr fazer a cada 15 minutos, meia hora, mas cara, fazer sei lá, três vezes de manhã e três vezes à tarde, sabe, de duas em 2 horas, às 9, às 11, às 13, às 15. E qual o horário? Se Porque teria que ser por Pix isso, né? 17 sabe 19, sei lá. Aí você, pô, você mata o

**Aurelio Saraiva:** Mas eh mas tinha uma um cenário,

**Fabio Margulies:** problema.

**Aurelio Saraiva:** Fábio. ah, não lembro se era um ano, um ano e meio, 1 ano e meio, dois anos atrás, né, que eu tinha visto ali o fluxo e tinha um cenário ali que eu tinha que mandar o arquivo do Knab manualmente pro

  
  

### 00:14:20

  

**Aurelio Saraiva:** fundo, né, via um FTP, o fundo validava manualmente esse processo, né, e tinha basicamente tinha uma pessoa que fazia a validação e depois ele respondia o e-mail falando os erros, né? Eh, OK. Eh, isso é só é só porque a gente não tá integrado por por API, mas teoricamente eu poderia fazer por API. ou é uma limitação do fundo, ou a gente vai ter fundos com limitações de eh de integração.

**Fabio Margulies:** Não, a gente a gente não deveria ter fundo com alimentação de integração. A gente paga para eles, a gente pode exigir. Eh, a gente não falou, a gente vai ficar com basicamente dois administradores, né, Rafa, que é Canastra e Daikoval, certo? Daikoval Barrangá, né? Porque ali é meio misturado ali, né?

**Rafael Macedo:** Mas eles têm a PI, viu, Fábio?

**Fabio Margulies:** que lá é que

**Rafael Macedo:** Acho que o que a gente teria mais dificuldade é o próprio bank, mas o restante

**Fabio Margulies:** o o bbank, o endankurélio até um caso à parte que eu acho que depois depois eu queria até puxar um papo, acho que a gente puxar um papo lá com Elisa, Paz, Moreira, eh, o Manu, pra gente falar que até que a gente tá falando ontem, porque a gente tá num tá numa ideia, ainda não tá batido o martelo de Angbank, da assim, o AngBank não tem mais as plataformas de gestão de carteira.

  
  

### 00:15:34

  

**Fabio Margulies:** Lá não tem mais sinc e função que a gente anda arquivo para jogarem dentro do função para home e sinca para para auto e consignado. É deles usarem as nossas ferramentas, usarem service para gestão de carteira. Cara, ela acontece, tá no mesmo grupo. A única coisa que eles precisariam é a PIs do lado deles para fazer a governança. Constrói alguma coisa lá do lado deles, um desenvolvimento em house para conseguir fazer comando de sessão,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** para acompanhar aquilo que precisa ser feito, eh, para levar todos os dados para paraa parte de controladoria, envio de cadooc 3040, 3044, seja lá todos os cadoc eles têm que mandar. Mas puxando as informações aqui, putz, pra gente chegar lá, a gente precisa fazer um monte de evolução do nosso lado também, tá? Eh, e aí até cheguei a falar com o Ricardo, Ricardo falou: "Tá bom, eh, eu entendo que a gente não bateu o martelo nisso tudo,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** mas você já tá me trazendo uma lista deuns 10 problemas ali que a gente precisa resolver, que serão pré-requisitos para, se a gente quiser dar esse passo e que são obrigatórios a gente fazer até para melhorar nossa vida com a Bank." Então,

  
  

### 00:16:34

  

**Fabio Margulies:** a gente vai apresentar um projeto, um plano pro Ricardo para falar qual que é o esforço de de correção dessas 10 desses 10 problemões que a gente tem, tá? a gente não tem ninguém alocado para fazer isso. Aí eu não sei se nessa modernização aqui que a gente tá construindo, se a gente deveria pensar unir os esforços, tem um programa hoje dedicado à otimização de sessão, se a gente não deveria juntar essa turma e sentar e de repente pensar

**Aurelio Saraiva:** Tá, mas essa essa essas mudanças 10 itens que você citou aí do do NBank aí,

**Fabio Margulies:** junto.

**Aurelio Saraiva:** né, eh isso abriria a possibilidade da gente encerrar no a SCD,

**Fabio Margulies:** Não, não, não. Sãoo, são dois, são dois assuntos separados.

**Aurelio Saraiva:** Não. Ah, tá.

**Fabio Margulies:** São dois assuntos

**Aurelio Saraiva:** Não, não, não, não,

**Fabio Margulies:** separados.

**Aurelio Saraiva:** não seria um um enable pra gente pra gente migrar, por exemplo,

**Fabio Margulies:** Não,

**Aurelio Saraiva:** a nossa operação, porque no final teoricamente eu poderia,

**Fabio Margulies:** não,

**Aurelio Saraiva:** né,

**Fabio Margulies:** não,

**Aurelio Saraiva:** tipo, eu poderia simplesmente tirar e CD e fazer a originação tudo via NB,

  
  

### 00:17:31

  

**Fabio Margulies:** não. Poder poderia.

**Aurelio Saraiva:** né?

**Fabio Margulies:** Eu eu não entendi direito que quando Sérgio e Érica, eu tava no papo, Sérgio Érica e o Lucas começa a conversar, às vezes para mim é grego, eles começam a usar um é muito difícil acompanhar,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** mas basicamente tem uma questão de alocação de despesas e de custos que incorreriam no banco, que seria pior. E também tem a questão da cobrança do ágil, porque hoje a gente cobra o ágil do banco. Então, para operação é bom isso, tá? Eh, se a gente origina pela pelo Bank, a gente não consegue cobrar o A. Como isso? Isso já traz um eh eh uma questão bastante grande ali de de receita. Eh,

**Aurelio Saraiva:** Угуm.

**Fabio Margulies:** mas acho que assim, eh, eu acho que a gente deveria conversar e esses essas 10 iniciativas que que eu coloquei lá, 10 pontos problemas que a gente tem, em teoria elas ajudam a até nessa conexão com os fundos, por exemplo, e com controladoria. E aí l você baixou a mão, mas depois você lemb arrumar calculadora de servicing que não fun que que não faz a a correta locação de principal juros.

  
  

### 00:18:29

  

**Fabio Margulies:** Eh, o IPCA que ele não tá sendo calculado da forma correta, então da divergência com os fundos, eh, motivos das baixas. Então, por exemplo, a gente conseguir ao lado de cada baixa colocar o motivo correto pelo qual ela foi baixada, porque se eu coloco o motivo da baixa correto e eu aviso o fundo, aviso o bank, eu minimizo a chance de ter um erro, porque ele sabe que ele tá recebendo um valor a menor e e inclusive vai poder salvar esse lado dele, porque eu tô dando desconto, foi uma negociação, foi uma decisão judicial, né, ou qualquer outro tipo de problema que pode ter. e tem uma série de pontos ali. Mas e então então é só é só colocando colocando mais isso. Então essa conversa partiu em paralelo, sabe? Eh, mas o mesmo desejo da gente melhorar essa integração com combank e com os fundos, tá? É que o banco é muito mais complexo,

**Leonardo Luciano Da Silva:** Eh,

**Aurelio Saraiva:** Sì, s Sì, sì,

**Fabio Margulies:** tá?

**Aurelio Saraiva:** sì.

**Leonardo Luciano Da Silva:** eu só eu só queria assim e dar um reforço sobre o a gente vem com BP fazendo um esforço para entender todos esses problemas na quebrar aí em caixas menores e entender de fato onde é a causa raiz.

  
  

### 00:19:34

  

**Leonardo Luciano Da Silva:** Eh, a integração, eu a minha percepção que ela é 20 a 25% do problema. a gente tem muito, muitos processos que foram sendo construídos, evoluídos, eh, e melhorando, enfim, que ocorrem à margem das ferramentas oficiais nossas,

**Aurelio Saraiva:** He.

**Leonardo Luciano Da Silva:** que é o service car. Então, assim, muitos processos ou ou até processos que t problema antes de chegar aqui, né, como eh colateral e tudo mais. Então,

**Fabio Margulies:** M.

**Leonardo Luciano Da Silva:** eh a gente tem um um trabalho bem grande eh eh interno antes de falar, pronto, agora agora a integração vai resolver, né?

**Aurelio Saraiva:** Sim, acho que a gente tem bastante consistência, por exemplo, esses pontos que o Margulho comentou aí, né? Eh, a calculadora de service não bate, então a gente precisa ajustar a calculadora, sabe? Isso não tem nada a ver com o fundo, sabe? Isso tem a ver com o nosso processo interno aqui da baixa correta com o motivo do do assim é uma é um recurso básico que a gente precisa ter no nosso dia a dia. Não tem também não tem nada a ver com o fundo, né?

**Leonardo Luciano Da Silva:** Sì.

  
  

### 00:20:33

  

**Aurelio Saraiva:** Então tem várias coisinhas pequenas que eh são em consistência de etapas anteriores, né?

**Fabio Margulies:** Com fundo não, mas combank sim,

**Aurelio Saraiva:** né?

**Fabio Margulies:** tá? Porque o endank ele recusa. Se ele tá esperando 100, você manda 90, ele recusa,

**Aurelio Saraiva:** Não, não. O que eu digo, o que eu digo é ter o recurso para colocar o motivo na nossa baixa de parcelo,

**Fabio Margulies:** tá?

**Aurelio Saraiva:** né? Eh, não deveria ser um recurso exclusivamente para para fund, isso deveria ser um recurso exclusivamente creditas. Ou seja, quando eu olho o histórico daquele cliente,

**Fabio Margulies:** Sim.

**Aurelio Saraiva:** eu quero saber porque aconteceu isso, né?

**Fabio Margulies:** Uhum. Sim, sim.

**Aurelio Saraiva:** E não necessariamente porque eu eh eu preciso salvar essa informação só porque o fundo ou bem quer, né?

**Fabio Margulies:** Concordo.

**Aurelio Saraiva:** Ô, ô, Léo, você ia comentar, mostrar alguma coisa? Eu vi depois o documento que eu vi que os dois links que tava junto ali, eu cliquei no primeiro e esqueci do

**Leonardo Luciano Da Silva:** Sim, é o os dois links que eu mandei, um é toda a documentação e uma delas se chama SIPOC,

  
  

### 00:21:19

  

**Aurelio Saraiva:** segundo.

**Leonardo Luciano Da Silva:** que é o processo transcrito, escrito, etapa a etapa num método específico de mapeamento de processo. E o Miro é literalmente é um fluxo de BPMN e de todos os processos. Aí tem uma visão sintética, uma visão, se quiser, eu passo aqui para para rapidamente mostrar para você, só para para ser

**Aurelio Saraiva:** Pode ser, pode ser. Vamos dar uma passada

**Leonardo Luciano Da Silva:** alocado.

**Aurelio Saraiva:** nele.

**Leonardo Luciano Da Silva:** Colocar

**Fabio Margulies:** Maria aqui do fluxo gigante.

**Leonardo Luciano Da Silva:** aqui

**Fabio Margulies:** Ч.

**Leonardo Luciano Da Silva:** carregando, ó. Então, eh, aqui aqui é uma versão mais sintética que a gente fez, tá? Mas do fluxo, só para mostrar como é que funciona a side esteira de funding ops, né, digamos assim. Mas aqui embaixo tem todos os processos, ó. Caixa a caixa é detalhado. Então cred selling é especificamente por produto. Então credado que é o processo de sessão, né? Auto e home. Aí embaixo tem as áreas que são, digamos assim, o o pósessão, né? Que é o gestão do portfólio.

  
  

### 00:22:48

  

**Leonardo Luciano Da Silva:** Aí reestruturações e também produto a produto, caixinha a caixinha. Aí collection, né? que é o time que faz as conciliações eh e prestação de contas ao fundo de pagamento de parcelas, né? Rest é só é só reestruturações,

**Fabio Margulies:** อ

**Leonardo Luciano Da Silva:** coláeros é de garantia, né? as questões de retomada de garantia. E daí tem os sub alguns subprocessos aqui dentro também, que são os processos dentro da estrutura de credelling, que são processinhos menores e seguros, que tem uma uma estrutura que é um pouquinho diferente da dinâmica, né, do que as outras áreas. é um processo específico assumido por essa frente. Eh, todos eles têm aqui eh detalhadinho caixa a caixa. Aí eu vou mostrar

**Aurelio Saraiva:** O o que o que que seria seguros ali? A gente faz senso,

**Fabio Margulies:** É seguro seguro de cont a pólice de home.

**Leonardo Luciano Da Silva:** também.

**Aurelio Saraiva:** não?

**Fabio Margulies:** você tem que subir os contratos na plataforma do seguro e você tem que pagar por ele. Então assim, também é um processo totalmente manual, a gente não pode correr risco porque já aconteceu da pessoa que quis morrer ali e não tava segurada.

  
  

### 00:24:02

  

**Fabio Margulies:** Dureza,

**Aurelio Saraiva:** B

**Fabio Margulies:** juro, aconteceu, por sorte foram contratos pequenos assim, mas eh um dia um dia pode dar muito ruim, mas a gente tá com processo manual ainda, mas com muito mais controle. A galera em cima, tá?

**Aurelio Saraiva:** Mas a,

**Fabio Margulies:** Mas um dia pode acontecer um é isso.

**Aurelio Saraiva:** mas a gente, a gente cobra do cliente, né, nas parcelas, né, o seguro. Mas aí a gente a gente tem que pagar a gente que paga o

**Fabio Margulies:** A gente cobra na parcela, a gente a gente faz apuração com saldo, é em cima do saldo devedor. Você tem dois seguros, o MIP e o DFI.

**Aurelio Saraiva:** seguro.

**Fabio Margulies:** O DFI é fixo, então todo mês você paga porque ele é em cima do valor do imóvel. O MIP você pega o saldo devedor do último dia do mês de cada contrato, você vem que fundo que ele tá e você vai lá e paga e paga a seguradora e depois a gente vai lá e pega o reembolso com o fundo. Basicamente

**Aurelio Saraiva:** Entendi. não conhecer esse fluxo não.

**Leonardo Luciano Da Silva:** E também eh aí também Aurélio tem o mape,

  
  

### 00:24:39

  

**Fabio Margulies:** isso.

**Leonardo Luciano Da Silva:** esse mapeamento que você viu em caixinhas, tem ele mais detalhado ainda, transcrito etapa a etapa. Então aqui literalmente empanilhado, você vai passando processo a processo, etapa a etapa e cada etapa dessa tem onde acontece, né? Em qual sistema acontece, qual é o input, output de cada etapa, o tempo médio que que as pessoas gastam por mês nesses fluxos tem. Então tá bem bem detalhado aqui todos os processos. Pode ter um processo outro que não esteja aqui por causa de setembro para cá teve coisas que andaram surgindo,

**Aurelio Saraiva:** Угуm.

**Leonardo Luciano Da Silva:** mas eh acredito que dentro do 8020 das dos problemas estão mapeados. Até até curioso aqui, ó. Eh a gente um um número que chama bastante atenção pra gente é que eh nesse, cadê o miro, gente? Eu tirei o meu sem perce tá aqui. Então, por exemplo, nesse evento que a gente fez o ano passado, um número bastante que chama atenção, que é é cabal em toda essa estrutura, é basicamente 50% do esforço do time tá dentro do de planilhas. Então, metade do tempo do esforço do time tá dentro disso. Então isso mostra o quanto tem a manualidade aqui dentro, né?

  
  

### 00:26:09

  

**Leonardo Luciano Da Silva:** E e basicamente tudo esforços determinísticos, assim, não nada nada grandiosamente cognitivo de tomada de decisão assim. E é isso.

**Fabio Margulies:** E e as APIs que eles têm lá, você deu uma

**Aurelio Saraiva:** Eh,

**Fabio Margulies:** olhada.

**Aurelio Saraiva:** Eu dei uma olhada assim, né? Eu ainda tô tentando entender tudo que tem ali, mas eh a princípio ela me permite fazer fazer o processo de comunicar sessão contrato a contrato, tá? Não precisaria mandar em lote, eu poderia mandar contrato a contrato e inclusive parcelas, né?

**Fabio Margulies:** Так.

**Aurelio Saraiva:** À medida que eu vou eh recebendo pagamento, poderia comunicar também eles também. Então não precisaria mandar em lote também, né? Eh, aí é uma decisão nossa depois de se a gente quer mandar em lógico, quer eh, fazer um a um,

**Fabio Margulies:** O de o de o de parcela.

**Aurelio Saraiva:** né?

**Fabio Margulies:** Entendo que um a um acho que não tem nem o que pensar. O disessão acho que tem que entender um pouquinho melhor, porque tem o processo como ele tá construído hoje, como ele vai ser construído, né? Porque como que como que é?

  
  

### 00:27:12

  

**Fabio Margulies:** Ou a gente manda um arquivo lá pro fundo,

**Aurelio Saraiva:** Угу.

**Fabio Margulies:** o fundo sobe na ferramenta dele lá, valida. Dando, tando tudo certo, ele vai lá e dispara para click, vai ser para idt, quero comprar esses contratos. Eh, aí só tem que entender se essa comunicação pode ser contrato a contrato, porque contrato a contrato o que você faz? Ele vai lá, pega aquela CCB que tá no Tempos do e leva pro alto, tá na SCD e leva pro alto, sei lá, para qualquer lugar. Faz o endosso, transfere a titularidade dentro lá da eh eh do do do bucket lá da plataforma da da IDT e gera um termo de sção para ser assassinada.

**Aurelio Saraiva:** Uhum.

**Fabio Margulies:** Eh, então acho que isso ainda não tá automático,

**Aurelio Saraiva:** E aí a gente tem que assinar manualmente automático assinatura.

**Fabio Margulies:** né, Rafa? A gente na Click a gente assina, alguém tem que entrar lá e assinar.

**Rafael Macedo:** É manual.

**Fabio Margulies:** E mas na IDT a gente vai fazer com certificado em nuvem, né, para certificar aqueles certificados ECPF, sabe? Que é do tipo A1, sei lá o que significa isso, mas que a gente consegue automatizar essa assinatura.

  
  

### 00:28:09

  

**Aurelio Saraiva:** Si.

**Fabio Margulies:** Mas isso isso é um negócio ridículo pra gente fazer, tá? Essa é a parte mais fácil da gente automatizar. Só todo mundo pegar o certificado a um e a gente seguir.

**Aurelio Saraiva:** Não, legal. Não, legal. Bom, é, dá, dá pra gente deixar parametrizável, né? Tipo, qual o volume que a gente quer fazer, né? Mas eu acho que dá para pensar em como é que a gente faz de zoom a um mesmo, né? Eh, mesmo que nesse momento a gente não faça também, tá? Eh, não sei, eu tenho bastante informação aqui já, Marculho. Eu acho que eu vou me aprofundar um pouquinho mais aqui agora. Eu não tinha visto o Miro que o Leonardo tinha mandado, que ele tinha mandado dois link, né? Ali eu cliquei em um e eu fiquei nele no drive ali e esqueci de voltar lá para ver se tinha mais coisas, tá? Olha a minha aí. Eh, devo levar esse desenho também lá para dentro e e aí eu devo começar entrar um pouquinho mais no detalhes, né, de de API aí, né, e trocar uma ideia com a canasta,

  
  

### 00:29:10

  

**Fabio Margulies:** Tá. Você você quer você quer que eu puxe um papo com eles eh pra gente pensar?

**Aurelio Saraiva:** né?

**Fabio Margulies:** Porque a gente tem um acompanhamento lá semanal, né? da semana passada eles focaram muito no de curto prazo, mas eles vão ter que apresentar um plano mais de longo prazo pro Sérgio, né, que Sérgio é pedido. Eu não lembro quando vai ser, mas deve ser aqui umas duas semanas, se eu não me engano,

**Aurelio Saraiva:** É,

**Fabio Margulies:** é no final do mês,

**Aurelio Saraiva:** a gente é, a gente tem reunião amanhã,

**Fabio Margulies:** se não me engano.

**Aurelio Saraiva:** né? Não, sexta.

**Fabio Margulies:** Isso. Toda, a gente tem o semanal, mas a gente vai ter uma reunião, ó, a sexta-feira, dia 26, às 8:30, que o Sérgio marcou, que é para pra gente falar sobre evolução, eles vão apresentar um plano maior, né, o que que vai acontecer lado deles. Então, se quiser, a gente pode tentar puxar um papo além do de sexta-feira para tirar dúvida para sexta-feira eles já conseguirem chegar com alguma coisa um pouco mais evoluída.

  
  

### 00:30:07

  

**Fabio Margulies:** Você que me diz.

**Aurelio Saraiva:** Você falou 6:30, não eh 8:30, né?

**Fabio Margulies:** O 8:30 Brasil. É,

**Aurelio Saraiva:** Ah, tá.

**Fabio Margulies:** 8 Brasil.

**Aurelio Saraiva:** 8:30. Tá beleza. Tô tô aqui nesse V. Aí no final do dia a gente tem uma outra reunião. Final do dia não, né? Na tarde tem outra reunião. É que para mim já é final do dia,

**Fabio Margulies:** É, não é isso? É que é que toda sexta à tarde a Érica marcou um FUP semanal,

**Aurelio Saraiva:** tá

**Fabio Margulies:** né?

**Aurelio Saraiva:** bom?

**Fabio Margulies:** Aprofundamento projeto Canasta Acreditas, mas na no dia 26, então nas que é na semana que vem, né? Na sexta-feira da semana que vem eles vão apresentar pro Sérgio já o plano.

**Aurelio Saraiva:** Tá, mas é, mas é, mas é ainda,

**Fabio Margulies:** Eu não sei se eu acho que não.

**Aurelio Saraiva:** mas ainda é o de curto prazo, né?

**Fabio Margulies:** Ali já é também pensando um pouco mais do de longo prazo.

  
  

### 00:30:48

  

**Fabio Margulies:** Por isso que eu acho que de repente vale a pena a gente puxar um papo lá com o Daniel e da Canastra que é o o que que ele é. Você sabe, Rafa? Eu não sei o que ele é. lá.

**Rafael Macedo:** É de produto.

**Fabio Margulies:** Ah,

**Rafael Macedo:** Não, não sei qual que é o cargo dele não,

**Fabio Margulies:** de produto.

**Rafael Macedo:** Fábio. Sei que ele tá tocando à frente produto.

**Fabio Margulies:** Isso

**Aurelio Saraiva:** O Daniel Bast aqui diz que ele é

**Fabio Margulies:** é,

**Aurelio Saraiva:** estruturação, diz que a função dele é estruturação, área.

**Fabio Margulies:** é, não sei, mas ele ele que tá puxando essa frente, então a gente pode marcar um papo lá com ele. Você vai colocar alguém de tecnologia que é o Merola acho que atende a gente

**Aurelio Saraiva:** Tá bom.

**Fabio Margulies:** e

**Aurelio Saraiva:** Vamos marcar aí, Marculinho, um outro papo aí. A gente já leva algumas coisas para

**Fabio Margulies:** quer. Tá, eu eu olho até até que hora até que hora você consciente,

**Aurelio Saraiva:** eles.

**Fabio Margulies:** só para só para tentar, hein?

  
  

### 00:31:35

  

**Fabio Margulies:** E os horários

**Aurelio Saraiva:** Olha,

**Fabio Margulies:** certos,

**Aurelio Saraiva:** se você marcar qualquer reunião que finalize antes das 4 da tarde, eu consigo, tá?

**Fabio Margulies:** tá? Antes das da tarde do Brasil. Tá bom, eu vou marcar aqui, vou olhar sua agenda e vou tentar marcar aqui.

**Aurelio Saraiva:** Não, fechou. E aí se tiver alguma coisa em cima ali,

**Fabio Margulies:** Então,

**Aurelio Saraiva:** tá, Margulho, eh, pode marcar, tá? Aí me avisa que depois eu me organizo aqui para para

**Fabio Margulies:** tá bom, beleza,

**Aurelio Saraiva:** remanejar,

**Fabio Margulies:** então. Tá bom, pessoal. Então, tirou mais alguma dúvida, qual coisa também já manda um dislik pra gente

**Aurelio Saraiva:** não? Tranquilo.

**Fabio Margulies:** aqui.

**Aurelio Saraiva:** Eu acho que com base nisso aqui eu já vou est mais algumas perguntas e aí a gente consegue falar no síncron ali.

**Fabio Margulies:** Tá bom, beleza então.

**Aurelio Saraiva:** Não preciso mais tomar o tempo em me vocês.

**Fabio Margulies:** Maravilha. Beleza, Aurélio. Valeu.

**Aurelio Saraiva:** Valeu, gente. Tchau. Ja.

**Fabio Margulies:** Tchau.

  
  

### A transcrição foi encerrada após 00:32:21

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
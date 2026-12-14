---
title: Comitê Engineering Leadership
date: 2026-06-23
datetime_madrid: "2026-06-23 19:04"
datetime_brt: "2026-06-23 14:04"
source: notion-meeting-notes
notion_page_id: 388ed3be185b810d8dd8d2302434f046
notion_url: "https://app.notion.com/p/388ed3be185b810d8dd8d2302434f046"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5388
raw: _raw/reunioes/2026-06-23_comite-engineering-leadership/notion-2434f046.md
raw_id: reu-2026-06-23-comite-engineering-leadership
---

# Comitê Engineering Leadership

## Resumo

### Tarefas
- [ ] Preparar slides sobre testes do orquestrador e compartilhar antes da MR
- [ ] Definir e listar 20-25 casos de refluxo complexos para testar na nova arquitetura de Auto Equity
- [ ] Organizar proposta conjunta sobre ambientes (local, preview, staging): dimensionamento de máquinas, governança de uso e resolução de problemas pendentes
- [ ] Compartilhar atualização sobre programa de Infosec com o time de engenharia no PI Planning
- [ ] Finalizar post-mortem do incidente de segurança e compartilhar apresentação detalhada esta semana
- [ ] Compartilhar plano de ação consolidado (58 ações em 10 domínios) até 31 de julho
- [ ] Definir alocação de esforço dos times para frentes de segurança no PI Planning de quinta-feira
- [ ] Incluir na agenda da próxima semana: governança de ferramentas (quem pode usar DataDog, N8N) e divisão de trabalho de vulnerabilidades entre Infosec e times
- [ ] Revisar processo de resposta a incidentes e identificar melhorias na comunicação entre times
### Progresso
**Projeto Mova (BNDES)**
- Creditas decidiu entrar no programa do BNDES para financiamento de carros e motos zero km para motoristas de aplicativo
- Programa já começou na sexta-feira e vai até setembro
- Time inicial: 1 dev alocado + 50% do Vandi, com Lucas e Gabi envolvidos
- Produto de parceiros C2C precisa ser adaptado para oferecer esse tipo de financiamento
- Carros devem ser zero km e lista de veículos elegíveis é fornecida pelo BNDES (até R\$ 150 mil)
- Ainda não há acesso às APIs e sandboxes da Serpro; MOCs da documentação sendo gerados por IA
- Buscando parceiros para carros novos
**Arquitetura de Testes do Orquestrador**
- Modelo de testes pode rodar localmente na máquina do desenvolvedor com Temporal IO
- Produto dummy sendo criado para integrações locais, evitando uso de staging/produção
- Estratégia definida: Testes Tipo A (casos de refluxo mais habituais, 4-7 testes cobrindo grande percentual) e Testes Tipo B (refluxos randômicos para explorar situações não identificadas)
- Foco atual: refluxos das gray zones de Auto Equity; outros refluxos serão atacados a partir de julho
**Incidente de Segurança**
- Post-mortem sendo finalizado esta semana
- 58 ações mapeadas em 10 domínios (engenharia, infosec, jurídico, legal)
- Seguro cyber sendo renovado (vence em julho) com Camila Bianco
- Processo de correção de vulnerabilidades sendo estruturado para médio prazo
- Vulnerabilidades detectadas automaticamente e validadas por IA (Semgrep)
**Infraestrutura e CI/CD**
- Pipeline padrão de CI/CD sendo criado para todos os projetos (Eduk liderando)
- Guilda de observabilidade apoiando desenvolvimento dos times
- Town Hall será usado para compartilhar boas práticas
### Bloqueios
**Projeto Mova - Dúvidas sobre fluxo financeiro**
- Não está claro se o desembolso será direto do BNDES para fabricante/concessionária ou se passará pela Creditas
- Incerteza sobre se a dívida do cliente é com Creditas ou com BNDES
- Necessidade de esclarecer o envolvimento da SSD e mecanismo de desembolso
- BNDES pode desembolsar até 270 dias após aprovação - mecanismo precisa ser esclarecido
- Importante definir impactos no fluxo de banking para evitar problemas de repasse (como no consignado)
**Instabilidade do Ambiente de Staging**
- Times estão perdendo muito tempo com instabilidade
- Problemas frequentes: sistemas param durante reviews, PRs são sobrescritas entre times, deploys interrompem testes
- Ambiente de preview pouco usado devido a limitações de autenticação via Kong API Gateway
- Times não têm conhecimento ou estabilidade para testar tudo localmente
- Ambiente de dev foi descontinuado no passado por custo (\~R\$ 25-30 mil/mês) e baixo uso
**Segurança e Vulnerabilidades**
- Backlog de vulnerabilidades ainda não está estruturado; foco atual em crítico e urgente
- Processo de correção contínua de vulnerabilidades precisa ser definido
- Necessidade de definir divisão de trabalho entre correção centralizada (Infosec) e descentralizada (times)
- Estratégia de correção precisa ser otimizada (ex: upgrade de PostgreSQL resolve milhares de vulnerabilidades de uma vez vs. corrigir biblioteca por biblioteca)
- Vulnerabilidades de regras de negócio são mais críticas e demandam discovery dos times
- Pessoas de produto usando ferramentas de engenharia (GPT + N8N com trigger do Datadog) sem governança clara

## Transcrição

se a gente usar o portal de operações, etc. A gente ia apresentar na semana passada. Achei que você estivesse fora até sexta-feira.
Férias de novo? Não é possível. Quantas férias você tem na Espanha? É que lá dá para pegar picadinha, três dias, dois dias. Quem manda na empresa fica assim. Eu falei, mas como assim já vai vencer? Ele falou, é, vai vencer. Então, eu acho que é isso. Aí eu tive que fazer um acordo para postergar as férias.
Mas do nada o Guilherme mandou uma mensagem. Eu ainda tenho que parar e estudar isso. A gente tinha colocado na pauta falar um pouquinho dos testes do orquestrador. Eu fiz dois slides ali muito em cima.
Eu puxei com o Marcelinho aqui e coloquei alguns objetivos para a gente fechar essa semana algumas coisas dos testes. Apresentar a ideia ali do produto Dummy, etc. Se eu falar alguma groselha... Isso aí, a gente vai testar workflow, refluxo, etapas macros.
O Ricardo avisou a gente que ele vai atrasar 10 minutos.
Vamos começar por essa pauta do Projeto Mova? Acho que eu tenho uma apresentação aqui também compartilhada. Basicamente é o seguinte, existe um novo programa do BNDES para fazer financiamento de carros e de motos para motoristas de aplicativo.
acredita estar olhando para isso há algum tempo e umas duas semanas atrás decidiu entrar com o objetivo principal de aprender. se conectar com o BNDES, através do SEPRO, com esses programas. E a gente está alocando hoje duas pessoas inicialmente. A gente imaginou que a complexidade demandaria
Um time de dois devs mais um staff tempo parcial ali acompanhando. A gente foi começar um pouquinho mais modesto do que isso, a gente vai começar com um dev alocado e mais 50% do Vandi ali. A ideia é a gente começar a mudar o nosso produto de parceiros dentro de C2C.
Para poder oferecer esse tipo de financiamento, tem uma série de requisitos novos ali, um deles é o fato de que os carros têm que ser zero. E a gente ainda não tem parceiros de carro zero ainda, então a gente tá correndo atrás disso. E a ideia é como esse fluxo funcionaria?
O motorista de aplicativo entra no gov.br... Entra no gov.br, comprova a elegibilidade dele para o programa lá dentro do sistema do BNDES. Precisa ter mais de um ano trabalhando com o aplicativo, mais do que, não lembro se 100 corridas. demonstrando que ele é um motorista de aplicativo e que ele está apto a entrar no programa. Aí lá dentro do Serpro, dentro do BNDES, é gerado um certificado dizendo que esse cara está apto.
Com esse certificado, ele busca um parceiro. Se sim, aí a gente faz a emissão da CCB e tudo mais. emitido lá no BNDES, etc, etc, etc. Então a gente tá olhando agora que modificações a gente precisa fazer. O programa já começou, então a partir de sexta-feira, teoricamente, o BNDES já está originando dentro do programa e ele vai até setembro.
Então, se a gente quiser se beneficiar dele a toque de caixa, a gente ainda não tem acesso às APIs, aos sandboxes da Serpro para fazer isso. A gente começou fazendo a parte de MOCs da documentação gerados por IA. Estamos credenciando, buscando os parceiros para carros novos e começando agora a fazer essa adaptação.
Sprouts.
O fluxo vai ser a gente receber o dinheiro e a gente repassar exatamente o dinheiro que a gente recebeu? Ou vai ser tipo consignado, onde a gente dá o dinheiro para o cliente e a gente espera o repasse para nos pagar? Eu fiquei com essa dúvida também, a gente está aprendendo aqui sobre o programa porque isso começou há duas semanas e efetivamente só na semana passada que a gente se estruturou.
E a primeira apresentação que eu vi tinha uma observação de que o BNDES repassaria o dinheiro diretamente. Esqueci de mencionar que a lista de veículos que estão habilitados para isso também é dada pelo BNDES. Tem só alguns veículos de alguns fabricantes que se habilitam até 150 mil reais de empréstimo.
Dizia que esse desembolso seria direto para o fabricante ou concessionária. Estava mencionando que seria através da Creditas, então eu não tenho certeza do fluxo. Pode ser tanto direto quanto esse mecanismo em que a gente libera. A minha dúvida é, o BNDES vai financiar?
Ser um meio para a gente, enquanto originador de garantir que a gente recebe o dinheiro. No final é assim, a dívida do cliente é com a Creditas ou é com o BNDES? Acho que é um bom ponto para a gente esclarecer também. É um bom ponto mesmo. Me parece estranho isso com o BNDES.
Eu pergunto isso tudo porque é muito importante a gente estar muito próximo com a estrutura de banking. A parte de banking, para a gente entender qual é o envolvimento da nossa SSD, quem desembolsa e tal. O maior problema que a gente tem até hoje é repasse.
Então, o consignado como é que funciona? E a gente tem que receber esse repasse desse desconto, né. Isso é o que mais dá problema até hoje. A gente até hoje não recebe tudo, né, e se tiver qualquer mecanismo onde o dinheiro não saia daqui, etc, a gente tem que prever alteração no fluxo do banquinho, de desembolso, essas coisas.
Eu lembro de ter visto em uma apresentação também que o desembolso pelo BNDES poderia ser feito até 270 dias após a aprovação e assinatura de contrato. Então tem que se esclarecer a respeito desse mecanismo todo. Tem que entender se o BNDES não entra mais como um garantidor.
O que você acredita que o BNDES está desembolsando? Eu já participei dos programas do ICMS. Então, por exemplo, existem algumas cooperativas... Sou sócio de uma cooperativa de crédito, e aí de vez em quando o BNDES libera dinheiro para poder aumentar o capital da empresa.
Eu como cliente do banco, posso contratar 10 mil reais? Só que eu era como sócio da empresa. E isso sai sem juros para mim. Eu ainda tenho que pagar para a cooperativa, que repassa para o BNDES, ou seja, no caso, dez mil. Só que eu sou isento de juros, nesse caso. Então, eu não pago juros. Quem tá pagando juros, nesse caso, é a própria cooperativa.
Então, imagino que aqui é, o BANDESE, ele vai liberar o capital e a gente ganha com juros depois de cobrança, como acontece nas cooperativas também. A referência que eu tinha era essa daqui. Realmente não sei se vai passar pela gente aqui com que condições.
Uma série de coisas como teto de juros que para participar do programa, esses juros são menores se for uma motorista mulher. Eu tenho uma série de coisas aqui.
Fundo garantidor, contratação digital do vendedor online.
Quem que tá tocando com você, Maçã? Gabi ou de produto?
Se tivesse no escopo da Gabi, diretora? Eu acessei a página oficial, pelo que eu estou entendendo. O fundo garantidor.
Sim, desculpa. A Gabi tá? Eu falei Lucas é uma pessoa que tá no squad que a gente tá montando. E tava comigo lá em Core Components e tal. Sino, mas supe este bastante asimado todo. Desculpem o atraso, eu estava conduzindo. E agora a gente pode retomar com os assuntos do dia.
Las simulaciones de conversas con clientes que comentamos con Sergio. alguna simulasao que le feis.
O Marcelo estava falando no mudo.
Vocês me escutaram? Deixa eu só localizar, eu fiz uma apresentação de dois slides.
Um...
Deixa eu apresentar rapidinho.
Lembra que estuvemos falando moito da arquitectura de consideración? Para MR más también este mismo, no?
Sem grandes níveis de detalhe aqui, mais para apoiar o discurso. Em termos de tecnologia, como é que a gente está viabilizando essa arquitetura de testes? A gente tem o nosso orquestrador, ele fornece essa tecnologia Temporal. E a gente tem o outro item bastante necessário aqui dessa estrutura, é long application e as interações.
O modelo que a gente está desenvolvendo aqui para essa bateria de testes pode rodar diretamente na máquina do desenvolvedor. Então a ideia seria: o desenvolvedor sobe uma instância do Temporal IO com as regras de orquestração instanciadas que a gente vai testar?
A gente já carrega as fixtures dos cenários de teste. E a gente está criando. um produto dummy que foi necessário para gente poder fazer as integrações locais, evitando também que a gente batesse no ambiente de staging, no ambiente de produção, se for o caso.
em uma série de coisas compartilhadas. Então a ideia é que a gente desenvolva esse produto dummy e ele vai estar disponível também em produção e staging. Porque isso vai viabilizar a gente de fazer esses testes em produção e até pensar em testes de carga e de resiliência nesses ambientes, além dos testes locais.
A ideia é que nesses fixtures, a gente tem esse produto dummy, testes locais. Primeiro, a gente usar esses fixtures de teste para gente validar o comportamento em cenários esperados, quando a gente tiver uma invalidação de uma determinada fase. mas também a gente está falando muito de criar cenários sintéticos.
Como é que o orquestrador vai lidar com um cenário que hipoteticamente nem é possível de acontecer? Para fazer uma espécie de chaos engineering. Vamos fazer diferentes cenários hipotéticos, com diferentes coisas quebrando e ver como as regras implementadas no orquestrador.
Sim, mas está bom para ter essa arquitetura de testes que podemos utilizar para diferentes situações, inclusive cenários de resiliência, etc. O pedido foi mais concreto, que foi pressure testing da arquitetura nova de auto equity para cenarios de refluxo que queremos garantir que a arquitetura funciona.
Neses casos de reflujo, de que o cliente xa avanzou todo o proceso da estera e ao final do proceso de repente quere mudar unha data do comenzo, etcétera. Eu estaba visualizando era ter a nivel moito práctico. de facer pensar vinte, vinte e cinco, trinta test de casos complexos de refluxo e estalos contra a arquitectura nova.
E verá o resultado, que tal vez vaia ser que fagamos trinta test e resulta que vinte e oito deles acontecen perfectamente sen problema, máis de repente temos un ou dous, tres. A arquitectura no soporta. Entón temos un aprendizado de que nalgúns casos non estamos sendo capaces de entregar coa nova arquitectura, ben práctico, ou estou falando. Esa era a idea.
Sim, mas a gente ainda não tem as regras de todos esses casos implementadas dentro do orquestrador para fazer esses testes. Nem os casos, nem a implementação em si das regras. Mas então o que acontece? A gente não tem como afirmar isso. A gente entende que ela tenha essa flexibilidade, a gente não implementou as regras ainda pra... Deixa eu dar um rollback aqui e falar de outra maneira.
Dentro desse framework, uma coisa que a gente está propondo é: vamos implementar esses cenários que a gente quer testar e vamos fazer test-driven development. Perfeito, eu concordo com isso. Vamos a definir 20, 25, 30 casos complejos que precisamos resolver. Vamos a pasar por la nueva arquitectura, vamos a ver qué acontece que no está funcionando bien. Como consecuencia de eso tenemos que incorporar reglas nuevas.
Està bé, però jo tractaria de començar amb casos que volem resoldre.
A gente deve começar por esses casos aí, tá Ricardo? a gente tem mapeado os principais casos de refluxo da esteira atual, do produto atual, que esses casos já existem e a gente vai pegar eles e colocar dentro do processo de configuração ali para fazer os testes. Uma segunda etapa seria a gente fazer um teste muito mais exploratório.
Eu vou colocar processos randômicos de refluxo que a gente nem imagina que existe. Ok, está bom. Estou de acordo. Se comenzamos falando de que estamos creando unha arquitectura de teste que temos que desenvolver para facer non sei que e tal, eu imaxino cal vai ser a reacción de Sergio.
No vamos a pensar una arquitectura, vamos a hacer tests. Podemos facer estes primeiros. A arquitetura que habilita a gente a fazer esses testes. Na verdade, a gente só precisa configurar.
Testes tipo A. Os casos de refluxo máis habituais? Podemos tener como 4, 5, 6, 7 testes que cubren un porcentaje grande de reflujos. Ese sería tipo A. Luego, testes tipo B. Testes de reflujos más randómicos. para explorar situacións que inclusive no temos identificadas.
Poderamos presentar os testes tipo A, correr testes. Si no podemos resolver aínda porque precisamos incorporar reglas que no están todavía desenvolvidas, también está bien. Quedarán pendientes pola frente porque ainda estamos concentrados en testes tipo A.
que tareas o que tudus tenemos que hacer, no? Montomas.
Podemos tomar o caso de Auto Equity. De facto é o que estamos facendo, xa estamos falando de arquitectura auto equity. Tem dois momentos que o time identificou. Um deles são esses refluxos das gray zones, que é o que a gente está atacando agora. Os outros refluxos a gente vai atacar na sequência, a partir agora de julho.
Ok, meu ponto é começemos listando todos os testes que a gente quer fazer. Ahora, en julio, en septiembre, todos. Podemos tener dos, tres, cuatro diferentes tipos. E logo dentro de isto, que a xente pudo facer ata hoxe. Eso sería un poco...
Ok, visto entonces este tema, vamos a preparar ahí unas slides y si quieren compartir ya antes la MR, pues dar una ojeada. Eu já até pra gente pensar. a direção que a gente tá indo da plataformização com a questão da IA? São duas frentes que estão trazendo à tona alguns gargalos.
E que agora está ficando mais evidente. Um que eu sinto que está impactando bastante os times é a questão do ambiente de staging. Está muito instável, porque na prática o que acontece, os times têm o ambiente local para desenvolver, o ambiente de staging e o ambiente de produção.
E nesse momento o que acontece? A gente está indo na plataformização, então todo mundo tá usando os mesmos componentes. Na prática, por um lado a gente está ganhando algumas frentes, por outro a gente está ficando lento em algumas outras. Então, as reviews, por exemplo, de cartão de crédito que a gente tem feito com o time,
É muito raro a gente conseguir rodar a review lisa, redonda, sem que no meio da review um sistema pare de funcionar, uma PR seja sobrescrita, alguma coisa aconteça e a gente não consegue terminar a review. E óbvio, tem outros times, mas cartão eu estou mais perto.
A gente já teve algumas conversas sobre o que seria o mundo ideal, de fato o dev conseguir testar tudo local, e não usar o ambiente de staging quando ainda não tem certeza daquele código. Mas eu realmente sinto que se a gente não tiver um plano e a gente não avançar sobre isso, os times têm se atrapalhado muito na prática. A gente está perdendo muito tempo.
Abinojie ji.
Ornalui, no caso que vocês acompanharam essas instabilidades nos outros sistemas, vocês chegaram a tentar entender por que elas estavam acontecendo? Se era porque o outro time estava testando alguma coisa, se era só porque estava quebrado? Tem de tudo, assim. Por exemplo, a gente tá no meio da review, o time tá fazendo um deploy. Baixou a aplicação e vai subir de novo.
Tem PR que um time tá sobrescrevendo outro. E tira a versão de alguém que tava rodando e para de funcionar. Eu não sei se com as evoluções que a gente tá fazendo Se a gente de fato não deveria ter um outro ambiente mais estável, como se fosse um sandbox para gente aqui dentro, sabe? Ter um ambiente estável para testar.
Eu lembro que o Rafalel tinha algumas ideias de como a gente deveria usar melhor o ambiente local, mas o fato é que hoje a gente não tem... Os times tanto com conhecimento quanto com estabilidade de conectar tudo local com o que eles precisam e acabam usando o ambiente de staging para todos os testes praticamente mesmo.
Eu só ia complementar que lá na iFood a gente teve bastante desses problemas. Alguns problemas, a gente achou que poderia ser de colocar mais dinheiro. Acho que também só trazendo um pouco de histórico antigo de quando a gente matou o ambiente de dev, que existia também.
Foi uma decisão muito baseada em custo, basicamente era um ambiente que ninguém utilizava, não lembro exatamente o valor, mas acho que era na casa dos 25 mil por mês que era gasto. Só me confirma se estou falando aqui um valor muito distante. Não, acho que 30 mil foi um sandbox que a gente mandou.
Tenho quase certeza que era um valor mais alto mensal. Salvo engano, também ninguém usava o ambiente. Eu acho que a gente indo para aquela estratégia de inner sources que a gente estava discutindo também como um padrão. desenvolvimento e não como uma exceção, pode ser que a gente tenha mais impacto nesse espaçamento gargalo.
Eu acho que a gente tem alguns problemas aí. sobre escrita de PR, sobre escrita de PR. Tecnicamente a gente tem um local para testar, que é o ambiente de preview do núcleo. A gente precisa usar, ou seja, a gente tem muita restrição de autenticação. Por quê? Porque precisa passar pelo Kong.
Uma vez que a gente resolve esse problema, a gente conseguiria talvez deixar o ambiente de stage mais dedicado e estável para testes integrados. Não que ele estaria estável 100%, mas ele estaria mais estável para testes de integração que a gente poderia comunicar às pessoas para fazer isso.
E aí, o que leva as pessoas a deixarem o ambiente de staging instável? Eu mando esse PR para a station para testar lá no Lateform se o nome social funciona. Em vez de o time subir o ambiente que ele previu, chamar a API e verificar se funciona. Ou seja, ele passou por cinco aplicações intermediárias para chegar lá na interface para ver se o campo funciona.
Eu peguei muitos desses casos aqui na parte de modernização, onde o pessoal estava subindo uma aplicação, sobrescrevendo um ambiente de teste só para ver se o formulário funcionava. Porque agora mesmo a gente não está fazendo uso do ambiente de preview?
Muito pouco, porque a gente tem limitação de autenticação ali. As nossas aplicações exigem que a gente esteja autenticado, e a autenticação hoje é propagada via Kong API Gateway. e esse ambiente que previu não estão cadastradas no kong. Eu acho que eu não trouxe aqui nem pra gente sair com uma solução, mas é mais pra sinalizar, olha, eu acho que a gente precisa se atentar pra isso.
Eu posso ficar responsável por organizar alguma coisa da sequência? Temos local, ambiente preview, ambiente staging. Eu acho que deberíamos tratar de crear conjuntamente unha proposta. Primeiro, dimensionamento de máquinas para preview, para staging, se estiverem sendo bem usados.
non sei si o dimensionamento de preview pode ficar pequeno, porque como a xente non está facendo uso, tal vez poida ser pequeno. Cal debería ser o dimensionamento de máquinas para este IN, como compara iso cos gustos actuais, etc. Outra é governance. Que instruções queremos dar aos tripulantes para que casos vocês deveriam usar o ambiente de preview?
Por último, si temos problemas no uso de ambiente de preview, tratar de buscar as solucións. Combinando eses tres elementos de dimensionamento de máquinas, gobernanza dos ambientes. Temas que están pendentes de resolución, vamos a trabajar una propuesta.
O nosso ambiente de preview é temporário, então o custo deveria ser baixo. A gente sobe o ambiente preview dinamicamente junto com a infraestrutura de staging. Por mais que ele fosse pouco usado, tem custo fixo só de manter a plataforma no ar. Não tem esse custo fixo, mas a gente tem limitações.
Só antes da gente fechar esse assunto, trazer um ponto... Tem um ponto super importante que o Aurélio comentou, que é treinamento e como utilizar essas coisas com o time. Eu acho que faz até bastante tempo que a gente não tem ações mais intencionais nesse sentido, tirando agora a parte de IA, que a gente está um pouco mais próximo, falando sobre...
práticas de desenvolvimento e afins. Dentro de Foundation, lá no passado, a gente tinha o time de Dev Experience. Naquela época não era muito a função deles fazer isso. A gente está fazendo uma frente ali com a guilda de observabilidade também, enfim, para apoiar melhor ali o desenvolvimento dos times. A gente pensa nessa frente também.
Sí, también aproveitemos no Town Hall para compartir este tipo de buenas prácticas. Entonces aprovechemos esta oportunidad para este tipo de cosas.
Eu ia comentar sobre um assunto relacionado que a gente discutiu há um tempo. Então, hoje a pipeline do CI/CD é responsabilidade de cada time. Cada time meio que toma sua decisão de quando faz deploy para o ambiente de staging e tal, e às vezes a gente ter a funcionalidade disponível não quer dizer que ela está sendo usada pelos projetos.
Porque cada um configura de um jeito. repensando e estudando como funciona.
A gente tá trabalhando aí em criar um pipeline
Para ser padrão em todos os projetos. O Eduk tá tocando muito isso à frente, tá? Às vezes a gente repensa isso e coloca vocês dois como tomadores de decisão, mas quem executa é a foundation.
A gente fala depois.
Ok, perfecto. Então, temos poucos minutos antes de fechar e três temas. Eu estava pensando que talvez seria compartilhar com todo time sobre o incidente de segurança, não? un pouco o status actual e tal vez os outros dous puntos sobre a actualización da consultoría de riscos.
Inclusive porque o comité da próxima semana, tal vez, eses dous puntos podemos ter con el. Eu vou falar um pouquinho aqui do incidente e aí eu só vou puxar o tema ali do DataDog. Com relação ao incidente, a gente está finalizando o post-mortem essa semana. E eu estou finalizando aqui o consolidado das informações, uma apresentação que eu vou compartilhar com vocês.
está um pouco mais detalhada com relação ao plano de ação, onde hoje a gente tem 58 ações mapeadas em 10 domínios, envolve engenharia, toda a parte de infosec, a parte ali de jurídico, legal, e também os próximos passos do que a gente vai fazer de ações até o dia 31 de julho.
é o que a gente identificou de ações mais imediatas, tá? Então, eu vou compartilhar a apresentação com vocês. Se vocês tiverem qualquer dúvida, avisem. E mais detalhes a gente também vai levar na MR de sexta-feira. Tá bom? Então só para dar uma visão geral aqui. A gente puxou na sexta-feira um papo, Aurélio participou ali, muito para a gente conseguir ter uma visão consolidada nesse plano.
Incluindo as ações que a gente tem na perspectiva de engenharia para a parte de aplicações. A gente também está renovando o seguro cyber. Então, eu e a Camila Bianco, a gente está fazendo toda a avaliação, porque ele vence agora em julho. Então a gente tá fazendo uma avaliação para renovação também do seguro, tá?
Tem um ponto, Fafa, que vai ser bem importante, que a gente tenha PI Planning quinta. E que eu imagino que agora a gente tenha vários apontamentos aí que agora subiram de criticidade para a gente tocar e a gente vai ter que encontrar espaço nos times para poder endereçar.
Óbvio, sem abrir o que exatamente aconteceu, mas talvez compartilhar um direcionamento com os times de que a gente tomou a decisão de Q3 em Q4. A gente pode até usar os nossos WASP, que tem coisa de segurança lá para não abrir para os times, para ir de encontro aos nossos objetivos desse ano e etc.
Isso era um ponto, porque quando a gente definiu o ZOAS, a gente reservou uma fatia de tempo. Então a gente quer fazer esse link, tá Malu? Mas claro, vai ter coisas ali que talvez a gente tenha que repriorizar, né? Vai ter que combinar para priorizar.
A gente tem o que é de infosec legal e o que é de engenharia a gente tem mapeado algumas ações aqui, mas é isso que a gente precisa complementar, tá? A gente tem algumas ações, vou compartilhar no doc aqui com vocês. Vou buscar correr para ver se a gente consegue ter tudo até IPM Planning.
Eu acho que é unha boa oportunidade para facer un update a todo o time sobre o programa de Infosec en xeral. Mas eu acho que não demos nenhum update ao time de engenharia sobre os avanços às linhas de trabalho. As mudanzas que fixemos ao longo do camiño para tratar de ser EI-FES, etc.
Dentro de ese update podemos comentar que hemos priorizado algunas iniciativas dentro del backlog para responder a este incidente también.
Só para comentar um pouco o que o Ti levantou, a gente não tem um backlog fechado ainda. O que tem aparecido de crítico e urgente, a gente tem endereçado. Isso tem avançado no que é urgente. O que é menos urgente ainda precisa ser estruturado. Inclusive, a gente tem provocado bastante o time ali pra ter um processo de correção de vulnerabilidade que a gente consiga acompanhar no médio prazo. Porque a gente ainda está num estágio um pouco...
Sabe resposta imediata e tal, reativa, mas esse gás vai acabar e a gente precisa ter um negócio mais contínuo depois. Aí a gente tá setando ainda qualquer desses processos. A gente está em teste de ferramenta, enfim, para dar essa visibilidade. Tenho lá vulnerabilidades conhecidas de bibliotecas, etc, que são coisas, potenciais problemas detectados automaticamente, mas não necessariamente validados pelo time.
Tem uma outra frente aqui, que são findings validados pelo time ou por IA que a gente sabe que são exposições ou coisas críticas que aí precisam ser corrigidos. Então acho que tem um lado mais cautelior e outro mais correção tempestiva que a gente tem que acertar bem o processo ainda.
A gente deveria gastar tempo olhando essas vulnerabilidades, que são não acreditas quanto deve, e corrigi-las? Ou lá pode ter muito falso negativo que a gente deveria primeiro esperar um filtro? O que tem lá já passou por uma... Mas o que está lá foi detectado automaticamente e validado por uma AI da plataforma que a gente usa, que é o Semgrep.
Então a princípio o que está lá está correto e é reachable. Mas não quer dizer que o time de infosec conseguiu desenvolver um exploit e validou que isso está público na internet. São vulnerabilidades, só que não quer dizer que ela é explorável. E ter um espaço do nosso backlog nos próximos quartos para atacar isso de maneira contínua, e aí vão ter coisas que vocês vão trazer que vão ser mais críticas, e que aí a gente tem que atuar com urgência, como se fosse um incidente. Isso é importante, porque vulnerabilidade a gente sempre vai ter.
Vulnerabilidade vai fazer parte do nosso dia a dia e a gente vai ter que ter ali um processo, um fluxo. mas o que é mais crítico agora identificado decorrente a todo esse assessment que a gente tá fazendo aqui trabalho pós-incidente, esse sim a gente vai ter que combinar vai ter que endereçar.
Uma dúvida bem prática também para o planejamento. Quanto de fato a gente vai colocar na prática de esforço dentro dos times para atuar nessas frentes de segurança? A gente tinha alocado dez por cento. A gente já tinha combinado alocado dez por cento lá na definição dos OAs, tá? Se a gente usou todo esse espaço, eu não sei, mas aí a gente vai ter que combinar ali.
Eu não sei te dar todas as respostas agora, tá? Até porque a gente tem que dizer o que deixa de ser feito. Eu já comentava que algo seria tal planejamento.
Por exemplo, quando a gente olha vulnerabilidade de bibliotecas, eu vejo que existe um processo que a gente prioriza e fica enxugando gelo. Sabe por quê? A gente corrige biblioteca a biblioteca. Quando na verdade a gente só deveria fazer upgrade do PostgreSQL e matar vinte mil vulnerabilidades de uma vez só.
Então, tem estratégias e estratégias aí que os times adotam. Todos os dias surge uma coisa nova. E aí tem o outro ponto que são as vulnerabilidades que são regras de negócio que não estão mapeadas. Não estão mapeadas, por exemplo, ferramentas automatizadas.
Quando é regra de negócio, o fluxo de processo dentro da aplicação, isso é mais crítico, porque isso uma IA não vai resolver sozinha. Isso sim a gente tem que priorizar, isso demanda capacity e muitas vezes demanda spike ou um discovery do time para poder entender como resolver.
Então eu acho que a gente precisa organizar bem aí para a gente não gastar tempo do time fazendo coisas que no final do dia não vai resolver o ponteiro. Sí, un poco en la misma línea de duda de en qué medida queremos hacer el trabajo de estado de vulnerabilidades centralizado o descentralizado.
Entendo que cada team tiene que tomar ownership. Ao mesmo tempo podemos ter algunhas vulnerabilidades que sería mellor traballar de forma centralizada desde o time de Infosec directamente. Podemos pensar un poco en esa línea, cómo dividir el trabajo entre esos dos frentes.
Acho que são duas coisas, uma é a gente se organizar aqui, né? E a outra é a gente conseguir trazer na semana que vem talvez esse tema, Ricardo. Como na semana que vem temos comitê, vamos aproveitar esse comitê. sería bo si antes do comité temos un pouco esa claridade.
Queremos tomar responsabilidad desde el time de Infosec. Tal vez alguna vulnerabilidad mayor abordar de esa manera. E remarcar con eles iso para que todos entendan que parte do traballo de cada que seres.
Incluir por favor para agenda próxima semana. Entendo que as persoas de produto non deberían estar facendo uso desa ferramenta, dunha ferramenta de enxeñería. podemos aproveitar tamén a próxima semana para comentar sobre iso tamén porque él está tratando de facer uso desa ferramenta.
A gente começou a pegar alguns casos aqui mais preocupantes. O caso que apareceu foi um caso de GPT para fazer uma automação. Usando o N8N a partir de um trigger do Datadog.
Inclusive pode ser que eu autorizara isso, porque estou recebendo continuamente petições. Agora a gente sabe de onde é que está vindo isso. Em alguns cenários até faria sentido, né? Eu acho que é bom ter essa demanda, que os times estão querendo fazer coisas.
Tal vez eso sería interesante para la próxima semana. Vosotros como personas de producto, de BP, de Analytics, van a tener autonomía para todo este tipo de tareas, más para estas otras o camino a través de ingeniería. Se tiver dúvida, nos pergunta ali, tá?
Aproveitemos no comité da próxima semana. este tema de solicitudes para marcar un poco o que debería caer de un lado o caer de otro. O incidente é unha oportunidade tamén para analizar a resposta. Eu acho que a resposta en xeral foi moi boa. A coordinación foi boa entre os diferentes teams, de poses, legal, de risco, etc. tamén con bastante axilidade nos fins de semana.
En xeral a miña impresión foi moi boa da resposta ao incidente. Mas ainda con iso, é unha oportunidade para revisar un pouco con calma o proceso, se temos algún aprendizado. algo que poderíamos mellorar desde o punto de vista de comunicación entre teams.
Sim, tem sim. Último ponto super rápido, tá? É uma empresa que vai ficar três, quatro semanas aqui na Acreditos fazendo um acesso mentalino no contexto do cartão de crédito. E esse acesso mentalinho é para identificar possíveis riscos não só no aspecto de negócio e também eles trouxeram alguns pontos de avaliação para a segurança.
Então a gente vai fazer algumas entrevistas, algumas reuniões com eles para identificar e ver se o que eles estão trazendo faz sentido. E ao final eles entregam um relatório com recomendações. Então, para compartilhar com vocês aí que vai ter essa atuação no escopo do cartão.
Ok, perfecto. Incluía na próxima semana os puntos que comentamos. Perfeito, obrigado. Obrigada, gente. Tchau, tchau.

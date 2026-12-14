# **ð Observações**  

 ago. 4, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA4MDRUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EOJrynuoHq1RFCCEWWGI0-Jnh9w5s5WHe_GWQC1TeL4/edit?usp=drive_web&tab=t.b6jmt5i5vwcg) [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/1kRwXkG3TjFCHrCTOFaflx0iqCGQ4uf8GJvhBKROvE0c/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Debates sobre arquitetura, escalabilidade de Inteligência Artificial e migração de dados de Business Intelligence definiram o projeto.  
  
**Estratégia da nova arquitetura**  
A equipe prioriza a implementação gradual de regras no orquestrador para garantir flexibilidade. A abordagem de Desenvolvimento Orientado a Testes assegura a estabilidade das edições de dados.  
  
**Escalabilidade de Inteligência Artificial**  
Preocupações sobre a transição de Provas de Conceito para arquitetura robusta destacam gargalos de infraestrutura. A engenharia acompanhará a transição para suportar a totalidade do tráfego.  
  
**Cancelamento de migração BI**  
O projeto de migração de Business Intelligence foi classificado como custo irrecuperável devido à futura substituição do sistema. A decisão final é interromper o processo para evitar investimentos desnecessários.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Compartilhar métricas: Compartilhar as últimas métricas e a quebra em cada uma das fases dos leads que não passam até o fim do serviço no Slack.
  - \[Eduardo Maçan\] Apresentar nova arquitetura: Levar de forma explícita no próximo monthly da nova arquitetura a distribuição dos leads dentro da faixa atendida pela arquitetura.
  - \[Eduardo Maçan, Aurelio Saraiva\] Acompanhar escalabilidade: Priorizar durante o mês de agosto o acompanhamento do escalado das aplicações focando na transição do contexto de MVP para resiliência e arquitetura de sistemas.
  - \[Eduardo Maçan\] Avaliar migração BI: Validar com o time de negócio a necessidade da migração do banco de BI e alinhar a estratégia com Thiago.
  - \[Renato Zannon\] Discutir escalabilidade: Provocar o time de AI Factory a discutir pontos de resiliência e escalabilidade das aplicações.

  
  

### **Detalhes**

  - **Gestão de leads e nova arquitetura**: Eduardo Maçan detalhou a estratégia para a nova arquitetura, focando na análise dos leads que não completam o fluxo, a fim de identificar as razões do descarte e priorizar o desenvolvimento das funcionalidades mais críticas. O objetivo é aumentar o volume de leads atendidos sem causar impacto negativo na originação. Eduardo Maçan se comprometeu a compartilhar as métricas atualizadas e a quebra de dados por fases no Slack.
  - **Fluxo de decisões assistidas**: Eduardo Maçan explicou o funcionamento das "decisões assistidas", um processo onde documentos que não são legíveis, por exemplo, exigem intervenção humana via portal de operações. O framework de teste avalia três estados possíveis para o lead: negado (cancelado), refluxo (usuário refaz o processo) ou aprovado. O orquestrador precisa lidar com esses estados para garantir o teste de combinações variadas de cenários.
  - **Implementação de regras no orquestrador**: Eduardo Maçan e Aurélio Saraiva discutiram a necessidade de implementar regras no orquestrador via código de forma gradual. A equipe busca evitar um modelo "Big Bang", preferindo aplicar as regras à medida que a funcionalidade avança, o que facilita negociações com as áreas de risco e comercial e garante que o backend entregue valor real ao negócio.
  - **Desenvolvimento e validação de funcionalidades**: Aurélio Saraiva alertou para o risco de implementar regras no orquestrador para fluxos ainda não desenvolvidos, como dívida externa do cliente ou garantidor, o que poderia gerar código obsoleto e testes que não validam a funcionalidade completa. Ricardo Forcano Garcia reforçou que a prioridade deve ser garantir a flexibilidade da nova arquitetura e o suporte às funcionalidades existentes antes de avançar para casos menos frequentes.
  - **Flexibilidade de dados e Test Driven Development**: Ricardo Forcano Garcia definiu como prioridade a capacidade da nova arquitetura de permitir a alteração de dados básicos — como garantias, valor do empréstimo, parcelas e dados pessoais — em qualquer estágio do processo. Eduardo Maçan confirmou que a equipe está trabalhando nessa integração e utilizando uma abordagem de "Test Driven Development" (TDD) para garantir que os refluxos de processo ocorram corretamente após as edições de dados.
  - **Roadmap de implementação e testes**: O próximo caso de uso mapeado é a troca de veículo em solicitações de financiamento, com expectativa de entrega até o dia 21. Eduardo Maçan destacou que os testes focarão no comportamento ("behavior") do sistema, em vez de chamadas técnicas específicas, para facilitar o acompanhamento. Mudanças de endereço também foram identificadas como um ponto complexo, exigindo testes específicos devido a nuances de risco e custos variáveis por localidade.
  - **Logística da reunião Monthly e ausências**: Fabricia Doria informou que a próxima reunião "Monthly" ocorrerá no dia 20 de agosto. Ricardo Forcano Garcia comunicou que estará de férias entre os dias 6 e 26, impossibilitando sua participação. Foi decidido que tópicos técnicos, como segmentação de redes e modelos de fornecedores, serão postergados para a reunião de setembro para garantir a presença de Ricardo.
  - **Escalabilidade de agentes de IA**: Aurélio Saraiva expressou preocupação com a escalabilidade das aplicações de agentes de IA (backoffice e cobrança), que atualmente operam como provas de conceito (PoC). Aurélio Saraiva destacou que o ecossistema pode não suportar um aumento para 100% do tráfego sem uma reestruturação para garantir resiliência. Ricardo Forcano Garcia defendeu que a equipe deve forçar o escalado para identificar gargalos reais de infraestrutura, solicitando que a engenharia acompanhe a transição do modelo de PoC para uma arquitetura de sistemas mais robusta durante o mês de agosto.
  - **Observabilidade e integração das equipes**: Renato Zannon mencionou que a frente de observabilidade dentro da fundação está ativa, embora a escalabilidade das "AI Factories" estivesse fora do radar até então. Eduardo Maçan confirmou que encontros entre os times estão ocorrendo para integrar a equipe de AI Factory à nova arquitetura, o que deve provocar as discussões necessárias sobre a necessidade de escalar a operação de forma segura.
  - **Impasse na migração do banco de dados de BI da Seguros**: Eduardo Maçan relatou dificuldades com a migração do banco de dados de BI da Minutos Seguros para o Red Shift, um projeto que está atrasado há meses. Existe a possibilidade de negociar com um novo fornecedor, a Compasso, ou questionar a necessidade de continuar com o contrato atual. Ricardo Forcano Garcia orientou que Eduardo Maçan consulte Thiago, que está de férias, para alinhar a estratégia, priorizando a definição da arquitetura correta em detrimento da redução de custos imediata.
  - **Reavaliação do projeto de migração de BI**: Aurélio Saraiva e Eduardo Maçan concluíram que, como a nova arquitetura de Seguros deve substituir o ecossistema antigo até o final do ano, a migração do banco de dados de BI pode não valer o esforço técnico e financeiro. Ricardo Forcano Garcia concordou em tratar o projeto como um custo irrecuperável ("sunk cost"), sugerindo que a melhor decisão é provavelmente não realizar a migração, dependendo da confirmação de que não existem obrigações contratuais impeditivas.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=dYOWR5iGiKghxQLAfpxzDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 4, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:00**

  

**Eduardo Maçan:** Inclusive, a gente tem feito porque a qual é a ideia? A ideia é a gente olhar para esses leades que não passam até o fim do aloserviço, olhar paraa razão, pelo volume e a razão desses de que esses leads não estão passando e focar em atender exatamente aquela feature que tá faltando para esses leads em maior número. Porque eh qual é a nossa filosofia aqui, né? Não, isso não é tanto sobre o pressure test, mas acho que vale a pena eh reforçar. Eh, a ideia é a gente atender o maior número de leads dentro dessa faixa que tá sendo eh transferida pra nova arquitetura para depois aumentar a faixa, né? porque senão a gente a gente cai em muita muito descarte e aí começar a impactar na originação. Então a ideia é justamente isso. A gente tem monitorado, eu só não tenho os números de de cabeça aqui, mas eu posso compartilhar com você as últimas métricas e a quebra em cada uma das fases

**Ricardo Forcano Garcia:** Sì,

**Eduardo Maçan:** ali.

**Ricardo Forcano Garcia:** compartilhe depois no SL por favor.

**Eduardo Maçan:** Esse esse é um dos temas que eu te queria ter trazido pro para esse último monthly e não deu, mas eu quero levar de forma mais explícita no próximo monthly da nova arquitetura.

  
  

### **00:01:17**

  

**Eduardo Maçan:** Eh, como é que a gente tá vendo a distribuição dos leads dentro dessa faixa que tá sendo atendida pela nova arquitetura? E o fluxo é linear, né, no pressure test, mas nem tanto, porque na verdade só o início e o fim dele são fixos, né? Eh, no meio do caminho, qualquer um desses componentes que estão marcados aqui podem ser chamados eh em em qualquer ordem. Eh, depende muito mais da situação ali do que o Existe, claro, um caminho mais normal dentro deles, mas a gente também tá olhando para essas variações. E isso já foi feito em 10/07, né, esse caminho e agora até conseguimos pegar uma uma um problema em produção. Agora, esse essa fase aqui, refluxos de decisões assistidas, eh esse daqui testa todos os cenários que a gente já implementou de decisões assistidas, que seja, por exemplo, um documento que foi carregado e não tá legível e precisa de uma atuação humana. Eh, isso é o que a gente chamou de decisão assistida. ele vai pro portal de operações, um humano diz se sim ou se não. E aí a a isso gera três estados possíveis, né? é negado, eh, negado do tipo, eh, cancela esse lead, é um problema muito sério.

  
  

### **00:02:46**

  

**Eduardo Maçan:** Então, eh, é um outro que é negado, mas não derruba o lead, o usuário pode voltar e refazer e aí gera um refluxo mesmo propriamente dito. E o terceiro estado é aprovado. Então, para esses eh momentos em que as decisões assistidas podem acontecer, o framework testa as diferentes possibilidades e o como o orquestrador e a LAN Application eh se comportaram. qual foi o próximo estado que foi decidido para ela, paraa gente poder fazer a eh um teste de combinatório e explorar os diversos cenários. O por que que é importante dizer que a gente tem isso daqui pro pros casos que a gente já construiu? Isso fala um pouquinho do desse do ponto quatro também, que é onde a gente tá agora, porque a gente precisa implementar as regras, implementar as chamadas no orquestrador com código. E aí, Aurélio, me ajuda a explicar se eu se eu não for didático aqui o suficiente, mas a gente precisa implementar essas regras com código no orquestrador para para poder testar. Então, a a gente se a gente a gente teria que para fazer os testes de, por exemplo, de todos os refluxos, mesmo antes de ter a os componentes e as regras implementadas, a gente teria que fazer toda a implementação do orquestrador eh no Big Bang inicial.

  
  

### **00:04:21**

  

**Eduardo Maçan:** O que a gente tá buscando fazer é eh levantar essas regras, implementar essas regras que muitas vezes precisam ser negociadas ali com risco, com comercial. a gente não necessariamente vai aplicar os mesmos modelos, as mesmas regras da da arquitetura anterior. Então, a gente tá fazendo isso à medida que a gente avança nessa funcionalidade. Se a gente fosse fazer um grande mapa de todos os refluxos possíveis e todas as decisões de negócio a serem tomadas eh em cada uma desse, em cada um desses cenários, a gente entraria num modelo de implementar, implementar implementar o backend sem entregar valor final pro negócio ainda, porque a gente precisa fazer ao mesmo tempo as regras, integrações e componentes muitas vezes.

**Ricardo Forcano Garcia:** un exemplo das reglas para entender

**Eduardo Maçan:** H, agora por

**Aurelio Saraiva:** Eh, por exemplo, ô Ricardo,

**Ricardo Forcano Garcia:** Mir

**Aurelio Saraiva:** eh, uma das partes do fluxo é lidar com dívida externa do cliente, eh, e garantidor, né, que é, ou seja, o quem tá pedindo empréstimo não é o proprietário do veículo, tá? Então, eh, a gente precisa colocar isso no orquestrador para testar os N fluxo envolvendo esses cenários aqui. Só que a gente não tem implementado. a gente ainda nada para lidar com garantidor, né?

  
  

### **00:05:52**

  

**Aurelio Saraiva:** A gente não desenvolveu essa parte ainda, né? Eh, e a gente também ainda não desenvolveu 100% a parte de lidar com dívida externa do do cliente, né? Então,

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** eu trazer essas regras pro orquestrador significa que eu vou est implementando uma regra de negócio lá que ela não vai tregar nada, né? Eh, é um código que pode ficar ficar abandonado ali, né? ele vai eh é um teste que eh ele tende a envelhecer, né? Porque eu no final eu não validei ele completamente, eu validei o orquestrador, mas eu não validei a feiture completa, né? E aí existe o risco da gente implementar muitas regras no orquestrador de vários fluxos, de coisas que a gente nem chegou ainda a implementar. E aí a gente, quando a gente pode implementar, pode ser que a gente descubra que a gente tem que implementar diferente, né?

**Ricardo Forcano Garcia:** entendo que casos diferentes, no una cosa para funcional que a gente implement arquitectura para poder facer esos refluxos un caso que arquitectura no inclalidade que aa están pendentes Então euo que o primeiro é o primeiro mais importante, não para para o que já implementamos, o que já forma parte a que é parte da funcionalidade da nova

  
  

### **00:07:13**

  

**Aurelio Saraiva:** Mhm.

**Ricardo Forcano Garcia:** arquitetura garantir que temos esa capacidade de flexibilizar o fluxo do proceso con cliente, ¿no?

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** o alterar os dados de alguno de esos componentes que existen dentro da nova arquitectura, etcétera, etcétera. Es un caso. Luego a implementa de casos novos e non me preocupa tanto porque temos que desenvolver, temos que acordar con negocio, como facer, etcétera, non?

**Eduardo Maçan:** É, e aí a gente inclui nos casos novos mesmo, casos que já são atendidos e mapeados na arquitetura antiga, porque quando a gente tá trazendo esses use cases paraa arquitetura nova, a gente tá rediscutindo regras, integrações, etc. para tentar fazer uma coisa.

**Ricardo Forcano Garcia:** O primeiro que eu falei, como estariamos? Ol,

**Eduardo Maçan:** Hoje a gente já tá com até aqui com todos com os

**Ricardo Forcano Garcia:** no, no.

**Eduardo Maçan:** refluxos.

**Ricardo Forcano Garcia:** Eh, bu eh si entendo que por exemplo o caso de un cliente que está na estera de orina e que recorreu praticamente todo o fluxo da estera etcétera, e de repente a final do processo que mudar algum dado eh do carro, não tem que fazer un refluxo para alterar un dado, não da garantía.

  
  

### **00:08:44**

  

**Ricardo Forcano Garcia:** No, eh, entendo que iso a nova arquitetura permite fazer com facilidade ou

**Eduardo Maçan:** permite e é esse esse quatro aqui que são as alterações de dados que a gente tá trabalhando agora.

**Ricardo Forcano Garcia:** não?

**Eduardo Maçan:** Hoje a gente não tem, e na arquitetura antiga, a gente também não tinha a possibilidade do próprio cliente modificar uma eh a gente precisa implementar na Lowan Application, né, essa a não só a a possibilidade de editar as APIs, elas já existem, mas a gente precisa mapear o uma edição de, por exemplo, sei lá, eu alterei o veículo da da proposta. Ah, todo esse framework que é o asset, né, notifica application que houve uma alteração. A application muda o estado dela para dizendo que o asset anterior foi invalidado,

**Ricardo Forcano Garcia:** Ja.

**Eduardo Maçan:** o orquestrador determina qual vai ser o próximo estado. Isso é o que a gente tá construindo agora, essa integração desses espaços todos. Então assim, a a por isso que a gente também tá fazendo aqui o estudo de como eh a gente vai colocar eh como não, a gente já sabe como, mas das regras que a gente vai colocar e dos casos nos testes também. A gente tá fazendo os testes quase como o test driven development. A gente faz o teste,

  
  

### **00:10:06**

  

**Ricardo Forcano Garcia:** mas é a minha dúvida. Estamos fazendo testes mesmos para eh garantir que a

**Eduardo Maçan:** implementa.

**Ricardo Forcano Garcia:** arquitectura ya resolvia iso resolvi iso ou estamos facendo test driven development porque a arquitectura no resolvía iso

**Eduardo Maçan:** A arquitetura atual resolve isso, ela dá funcionalidade pra gente tratar isso. Tá, a gente tá fazendo os testes, eh, teste driven development porque assim, a gente tá eh desenvolvendo a a funcionalidade de alteração dos dados pro cliente poder alterar os dados. Isso não existia, isso a gente tá colocando agora. Então, a gente tá fazendo essa funcionalidade e colocando os testes para garantir que o

**Ricardo Forcano Garcia:** Ja.

**Eduardo Maçan:** o os refluxos aconteçam da maneira eh mais

**Ricardo Forcano Garcia:** Qual? OK. Eu acho que entendi.

**Eduardo Maçan:** correta.

**Ricardo Forcano Garcia:** Eh, então o o meu único punto é a priorização que eu comentei, não? Eu priorizaria primeiro todo que tem que ver con dar flexibiliz flexibilidade para alteração de dados básicos, não? que tem que ver con a garantía,

**Eduardo Maçan:** Endereço.

**Ricardo Forcano Garcia:** con o tamaño de empréstimo,

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** número de parcelas, eh dados da persoa, etcétera.

  
  

### **00:11:27**

  

**Ricardo Forcano Garcia:** Os dados que sempre temos eh que ya están nos componentes de arquitectura, garantir que podemos alterar eh os dados en qualquer momento, tornar de volta, mudar, continuar, etcétera. Para min iso sería primeira prioridade e logo outra prioridade é os casos que falou Aurelio. que incorporar funcionalid adicional como por exemplo o cliente que una divida externa o que un garantidor que diferente do dono do da garantía etcétera. Eu porque esos casos van a ser máis pequenos, entendo que en volumetría vamos a ter a miña hipótese é que vamos a ter moitos máis clientes que no processo de originas no momento dado queren mudar algú dado garantía de los

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** mesmos de préstimo etca clientes en esos casos un poco más corner cases que aa precis desenvolvidos, no? Vocês concordan con

**Eduardo Maçan:** Sim. Tanto que eu até avancei aqui pro final.

**Ricardo Forcano Garcia:** iso?

**Eduardo Maçan:** O próximo caso que tá mapeado para eles é justamente de troca do veículo. Eventualmente você tá vai tá fazendo um uma solicitação de financiamento com o carro a não atingiu o valor que você queria. Fal, pô, eu tenho um outro carro, vou usar esse outro carro como garantia. a gente deveria voltar no no nos na nos motores, na nas regras ali necessárias para validar aquele segundo carro e seguir com o mesma originação, com o mesmo.

  
  

### **00:13:04**

  

**Eduardo Maçan:** Então, esse é o próximo caso. a expectativa é a gente já tá com isso, eh, com isso pronto até dia 21, né, que primeiro a gente fazer assim algumas eh melhorias aqui na na maneira de expressar o teste, porque a gente quer usar menos linguagem técnica do tipo chamou essa API, ela retornou erro, faz retrial e focar muito mais no behavior, né? você fala assim, ah, eh, até pra gente poder gerar automaticamente o acompanhamento para pessoas que não tão acompanhando nesse nível de granularidade. que o eh não é importante se a gente teve que fazer duas chamadas paraa mesma PI para poder ter o resultado, porque a primeira falhou. O importante é se o cliente chegou e fez uma alteração, eh, em que casos ele conseguiu, em que casos ele não conseguiu e se as decisões do orquestrador foram corretas, né? É isso que a gente tá olhando. A gente escolheu o a troca do veículo e alguns dados básicos. Um dos que a gente tava checando ali, a possibilidade era endereço, mas o o endereço é até mais complexo,

**Aurelio Saraiva:** O

**Eduardo Maçan:** é até um ponto interessante que eu aprendi, chegou a minha a minha ao meu conhecimento recentemente, porque se você mudar o seu endereço dentro da mesma cidade, talvez eh não haja tanta tanto problema.

  
  

### **00:14:37**

  

**Eduardo Maçan:** Você só faz uma atualização, roda uma política e funciona. Mas se você alterar de repente para um outro estado, os valores de coisas como licenciamento de veículo, etc, que entram na composição, mudam. Eh, o fator de risco, dependendo, sei lá, Rio de Janeiro geralmente tem um fator de risco mais alto. Então, assim, até a troca de endereço, que aparentemente soa simples, tem nuances que vão ser vão precisar ser testadas caso a

**Ricardo Forcano Garcia:** Sì,

**Eduardo Maçan:** caso.

**Ricardo Forcano Garcia:** inclusive podemos dar préstimo dependendo eh da idade,

**Eduardo Maçan:** Então,

**Ricardo Forcano Garcia:** non?

**Eduardo Maçan:** o veículo, endereço e dados pessoais são as coisas que estão mais prioritárias.

**Ricardo Forcano Garcia:** OK. OK. Ah, perfecto, perfecto. Vamos a avanzar con iso. Eh, perfeito. OK. Algum outro tema que vocês queirán comentar? Eh, só para lembrar, eu estou saindo de ferias na quinta,

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** día 6, tornarei de volta 26, eh, que uns días antes do do offside. Eh, si eu no estar participando reunicamente eu vouar no meu slalqu

  
  

### **00:15:53**

  

**Eduardo Maçan:** Eu

**Ricardo Forcano Garcia:** cosic o si algú tema urgente ligar o mandar WhatsApp algum anticipação das férias que vocês quer ou comentar?

**Fabricia Doria:** Ricardo,

**Eduardo Maçan:** vou ceder a vez, depois eu volto.

**Fabricia Doria:** não,

**Ricardo Forcano Garcia:** Desculpe.

**Fabricia Doria:** eu ia só comentar que esse mês a Montley vai ser uma semana antes, né? Então a Mley vai ser lá no dia 20,

**Ricardo Forcano Garcia:** Si,

**Eduardo Maçan:** Sì.

**Ricardo Forcano Garcia:** eu non vou a estar,

**Fabricia Doria:** né?

**Ricardo Forcano Garcia:** eu non vou a estar para modl porque non,

**Fabricia Doria:** Tá?

**Ricardo Forcano Garcia:** eu teño que conectar na verdade duas reuni ao consello, rauni con a conectar para mold porque senón no

**Fabricia Doria:** Não, não,

**Ricardo Forcano Garcia:** estar reunas semanas,

**Fabricia Doria:** senão você não vai estar de é a pergunta do

**Ricardo Forcano Garcia:** non? Mas vocês podem eh gerenciar perfectamente e

**Fabricia Doria:** mar.

**Ricardo Forcano Garcia:** eh quando est de volta podemos

**Fabricia Doria:** Não, perfeito. Era mais só para saber se tinha algum outro tema fora os que a gente já anotou para levar,

**Ricardo Forcano Garcia:** comentar

**Fabricia Doria:** se você queria que levasse algum outro ponto, tá? Porque a gente já já pegou ali na na sexta-feira os que a gente identificou que precisava dar um retorno na próxima.

  
  

### **00:17:11**

  

**Ricardo Forcano Garcia:** si euo que combinamos llevar algunos temas do retorno Eu non lembro que temas eran agora mesmo, na verdade. Eu acho que era o tema de fornecedores, era uno dos temas, non? E outro tema

**Fabricia Doria:** era o percentual de de hoje da clareza do percentual ali dos 33% que a gente falou que tem hoje com uso de a, né? O que que eram ferramentas internas, o que que era externo, né? A gente falou com relação ali à parte de perímetro de rede, né?

**Ricardo Forcano Garcia:** Sì,

**Fabricia Doria:** Pra gente compartilhar um pouco da clareza.

**Ricardo Forcano Garcia:** à

**Fabricia Doria:** Eh, a gente comentou também sobre possíveis, né? Yeah. aí com outras empresas também,

**Ricardo Forcano Garcia:** Sì, tal vez estava pensando que

**Fabricia Doria:** né?

**Ricardo Forcano Garcia:** eh o tema de segmentação de redes en particular e e o modelo de fornecedores,

**Fabricia Doria:** M.

**Ricardo Forcano Garcia:** o que son temas un pouco técnicos talvez poder deixar para mod de setembro e para eu poder participar e nesta mold de agosto vocês podem ter una actualização conocer un pouco do progreso das frentes de traballo, as iniciativas, as métricas, indicadores, etc.

**Fabricia Doria:** Pode deixar, tá? Até porque a gente também não conseguiu fechar muito o tema ali de resiliência, né?

  
  

### **00:18:40**

  

**Fabricia Doria:** Faltou ali ao final, a gente também não conseguiu, mas eu acho que esses temas técnicos a gente puxa lá na outra, então tá, a gente dá mais status.

**Ricardo Forcano Garcia:** Sim, como vocês veiam, mas cone critério eu acho que podemos fazer

**Aurelio Saraiva:** Tá? Eh,

**Ricardo Forcano Garcia:** sim.

**Aurelio Saraiva:** eu ia comentar sobre esse ponto de resiliência aí, né, que tem um ponto que tá me chamando atenção, Ricardo, que é a gente tem falado muito aí em alguns fóruns, né, de expandir, né, eh, o percentual que os agentes, tanto de backoffice quanto agente conversacional, né, de cobranças tão tão atuando aí no no dia a dia, tá? percentual de de atuação. Eh, com todo mundo que eu converso de desenvolvimento ali assim, cara, e eu questiono, gente, se eu colocar 100% do tráfego da nossa operação pros agente, o que que acontece? quebra assim, derruba, sabe assim? Eh, eh, a nossa infraestrutura, o que foi feito, tá,

**Ricardo Forcano Garcia:** Tá.

**Aurelio Saraiva:** em qualquer em qualquer frente de Ah, tá, tá, Ricardo, eh foi um poque, foram MVP que assim, cara, eh, não dá pra gente escalar escalar a solução aí, né?

  
  

### **00:19:51**

  

**Aurelio Saraiva:** E a gente tá e a gente não tá falando disso aí,

**Ricardo Forcano Garcia:** Hm.

**Aurelio Saraiva:** a gente não tá priorizando, né? E aí isso me preocupa o ponto que, ah, vamos sair de 10% para 50%. Claro, o nosso nosso ecossistema não vai suportar assim, nosso ecossistema suporta, né? Mas essas aplicações que foram criadas, elas foram criadas para validar um conceito, validar uma uma ideia, validar um fluxo e não tá sendo pensado em resiliência e escalabilidade dessas aplicações, né?

**Ricardo Forcano Garcia:** Mas ese é precisamente o punto. Punto porque eu estou pedido, escalado, porque eu quero os teames encontrar esos desafíos e a melhor forma de encontrar esando a escalar e encontrando a a dificultade de facer porque o sistema não soporta a volumetría, non? Eh, de todas maneiras, eh, primeiro vamos a ir a 100%. Segundo,

**Aurelio Saraiva:** Mhm.

**Ricardo Forcano Garcia:** estamos falando de copos acotados, no? Por exemplo, falamos collections,

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** mas na verdade estamos falando de collections autoequity a 30 texto WhatsApp. Então o perímetro volumetra è pequeno inclusive consiguiendo al 100% que estamos 100% a comenzar 310 a estamos autoequity texto WhatsApp

  
  

### **00:21:08**

  

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** então inclusive inclusive con meu pedido de acelerar o escalado eu ao que o salto e volume que vamos a dar no m de agosto e também non va ser tan grande, mas si que esperaria que sea un poco grande como para provocar esos desafios que você mencionou.

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** Es é precisamente o punto porque en lugar de teorizar noente aumente o escalado vamos a encontrar un problema queor vamos pela frente e vamos ir encontrando os desafios vamos ir resolviendo si no continuamos teorizando e no avan

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** Amos,

**Aurelio Saraiva:** É, o meu ponto é que é é que assim, esse essas aplicações, né, elas estão elas começam a se tornar complexas,

**Ricardo Forcano Garcia:** não

**Aurelio Saraiva:** tá? Por exemplo, e elas começam a ter um impacto na originação. A o agente de a de que o Deck era ali que tá trabalhando, né, da estrutura de autoec, ele sozinho já tá sendo responsável por 15 milhões da originação de auto, tá? Então, assim, é um volume grande. Aí é, aí eu expando eh eu expando o percentual de CI.

  
  

### **00:22:19**

  

**Ricardo Forcano Garcia:** Seja

**Aurelio Saraiva:** E chega num ponto que o agente quebra, ou seja, o time não consegue resolver, né, e ou leva muito tempo para resolver, o impacto na originação é alto, né, porque a gente não tá olhando, a gente não tá olhando a arquitetura dessas aplicações,

**Ricardo Forcano Garcia:** m

**Aurelio Saraiva:** porque assim, é tudo poque ainda, né? Eu acho que a gente tem que avançar, mas eu acho que em paralelo a gente não tá olhando o que que a gente deveria fazer para poder escalar, sabe? Não é que a gente deveria parar,

**Ricardo Forcano Garcia:** debería Sì,

**Aurelio Saraiva:** sabe? Mas eu acho que em paralelo, né?

**Ricardo Forcano Garcia:** sì,

**Aurelio Saraiva:** deveria pegar algumas pessoas mais sênias ali, né, gente? Olha só,

**Ricardo Forcano Garcia:** sì.

**Aurelio Saraiva:** a gente precisa organizar. O que que a gente precisa fazer aqui para ter resiliência? Que que a gente precisa para ter métricas, né? Para saber que se algo tá quebrando, né? Tá dando problema, não sei, né? Então,

**Ricardo Forcano Garcia:** Si,

  
  

### **00:23:06**

  

**Aurelio Saraiva:** eh,

**Ricardo Forcano Garcia:** non na parte das métricas,

**Aurelio Saraiva:** tá faltando

**Ricardo Forcano Garcia:** na parte das métricas é o que estamos falando,

**Aurelio Saraiva:** essa

**Ricardo Forcano Garcia:** a torre de controles, etcétera, mas que aínda temos que criar tamén, non? Non, non, mais concordo 100% con vosted.

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** De facto, eu pediría a vocês eh acompañar eh en paralelo con esa frente de traballo,

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** no acompañar porque certo os teames de dos squads de factory eles no van a ter a

**Eduardo Maçan:** Ora

**Ricardo Forcano Garcia:** capacidade de pensar sobre iso, no? están focados nacional e precisamos eh o apoio de de vocês para começar a pensar na arquitectura certa para poder escalar com resilencia e con monitoramento, etc. Então, ou si concordo 100% e da da mesma forma que eu pedi aos

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** quash eh eh ter prioridade no escalado, eu pediría a vocês também durante este mês de agosto ter prioridade en acompañar o escalado con ese traballo, no? De como temos que mudar de un contexto depoque a un contexto de arquitectura de sistemas de acréditas, não?

  
  

### **00:24:12**

  

**Ricardo Forcano Garcia:** que va a ser un proceso ao longo de semanas, mas temos que comenzar, ese é un pouco o meu punto,

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** temos que comenzar a a pensar en iso. Eh, e eu quero provocar un pouco a necesidade de de fazer por como consecuencia do escalado. Senón, nunca nunca vamos a encontrar a necesidade de fazer, non?

**Renato Zannon:** Perfeito. É melhor fazer sob controle no momento que a gente ainda consegue virar o percentual do que vira um volume que a gente não consegue atender de repente, né? É, eu a gente tá com a frente lá de de observabilidade dentro de foundation, né? Hoje teve a guilda inclusive. Eh, mas confesso que tava meio fora do radar esse no meu pessoalmente, esse ponto da escalabilidade na II colar junto com eles, talvez provocar, porque isso não veio como umas das dores, né? eh, de forma orgânica do team, mas a gente pode provocar e ver o que a gente consegue ajudar mais diretamente, né? A gente tava focando ali em financial risco, eh, aplicações tier um e que a gente tem ali que são críticas pros produtos mais estabelecidos, mas acho que tava um pouco fora do radar esse ponto das EI Factories.

**Ricardo Forcano Garcia:** Sì, non e o o meu pedido de ter foco eh no escalado foi ontem, não foi un día ou do días eh atrás, non?

  
  

### **00:25:33**

  

**Ricardo Forcano Garcia:** para aproveitar o mês de agosto iso, non? Mas si un pouco euo que o conceito o conceito é que dentro deuns meses, se temos sucesso con todo o que estamos fazendo, eh, na operação na operação do negócio da créditas vai acontecer via, não não vai ser eh proyectos, iniciativas poucas, não vai ser a operação mesma. Então todo que estamos facendo enería, temos que comenzar a a mudar a pensar nos sistemas idénticos first porque embora aí ten porcentages pequenos dentro de 3 6 9 meses van a ter e a maioria da operação, non? Então en todo o que facemos em termos de arquitectura, resilencia, observabilidade, todo venimos de un mundo en que estamos oando sistema tradicional, arquitectura tradicional eh con nova arquitectura que estamos eh desplegando vamos a ter que dar máis foco en todo o que facemos aos sistemas porque van a tornar a operação mesma da compañía en poucos meses, non?

**Aurelio Saraiva:** Yeah.

**Eduardo Maçan:** e

**Ricardo Forcano Garcia:** algú se algú momento identifican algú eh de breaker,

**Eduardo Maçan:** sobre

**Ricardo Forcano Garcia:** no? algún punto en que creen que o risco está chegando a un nivel de criticidade moito alto. E vamos a falar sobre iso tamén, eh porque eu estou provocando eh para provocar precisamente esta conversa que estamos tendo agora mesmo, este acompañar ves etcétera e e é a provocar aos quas para avanzar etc.

  
  

### **00:27:18**

  

**Ricardo Forcano Garcia:** al mesmo tempo que desde inería responsabilo

**Eduardo Maçan:** Eu

**Ricardo Forcano Garcia:** rápido que deberíamos estevando un punto de criticar comentar gerenciar iso

**Eduardo Maçan:** só comentar que a gente já tá tendo hoje e amanhã alguns encontros com o time de A Factory para integração na nova arquitetura. Então acho que esse ponto de da necessidade de escalar, provavelmente vai ser eh se não tocado, levantado ali nesse grupo. A gente tá fazendo essa aproximação dos dois times.

**Ricardo Forcano Garcia:** H

**Aurelio Saraiva:** É, eu já levantei, na verdade, né? E aí que tá o próprio time fala assim, se tá é complicado se a gente quiser dobrar o a operação,

**Ricardo Forcano Garcia:** Vocês

**Aurelio Saraiva:** né? Então, por isso que eu levantei isso aí, né? O próprio time já trouxe isso no questionamento que eu fiz nessa reunião, né?

**Ricardo Forcano Garcia:** tem que como responsáveis da arquitectura tem que pressionar essa direção, não?

**Eduardo Maçan:** Yeah.

**Ricardo Forcano Garcia:** na minha responsabilidade de presionar no escalado. A responsabilidade de AWS é presionar con arquitectura e no equilibrio esta virtude como Aristóteles definiu faz muitos séculos no estádo entend criterio para

**Fabricia Doria:** Esperamos

**Eduardo Maçan:** Sim.

  
  

### **00:28:44**

  

**Ricardo Forcano Garcia:** supervisar a evolu cosa vamos a falar

**Fabricia Doria:** ter que te chamar para nada. Nossa missão é não te acionar.

**Ricardo Forcano Garcia:** No, no, no, mas algún momento precisando e podemos fazer eh sem

**Fabricia Doria:** Não, a gente sabe, a gente sabe.

**Ricardo Forcano Garcia:** problema.

**Eduardo Maçan:** Se ninguém tiver mais nenhuma, eu vou dar só um último headsup, eh, para aproveitando, então, que a gente lá em seguros, né? Eh, tem um tema que o Sérgio perguntou na na Mfley lá sobre a as migrações. Ah, a gente tem eh a migração do banco de BI, né, que a gente espera uma economia grande já desligando esses bancos. Esperamos que isso já aconteça agora em agosto. O que tá acontecendo ali? era para já ter acontecido, já ter sido concluído o processo de migração, acho que no na virada do ano, mas a gente até tava num momento Yeah. A gente tava checando se a gente não deveria cancelar o contrato e os últimos pagamentos daquele contrato, porque eles não entregaram o que tava o que tava acontecendo. O Thiago tava olhando essa migração para pro red shift. E aí agora eh a gente tá no impasse eh impasse assim, a gente tá olhando ali qual que é o melhor estratégia.

  
  

### **00:30:13**

  

**Eduardo Maçan:** Se a gente insiste com eles por questões contratuais, por questões, enfim, uma série de outras situações, para eles concluírem esse projeto, o que nos dá um certo risco. Se eles não concluíram até agora, será que eles vão conseguir concluir nesse período? Ou se a gente olha para uma outra para um outro fornecedor, né? A gente tá nesse momento tendo, a gente vai ter hoje uma reunião de negociação. Quem é o outro fornecedor? O outro fornecedor possível é a Compasso. Eh, pois é, vi falando, fazendo carinhas ali, porque a Compasso tem experiência nisso, já atende ali o o já atende ali, né? Eh, principalmente o Thiago ali e tem atendido a gente

**Ricardo Forcano Garcia:** Mas qual é o fornecedor atual?

**Eduardo Maçan:** queiros.

**Ricardo Forcano Garcia:** Não, não conheço. Não conheço.

**Eduardo Maçan:** É, eh,

**Ricardo Forcano Garcia:** E e que que é exatamente o que está

**Eduardo Maçan:** ele só eles estão fornecendo a

**Ricardo Forcano Garcia:** fornecendo?

**Eduardo Maçan:** migração dos bancos da Minutos Seguros, né, de de seguros, dos bancos de de BI. É uma réplica do banco de produção que as pessoas usam para eh eles eles estavam migrando tabela a tabela, dado a dado, entendendo todas as as mecânicas por trás da construção dos dados ali e levando pro Red Shift.

  
  

### **00:31:36**

  

**Eduardo Maçan:** Isso já atrasou se

**Ricardo Forcano Garcia:** Mas na verdade eh no sé que

**Eduardo Maçan:** meses.

**Ricardo Forcano Garcia:** estamos agora falando de mudar a datab que ten que ver con dados, não?

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** E en breve, então não sei se queremos fazer un proceso de mudança a red neste

**Eduardo Maçan:** E

**Ricardo Forcano Garcia:** momento.

**Eduardo Maçan:** então, eh, nesse momento talvez não, mas isso já vence. era para ter terminado no ano passado, sabe?

**Ricardo Forcano Garcia:** Ya, ya ja,

**Eduardo Maçan:** E e seguros e seguros precisa disso pra gente fazer desligamento desse desse banco e economizar algumas

**Ricardo Forcano Garcia:** ja.

**Eduardo Maçan:** licenças. Essa é metade da questão que a gente tá lidando agora. A outra

**Ricardo Forcano Garcia:** Mas iso você não sei como de coordenado está congo,

**Eduardo Maçan:** metade.

**Ricardo Forcano Garcia:** não é um tema de arquitetura de dados e ent deinir deber o criterio

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** para combinar o atraso que temos c\*\*\* mudanza que va convergiendo concis de mudar para databaks. No sé, una possibilita, no mudar para ser mudan bricks. de mudar agora dentro de se meses vol a mudar de

**Eduardo Maçan:** Exato.

  
  

### **00:33:00**

  

**Aurelio Saraiva:** 어,

**Eduardo Maçan:** Eh,

**Ricardo Forcano Garcia:** novo.

**Eduardo Maçan:** eh, pelo tanto que falta.

**Aurelio Saraiva:** маса.

**Eduardo Maçan:** Oi, caí. dizer que pelo que falta do projeto, eh, talvez fosse, fizesse mais sentido concluí-lo, porque é mais difícil sair da, da arquitetura de seguros para algum outra fonte de dados do que da Red Shift pro Data Breaks. Então, talvez esse fosse um caminho mais viável.

**Ricardo Forcano Garcia:** Depende do estado do proecto. Eu não tenho ni idea. Sì.

**Eduardo Maçan:** E aí outra o outro fator que eu tô tentando ajudar eh eh desenrolar ali é essa essa negociação com a Compasso, porque aí até a a incorporação daquele profissional que a gente queria trazer, ela meio que tá condicionada a novos eh novas possibilidades de contratos com a compasso. Aí o

**Ricardo Forcano Garcia:** Mas compá era a colaboração que a gente tinha de graça pelo

**Eduardo Maçan:** Thaago,

**Ricardo Forcano Garcia:** AWS

**Eduardo Maçan:** sim, mas eles já eles já ofereceram serviços de dados e de migrações no passado, gente, e foram bem e eles estão e aí o Ricardo, ô Ricardo,

**Ricardo Forcano Garcia:** ไป

**Eduardo Maçan:** o Thiago colocou assim nessa negociação eventualmente a possibilidade pra gente poder ter a internalização do Gustavo lá da, né, de Iá de Seguros.

  
  

### **00:34:17**

  

**Eduardo Maçan:** ah, uma negociação de eventualmente um novo projeto, que seria essa conclusão dessa migração. Então, eh, se essa semana a gente não sair com uma conclusão, eu vou talvez te mandar uma mensagem dizendo assim: "Olha, seguir pelo caminho A ou pelo caminho B,

**Ricardo Forcano Garcia:** Sì, sì.

**Eduardo Maçan:** porque acho que isso já tá

**Ricardo Forcano Garcia:** Eh,

**Eduardo Maçan:** demorando.

**Ricardo Forcano Garcia:** antes de de contactarme a você debería contactar a Thiago que está de ferias porque debería ser a conociar iso

**Eduardo Maçan:** Perfeito. Mas só para te dar um headsup, porque assim, surgiu no mão da da das dificuldades da que a gente tava tendo para fazer a redução dos custos e isso é uma das coisas que tá entrando no caminho. Eu não tive muito espaço ali, fiquei um pouco sem saber como transmitir essa informação pro Sérgio ali na hora. E aí

**Ricardo Forcano Garcia:** Además para esa parte de reduz de custos é un poco secundaria o

**Eduardo Maçan:** fala

**Ricardo Forcano Garcia:** que estamos falando que quero dier se obetivo de custos en lugar de ter en setembro temos en deembro

**Eduardo Maçan:** tá

**Ricardo Forcano Garcia:** eniro, no tan importante,

**Eduardo Maçan:** perfeito.

**Ricardo Forcano Garcia:** important para importante como facemos eh o processo de mudança con esa complexidade de queamos una mudanza en proceso a reciel tomando a decisud a data bricks.

  
  

### **00:35:42**

  

**Ricardo Forcano Garcia:** Ent todo ese proceso desmunisado eh do proceso de mudanza mesmo e arquitectura objetivo qual é a mellor soluo desde punto de vista de proecto de mudança, arquitectura etcera implica que temos una zona redus de custos de 3 meses no tanto problema o que problema é si como consecuencia deo vamos a ter un proceso de mudano, complexo ou refacer de novo dentro de 6 meses, etcétera, non?

**Eduardo Maçan:** Sim. Bom, era isso. Prometo não interromper suas férias com esse assunto. falar com o Thiago.

**Ricardo Forcano Garcia:** me contactar o meu punto que Thiago como

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** responsableir debería ser a poa tratando de tomar esa decisão, non? Se vocês querem podemos comentar sem problema.

**Eduardo Maçan:** Perfeito.

**Aurelio Saraiva:** Eh, que eu ia perguntar assim, eh, existe uma e tá tá bem Eu conversando com com o Jonathan,

**Ricardo Forcano Garcia:** Aurelio

**Aurelio Saraiva:** tá, que é o principal lá de seguro, ele tá bem otimista que final do ano a gente desliga o ecossistema antigo de seguros e usa 100% no novo, a nova solução. Por que que a gente tá fazendo migração do banco de dados de B se eu tô migrando com uma solução nova dentro de casa?

  
  

### **00:37:08**

  

**Aurelio Saraiva:** Sabe porque eu não entendi porque a gente tá fazendo uma migração para depois recriar tudo num outro banco de

**Eduardo Maçan:** É porque é porque ela

**Aurelio Saraiva:** dados.

**Eduardo Maçan:** começou antes do processo do projeto da nova arquitetura.

**Aurelio Saraiva:** Não, mas aí cancela agora,

**Eduardo Maçan:** Isso já Pois

**Aurelio Saraiva:** sabe? Mas aí cancela assim,

**Eduardo Maçan:** é.

**Aurelio Saraiva:** assim, em seis meses, é, aí que tá assim, em seis meses eu vou eu vou migrar para uma outra arquitetura que o time vai ter que reconstruir o todo, já tá tendo que reconstruir toda a estrutura de dados nova ali, cara. Deixa o banco banco de dados de BI do jeito que tá até agora lá até o final do ano e depois a gente só desliga, né? Por que que eu tenho que fazer imigração?

**Eduardo Maçan:** Essa é essa é uma da é um dos pontos que eu tava comentando com o Ricardo, que talvez eu decida, eu dê meu eh meu conselho da gente seguir por esse caminho, por exemplo. Então,

**Ricardo Forcano Garcia:** No,

**Eduardo Maçan:** esse é

**Ricardo Forcano Garcia:** no claro claro uno do casos o caso principal

**Eduardo Maçan:** o

  
  

### **00:38:00**

  

**Ricardo Forcano Garcia:** rodando pequeno porcent arquitectura de seguros no objetivo 100% a fin de ano que noas de facto no enta mañá fin de ano é a mañá para este tipo de proyectos que estamos falando.

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** Sì, sì, totalmente un bon punto deí sentido tipo de

**Eduardo Maçan:** Eu

**Ricardo Forcano Garcia:** escenario,

**Aurelio Saraiva:** É, não vale o esforço porque a gente vai fazer um monte de reunião,

**Ricardo Forcano Garcia:** no?

**Aurelio Saraiva:** contratar mais uma empresa, tentar reentender como é que tá o projeto para daqui a 5 meses, não servir para nada.

**Eduardo Maçan:** eu vou entender Eh,

**Ricardo Forcano Garcia:** conecta conto que nova arquitectura vamos a querer construir os bancos de dados Ho. eh no datab eh no? Então,

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** en resumo, a hipótese agora mesmo é que vamos a querer facer a mudança res porque não no sentido e no contexto de da nova arquitectura escalando a 100% a fin de ano e da contratação de databes. con esas do premisas no te sentido facer a mudança. inclusive aunque esté rodando e hoa está usando e os bancos de dados antigos,

**Eduardo Maçan:** Mhm.

  
  

### **00:39:22**

  

**Ricardo Forcano Garcia:** no usando os bancos de dados antigos até final do ano si temos expectativa que a final do ano de ter nova arquitectura e

**Eduardo Maçan:** Perfeito.

**Ricardo Forcano Garcia:** M.

**Eduardo Maçan:** Eu vou só dar um fazer um último check para saber se alguém de negócio tem uma razão muito forte para querer para exigir esse caminho, para para pra gente seguir nesse caminho. Senão eu também concordo que é melhor. Esses custos já foram afundados, a gente já paciência e eu

**Ricardo Forcano Garcia:** Sì, es un S cost.

**Eduardo Maçan:** não beleza.

**Ricardo Forcano Garcia:** Es un S cost. Ya está, no. OK, perfecto. Então, ya queamos, non? Nada de novo, estou a sua disposición se ten algum tema oriente. Eu estarei o Slack e se nos vemos no dia 26 ou 27, non lembro ben quando 27 estou de volta e e enseguida no offside e estará perfecto.

**Fabricia Doria:** Obrigada,

**Ricardo Forcano Garcia:** Obrigado.

**Fabricia Doria:** Ricardo. A gente se fala.

**Renato Zannon:** Bom descanso,

**Aurelio Saraiva:** Ciao.

**Fabricia Doria:** Bom mesmo,

**Ricardo Forcano Garcia:** Não,

**Fabricia Doria:** Aurélio.

**Renato Zannon:** Ricardo.

**Fabricia Doria:** Boas férias de

**Aurelio Saraiva:** Mas é sexta,

**Ricardo Forcano Garcia:** não.

**Aurelio Saraiva:** é um dia só de

**Fabricia Doria:** novo.

**Aurelio Saraiva:** novo.

**Renato Zannon:** Tchau. Ja.

**Aurelio Saraiva:** Tchau. Tchau, gente.

  
  

### **A transcrição foi encerrada após 00:40:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
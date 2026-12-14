# **ð Observações**  

 ago. 17, 2026

## **FUP - Ambiente de testes**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [FUP - Ambiente de testes](https://calendar.google.com/calendar/event?eid=NGg2b3NsMGthczEzOWV2NnE1MDBsNDJxYmwgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?usp=drive_web&tab=t.mzwwcf6kjjg8) 

  
  

### **Resumo**

Discussão abordou processos de ambiente, controle de deploys e a decisão de adiar mudanças em staging.  
  
**Atualizações no ambiente técnico**  
A atualização do componente Gator é necessária para garantir consistência operacional. O workflow compartilhado impõe bloqueios em incidentes ou falhas de deploy.  
  
**Controle centralizado de deploys**  
Pipelines exigirão uso do workflow da equipe de Foundation até o final de setembro. A meta é eliminar sobreposições de deploys em staging.  
  
**Mudança no modelo staging**  
Ficou decidido que a implementação do modelo de takeover em staging será adiada até a normalização da autenticação via Ingress.

  
  

### **Próximas etapas**

  - \[Renato Zannon\] Atualizar Gator: Realizar upgrade da versão do Gator para alinhar com o ambiente de produção e evitar divergências de comportamento.
  - \[Renato Zannon\] Habilitar autenticação: Implementar funcionalidade de autenticação no Ingress para permitir testes funcionais em ambiente de preview.
  - \[Rafael Leonardo\] Enforce workflow: Remover a permissão atual de deploys nas pipelines para forçar o uso do novo workflow centralizado e evitar atropelos no ambiente de staging.
  - \[The group\] Organizar Open House: Organizar um Open House para discutir problemas de pipeline e desenvolvimento em staging, utilizando o workflow centralizado como solução.
  - \[The group\] Coletar dores: Solicitar que os times coletem e descrevam seus casos de uso e problemas recorrentes de desenvolvimento para discussão no Open House.

  
  

### **Detalhes**

  - **Abertura e conversas informais**: A reunião começou com uma conversa informal entre Fabricia Doria, Renato Zannon, Rafael Leonardo e Aurelio Saraiva, na qual os participantes discutiram atualizações gerais e atividades recentes do ambiente de trabalho ([00:01:14](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.nqyjuidh3f8b)).
  - **Planejamento de férias**: A equipe discutiu as regras para o agendamento de férias. Aurelio Saraiva mencionou a necessidade de um planejamento com 45 dias de antecedência no Brasil ([00:03:15](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.o9zyrff8tb5a)). Os participantes comentaram sobre a pressão e o estresse emocional associados ao planejamento de períodos de descanso antes do final do ano ([00:04:09](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.2gzv4x0onhi)).
  - **Check-point técnico do ambiente de Preview**: Ana Lucia iniciou uma revisão sobre projetos técnicos. Renato Zannon relatou avanços na capacidade das aplicações em ambiente de preview receberem requisições autenticadas sem depender de dependências externas. Renato Zannon enfatizou a necessidade de realizar um upgrade na versão do 'gator' para manter a consistência com o ambiente de produção e evitar divergências de comportamento ([00:06:25](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.sk70uiqxw5ai)).
  - **Implementação do Workflow Compartilhado**: Aurelio Saraiva forneceu um status sobre o workflow compartilhado, com prazo final até o fim de agosto. Foi esclarecido que, embora a implementação não afete diretamente a produção, o bloqueio ocorrerá em casos de incidentes ou tentativas de deploy, forçando as equipes a resolverem o pipeline antes de prosseguir com novas implantações ([00:07:38](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.7ltlzzwthz24)).
  - **Controle de deploys no núcleo e em Staging**: Rafael Leonardo discutiu o plano para limitar a possibilidade de times realizarem deploys que se sobreponham em staging. A estratégia envolve remover as permissões atuais das pipelines de realizar deploy diretamente no núcleo, exigindo o uso do workflow sancionado pela equipe de Foundation, com um prazo final de adaptação até o final de setembro para o workflow global ([00:10:28](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.jesbssp6i0q9)). Aurelio Saraiva estimou que cerca de 90% das aplicações principais de empréstimos já estão sob controle ([00:11:50](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.3iszimsm15dy)).
  - **Estratégia de engajamento via Open House**: A equipe debateu formas de capacitação sobre o ambiente de preview. Renato Zannon sugeriu utilizar o "Foundation Open House" como um fórum para discutir as dores dos times e apresentar o workflow centralizado como a solução proposta ([00:13:17](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.w4ectcwipr4w)). Aurelio Saraiva reforçou a importância de solicitar explicitamente a presença de lideranças técnicas ('spec') neste evento para garantir maior engajamento ([00:16:32](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.3e0k641s106n)).
  - **Histórico e declínio das reuniões de Principles**: O grupo discutiu a redução da frequência das reuniões de 'Principles'. Renato Zannon, Rafael Leonardo e Aurelio Saraiva observaram que essas reuniões se tornaram ineficientes, com baixa interação, falta de debate e um modelo de comunicação unidirecional ([00:19:03](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.1eovs18vln1n)). O consenso foi que o fórum perdeu o propósito por falta de incentivos ou consequências claras para a participação ([00:21:56](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.7a43gq2jzesf)).
  - **Equilíbrio da liderança técnica**: Ana Lucia refletiu sobre o desafio de equilibrar o trabalho de liderança técnica voltado para o futuro com a necessidade de resolver problemas imediatos de 'incêndios' operacionais ([00:26:36](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.g7n3qhyz6uj5)). Foi reconhecido que, embora a liderança precise focar em inovações, é necessário encontrar um equilíbrio para garantir que a operação corrente seja mantida ([00:24:49](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.xjgmoro47f32)).
  - **Dependências de autenticação para o ambiente de Preview**: A discussão abordou a viabilidade do ambiente de preview. Aurelio Saraiva explicou que, atualmente, o ambiente é bloqueado por questões de autenticação, especificamente a falta do plugin JWT no Ingress, o que leva alguns times a desativarem a segurança para realizar testes ([00:30:05](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.8uda0hdit281)). Ficou decidido que a aplicação do modelo de takeover em staging será adiada até que a autenticação no Ingress esteja funcional, com previsão para setembro ([00:32:26](https://docs.google.com/document/d/1S1ffZRcvuWATg918r1KUTTYHRKY7DT_vpWvYwhMD4QQ/edit?ouid=108913238464406425154#heading=h.qon2r2ydm5w5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Nqb0wPVkNlnsacKBSMgmDxIUOBEBMgUIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **FUP - Ambiente de testes - Transcrição**

### **00:01:14**

  

**Fabricia Doria:** E aí,

**Renato Zannon:** Hello.

**Fabricia Doria:** como é que você tá? Te mandei um ping há pouco tempo.

**Renato Zannon:** Eu te mandei o pong. Não

**Fabricia Doria:** Ai, eu visto.

**Renato Zannon:** vou.

**Fabricia Doria:** Eu tô eu tô em fases hoje. Eu tô assim, ó. Eu disse, tô sentindo falta de alguma coisa. Não falei com o Zanon hoje. É isso. Preciso falar com ele para bater o cartão. Ponto. Ah, mas deixa eu te contar, ó. Tricô, tricozão. Antes, eu ia dizer antes do Rafa chegar. Antes do Rafa chegar agora, pô, não vou poder.

**Rafael Leonardo:** O assunto chegou,

**Fabricia Doria:** O assunto chegou. Ó, Zanon,

**Rafael Leonardo:** né?

**Fabricia Doria:** o Rafa hoje trouxe babados do mercado pra gente. Ah, o Zanon, né? Não é ambiente seguro. Ó, babados, babados ali. Eh, sabia que a galera não tá mais na turb? Pessoal saiu todo da turb. Ah, o Zanão tá ligadaço

**Renato Zannon:** Tô tô sabendo, tô sabendo de alguns de alguns

  
  

### **00:02:18**

  

**Fabricia Doria:** no Tá.

**Renato Zannon:** casos.

**Fabricia Doria:** Então, eu sou a única aqui que é a desatualizada de todos os Ah, tá bom. Então,

**Renato Zannon:** Olá,

**Fabricia Doria:** nem vou falar mais que vocês estão muito atualizados.

**Ana Lucia:** Hello,

**Rafael Leonardo:** E aí,

**Fabricia Doria:** Hello.

**Rafael Leonardo:** gente?

**Ana Lucia:** tudo bom?

**Rafael Leonardo:** Bom

**Ana Lucia:** Como vão vocês bem?

**Rafael Leonardo:** demais.

**Fabricia Doria:** Certo? Sim, tranquilo jamais.

**Ana Lucia:** Não,

**Fabricia Doria:** Tudo certo sim.

**Ana Lucia:** tranquilo.

**Fabricia Doria:** Tranquilo jamais.

**Aurelio Saraiva:** Tranquilidade passa longe.

**Ana Lucia:** Tranquilidade. Tem uns anos aí que não sabemos o que é.

**Fabricia Doria:** Olha Não,

**Rafael Leonardo:** Nem fala que chama,

**Ana Lucia:** Ne.

**Rafael Leonardo:** né? M.

**Fabricia Doria:** não, não, não, pode parar. Vamos mudar de assunto. Aurélio, como está essa vida de burguês em Florianópolis?

**Aurelio Saraiva:** Como assim? Vida de burguês. Não tem vida de

**Fabricia Doria:** Cara,

**Aurelio Saraiva:** burguês.

**Fabricia Doria:** um cara que tem férias 12 vezes por ano é burguês.

**Aurelio Saraiva:** Ah,

**Fabricia Doria:** Simples assim.

  
  

### **00:03:15**

  

**Aurelio Saraiva:** ele não tem f do rea não. Assim os dias, o importante é contar os dias úteis, não contar. Quantas vezes esses dias são tirados ao longo do ano?

**Fabricia Doria:** O Aurélio faz um planejamento estratégico ao longo do ano para aproveitar melhor os dias

**Aurelio Saraiva:** É,

**Fabricia Doria:** de

**Aurelio Saraiva:** os benefícios aí do ainda do da da Espanha,

**Fabricia Doria:** Ah,

**Aurelio Saraiva:** né?

**Fabricia Doria:** eu sempre fui muito ingênua para isso. Minhas amigas diziam: "Ah, eu fiz isso,

**Aurelio Saraiva:** Nossa.

**Fabricia Doria:** eu julguei aqui e eu lá toda Caxias, né? Bah, perdi de fazer uma emenda aqui do feriado e tal". Mas a gente aprende, né? Bom

**Aurelio Saraiva:** Não. E o ruim é que a aí tem que planejar 40 dias antes, né? 45 dias.

**Fabricia Doria:** dia,

**Aurelio Saraiva:** Como é que é da regra agora? 45 dias na no Brasil, né? Acreditas,

**Ana Lucia:** É,

**Aurelio Saraiva:** né?

**Ana Lucia:** tem um tempão que é o tempo para justicar a folha, né?

  
  

### **00:04:09**

  

**Aurelio Saraiva:** É. Então, aí tem isso aí. Aí você tem que pensar na na no negócio lá na frente, né?

**Ana Lucia:** Ah, mas olha, eu não vou reclamar disso não. Eh, se toda a preocupação do mundo fosse, eu tenho que pensar nas minhas férias com antecedentes. Amor, de tudo que eu posso reclamar na vida, eu não vou reclamar disso não. Deixa

**Fabricia Doria:** Aí eu vou fazer aquela pergunta.

**Ana Lucia:** quieto.

**Fabricia Doria:** Férias, o que se trata?

**Rafael Leonardo:** Pô, tem uns dias para marcar aí,

**Ana Lucia:** A

**Rafael Leonardo:** hein.

**Fabricia Doria:** Ó, começou,

**Ana Lucia:** sói lembrei,

**Fabricia Doria:** começou que agora brota, né? Brota férias agora.

**Rafael Leonardo:** Aí, aí você escolhe se você prefere que eu marque ou que people me obrigue,

**Ana Lucia:** né?

**Rafael Leonardo:** mas uma coisa ou outra vai acontecer até dezembro.

**Renato Zannon:** Teve isso,

**Fabricia Doria:** de chantagem emocional ao qual a gente está sujeito.

**Renato Zannon:** teve isso. Eh, isso aí aconteceu comigo recentemente.

**Fabricia Doria:** Так.

**Renato Zannon:** Não people brigando, mas eu indo no limite até people ouvir e e bater na porta. Então melhor não.

**Ana Lucia:** É bom, gente, por que que eu marquei esse papo?

  
  

### **00:05:13**

  

**Ana Lucia:** Eu tava com saudade de vocês. Ah, eh, mas não só por isso, é porque eu lembro que a última agenda dessa, eu não lembro se eu fiquei doente, se eu tive um problema, eu sei que eu não vim, aí a gente falou alguma coisa, eu queria só fazer um um checkpoint mesmo eh do tema. Aurélio avançou com as questões ali do

**Aurelio Saraiva:** Fló compartilhado.

**Ana Lucia:** workflow compartilhado. Obrigado. Eh, tá cobrando a galera lá. Estamos com alguns problemas de adoção, estamos convencendo a galera, mas eu lembro que tinha outras etapas que eu vou falar a verdade, eu sempre esqueço quais eram as outras. Eu lembro que uma é a cara do Zanon. Tinha alguma coisa de autorização que a gente tinha que fazer e tinha uma terceira que eu também nunca lembro exatamente o que que era.

**Aurelio Saraiva:** do núcle. É o do Rafa do

**Ana Lucia:** Tá vendo? Deve ser. Eu lembro que eram três, cada um de vocês ficou com uma.

**Aurelio Saraiva:** NC

**Ana Lucia:** E aí,

**Renato Zannon:** Pô,

**Rafael Leonardo:** Boa.

**Renato Zannon:** eh,

**Rafael Leonardo:** Posso?

**Renato Zannon:** o meu, por favor, tá, eu, eu não mutei, então eu vou falar.

  
  

### **00:06:25**

  

**Renato Zannon:** Eh, a minha avançou, apesar de não ter terminado ainda. Eh, tinha alguns pré-requisitos importantes ali. O ponto era a gente poder permitir que as aplicações que estejam em ambiente de preview possam receber requests autenticadas, certo? sem precisar depender do con. Eh, isso avançou, apesar de não ter terminado ainda, eh, avançou alguns pré-requisitos que a gente tinha, tá? Então, algumas questões de versão do plugin, coisas, enfim, mais low level ali que precisava tirar da frente. Isso já avançou bem. Única coisa que eu queria ajustar antes de partir para isso é a gente fazer um upgrade da nossa versão do gator para ficar igual do in pra gente sincalmente não ter problema de ter divergência entre versões, tá? Porque esse que é o meu principal receio aqui, porque o que a gente fizer aqui, apesar da gente tá com o objetivo de colocar para ambiente de preview, na prática, a gente vai aplicar em todos os ambientes, inclusive produção. Então, não queria abrir margem pra gente ter divergência de comportamento, nenhuma bizarrice, então, aproveitando aí para resolver alguns débitos técnicos pra gente conseguir fazer isso bem.

**Ana Lucia:** E aí,

**Rafael Leonardo:** Eh,

**Ana Lucia:** tua previsão, Aurélio?

**Rafael Leonardo:** Eh,

  
  

### **00:07:38**

  

**Ana Lucia:** O você deu até que dia mesmo pro pessoal fazer o negócio do workflow agora,

**Aurelio Saraiva:** até final desse mês.

**Ana Lucia:** agosto.

**Aurelio Saraiva:** Sim,

**Ana Lucia:** Você sabe que vai escorregar,

**Aurelio Saraiva:** vai ser dia primeiro.

**Ana Lucia:** você vai ter que dar mais uns 15 dias para eles ali,

**Aurelio Saraiva:** Isso não,

**Ana Lucia:** né? Em setembro.

**Aurelio Saraiva:** não vou dar não, tá?

**Ana Lucia:** Ah, é?

**Aurelio Saraiva:** Porque assim,

**Ana Lucia:** M.

**Aurelio Saraiva:** não é algo que vai impactar produção, tá? vai impactar eh provavelmente algum incidente, tá? Eh, se rolar algum incidente, eles vão ter que resolver o papeline antes de resolver incidente, tá? Então vai ser pontual em alguns casos e no dia a dia, quem precisar fazer deploy em algumas aplicações vai est bloqueado, eles vão ter que resolver o fix antes, né, do pipeline, tá? Então assim, não é algo que deveria atrasar o time, né? Eh, drasticamente aí eh se a gente bloquear, tá? Então não deve causar um impacto eh no dia a dia, tá? Fora que assim, a gente tem um monte de aplicação que o time não toca faz alguns meses, né?

  
  

### **00:08:34**

  

**Aurelio Saraiva:** Então eles só vão perceber que essa aplicação foi bloqueada daqui a dois meses que eles vão ter que resolver o pipeline,

**Ana Lucia:** Tipo dessa reunião que a gente tava com o Zaca,

**Aurelio Saraiva:** tipo essa daí que tem um monte de aplicação rodando lá que faz tempo.

**Ana Lucia:** que tem 40 e tantas aplicações que ninguém me chamou.

**Aurelio Saraiva:** Sim.

**Ana Lucia:** Entendi. É, aí a sua parte da nosota, expectativa, então seria pr para quando agora?

**Renato Zannon:** Quero fechar esse assunto ainda dentro de agosto.

**Aurelio Saraiva:** Так.

**Ana Lucia:** Aí tem um ponto que tá com você, Rafa, é o lance do núcleo.

**Rafael Leonardo:** Eu ia comentar sobre isso. Eh, p\*\*\*\*, meu vídeo tá horrível por motivos de A minha internet tá horrível por motivos de o rolê do o Mosil e tá me sabotando hoje. Mas o que o o ponto que tá com a gente é essencialmente eh limitar a possibilidade dos times de fazerem deplo que se atropelam. em stage. Eh, uma parte disso, o workflow eh um work uma parte disso o workflow centralizado do Aurélio resolve. Eh, mas a outra parte é, a gente vai remover a permissão da das pipelines, atualmente fazer deplin núcleo para que uma pipeline que sabe lidar com atropelos em stage, digamos assim, eh, que coloca uma camada de enforcement a mais eh no processo que o Aurélio tá trazendo, eh, eh, evite que isso aconteça, enfim, em linhas mais abstratas.

  
  

### **00:10:28**

  

**Rafael Leonardo:** É isso que a gente tá fazendo no núcleo. Eh, então, essencialmente a gente tá mudando a forma de desenvolvimento dos times que não usam workflow de cotlin. Eh, então, galera de TypeScript, enfim, eh, outras PHP, outras linguagens, minuto, enfim. Eh, e aí o, bom, isso já foi rolaado. A gente já tem times que estão aderindo a esse workflow, apesar de não ter na ponta da língua. como tá do S nesse momento. Eh, acho que o grande ponto é isso só vai ser completamente efetivo quando a gente conseguir desativar o PEF de deploy que existe atualmente, que é p\*\*\*\*, quando você não puder mais fazer deploys que se atropelam em staging, significa que o único o único modo de fazer deploy é via workflow que Foundation disponibiliza, que não se atropela eh explicitamente em staging, pelo menos. E aí a data de eh a data final para que os times possam aderir até esse workflow e a gente desativar o modelo de deployment atual é no final do mês que vem. Então o Aurélio deu até o final de agosto para que a galera se adeque em relação ao workflow do Cotlin. Eh, e aí a gente tem até o final de setembro para que os times se adequem até o workflow global.

  
  

### **00:11:50**

  

**Rafael Leonardo:** Com isso, eh, o processo de takeover via aprovação de lider eh de de líderes spec Speck Mas eh para que um time atropele stage, digamos assim, eh vai ser a única forma de atropelar stage.

**Aurelio Saraiva:** Eh, mas a a eh agora já final de de agosto, tá? A gente basicamente já tem eh praticamente todas as aplicações principais de acreditas, tá? Eh, o que o que estaria fora desse desse controle, tá? a gente tá falando de aplicações de data, tá? Que acabo que normalmente elas não fazem parte do do ecossistema do transacional, né, salvo algumas aplicações e reessões aí, né? Ah, a gente vai ter algumas aplicações aí de Dnet, tá? Eh, ainda não tá dentro do processo, mas não afeta praticamente quase nada de acreditas, vai afetar muito mais o time de seguros, né? Eh, então afeta a e dentro do nosso transacional da da Credit, tá? Deve ficar alguma coisa em node fora também, tá? Ou seja, frontendes, tá? E BFFs que estão fora até final de de agosto, até final da do prazo do Rafa também, tá?

  
  

### **00:13:17**

  

**Aurelio Saraiva:** Então, seja, eu diria que pelo menos uns 90% aí, tá? Eh, do que afeta as principais aplicações de empréstimos, estariam coberto já dentro sem um atropelo, já tá.

**Ana Lucia:** Boa. E vocês acham que a gente precisa seguir naquela questão de fazer alguma capacitação, dar algum treinamento pro time sobre o uso do ambiente de preview, melhores práticas ou então aquela ideia de pegar um time para fazer um uma poque de como é que eles lidam e a gente fazer mais acompanhado e aí vai disseminando ou vocês acham que não? Só um comunicado, a galera vai se encontrar sozinha.

**Renato Zannon:** Eh, eu acho que o comunicado sozinho não se sente. Eh, mas eu acho que pros times talvez talvez seja difícil de juntar os as pontas do quebra-cabeça do tipo, esse problema que eu tô tendo é resolvido por essa solução aqui. Eh, e aí o que eu tô em mente aqui é talvez fazer um fal, dar uma lição de casa pros times que estão tendo esse tipo de dor, descrever os music cases que eles têm. Aí eu que me veio à cabeça foi o Foundation Openhouse, mas pode ser, sei lá, qualquer coisa. Eh, tem algum ponto em que a gente possa fazer uma discussão e as pessoas perceberem que aquele problema acontece primariamente por questões de workflow, sabe?

  
  

### **00:14:58**

  

**Renato Zannon:** E aí a gente poder falar: olha, Se a gente tivesse usando o workflow centralizado, esse problema não estaria acontecendo ou até às vezes surgir algum outro problema que a gente não bapeou. Mas enfim, eu acho que esse talvez essa discussão aberta de estou tendo essa dor, essa aqui é a solução proposta, seja mais fácil do que a gente unidirecionalmente falar. Façam isso.

**Rafael Leonardo:** Eh, eu ia quase nessa linha, mano. Eh, eu tava pensando que talvez a dinâmica de office hours fosse interessante para apoiar times que estão tendo dificuldade. que uma coisa não necessariamente elimina a outra, mas eh p\*\*\*\*, seria, acho que a sua ideia de de usar o Openha House como ponto de partida me parece talvez mais eficiente para ajudar a galera que eh simplesmente não sabe por onde começar. Eh, e aí começar a discutir os cases de forma mais aberta e aí, enfim, a gente pode eh reforçar as mensagens, Aurélio, sobre o fato de que talvez o PSD seja uma boa forma de ter visibilidade eh de quem tá tendo adoção, dificuldade na na adoção, tá? Então, pedido de suporte para Foundation, por mais que eh por mais que nesse momento o time talvez tenha mais dificuldade em apoiar na adoção porque tá mais distante, eh mas até bom para quebrar essa essa primeira barreira, mas se eventualmente a gente perceber que Oh.

  
  

### **00:16:32**

  

**Aurelio Saraiva:** Rafa, travou ou foi? Eu

**Renato Zannon:** Travou.

**Aurelio Saraiva:** não,

**Renato Zannon:** Eu acho que foi o travamento tecnológico dessa vez como foi ele travando no meio da fala.

**Aurelio Saraiva:** mas a só complementar também o o complementar não, eh, falando sobre o Rafa ali, eh, eh, eu acho que o open house poderia ser usado, tá? Mas eu eh faria um especificamente e a gente convocaria os spec,

**Rafael Leonardo:** Zo. M.

**Aurelio Saraiva:** tá? Pedir ajuda na lua aí aí do maçã, né? Gente, olha só, eh, a gente vai fazer um open house, vamos falar sobre o ambiente de preview e a gente quer que pelo menos os spec priorize o open house naquele dia especificamente, né? Aí, beleza. Aí depois a gente pode eh cada um vai entrando conforme a necessidade, né? Mas se a gente fizesse uma comunicação de para incentivar pelo menos spec para ajudar, tá?

**Renato Zannon:** Pô, é, eu também acho, eh, acho que tem que ser explicitamente pedido, inclusive um, uma liçãozinha de casa do tipo, olha, coletem as dores que os seus times têm.

  
  

### **00:17:33**

  

**Renato Zannon:** Eh, ao invés de que às vezes a galera entra meio aleatória, ela não sabe do tema, tem que pensar na hora, às vezes não considera todos os aspectos. Eh, mas eu ia levant eh comentar assim, tipo, por que também deve ser usado para isso, eu não falaria sobre adoção do workfow centralizado como o tema, e sim problemas de pipeline/ra desenvolvimento em staging como tema. E aí, O workshop centralizado é a solução proposta.

**Aurelio Saraiva:** Faz sentido. Ja.

**Ana Lucia:** É só tem um ponto falando dos meus times. Eu tô com uma dor, por exemplo, cartão de crédito, cartão de benefícios e benefícios tá sem step principal neste momento. E são times que eu acho que sentiriam bastante dessas dores porque usam muitas plataformas. Mas eu posso conversar com o Zaka da gente pegar um um representante de cada time e colocar na gente. M.

**Aurelio Saraiva:** No, eh que Eu acho que a gente pode fazer anal, a gente pode fazer um comunicado ali aberto para todo mundo, tá? Para tec inteira, tá? É assim, quem quiser entrar poderia entrar, talvez, sabe? Mas eh eu reforçaria, né, no junto com com a liderança a presença dos spec, pelo menos, né?

  
  

### **00:19:03**

  

**Aurelio Saraiva:** Claro, tem o time que não vai ter, mas eh eu abriria para todo mundo aí, tá? Não sei. Eh,

**Rafael Leonardo:** É,

**Aurelio Saraiva:** não sei como é que você tá passando na organização,

**Rafael Leonardo:** eu até peguei esse,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** eu ia até pegar esse ganjo gancho porque hoje esse já é um evento que a gente convida toda protec. Eh, acho que o grande ponto é só a gente combina, estamos combinando a temática, a pauta, eh, mas acho que do lado das lideranças do dos times, a gente só precisa reforçar a importância do engajamento nessa edição em específico.

**Ana Lucia:** Sim, aquela agenda de principes steffes, ela tem rolado? que as quintas,

**Rafael Leonardo:** Eh, não.

**Ana Lucia:** quartas, não.

**Renato Zannon:** A defes já tem tempo que não tem não tem mais. de principles acontece uma vez a cada lua che

**Rafael Leonardo:** Так.

**Fabricia Doria:** E por que que vocês acreditam que caiu essa recorrência?

**Renato Zannon:** não tinha interação,

**Aurelio Saraiva:** Qual? Qual?

**Renato Zannon:** era a deess era assim,

**Aurelio Saraiva:** Ah, tá. SP.

**Renato Zannon:** era um em tempos diferentes, mas era sei lá 30 pessoas na call e eram duas conversando e não tinha não tinha debate nenhum assim.

  
  

### **00:20:32**

  

**Ana Lucia:** Eh, mas eu não sei. Eu ainda acho que o fórum é necessário. Fórum de pessoas, que eu digo, talvez a gente precisasse repensar o formato. Acho que reunir as lideranças técnicas tem o seu valor ali pra gente debater pontos como esse aqui. a gente poderia, né, tá num fórum desse aí debatendo e tal,

**Renato Zannon:** M.

**Ana Lucia:** tá? Talvez é uma questão de achar o formato.

**Renato Zannon:** Pode ser. É, no passado a gente ia no junto todo mundo na mesma sala, a gente até tinha algumas algumas pautas, enfim, mas era eh acabava um modelo meio Ah,

**Ana Lucia:** são sempre as mesmas pessoas levando, né, normalmente. Yes.

**Renato Zannon:** é exato, exato. E e acabava um modelo meio unidirecional, não virava um debate, sabe? Eh, virava um hands.

**Aurelio Saraiva:** É uma reunião de comunicado.

**Renato Zannon:** É.

**Rafael Leonardo:** 2 centavos de quem participava dessa reunião.

**Aurelio Saraiva:** M.

**Rafael Leonardo:** Não, como Stef eh, cara, essencialmente era um fórum que a gente tinha eh pedidos de priorização ou descobria que precisava entrar em alguma saí quest. Eh, e aí, p\*\*\*\*, consequentemente eh, se eu não participar, eu continuo com o volume de de coisas que eu já tenho para fazer muito autoestáveis.

  
  

### **00:21:56**

  

**Rafael Leonardo:** Então acho que isso só corrobora com ponto do formato assim.

**Fabricia Doria:** Eh, não, eu perguntei porque experiências anteriores também tinha alguns fóruns que não estavam evoluindo e aí o que foi mudado foi o formato mesmo, né? Então, colocar algumas pessoas como ponto de referência para organizar eh regras mínimas do tipo, ah, chegar lá e sempre ser os mesmos que puxam os temas, entendeu? Os grupos iam variando, né? Ah, pra próxima reunião tem esses temas, quem conduz é essas pessoas. Não, pro próximo muda, não são as mesmas. Então, algumas pequenas coisas ajudaram a isso se manter, porque aconteceu também a mesma coisa. tinha o fórum e chegou num momento que era sempre o mesmo e a maioria ficava sem falar, mas eu acredito que é um fórum bem importante, por isso que eu perguntei

**Renato Zannon:** É, o ponto é que não tinha, acho que o Rafa levantou muito bem, não tinha incentivo, né, ou pelo menos não é enxergado essa vantagem de você levantar um assunto lá e você se se posicionar numa discussão. Se você ficasse quieto, tava tudo bem, não tinha nenhuma consequência. Se você falasse, você tinha mais trabalho.

**Aurelio Saraiva:** É. E aí, tipo, as pessoas até iam na primeira na reunião, na segunda, e depois começava a cair o fórum, tá?

  
  

### **00:23:22**

  

**Aurelio Saraiva:** O, e assim, um uma das minhas maiores críticas na época a gente tinha esse ponto aí, tá? É que assim, eh, sendo bem sincero, tá? eh lideranças técnicas, né, do tipo e de diretor cobravam para ter essas reuniões de alinhamento, mas eh não existia cobrança nas pessoas para participar da da reunião. queriam que as coisas fluíssem, por exemplo, delegavam, por exemplo, para mim, pro Bruno lá, o Bruno Rocha na época, pro Zanon, tentar forçar as pessoas a entrar, só que aí ficar Yeah. os réos diretores sem cobrar os times, sem cobrar as lideranças para poder participar e trazer o tema. Ou seja, né, eh delegava a responsabilidade, tem que ter reunião e ela nunca aconteceu, né? Então assim, eh uma reunião da saí funcionar tem que ter eh uma via de mão dupla aqui assim também porque senão fica parece que é uma reunião orgânica que deveria eh fluir sozinha, né? Só que não funciona assim,

**Fabricia Doria:** É, eu deixo a vida me levar, né?

**Aurelio Saraiva:** né?

**Renato Zannon:** Assim,

**Ana Lucia:** Beleza.

**Renato Zannon:** uma coisa que me incomoda no geral é que a gente tem pouco pouca discussão sobre o workflow de desenvolvimento assim, exceto em em lugares times muito localizados.

  
  

### **00:24:49**

  

**Renato Zannon:** Eh, faz muito tempo, então a gente não tem uma discussão aberta em que as pessoas realmente se interessam sobre assunto e discutem. Então, é um pouco o que eu tava tentando tocar quando sugeria ali o o Foundation Open House e dar lição de casa especificamente especificamente pro time, sabe? Eh, porque culturalmente, infelizmente, a gente perdeu essa essa coisa de discutir temas técnicos nível empresa acontece localizado em alguns times.

**Ana Lucia:** Então isso me incomoda um pouco hoje, a gente não ter esses debates técnicos em alto nível, sabe? por exemplo, vai ter um debate que vai precisar avançar em torno de cedes invariavelmente. temas de a gente trazer mais inteligência pro portfólio, eh, não não tem como passar sem a gente falar de ah colátero, como é que a gente vai resolver esse embrolho, como é que a gente vai dar um pouco mais de clareza comparado ali na questão de pers que a gente teve e tudo mais. Esse é um ponto, né? Mas acho que tem várias outras decisões que e e que é e a parte do principalmente da da das discussões das lideranças. Hoje eu vou abrir um parênteses só para eh teve uma área me cobrando a atuação de uma pessoa do meu time que é um papel de liderança técnica, falou: "Não, a pessoa tava lá, entre aspas, perdendo tempo com o negócio X do futuro e o problema que tava acontecendo agora." Eu falei:

  
  

### **00:26:36**

  

**Ana Lucia:** "Não, mas o papel dessa pessoa é tá no futuro". Alguém precisa estar no futuro e alguém precisa estar no presente. Quando você tiver um problema, você registra um bop. que o time certo que precisa entrar para resolver vai entrar para resolver. que é isso, assim, a gente conseguir equilibrar nas lideranças pelo menos esse tempo. A gente sabe que o não é só pensar no futuro, nosso trabalho não é só esse, né? Mas tem um equilíbrio, né, de se a gente não tiver um pouquinho com a cabeça lá na frente, eh, acaba tendo consequências.

**Fabricia Doria:** É que não é só pagar incêndio,

**Ana Lucia:** É, e eu eu não tenho,

**Fabricia Doria:** né?

**Ana Lucia:** eu tô aqui falando, mas tô desabafando porque eu tô eu tenho que dar ideias também, né, propor eu vou pensar, tá? Vou pensar também. Não sei como resolver a renda isso aí. Faz um dia de cada vez, né? Vamos resolver o me de teste.

**Fabricia Doria:** M.

**Ana Lucia:** Aí depois a gente vê o que que a gente

**Aurelio Saraiva:** É,

**Renato Zannon:** Vamos,

**Aurelio Saraiva:** vamos fechar esse problema

**Ana Lucia:** faz.

**Renato Zannon:** depois a gente resolve as pessoas que é a parte

**Aurelio Saraiva:** primeiro.

**Fabricia Doria:** Eu

  
  

### **00:27:46**

  

**Ana Lucia:** A parte técnica é fácil.

**Aurelio Saraiva:** É,

**Renato Zannon:** difícil.

**Aurelio Saraiva:** ultimamente tô preferindo criar guardios e sistemas automatizados do que resolver parte de

**Fabricia Doria:** ia,

**Aurelio Saraiva:** pessoas.

**Fabricia Doria:** eu achei que tu ia dizer do que interagir com qualquer ser humano. Não.

**Aurelio Saraiva:** Também pode ser, tá? Às vezes é mais fácil coordenar vários botes.

**Renato Zannon:** É, é nova regra do PR analyzer. Para você mergiar essa per, você tem que ter falado pelo menos 5 minutos na última sint Ja.

**Ana Lucia:** Beleza, gente, obrigada. Ah, eu vou pegar essa transcrição, vou salvar aqui pra gente ter o resuminho. E aí a gente acho que vai se falando assim que para ver se pelo menos na questão da virada do mês, né, que aí já não vai ter finalizado a parte dele, os times vão ter migrado a maior parte aí, pelo menos do que é mais crítico e aí a gente vê se tá tendo os avanços. E aí a questão da agenda que vocês falaram com a galera, eu só me perdi um pouquinho nessa parte. Vocês vão mandar uma mensagem para eles no canal? Como é que a gente vai fazer essa parte?

  
  

### **00:28:56**

  

**Rafael Leonardo:** Eh, se a gente pode combinar assim que eh qual exatamente o push a gente quer levar pros times, mas putz,

**Ana Lucia:** Uhum.

**Rafael Leonardo:** eu já sinalizei para pessoa de foundation que tava cuidando da organização do próximo eh do próximo do próximo open house open house que a gente vai precisar precisar

**Ana Lucia:** HS. Ja. ร

**Rafael Leonardo:** monopolizar a pauta, então, só pra gente não abrir muitas trades aí, precisar dropar lá na frente. Eh, mas aí acho que o push que a gente vai precisar fazer pros times, a gente pode combinar a mensagem exatamente

**Aurelio Saraiva:** Промо. O open houseous a gente vai ter já o previo funcionando, porque assim,

**Rafael Leonardo:** eh,

**Aurelio Saraiva:** eu acho que não vale a pena a gente fazer reunião se a gente tiver um ambiente de preview funcionando, já

**Rafael Leonardo:** Yeah.

**Aurelio Saraiva:** sabe.

**Renato Zannon:** Hum. assumindo que a gente vai seguir a cadência das anteriores, não, não teremos

**Aurelio Saraiva:** É, então eu acho que a gente precisa segurar, tá? Talvez aí porque eh beleza,

**Rafael Leonardo:** M.

**Aurelio Saraiva:** a galera vai tá resolvendo o o falando de workflow, do problemas atuais, né? Mas é. a gente não vai dar, a gente vai dar opção que é aumente de preview, mas o aumento de preview não funciona, sabe?

  
  

### **00:30:05**

  

**Aurelio Saraiva:** A gente tem vários problemas de autenticação ali que a galera não dando aí, tipo, a gente já fez isso com o workflow compartilhado liberando, né? Tá lá com ambiente preview e me pingo o tempo inteiro aqui assim, tá? Mas eu não consigo usar o ambiente preview.

**Rafael Leonardo:** É,

**Aurelio Saraiva:** Mas tá lá no deploy,

**Rafael Leonardo:** mas tá,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** eu acho que eu perdi algum pacote então nessas caídas de internet, eh, porque eu tinha entendido que com o fluxo de takeover, o ambiente de preview já se torna eh estável conforme a a adoção de repositórios cujo o channel defow estável aumenta,

**Aurelio Saraiva:** Não,

**Rafael Leonardo:** não é

**Aurelio Saraiva:** ele tá habilitando, ele tá habilitando em todos os repositórios,

**Rafael Leonardo:** isso?

**Aurelio Saraiva:** tá? Tanto stage quanto preview. E as pessoas conseguem fazer takeover de stage e também consegue fazer o deploy no limit preview, né? O problema, o deploy funciona, funciona perfeitamente, cria o ambiente, tá? O problema é que as aplicações elas têm elas têm uma requisição de autenticação e e elas para acessar ela via Ingress do próprio componente ali, né?

  
  

### **00:31:18**

  

**Aurelio Saraiva:** E aí ela não tem autenticação, não tem plugin JWT. Logo, a aplicação ela ela não passa, ela não deixa fazer uma requisição, o time não consegue fazer uma request, tá? Aí o que que o que que alguns times estão tendo que fazer? Aí ele a galera tá indo lá desativando a autenticação da aplicação no PR, né, para poder testar no ambiente que preview e aí torcendo para poder desfazer a configuração chamando Deva Prod, né?

**Renato Zannon:** Não,

**Aurelio Saraiva:** tá rolando esse tipo.

**Renato Zannon:** mas aí é é tem tem orcar os melhores. Mas

**Aurelio Saraiva:** Sim, tem que rol, mas assim, tem gente fazendo esse tipo de coisa, sabe? Peguei cenário, né? Então, por isso que eu acho que se a gente for falar de de workflow,

**Renato Zannon:** beleza.

**Aurelio Saraiva:** né, de eh em si, né, a gente precisa resolver o ambiente preview antes, que é a parte de autoindicação. O que bloqueia hoje o ambiente de preview é autoindicação, né? Sei se entendeu, Rafa?

**Rafael Leonardo:** Cara, eh, para mim, ambiente de preview ainda é diferente de processo de takeover, que é essencialmente o que estabiliza o ambiente de stage.

  
  

### **00:32:26**

  

**Aurelio Saraiva:** É, é que eu não consigo liberar o takeover porque assim,

**Renato Zannon:** Так.

**Aurelio Saraiva:** eh, não consigo estabilizar o ambiente de de stage, tá? Se eu não consigo oferecer o ambiente preview. Ou seja, eh,

**Rafael Leonardo:** Tá,

**Aurelio Saraiva:** se eu colocar o takeovero que tá atualmente ali assim,

**Rafael Leonardo:** entendi.

**Aurelio Saraiva:** todo mundo vai mandar qualquer PR ambiente de ST e e vai continuar aquele negócio, vai e volta, vai e volta, vai e volta de várias aplicações, né? Eh, e o aumento de stage, ele nunca vai est estável, ele tá sempre oscilando bastante. Aí quando que a gente vai ter menos oscilação, né? Quando eu tiver uma um ambiente que preview que o time consiga testar as implementações, né, e eu só usar o ambiente de de stage, né, com takeover, somente em casos que realmente eu preciso de teste integrado, né? Hoje é padrão usar o stage.

**Rafael Leonardo:** Perfeito. Eh, putz. Nesse caso, valeria segurar segurar a o talkuse para quando a gente já tivesse o plugin de autenticação funcional no Ingress.

**Renato Zannon:** que é o ponto da, né, que aí a gente já tem uma resposta pronta pro pros dois

**Rafael Leonardo:** Ah, isso aí.

**Renato Zannon:** passos

**Ana Lucia:** Beleza, então deve ficar ainda pro outro.

**Renato Zannon:** pro de setembro.

**Rafael Leonardo:** Isso

**Ana Lucia:** Uhum.

**Rafael Leonardo:** aí.

**Renato Zannon:** Bom que dá tempo de de avisar os times com calma

**Ana Lucia:** Até. Uhum.

**Renato Zannon:** também.

**Ana Lucia:** Tá bom. Beleza,

**Rafael Leonardo:** Eu

**Ana Lucia:** gente. A gente vai se falando assim. Obrigada, viu?

**Aurelio Saraiva:** Legal. Ô Rafa,

**Ana Lucia:** Beijo.

**Aurelio Saraiva:** você tem dois minutinhos aí? Votação aí.

**Rafael Leonardo:** tenho

**Fabricia Doria:** Obrigada, gente.

**Renato Zannon:** Valeu,

**Aurelio Saraiva:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:34:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
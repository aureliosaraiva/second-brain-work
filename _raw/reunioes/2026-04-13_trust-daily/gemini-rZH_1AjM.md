# ð Observações  

 abr. 13, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MTNUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?usp=drive_web&tab=t.cjsidq95hjeg) 

  
  

### Resumo

Reunião de equipe abordou o status das tarefas, incluindo problemas de ID externo para testes em produção e uma discussão sobre a migração de componentes para o monorepo via spike.  
  
**Status de Tarefas e Testes**  
Foi discutido o status das tarefas pendentes e a necessidade de solicitar um novo e-mail para liberação de tokens de teste em stage. O teste de produção para Único encontrou problemas com um external ID inválido, exigindo um novo external ID válido para o próximo passo.  
  
**Estratégia de Telas e Monorepo**  
A equipe decidiu construir suas próprias telas, não utilizando SDKs ou microfrontends existentes para garantir total controle de customização e alinhamento de identidade. Um spike será realizado para a migração de componentes MFE para o monorepo, abordando ajustes de front-end e back-end e a transição de IDs.  
  
**Controle de Dados e Custos de OCR**  
A construção de telas próprias permitirá a coleta de métricas e logs no Datadog, transformando dados importantes em métricas permanentes para monitoramento. A equipe está negociando o alto custo do OCR da CAF e focando em um produto mais objetivo, visando maior eficiência e performance.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Criar Épico: Criar o épico para migração dos componentes de biometria e documentoscopia.
  - \[Guilherme Malinski\] Apresentar Estratégia: Puxar refinamento nesta semana para apresentar a estratégia de construção das telas de residência. O prazo máximo é quarta-feira.
  - \[Guilherme Malinski\] Negociar OCR: Negociar com a CAF sobre custo e separação dos produtos de OCR.
  - \[Luiz Morais\] Analisar Versões: Incluir no Spike a análise das versões V1 e V2 (com e sem monorepo) para garantir a compatibilidade de consumo.
  - \[Guilherme Malinski\] Validar Home Equity: Consultar Aurélio sobre a evolução da esteira antiga do Home Equity ou aguardar a chegada da nova arquitetura.

  
  

### Detalhes

  - **Ajuste de Câmera e Equipamento**: Luiz Morais e Guilherme Malinski iniciaram a reunião com uma breve discussão sobre a configuração do equipamento de Luiz Morais, que estava tendo um problema com a câmera. Eles conversaram sobre a utilização de um hub USB para conectar periféricos como mouse, teclado e câmera tanto ao computador de trabalho quanto ao pessoal, o que evita a necessidade de trocar cabos, com Luiz Morais referindo-se a isso como um KVM ([00:00:00](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.p2i7f55416cg)).
  - **Atualizações de Tarefas e Status de Pendências**: Luiz Morais compartilhou o status das tarefas atuais, informando que Thiago não pôde comparecer à reunião e que as atualizações seriam registradas. Eles mencionaram o envio de duas tarefas para revisão de código para a criação de habilidades no Open Code e abertura de PRs para automação ([00:12:21](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.rvzwt6f2ow7p)). Além disso, Luiz Morais está aguardando a finalização de um ajuste de Thiago e a liberação de tokens para testes em \*stage\* no \*card\* da Aqueira, tendo enviado um novo e-mail para solicitar um status ([00:13:27](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.girdt880x7uh)).
  - **Teste em Produção e Problemas com External ID**: Foi discutido o teste em produção do \*driver\* para a Único, realizado na sexta-feira com Zageto e Lúrian ([00:13:27](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.girdt880x7uh)). O fluxo de teste foi ignorado em \*Decis\* devido a um \*external ID\* inválido, e o próximo passo é buscar alguém de \*benéfice\* para gerar um \*external ID\* válido ([00:15:20](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.7yaqm32u9uhq)).
  - **Spike de Migração de Componentes para Monorepo**: Luiz Morais está trabalhando em um \*spike\* para a migração de componentes MFE de biometria e documentoscopia para o \*monorepo\*. Eles levantaram informações com Rodolfo e Mateus Louca e estão refinando os dados para preparar o rascunho do \*spike\*, e Guilherme Malinski indicou que eles criariam o épico para essa migração. Foi esclarecido que tudo relacionado a Renda e Residência já estará dentro do \*monorepo\*, e a comunicação com as BUs não mudará tecnicamente ([00:15:20](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.7yaqm32u9uhq)).
  - **Estratégia de Construção de Telas e Uso de SDKs**: Guilherme Malinski informou que eles estão finalizando o refinamento das telas de residência e planejam apresentar a estratégia de construção em um refinamento na semana ([00:16:45](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.ctci6h52ehd3)). Eles confirmaram que irão construir suas próprias telas, pois o SDK de captura em tempo real não serve para Renda e Residência, já que não há validação em tempo real para documentos não estruturados, e o \*microfrontend\* de tela de sucesso da BI também não será utilizado, pois não adiciona valor e eles preferem ter controle total para customização e alinhamento da identidade ([00:17:53](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.5ac57jnuk6xx)).
  - **Coleta de Métricas e Logs no Datadog**: A equipe reconheceu que ter suas próprias telas permite maior controle sobre as métricas e a possibilidade de adicionar eventos no Datadog para monitorar o comportamento do usuário e melhorar a usabilidade. Luiz Morais esclareceu que as métricas são permanentes, mas os logs expiram após uma semana devido ao volume, portanto, tudo o que é importante é convertido em métricas ([00:18:52](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.tovzqmuow2e1)).
  - **Ajustes de Integração com Monorepo**: Foi observado que, embora a comunicação técnica não mude, o orquestrador do \*monorepo\* assumirá itens como o \*header\*, o que exigirá ajustes para evitar duplicação, por exemplo, de cabeçalhos. Esse mapeamento de ajustes de \*front\* e \*back\* será abordado no \*spike\* de migração, incluindo a transição de \*BI ID\* e \*DO ID\* para \*LAP ID\* ([00:19:54](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.xoi9btjb8v8g)).
  - **Desenvolvimento do OCR para CAF e Negociação de Custos**: Luiz Morais confirmou que a implementação do OCR da CAF exigiria um novo desenvolvimento e não é recomendado jogar no \*release\* por questões de metodologia ([00:21:18](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.9468j814w8mn)). Guilherme Malinski mencionou que estão negociando o custo do OCR com a CAF, pois é muito caro, e precisam que a ferramenta valide o tipo de documento, como uma renda ([00:22:32](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.q0yte26c3phh)). A equipe discutiu que um produto mais objetivo, focado apenas na detecção necessária, seria mais eficiente em termos de desenvolvimento, manutenção e performance ([00:23:17](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.q8fx4xmenyr8)).
  - **Planejamento de Apresentação e Jornadas de Renda e Residência**: Guilherme Malinski se comprometeu a apresentar o refinamento de como construirão as telas até quarta-feira, começando pela residência e depois pela renda, que possui diferentes instruções para renda fixa e autônomo. Luiz Morais sugeriu que eles discutissem o modelo de trabalho com as telas pós-migração para o \*monorepo\*, focando no miolo do protótipo, já que o \*header\* e o \*stepper\* serão cuidados pelo \*monorepo\* ([00:24:31](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.9rv9jb2z9p0b)).
  - **Considerações sobre Versões V1 e V2 (Monorepo)**: A equipe levantou a necessidade de lidar com a compatibilidade entre a versão antiga (\*sem monorepo\*) e a nova (\*com monorepo\*), especialmente para o uso do componente em \*Home Equity\*, onde a arquitetura antiga ainda pode estar em uso. Luiz Morais reconheceu que provavelmente serão necessárias duas versões, e o \*spike\* mapeará as versões V1 e V2 (com e sem \*monorepo\*) ([00:25:31](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.sz4rfrjwsgd9)). A arquitetura dos componentes foi pensada de forma que os componentes internos (\*miolo\*) possam ser encaixados tanto na versão antiga quanto na nova do componente \*Pai\* do \*Miniapp\*, minimizando o esforço de desenvolvimento para a migração ([00:27:43](https://docs.google.com/document/d/1aV45KF_9vuo94VjP0gXhyQ5mvjt1kZgzT1DrZH_1AjM/edit?ouid=108913238464406425154#heading=h.seaa7cdz2k4l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=p-RL5AlnkQJhVH8gdB70DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 13 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Всё. Ч. Minh  
**Guilherme Malinski:** E aí, Luiz?  
**Luiz Morais:** Bom dia. Bom dia, Gu.  
**Guilherme Malinski:** Só de boa. Belezinha.  
**Luiz Morais:** Beleza.  
**Guilherme Malinski:** Desculpa a demora aí, mano. Cheguei agora de pouco e tava falando aqui com a Érica da esteira de renda e residência  
**Luiz Morais:** Beleza.  
**Guilherme Malinski:** aqui.  
**Luiz Morais:** Deixa só câa ligar aqui de fechar aí rapidinho. Угу.  
**Guilherme Malinski:** Foi a mesma foi para que outras pessoas A agora  
**Luiz Morais:** Ah, dessa vez o dessa vez dessa vez a culpa,  
**Guilherme Malinski:** sim, hein?  
**Luiz Morais:** o problema foi de Bills. A culpa foi minha. Bio ser humano. Ah, que tem um um rzinho aqui e ligo as as paradinhas. Aí tava desligado aqui da câmera.  
**Guilherme Malinski:** Ah, você tem um que une o seu computador principal com o notebook também,  
**Luiz Morais:** Ah,  
**Guilherme Malinski:** os mesmos periféricos. É isso?  
**Luiz Morais:** tenho, eu tenho um hub de USB onde eu conecto os periféricos, mouse, teclado, câmera, etc.  
   
 

### 00:11:35

   
**Luiz Morais:** E aí, eh, o monitor, conecta o monitor também. Aí o monitor é meu, teclado meu do que eu comprei, tem um MacBook da Acreditos. E aí quando saiu do trabalho, eu desconecto, conecto tudo, entra no meu PC pessoal, aí fica os periféricos, a tela, tudo no meu PC pessoal.  
**Guilherme Malinski:** Mano, tem um bagulho que é tipo um hub também que você conecta o PC principal e o notebook. Aí você não precisa nem trocar hub de USB pro seu PC principal,  
**Luiz Morais:** Ah.  
**Guilherme Malinski:** sabe? E a galera me contou aqui no Imperson também. E eu fazia a mesma coisa que você fazia, pô. Acabava o trampo, eu ligava o mouse, o teclado, tudo de novo no meu outro PC, né? Trocava USB.  
**Luiz Morais:** Aham.  
**Guilherme Malinski:** E aí tava ficando meio enjoada de fazer isso todo dia. Aí a galera falou,  
**Luiz Morais:** Uhum.  
**Guilherme Malinski:** tem um bagulho lá que quadradão assim,  
**Luiz Morais:** É KVM. É KVM. Me engano.  
**Guilherme Malinski:** não sei. Eu não, deixa eu pegar aqui,  
   
 

### 00:12:21

   
**Luiz Morais:** Uma parada assim parece KVM.  
**Guilherme Malinski:** ó.  
**Luiz Morais:** No meu ele fica no hub USB, só desconecta só o USB do hub.  
**Guilherme Malinski:** Sei.  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** Aham.  
**Luiz Morais:** jogo um, depois jogo no outro.  
**Guilherme Malinski:** Aí você liga.  
**Luiz Morais:** Aí tem tudo.  
**Guilherme Malinski:** Eu tenho um desse. Ele tem seis portas. O meu acho.  
**Luiz Morais:** Mas  
**Guilherme Malinski:** Eu tenho seis port. Você já fizeram a dele já? O Thaago tá aí.  
**Luiz Morais:** não, Thaago avisou que não vai poder entrar.  
**Guilherme Malinski:** Ah,  
**Luiz Morais:** Eh, o seguinte, até porque tá transcrevendo,  
**Guilherme Malinski:** tá.  
**Luiz Morais:** a gente deixa registrado aí. Vou compartilhar o aqui a gente falar e o gerem vai  
**Guilherme Malinski:** Tá.  
**Luiz Morais:** deixar  
**Guilherme Malinski:** Eu  
**Luiz Morais:** registrado.  
**Guilherme Malinski:** tinha  
**Luiz Morais:** Ah, começando da esquerda paraa direita. Deixar aqui. H, desde a última eu enviei para don essas duas tes que estavam em code review de criar a tesque de criar a skill no open code para criar tesque gira.  
**Guilherme Malinski:** a gente  
   
 

### 00:13:27

   
**Luiz Morais:** E essa outra foi para abertura de PRs eh para automatizar essas duas tarefas. H, já contemplei.  
**Guilherme Malinski:** Já alguma vez  
**Luiz Morais:** Ã, só um tá aparecendo aqui isso daqui também. Eh, eu tô também como pé nesse card do Aqueira sobre teste em stage. A gente tá com duas pendências para esse card aqui. Uma pendência é o terminar esse ajuste que o que o Thiago tá fazendo e a outra é receber os tokens para fazer um outro tipo de teste. Ah, eu enviei um novo e-mail reforçando solicitação, pedindo status dessa liberação, porque a gente já tinha mandado um e-mail com os a lista de pessoas para liberação do TO e aí tô aguardando em torno deles essas duas pendências. Ah, eu também eu também estou atuando nesse teste em produção do driver. Esse daqui é da Único, a gente fazer um teste de produção para que a Único envolvesse essa questão do drive, decision, etc. Sexta-feira nós fizemos um teste. Ah, tem um grupo lá. Se você achar interessante, eu posso te incluir. Ah, estamos estamos eu, Henrique, Gabriel. Gabriel aqui acho que errou. Eh, e Lúrian, desculpe, é Zageto e Lúria.  
   
 

### 00:15:20

   
**Luiz Morais:** Eh, nós fizemos um teste, mas o fluxo foi ignorado em Decis. Eh, aí hoje a gente terminou de investigar e Zagueto consultando constatou que não foi encontrado, né? Eh, devido o external ID está inválido.  
**Guilherme Malinski:** A gente chegando.  
**Luiz Morais:** Então, esse o próximo passo que a gente tá fazendo agora é vendo alguém de da de benéfice para gerar um external adivido. E aí não atualizou.  
**Guilherme Malinski:** É, eu acho  
**Luiz Morais:** Ah, além disso, eu estou nessa nesse spike de migração de components de MFE e biometria e documentoscopia para monorret. As últimas atividades nele foi levantar informações com Rodolf, com Mateus a Louca. Eh, e eu estou refinando essas informações para preparar esse draft do  
**Guilherme Malinski:** Isso.  
**Luiz Morais:** Spike. Parte dois.  
**Guilherme Malinski:** Boa. Eu eu vou criar o épico desse daí, tá? Do da migração dos componentes lá de biometria e documentoscopia.  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** E aí uma dúvida, Ren Residência já tá nascendo dentro lá do monorreto, né, da  
**Luiz Morais:** vai tudo que tem hoje vai já vai para para casa.  
**Guilherme Malinski:** Tá bom.  
**Luiz Morais:** ele fica meio transparente.  
   
 

### 00:16:45

   
**Luiz Morais:** É um o que muda ou na verdade, pelo que eu analisei, não muda eh a forma em que o au se se comunica com a gente. É só mundo que ele vai pro, ao invés da BU eh, importar no pil pra gente, ele já vai ficar no próprio monorap. Mas até mesmo parâmetros, eu verifiquei que a abordagem de de comunicação entre a aplicação da BI e a gente, o pessoal criaram custom props, em que eles vão poder se comunicar com esse custom props da mesma forma que eles se comunicam com as props de hoje.  
**Guilherme Malinski:** vaiorno e daí a gente vai  
**Luiz Morais:** Então, não tem quebra de contrato, eh,  
**Guilherme Malinski:** faz  
**Luiz Morais:** exceto se a gente mesmo fizer algum tipo de mudança aqui e já vai tudo que tem hoje,  
**Guilherme Malinski:** não,  
**Luiz Morais:** tudo que a gente tá fazendo fica de uma forma transparente porque fica numa camada mais interna,  
**Guilherme Malinski:** eu acho que  
**Luiz Morais:** não interfere eh no nível de integração com os wid widgets do monometro.  
**Guilherme Malinski:** show. Não. Beleza. Então eu vou, a gente tá terminando aqui de refinar as telinhas, tá, da residência, que é o que a gente vai puxar primeiro. E aí eu devo puxar um refinamento na nessa semana aqui para apresentar para vocês qual que vai ser a estratégia, tá?  
   
 

### 00:17:53

   
**Guilherme Malinski:** Mas daí no fim do dia a gente que vai construir as nossas próprias telas ali, tá? Porque o SDK de captura em tempo real, ele serve só paraa documentoscopia, então não serve para renda e residência. Eles falaram que não existe validação em tempo real para documento não estruturado, então não tem como usar. E tanto faz, sabe? Acho que tirar foto na hora da renda de residência eu acho que não precisa, sabe? Acho que muito difícil isso daí impactar algum fluxo,  
**Luiz Morais:** É.  
**Guilherme Malinski:** né? Para documento de identidade, beleza,  
**Luiz Morais:** Ah.  
**Guilherme Malinski:** mas renda e residência tranquilo. Eh, e deixa eu lembrar que mais. Ah, e aquele microfrontend que eles têm também da tela de sucesso, a nega, eles falaram que ele não valida nada também, sabe? É só uma telinha de enfeite para caso a gente quisesse utilizar para alguma coisa, a gente poderia, mas então não tem sentido, sabe? Se vai ser quase o mesmo esforço para implementar uma nossa e entregar uma de mais qualidade, a gente faz a nossa mesmo, sabe?  
**Luiz Morais:** Eh, a vantagem da nossa é que a gente tem mais controle para customização,  
   
 

### 00:18:52

   
**Guilherme Malinski:** Sim.  
**Luiz Morais:** alinhar com a nossa identidade. deles,  
**Guilherme Malinski:** Uhum.  
**Luiz Morais:** a gente pode, como não é algo que vai ajudar muito, pode só adicionar um um ponto cego aí que a gente não vai a gente vai perder o controle. Então, para esse caso, é melhor a nossa mesa.  
**Guilherme Malinski:** E aí até uma coisa legal que você falou de da gente ter o próprio controle é que as métricas das telas também ficam com a gente,  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** né? Então fica muito muito bom para acompanhar  
**Luiz Morais:** boa, boa as métricas, boa.  
**Guilherme Malinski:** também.  
**Luiz Morais:** E a gente pode no run do datadog a gente pode adicionar alguns eventos nessa própria tela. Se a gente quiser ver o comportamento do usuário,  
**Guilherme Malinski:** Uma  
**Luiz Morais:** a gente tem muito mais flexibilidade para adicionar algum tipo de de evento, alguma coisa que ele vai mandando informações pro dat do doog e a gente poder eh acompanhar melhor a o comportamento do usuário e assim medir e melhorar a Iex e usabilidade. Ó,  
**Guilherme Malinski:** dúvida no Datadog ele fica uma semana lá, né,  
**Luiz Morais:** voltou.  
**Guilherme Malinski:** os logs, é isso, né? Depois eles piram a gente salva de outra forma, porque eu lembro que vocês falaram que o documentoscopia ele é meio que para sempre  
   
 

### 00:19:54

   
**Luiz Morais:** Ah, as métricas é que picam,  
**Guilherme Malinski:** lá.  
**Luiz Morais:** as métricas é que não espiram. Eh, os logs, os logs expiram porque eles enchem muito e e aí eles não teria espaço. Então, tudo que é importante a gente cria métricas, né, para que ela fique permanente.  
**Guilherme Malinski:** Tá bom.  
**Luiz Morais:** Só um último adendo, na minha resposta anterior, já voltando o assunto anterior a esse, você falou sobre o o a integração com monorp e já estela de linha de residência. Eh, como eu falei, não muda no sentido técnico de integração, comunicação entre o nosso componente e outro, mas eh como o orquestador vai assumir algumas coisas, né, como reader, eh, etc., Então a gente é ideal que a gente já trate isso porque senão quando a gente subir no monorr vai ter por exemplo dois cabeçalhes. Aí essa esse tipo de coisa impacta no sentido que a gente já tem que ajustar eh antes da gente eh antes de migrar pro mon ao mesmo tempo.  
**Guilherme Malinski:** Tá. Uma dúvida. Isso já tá mapeado da gente fazer essa estruturação para migrar  
**Luiz Morais:** vai ficar nesse spike aqui.  
**Guilherme Malinski:** Happ.  
**Luiz Morais:** No spike vai mapear os ajustes de front e os ajustes de back.  
   
 

### 00:21:18

   
**Luiz Morais:** Ajust de back são relativamente poucos por esse motivo aí de migração. E basicamente hoje é a trabalha com Biid, com DOID, que é o ID do do eh do ID, que é o ID da gestão de documentos e vai trabalhar tudo com lapid. Então, ao invés do da BU bater aqui, mandar parâmetros e criar esses IDs de biometria e documentoscopia, eles vão só passar o lapid, a gente mesmo que vai criar esses IDs. E aí vou levantar como vai ser esses parâmetros, porque hoje a BU quem diz eh algumas coisas como fluxo, como alguns parâmetros que eles passam pra gente. Eh, isso vai ser levantado tudo nesse spike, vai ser criado as tescas, tanto envolvendo back quanto essa parte de fronté.  
**Guilherme Malinski:** Show de bola, Luiz. Aí, outra dúvida, só para morrer de certeza aqui, eh, pra gente implementar o OCR da CAF, ela é um outro desenvolvimento que a gente precisa fazer porque é um novo produto que a gente tem que chamar ou isso já veio meio que pronto assim com a integração que a gente fez atual? Eh,  
**Luiz Morais:** Ah,  
**Guilherme Malinski:** pegar.  
**Luiz Morais:** não, a gente teria que fazer outra implementação.  
**Guilherme Malinski:** Tá bom. Não,  
   
 

### 00:22:32

   
**Luiz Morais:** Eh, a gente poderia,  
**Guilherme Malinski:** beleza.  
**Luiz Morais:** obviamente, jogar no releas, não é recomendado. pelas metodologias que a gente trabalha aqui,  
**Guilherme Malinski:** Perfeito.  
**Luiz Morais:** o ideal é que a gente separe essas coisas,  
**Guilherme Malinski:** Não, show de bola. É que a gente tá discutindo o custo ainda lá com a CAP,  
**Luiz Morais:** né?  
**Guilherme Malinski:** né? Tá muito caro. Acho que tá R$ 2 lá cada cada consulta de OCR. A gente tá negociando volumetria. E até porque a gente não consegue subir esse produto em produção sem saber, pô, tô te mandando uma renda.  
**Luiz Morais:** Угу.  
**Guilherme Malinski:** eles me confirmarem se é uma renda mesmo. A gente levantou esse ponto na terça-feira da semana passada e aí o Vitinho tá discutindo com o pessoal lá, o Vitinho de risco, se eles conseguem ou separar os produtos, né, pra gente pelo menos saber qual que é o tipo do produto da entrega principal, que é o que a gente precisa, ou se ele abaixa o preço do CR pra gente utilizar.  
**Luiz Morais:** Uhum.  
**Guilherme Malinski:** Acho que é só  
**Luiz Morais:** Essas só CR, só com a validação que a gente tem aqui pode ser melhor,  
   
 

### 00:23:17

   
**Guilherme Malinski:** Já.  
**Luiz Morais:** né? Eu parece que o produto foi feito para outra coisa que envolve coisas além do que a gente precisa agora, né?  
**Guilherme Malinski:** Isso. Hoje se a gente entregar assim o OCR, sem problema. Só que ele tem que me falar se eu tô validando uma renda mesmo, sabe?  
**Luiz Morais:** É,  
**Guilherme Malinski:** Ok.  
**Luiz Morais:** pelo que eu entendi, até a forma de trocar dados, vai trocar dados que não não interessa pro pra nossa transação. Estaria até algo um pouco eh a manutenção disso, a forma de de de at de uso mesmo e ocupar mais processamento, mais mais demória, mais tudo. Então, se fosse mais objetivo, o nosso caso, tanto o desenvolvimento seria mais rápido, a manutenção seria mais rápida, a performance seria mais rápida e sabe que tudo que envolve performance reduz também custo da WS, né? Então se pudesse realmente fazer algo objetivo só para detectar essas coisas que a gente tá precisando, seria muito bom. E até o próximo seria mais rápido.  
**Guilherme Malinski:** Perfeito. A gente vai discutir aqui se eles conseguem separar os produtos lá, porque pra gente é o que importa, né? Só saber qual que é a renda e residência. Senão, se eles abaixarem o preço do Serra, aí a gente inclui e e desenvolve.  
   
 

### 00:24:31

   
**Guilherme Malinski:** Mas daí eu vou vou negociando lá com a galera. Mas show, Luiz. Show de bola, mano. Então, até essas até sei lá, até no máximo quarto aí a gente apresenta o refinamento para passar nas telas de como que a gente vai construir. Primeiro vai ser a residência, tá? E aí depois a gente passa pela renda, porque a renda ela tem outras instruções, né? Então ela tem paraa renda fixa um tipo de instrução pro cliente enviar. A renda do autônomo já é outro tipo, então ele pode enviar extrato de Uber, pode enviar eh sei lá, aluguel de casa que ele tem, pode enviar qualquer coisa, né? Então, é só para te explicar certinho os o as jornadas que vão acontecer e aí até quarta ali no máximo  
**Luiz Morais:** Uhum.  
**Guilherme Malinski:** eu trago pra gente fazer essas daí,  
**Luiz Morais:** Beleza?  
**Guilherme Malinski:** beleza?  
**Luiz Morais:** Aí depois a gente, talvez quando vocês trouxerem essas propostas, seria interessante a gente ver o modelo que a gente vai trabalhar com telas agora, tipo pós migrar para monoraps, a gente vai trabalhar com protótipo completo e considerar que a parte do do que é no application não vai ser desenvolvido aqui.  
   
 

### 00:25:31

   
**Luiz Morais:** Os seus protótipos vão ficar mais miolo aqui mesmo.  
**Guilherme Malinski:** E  
**Luiz Morais:** Até conforme vocês forem trazendo,  
**Guilherme Malinski:** agora  
**Luiz Morais:** a gente vai discutindo uma forma de comunicação  
**Guilherme Malinski:** não, show de bola. A gente discute lá, tira as dúvidas também que precisar, tá? Mas só para dar o spoiler também, o miolo ele vai ser nosso, tá? O header da dali para cima é tudo do mono porque vai ter stepper, vai ter o é só acho que é mais o stepper ali mesmo e a logo da acreditas que eles vão cuidar, tá? O resto é tudo nosso. Mas daí a gente apresenta ali, porque aí eu tenho outra dúvida. Eh, vamos imaginar que home ainda não tá na estrutura de monorrepo. Se eles quiserem utilizar o nosso componente, a gente teria que desenvolver uma experiência que a gente construiu esse header para eles utilizarem, certo? Eu viajei muito.  
**Luiz Morais:** Então você falou até algo que eu tô até anotando aqui, talvez tenha que ficar algo no spike aí pra gente eh ver a questão de V1,  
**Guilherme Malinski:** É porque duas formas, né?  
**Luiz Morais:** V2, né, com monorp, sem monorrer, eh essas versões antigas aí, vou até anotar aqui, mas provavelmente a gente vai ter que ter essas duas versões,  
   
 

### 00:26:42

   
**Guilherme Malinski:** É,  
**Luiz Morais:** né?  
**Guilherme Malinski:** eu também fiquei com essa essa dúvida se eles conseguem consumir a nossa jornada lá do mono para hom, mas eu acho que não, porque eles nem estão em estrutura de orquestrador lá ainda, então eu acho que não.  
**Luiz Morais:** É, é auto alto mesmo. Al tem ou todas altas?  
**Guilherme Malinski:** Oi.  
**Luiz Morais:** Eh, auto sim ou todas as autos.  
**Guilherme Malinski:** Não, autoe equity é o que a gente tá fazendo a nova arquitetura que tá em monorap, certo? E aí a gente usaria em home equity também, talvez na na esteira antiga deles lá para coletar renda e residência, sabe? Para já ter um ganho lá para eles. E lá não tá em estrutura de monorp ainda,  
**Luiz Morais:** Boaí,  
**Guilherme Malinski:** nada. Pelo que eu vi.  
**Luiz Morais:** provavelmente esse das coisas que eu ia levantar, mas já vou anotar aqui para não esquecer  
**Guilherme Malinski:** Tá. E aí acho que vale só a descoberta,  
**Luiz Morais:** S.  
**Guilherme Malinski:** mas daí isso daí eu vou ver se a gente ainda puxa para construir duas jornadas diferentes, tá? Porque eu vou ver com Aurélio primeiro se a gente evolui essa esteira antiga de Romer ou aguarda a nova arquitetura chegar lá em home equity também, sabe?  
   
 

### 00:27:43

   
**Luiz Morais:** Угу.  
**Guilherme Malinski:** Só para garantir mesmo que a gente não tá fazendo o esforço à toa, entendeu? Porque em algum momento a gente vai reestruturar todo o home equity lá também e aí vai usar da mesma forma que a gente tá fazendo para autoecity lá em home equity, sabe? Então orquestrador por lap, vai ter as jornadas lá por mono mesmo, tudo dentro de formato de widgets. E aí eu não queria ter o esforço à toa lá na esteira antiga se a gente vai parar de usar esteira antiga, mas até acredito que até chegar lá vai demorar bastante, né? Mas só para garantir que eu não tô fazendo um trabalho à toa aqui.  
**Luiz Morais:** Beleza, é só um último comentário. Eh, mas se for o caso de a gente visualizar que vai  
**Guilherme Malinski:** Belê.  
**Luiz Morais:** eh tem algum block aí a por exemplo, a gente ficar esperando por eles ou esperando por a gente, a gente poderia eh ter tanto a versão como tem hoje, onde eles eh importam o das props normal. quanto essa outra versão, eh, a forma que foi desenvolvido, já repetindo um pouco, eh, ele não interfere no que está dentro do conteúdo, no miolo, né? Então são componentes que eles vão se encaixando eh independentemente.  
   
 

### 00:29:05

   
**Luiz Morais:** Então a questão de renda e residência, quando a gente implementar, os componentes vão sendo encaixado internamente. O componente PY, tanto versão antiga quanto versão nova, eh não conhece detalhes em eh muito baixo nível. Então o que a gente implementar, tanto roda nessa versão atual quanto numa versão nova, em que a versão nova, basicamente ela vai importar de uma nova forma e ela vai ocultar ou não ter o reader, por exemplo,  
**Guilherme Malinski:** Entendi. Aí o esforço de desenvolvimento é baixo no geral.  
**Luiz Morais:** diferente  
**Guilherme Malinski:** A gente só ia ocultar ou ou exibir uma informação.  
**Luiz Morais:** é na verdade é praticamente o mesmo,  
**Guilherme Malinski:** Entendi.  
**Luiz Morais:** né? na verdade é praticamente o mesmo. A gente pode considerar que a gente vai criar um componente novo para esse de residência, componente interno pequeno. Eh, esse componente interno já é já é eh buildado aí, incluído pelo o componente pai do do Miniep. E o Min vai ter um outro tipo de componente PI que ele também vai conhecer todos os componentes internos e vai conectar sem muita diferença, viu?  
**Guilherme Malinski:** Entendido,  
**Luiz Morais:** Então meio,  
**Guilherme Malinski:** meu  
**Luiz Morais:** por exemplo, a gente não teria que devolver desenvolver duas dois desses componentes de residência,  
   
 

### 00:30:19

   
**Guilherme Malinski:** querido.  
**Luiz Morais:** seria apenas um. E tanto velho quanto novo, eh vão encaixando eles conforme eh, for sendo chamada o  
**Guilherme Malinski:** também que a gente teria uma estrutura geral e aí os os adicionais dessa estrutura geral  
**Luiz Morais:** mês  
**Guilherme Malinski:** para qualquer BU, assim, vamos assim dizer, né, que for usar um modelo, alguma coisa diferente, né?  
**Luiz Morais:** isso que é o componente da da aplicação e ele vai adicionando componentes de de  
**Guilherme Malinski:** Legal,  
**Luiz Morais:** de domínios, né? Então esse componente de aplicação vai ter um novo aí no no Monorreto.  
**Guilherme Malinski:** show.  
**Luiz Morais:** Esse componente de domínio aí como de renda, residência, documentoscopia, biometria, tudo é interno, não faz diferença com a aplicação em cima trabalho, viu? Então seria ação que a gente iria desenvolver,  
**Guilherme Malinski:** Maravilha,  
**Luiz Morais:** não seria dois.  
**Guilherme Malinski:** show de bola. Maravilha.  
**Luiz Morais:** Beleza, fechou, né?  
**Guilherme Malinski:** Fechou, Luiz. Somente tudo isso. Belê, valeu. Obrigado, hein, mano. Bom trampo aí.  
**Luiz Morais:** Valeu,  
**Guilherme Malinski:** junos.  
   
 

### A transcrição foi encerrada após 00:31:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
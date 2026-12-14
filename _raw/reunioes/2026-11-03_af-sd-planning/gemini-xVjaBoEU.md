# **ð Observações**  

 nov. 3, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjExMDJUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?usp=drive_web&tab=t.uoq9nb2qayyb) 

  
  

### **Resumo**

Reunião de engenharia debateu infraestrutura e automação, com foco na consolidação de fluxos e alinhamento estratégico.  
  
**Condições climáticas e jogos**  
Discussão inicial abordou problemas estruturais urbanos decorrentes de fortes chuvas. Participantes também conversaram sobre a instalação de sistemas operacionais em computadores e os impactos de lançamentos de jogos.  
  
**Status do comando takeover**  
Apresentação detalhou o andamento de testes em repositórios e a decisão de manter o comando com execução manual e confirmação por prompt. Melhorias técnicas e otimizações em ferramentas foram revisadas pela equipe.  
  
**Planejamento e inteligência artificial**  
Equipe alinhou a priorização de fluxos de contribuição e o uso de ferramentas de inteligência artificial. Alinhamentos finais cobriram a preparação para a semana de trabalho presencial.

  
  

### **Decisões**

## **Alinhada**

  - **Execução manual do comando stage takeover** Os participantes alinharam que o comando de stage takeover deve ser executado de forma manual em vez de automatizado pelo babysitter.
  - **Priorização do fluxo de contribuição do Harness** A equipe concordou em priorizar o épico de definição do fluxo de contribuição e priorização do Harness antes do Hypercare.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Apresentar melhorias Harness: Realizar demonstração das otimizações recentes do Harness para a comunidade de embaixadores durante a agenda de amanhã.
  - \[O grupo\] Definir fluxo Harness: Estabelecer o fluxo oficial de contribuição e priorização para o Harness.
  - \[Daniel Gonçalves\] Alinhar métricas Design: Agendar reunião com Carol para discutir a instrumentação e visibilidade das métricas do Design Creator.
  - \[Daniel Gonçalves\] Verificar release Design: Confirmar com Carol o status da liberação do Design Creator.

  
  

### **Detalhes**

**Condições climáticas e impacto das chuvas**:  ([00:00:38](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.cpecp997tjm9)): Mateus Teixeira Castro, Manoel Jose De Freitas Neto e Daniel Gonçalves discutiram as fortes chuvas ocorridas em Belo Horizonte e Santa Luzia, apontando problemas estruturais urbanos decorrentes da canalização de rios e os constantes transbordamentos na avenida Vilarinho.

-----

**Instalação do Steam OS e conversão de PC em console**:  ([00:04:06](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.f750nstklc0z)): Mateus Teixeira Castro relatou o processo de instalação do Steam OS em um computador com placa Nvidia para transformá-lo em um console de sala, utilizando a interface Big Picture, suporte nativo ao controle DualSense e compartilhamento de jogos via Steam Família, com comentários de Manoel Jose De Freitas Neto, Daniel Gonçalves e Aleff Alves Porto.

-----

**Lançamentos de jogos e impacto na produtividade**:  ([00:06:57](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.nyw66dky28gq)): Daniel Gonçalves avisou sobre os lançamentos iminentes do remake de Zelda Ocarina of Time e de GTA 6, gerando uma discussão com Manoel Jose De Freitas Neto e Mateus Teixeira Castro sobre o potencial impacto na produtividade da equipe devido à alta popularidade dos títulos.

-----

**Status do comando Takeover e testes de fumaça**:  ([00:09:39](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.44apqk43m4gx)): Mateus Teixeira Castro apresentou o andamento da finalização do comando takeover e a execução de testes de fumaça em um repositório de negociação, enquanto Daniel Gonçalves revisou o fluxo pretendido desde a aprovação do pull request até a validação em ambiente de staging.

-----

**Modo de execução do takeover e melhorias no Chi**:  ([00:12:13](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.7h8xlxk0cbd4)): Mateus Teixeira Castro, Manoel Jose De Freitas Neto e Aleff Alves Porto debateram se o comando takeover deve rodar de forma automática ou manual, alcançando o consenso de mantê-lo manual com confirmação por prompt; em seguida, Aleff Alves Porto detalhou o desenvolvimento de melhorias para tratamento de erros 404 e 422 e revisões incrementais de diff inspiradas no Code Rabbit.

-----

**Balanço de releases e otimizações do Harness**:  ([00:15:52](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.jhzdz83blk33)): Manoel Jose De Freitas Neto apresentou o balanço de 44 pull requests e 27 releases da semana anterior, detalhando melhorias técnicas como exclusão de repetição de testes no build, seleção de testes afetados, nova skill Randolf e a integração do stage takeover de Mateus Teixeira Castro para evitar entregas vazias de subagentes.

-----

**Autenticação SSO e redirecionamento via loopback para o plugin do Alf**:  ([00:18:16](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.xe4wvzeihclm)): Mateus Teixeira Castro explicou a abertura de um chamado para liberar o redirecionamento via loopback HTTP no plugin do Alf, com o objetivo de automatizar a autenticação via VSSO e o armazenamento seguro do token de acesso, eliminando a inserção manual exigida anteriormente.

-----

**Agenda com embaixadores e priorização do épico de contribuição**:  ([00:20:32](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.7pd7d72c93u2)): Daniel Gonçalves organizou uma demonstração das otimizações do Harness para a reunião com embaixadores a ser apresentada por Manoel Jose De Freitas Neto, confirmou com Carol a entrega do Design Creator e propôs priorizar o épico de fluxo de contribuição e priorização do Harness em detrimento do Hypercare, obtendo concordância de Manoel Jose De Freitas Neto e Aleff Alves Porto.

-----

**Mapeamento de fluxo de tarefas e tendências de Inteligência Artificial**:  ([00:26:25](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.6vbw2n7833uq)): Mateus Teixeira Castro relatou ter mapeado o fluxo completo de tarefas até o ambiente de staging para otimizar as reuniões de planejamento, enquanto Manoel Jose De Freitas Neto compartilhou tendências semanais de tecnologia, incluindo o GitHub Watch and Fix, Copilot Fusion e rastreamento de custos por merge e resolução de achados do Devin AI, complementado pelo pull request de Aleff Alves Porto para validação determinística de achados aceitos.

-----

**Gestão de comentários do Chi e jornais automatizados por agentes**:  ([00:31:07](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.3fs3w2901izf)): Aleff Alves Porto e Manoel Jose De Freitas Neto discutiram a possibilidade de configurar o Chi para comentar apenas em casos de solicitação de mudança ou em modo shadow para reduzir ruídos, após o que Manoel Jose De Freitas Neto demonstrou o funcionamento de jornais diários automatizados gerados por agentes de Inteligência Artificial através do Grock Bot.

-----

**Configuração local de modelos de Inteligência Artificial e estratégias de podcast**:  ([00:35:16](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.12xyh548j5pt)): Mateus Teixeira Castro comentou sobre as limitações de hardware ao configurar modelos locais de inteligência artificial em um Mac Mini M2 de 8GB, recebendo a sugestão de Manoel Jose De Freitas Neto de utilizar APIs na nuvem para fluxos agênticos, enquanto Daniel Gonçalves destacou o uso de skills para gerar podcasts voltados à estratégia da factory.

-----

**Planejamento da semana presencial e expectativa de nascimento em São Paulo**:  ([00:37:28](https://docs.google.com/document/d/1HxJiPuOmisiCsqv8wsCtVDmJswfDaQ0U7-yxVjaBoEU/edit?ouid=108913238464406425154#heading=h.rlmh8efdkjh9)): Daniel Gonçalves, Manoel Jose De Freitas Neto e Aleff Alves Porto alinharam os detalhes para a semana de trabalho presencial em São Paulo, enquanto Mateus Teixeira Castro compartilhou os preparativos de viagem e a possibilidade do nascimento do filho em São Paulo no final de dezembro, gerando expectativas e felicitações dos participantes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ek8gQD4dm1TTGhpwTJTyDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 3, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:38**

  

**Mateus Teixeira Castro:** Opa. Bom dia. Bom dia.

**Manoel Jose De Freitas Neto:** E aí, gente?

**Mateus Teixeira Castro:** E aí? Bom dia.

**Manoel Jose De Freitas Neto:** Tá tudo bem aí, Dani? Eh, choveu para c\*\*\*\*\*\*. Tá tudo bem aí também, Mateus?

**Daniel Gonçalves:** Cara, aqui tá tudo certo. Parece que BH que He.

**Mateus Teixeira Castro:** É que caiu um pé d'água. Pô, eu não moro em BH. BH, né? Mora em Santa Luzia. Aqui ontem choveu bem, mas assim não foi aquela chuva. Teve mais foi vento. Ventou muito antes de chover, mas a chuva foi normal. Mas fiquei sabendo que nem outras partes Belo Horizonte, tipo, teve granizo, teve ma rolê.

**Manoel Jose De Freitas Neto:** É, tava vendo jornal, velho. p\*\*\*\*, bagulho foi meio louco aí, né, velho?

**Daniel Gonçalves:** Yeah.

**Mateus Teixeira Castro:** O problema daqui, mano, é o seguinte. Se você for no, tem uma, tem uma avenida aqui que chama Vilarinho.

  
  

### **00:01:35**

  

**Mateus Teixeira Castro:** Se você for nessa avenida e cuspir no chão, ela larga, mano. Sem brincadeira. Se você jogar uma garrafinha de 500 ml, ela tipo transborda. Então lá qualquer chuvinha transborda lá. Aí dá essa meio que todo mundo já sabe, né? Então quando começa a chover ninguém passa por lá. Mas, mas é tenebroso aqui, velho. assim é cabuloso.

**Manoel Jose De Freitas Neto:** Não, porque p\*\*\*\*

**Daniel Gonçalves:** BH, acho que foi Lipe e outras cidades de São Paulo, assim também que canalizaram todos os rios. Aí quase toda rua de BH tem um córrego passando por baixo. Aí se chove muito. Aí eles começaram a expandir cidadinha para outros pontos aí. Eh, onde normalmente era um vale, alguma coisa desse tipo, aí virou cimento, né? Tem asfalto e tal. Aí jorra água para esses vales todos aí. Não tem muita solução.

**Mateus Teixeira Castro:** É, eles até estão fazendo uma obra tipo de tipo meio que criando galerias para conter isso.

  
  

### **00:02:57**

  

**Mateus Teixeira Castro:** de uma melhorada, tipo, realmente A gente dou uma melhorada ali, mas ainda assim quando chove muito e quando chove por muito tempo também, tipo, se ficar tipo pela uma semana chovendo direto, passço aí costuma não ter tempo de escoar toda a água.

**Daniel Gonçalves:** Pois é, passaram bem de feriado aí.

**Manoel Jose De Freitas Neto:** Graças a Deus. Tudo tranquilo.

**Mateus Teixeira Castro:** Certo.

**Manoel Jose De Freitas Neto:** Ô, sou feio no sábado, cara. Domingo, domingo e foi não. Minha avó trouxe minha avó para cá. Aí não

**Mateus Teixeira Castro:** Ô, mano, isso aí é fazer inveja na galera aí, velho, na moral.

**Aleff Alves Porto:** Tem que suf enorradas aqui.

**Mateus Teixeira Castro:** Tinha um cara que eu trabalhava, que ele trabalhava, ele morava de frente o mar. Aí ele largava serviço tipo 5 horas, aí tinha contato, né, e tal, ele tipo largava serviço e ele falou: "Mano, onde que eu tô agora?" Tip era 5:30, o cara dentro d'água surfando. Falei: "Ah, mano, essas coisas você guarda só para você, velho. Você precisa compartilhar não.

  
  

### **00:04:06**

  

**Mateus Teixeira Castro:** Sua a vida é particular sua e sem precisa compartilhar não. É triste.

**Daniel Gonçalves:** É a gente que é menino mexer com sofá e é um negócio que eu falei com aluno, pedi para dar errado.

**Mateus Teixeira Castro:** Ô, esse final de semana, antes de começar, eu fiz, pô, fiz um projetinho da hora aqui com, não sei se já conhece o Steam OS, você galera que curti jogar, pô, eu tava com um PC meu aqui que eu não tava usando, é por questão até de tempo, não tava tendo tempo de usar ele. Aí eu eu ia até vender ele, eu conversei com o meu primo, aí ele falou: "Pô, mano, por que que você não instala? Eu tento instalar o Steam OS no PC e faz ele virar um console." Aí eu gastei um tempo

**Manoel Jose De Freitas Neto:** Yes.

**Mateus Teixeira Castro:** ontem aqui consegui instalar a parada, tipo, ele não instala nativo, né? Porque meu meu computador é plataforma Nvidia, X é focado mais em AMD. Aí tem que rolar, tipo, você tem que instalar meio que uma distro Linux aqui e tal, fazer um rolê, mas no final, tipo, dá, você consegue rodar ali o Steam OS.

  
  

### **00:05:10**

  

**Manoel Jose De Freitas Neto:** M.

**Mateus Teixeira Castro:** E aí agora o computador virou tipo um console mesmo, você liga ele e com controle ele já abre numa interface de console. Só que com os jogos da Steam, aí é só baixar ali e jogar de forma nativa, sem ficar precisando tipo abrir PC, essas parada. Aí eu já deixei na sala aqui já. A mulher quase me matou aqui ontem porque eu tava assistindo um filme. Falei: "Pô, deixa eu testar um negócio rapidão".

**Aleff Alves Porto:** У

**Mateus Teixeira Castro:** Aí já deixei aqui na sala aqui.

**Daniel Gonçalves:** A interface do Steam OS é tipo aquele picture do da Steam.

**Mateus Teixeira Castro:** É,

**Manoel Jose De Freitas Neto:** É aquele big piele tem um módulo de desktop

**Daniel Gonçalves:** É.

**Mateus Teixeira Castro:** é aquele lá mesmo. Aí a

**Manoel Jose De Freitas Neto:** também.

**Daniel Gonçalves:** Hum. Não é legal.

**Mateus Teixeira Castro:** pô da hora. Tipo, agora eu ia, eu tava sem console que eu tinha vendido o meu play ano passado. Aí eu falei: "Ah, velho, tô tô afim de vez em quando dá vontade de jogar alguma coisa".

  
  

### **00:06:04**

  

**Mateus Teixeira Castro:** Tá, agora eu tenho de novo, tem um console, eu tinha um controle do Play 5, quando eu vendi, eu vendi, eu tinha dois controles, aí eu vendi com um e fiquei com outro. Aí funciona de forma nativa. Se você conectar via cabo, ainda funciona o dual sense. Tipo, alguns jogos que tem dual sense, ele dá para funcionar de forma nativa. Falei: "Ah, velho, estoura". Então,

**Daniel Gonçalves:** Você já pegou o Steam Box aí sem precisar comprar aquela console da Steam da Valve,

**Mateus Teixeira Castro:** é, é,

**Daniel Gonçalves:** né?

**Mateus Teixeira Castro:** basicamente ela tem um, tem esse e tem o Steck também, né? Que é tipo Nintendozinho assim, que é, acho, aquele lá eu tinha vontade de comprar. Ele é pequenininho, portátil. Caram para caramba.

**Aleff Alves Porto:** Os jogos estão muito caros também, né?

**Mateus Teixeira Castro:** É, o bom que eu tenho uma família aqui com a galera aqui. Aí tem, pô, tem jogo para caramba aqui.

**Aleff Alves Porto:** Compartilhando a conta.

  
  

### **00:06:57**

  

**Mateus Teixeira Castro:** Aí é,

**Aleff Alves Porto:** Ah, no.

**Mateus Teixeira Castro:** tem aquela Steam família que aí tem conta, tem jogo para caramba aqui. Tá aí, dá para tá de boa.

**Daniel Gonçalves:** É tipo,

**Mateus Teixeira Castro:** M.

**Daniel Gonçalves:** vou até depois comunicar vocês, o Thago aí que daqui dois dias lançam o remake do Zelda, o Karin of Time. Pegar uma testada de uma semana aí,

**Manoel Jose De Freitas Neto:** aqui.

**Daniel Gonçalves:** pelo menos

**Aleff Alves Porto:** Verdade, Zeldinha.

**Daniel Gonçalves:** tão falando do que vai lançar o GTA 6 também, né?

**Manoel Jose De Freitas Neto:** Vai lançar daqui a três dias também.

**Daniel Gonçalves:** E esse,

**Manoel Jose De Freitas Neto:** Vai, vai ser no mesmo dia. Па.

**Daniel Gonçalves:** pois é, e esse então falando que Z é muito famoso também, mas o GTA estourou a bolha total, né, de de games assim. Aí tá falando que esse aí vai gerar de fato um problema de produtividade, né, galera? SP

**Mateus Teixeira Castro:** Aí se aí eu tô sem tô sem console para jogar esse aí.

  
  

### **00:08:05**

  

**Mateus Teixeira Castro:** Vou zerar ele na live de alguém.

**Manoel Jose De Freitas Neto:** Так, так, так.

**Daniel Gonçalves:** é isso aí. Eu vou ficar sem também porque eu penso em cometer um equívoco financeiro de comprar um videogame só pro Eu não tenho PlayStation também, né? Mas aí não mexer com isso não. Ô pessoal, acho que não sei se a Carol Carol não confirmou. Acho que também ele não. Mas acho que essa planinha aqui ela não vai ser muito demorada. Eh, porque a semana também ela é mais curta. Eh, e ao mesmo tempo também acho que a gente tem alguns trabalhos que estão em andamento. Se a gente olha nosso, na verdade, É, eu acho que a gente tem algumas coisas que ainda não finalizaram semana passada. Aí eu queria mais entender se a gente usa essa semana para finalizar os pontos que a gente já tinham priorizado de semana passada ou se caberia alguma outra coisa.

**Manoel Jose De Freitas Neto:** Esses dois meu você pode mandar para resolvido que tá resolvido também. Aí eu não tenho nada para finaliz consegui finalizar tudo.

  
  

### **00:09:39**

  

**Daniel Gonçalves:** Boa.

**Mateus Teixeira Castro:** Bom, esse meu agora, eh, na sexta eu finalizei ali, né, o comando ali, o, o takeover e agora de manhã tô rodando no o modo smoke aqui, eh, num repositório. É, até vi aqui com com se tinha se a gente ia com isso a gente ia alterar alguma coisa eh no repositório, mas não, tipo, vai rodar de forma meio que de smoke ali. Então tô rodando no de negociation o o comando takeover com PR, então ele tá vai rodar somente para smoke, pra smoke inicialmente ali para verificar se tá válido, se tá conseguindo fazer OK. E aí, se tiver tudo certinho, eh, passo pro próximo passo ali, que aí sim é realmente testar, começar os ali, os testes pra parte de quando finalizar, quando o PR for aprovado, né, ele realmente pegar o que foi feito no PR e fazer os testes. Então, tô essa parte aí, por isso que esse ainda tá em desenvolvimento ainda, bom, que eu tô fazendo os testes dele agora e aí se tiver tudo OK, ele já passa para donado, já tá meiado na M, porém eu tô fazendo os testes dele, por isso que tá em ganho ali.

  
  

### **00:10:51**

  

**Daniel Gonçalves:** Só para eu relembrar o a solução, tipo, a gente vai, vamos supor, eh, um dev pegou a atividade para ser feita, implementou com RS, né? E depois pensando num caminho feliz aqui, né? Tipo, aí o o X foi lá, revisou, eh, o zelador fez as os apontamentos aí,

**Mateus Teixeira Castro:** Oi,

**Daniel Gonçalves:** tipo, aprovou. Aí, dito isso, com a aprovação do X, supondo que é um repositório que permite, né, o X ser um aprovador ali e tal. Aí na em staging e vai rolar esse takeover e a validação em stag ou vai ser mais que é isso?

**Mateus Teixeira Castro:** É, é que o smoke teste, inicialmente ele tá fazendo só um get da aplicação, né? Ele só verifica se subiu, OK, se não tá tendo problema ali. E aí e me corrige depois, se tiver enganado, sobre o conceito, mas vai ser depois ele vai testar realmente.

**Aleff Alves Porto:** M.

**Mateus Teixeira Castro:** ente ali os end points que foram corrigidos, né, o que foi corrigido ali para verificar se aquilo da plata se o que foi feito eh realmente subiu ali, né, antes de ir pra produção e se não quebrou nada.

  
  

### **00:12:13**

  

**Mateus Teixeira Castro:** E aí, eh, tem até um ponto, Manuela, filha, que é, eu acho que a gente já discutiu isso, mas eu não lembro. Esse comando, a gente vai deixar isso no babysitat ali, eh, para ele ficar olhando depois que o PR for aprovado,

**Manoel Jose De Freitas Neto:** Ка.

**Mateus Teixeira Castro:** ele vai ficar olhando ou a gente deixa isso para rodar de forma manual?

**Manoel Jose De Freitas Neto:** ENG não deixar de forma manual,

**Mateus Teixeira Castro:** É, você acha que deixa isso? Deixei isso de mano.

**Manoel Jose De Freitas Neto:** velho.

**Aleff Alves Porto:** É, eu também não acho.

**Mateus Teixeira Castro:** É porque tem a questão lá do do takeover que vai trocar o ambiente de stage, né? Então talvez deixar pessoa ali comunicar no no próprio time ali que ela vai subir o ambiente. Hoje o comando,

**Manoel Jose De Freitas Neto:** Ja.

**Mateus Teixeira Castro:** eu rodei aqui, ele ele já mostra já se você quer fazer o takeover ou esperar. Então ele já te dá essa opção, tipo, ah, você quer esperar, né, para passar ou ou deixa, já pode fazer o takeover já que já tá rodando aqui.

  
  

### **00:13:15**

  

**Manoel Jose De Freitas Neto:** Pô, aí é,

**Aleff Alves Porto:** Máximo demais.

**Manoel Jose De Freitas Neto:** eu acho que assim vai ser legal, pô.

**Mateus Teixeira Castro:** Perfeito.

**Daniel Gonçalves:** Vou só para eu relembrar como é que foi. Tá, tá sendo pensada a solução. É, é beleza.

**Aleff Alves Porto:** Boa. Das minhas aí eu puxei puxei mais o o fluxo de melhorar os lears ali do do Shi. E aí eu criei essa 404 e ela já puxou essa 422. Aí eu tô atuando nas duas por enquanto. A ideia é que a gente melhora ali os comentários, com os comentários, com tanto do zelador quanto de um humano ali ou do babysit, a gente consegue consiga entender mais rápido ali o que tá acontecendo. E aí também tem um ponto que eu puxei, eu puxei para fazer tipo uma fre tipo a do a do Code Habit. Porque hoje a gente, pelo que eu entendi, a gente quando a gente faz uma revisão, ela revisa todo o DIF ali do do PR sempre. Então a ideia é que se a primeira a gente revise tudo e depois somente o o push, sabe?

  
  

### **00:14:37**

  

**Aleff Alves Porto:** E aí a gente tem um comando que revise o DIF todo, se a gente quiser invocar ele. Угу.

**Manoel Jose De Freitas Neto:** Bom, eu queria falar disso aí que tá tendo uma discussão ali. Eu vi que você já tá participando. Pera aí do no canal ali e até o o Evandro entrou também, só que eu acho Acho que essa tua, isso daí que você tá falando, que você tá fazendo, tanto o incremental quanto o esse de do TIF, ele já vai resolver essa discussão, porque são coisas que nó realmente não tem no no no ki, né? São melhorias muito importantes as que estão fazendo.

**Aleff Alves Porto:** Boa. Foi até meio que baseado ali também já puxar isso logo. Mas é isso. Acho que é importante mesmo a gente tendo esse essa noção que tá melhorando ali os os retornos do Chile do K, o QI.

**Daniel Gonçalves:** Boa. Eh, eu acho que eventualmente a gente começa também a, é importante a gente começar a fazer releases do X, sabe?

  
  

### **00:15:52**

  

**Daniel Gonçalves:** É igual a gente faz do Harness ali também. E como é a ferramenta? oficial da crít para revisão de código.

**Aleff Alves Porto:** Mhm.

**Daniel Gonçalves:** Aí virou um produto também, né, da da factor que é ia até perguntar esse ponto, uma dessas que foram da don que eram relacionadas a otimizações do Harness, que semana passada eu montei um release de alguns pontos. Aí esses são pontos novos ou eram parte do que que eram do release de semana passada? Foi coisa para caramba, né?

**Manoel Jose De Freitas Neto:** Foram 44 PRs entre meus PRs meus e do ALF e do Mateus também ali. Mas, ó, eh,

**Daniel Gonçalves:** Quatro.

**Manoel Jose De Freitas Neto:** 44 PR, velho. Foram 27 relases. Release feit é perfeito, né, velho? Mas ó, o que que mudou, o que é que teve ali, ó? Eh, o planl e as reviews de difen o build não repete os testes. O Gest ganham seleção de testes afetados e o harness auto teste agora vem com agora vem zero e numa instalação nova.

  
  

### **00:17:13**

  

**Manoel Jose De Freitas Neto:** Aí tem um spec plan abrem com um resumo de até 40 linhas, mostrandoos no checkpoint do barrapl. O grillo e o fix. O grillo pergunta em rodadas de até quatro perguntas ao invés de uma pergunta só. O bug fixas ele trabalha com dois a cinco hipóteses falsificáveis. Um ponto do que o Mateus tinha falado lá no início lá. Eh, skills novas. Temos uma skill nova chamada Randolf. que ele salva o ponto de retomada antes do barra clear. E temos o stage takeover do Mateus, que tem uma dependência do stage al e uma entrega entrega vazia de subagente agora para o pipel. No. Aí, isso significa que quando ti a gente tinha esse bug que quando o sub gente tinha às vezes o sub gente entregava as coisas vazias pro agente, então ele ficava tinha que retomar de novo. Eh, tem mais, só mais dois.

  
  

### **00:18:16**

  

**Manoel Jose De Freitas Neto:** Pera aí, Mateus, que eu te mando, te trago já. Aí o Bor do PR ganhou evidência e porta, o Code Raptou o Key Learn, que isso aí foi tu que colocou, né? Eh, aí temos uma última que é uma regra de expand no planado depois de e ficou sem relase. O título está fora do formato que dispara a versão. Eu vou entender isso daqui, mas é isso.

**Mateus Teixeira Castro:** Eh, só ponto do Alf, eh, a gente ficou ali de inicialmente ali o AL tá de forma manual, então você precisa gerar o token e passar isso pro pro comando ali. E aí eu abri o chamado na quarta-feira passada para liberar o Redirect via loopback do vi via via http. Então, ou seja, eh, fazer igual funciona no Postman, que é você aperta ali, né, para fazer autenticação, ele abre ali o VSSO ali, você faz autenticação, aquele token já retorna pro Postman ali e aí você consegue fazer as aquisições, você consegue ter aquele aquele token.

  
  

### **00:19:28**

  

**Mateus Teixeira Castro:** A mesma coisa vai funcionar agora pro ALF também, pro plugin de ALF. Então, a ideia é que quando o Takeover pedir ali para para rodar o plugin de Alf, eh, esse plugin já vai abrir via o navegador VSSO e aí você faz o login, aquele token já fica salvo eh dentro do cofre do SO do do usuário,

**Aleff Alves Porto:** Ja.

**Mateus Teixeira Castro:** né, do sistema profissional do usuário para não passar pelo agente. E com isso a gente consegue fazer bem que o fluxo ali sem ter que a pessoa adicione o o token de forma manual, né? De forma assim, você tá automática ali. Era só um ponto ali que ficou para trás ali disso, mas que eu tava já já tava mapeado aqui. Tô esperando só pessoal criar esse esse esse chamado, né? Liberar esse esse redirect ali.

**Manoel Jose De Freitas Neto:** resolver, né?

**Mateus Teixeira Castro:** Uhum.

**Daniel Gonçalves:** Belez

**Manoel Jose De Freitas Neto:** Ué, mas aí aí Dani, eu acho que valeu, eu eu aqui vale umas três, quatro relases, velho.

  
  

### **00:20:32**

  

**Mateus Teixeira Castro:** Ja.

**Manoel Jose De Freitas Neto:** Que tem tem skill nova, tem melhorias, tem mudanças do mudanças na instalação, coisa que saiu. Tem uma par de coisa aqui. Eu vou eu vou isso, isso só do Harner, né? que ainda tem um kit também, que daqui a pouco o Aleff tá entregando porque eu subindo. também é o bagulho do do alerg

**Daniel Gonçalves:** Uhum. Aí com isso, eh, com esse tanto de melhorias, a gente tem uma agenda amanhã que é a do com os embaixadores, que é normal que a gente tem 15 dias. Eh, você taparia fazer um uma demo maluco, para a comunidade ali, tipo, acho que e como você acho que foi o mais contribuidor dessas últimas semanas com essas otimizações do Harness, talvez eh trazer isso ali pros outros specs, outros pessoas ali, acho que pode ser legal para pra galera manjar mais o que que tá rolando, sabe?

**Manoel Jose De Freitas Neto:** Traco, sem problema.

**Daniel Gonçalves:** Boa. Então aí eu entendo que tipo o Alif ainda tá agarrado aí, né, com a questão do do X barra zelador, né, tipo essa interação, evoluções ali, tipo, o Mateus tá também evoluindo com com stage.

  
  

### **00:22:18**

  

**Daniel Gonçalves:** A Carol, é, eu vou pegar com ela depois, mas é hoje que faz o release ali do Design Creator.

**Manoel Jose De Freitas Neto:** Ela já fez já.

**Daniel Gonçalves:** E é, aí eu quero marcar com ela é uma agenda para falar do das métricas lá que ela vocês ainda vão instrumentar e tal, mas pra gente ter essa visibilidade. E eu acho que é isso aí aqui também. Aí pensando nos épicos, eh, eu coloquei dois priorizados aqui, mano, mas eu não sei se dado esses pontos que você tem mexido, se daria para trabalhar, né? né, do Hypercare, que era aquele ponto do eh,

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** tipo, a primeira história dele, na verdade, primeira tesque dele seria eh essa aqui que a gente até falou semana passada, né, que deu definiu obsessabilidade pro design no harness. E tem uma outra época que daí eh eu penso que talvez seja até mais prioritário, que é eh a gente definir aquele fluxo de contribuição e priorização do Harness,

**Manoel Jose De Freitas Neto:** Eh,

**Daniel Gonçalves:** que eventualmente acho que vai ser útil pro X também.

  
  

### **00:23:40**

  

**Manoel Jose De Freitas Neto:** pô, concordo, cara. Esse daí é um ponto que a gente precisa fazer, né? Esse daí é seria interessante a gente fazer mesmo.

**Daniel Gonçalves:** É, talvez antes do Hyper C, né?

**Manoel Jose De Freitas Neto:** É.

**Aleff Alves Porto:** Acho que sim. Concordo.

**Daniel Gonçalves:** É, então acho que seria esse cara aí para esses caras, né, na semana.

**Mateus Teixeira Castro:** Pessoal, só uma dúvida, tipo de alinhamento aqui. O hyper ele faria, ele vai funcionar depois do do stage ali, né, do comando stage que ele basicamente vai fazer,

**Aleff Alves Porto:** อ

**Mateus Teixeira Castro:** qual que vai ser a funcionalidade dele mesmo. Só para entender o que que ele

**Manoel Jose De Freitas Neto:** é que o stage ele vai servir como teste, né? O rapper care a ideia dele é que a gente observe produção e faça rollback caso dê algum problema de algum problema em produção. Então imagina que a gente subiu, testou uma uma feature, né? E aí a gente vai ficar lá observando o datadog.

  
  

### **00:24:52**

  

**Manoel Jose De Freitas Neto:** Se der algum problema, a gente passa para volta, desculpa, volta, faz uma, faz um rollback. Ou se tiver o quando a gente tiver o blue green, a gente não faz o não vai pro gre não vai pro blu fica só não vai pro green fica só

**Mateus Teixeira Castro:** Ah, entendi. Нет.

**Daniel Gonçalves:** É, mas o Hyperc a gente tem uma dependência também, né, com foundation. Eh, a gente tem talvez uns pré-requisitos com questão de observar, mas para ele funcionar de forma eficiente ali, vai precisar um pouco de foundation

**Manoel Jose De Freitas Neto:** Vai Угуm.

**Daniel Gonçalves:** ou da nossa nosso innerce, né? a gente tem, a gente pode falar disso na quinzenaal que a gente tem com eles, talvez aí eventualmente a gente consegue puxar algumas coisas aqui do nosso lado como factory também. Mas beleza, galera. Acho que em de meia hora aí.

**Manoel Jose De Freitas Neto:** Não, mas tá tranquilo.

**Aleff Alves Porto:** Milagre, né? A gente sempre passa.

**Daniel Gonçalves:** É porque acho que é bom também que agora a gente já tem um pouco mais de certeza do que fazer,

  
  

### **00:26:25**

  

**Manoel Jose De Freitas Neto:** Ah.

**Daniel Gonçalves:** né?

**Aleff Alves Porto:** Sim.

**Daniel Gonçalves:** Acho que algumas plays eram mais de tipo a gente fazendo um discover junto ali com a play, talvez. E agora a gente tá um pouco mais loteado já.

**Aleff Alves Porto:** Boa. Show de bola.

**Manoel Jose De Freitas Neto:** Oh. O Mateus que tá aqui vendo a gente fazendo play em meia hora não viu a gente fazendo play em três.

**Aleff Alves Porto:** Só ideiasm. Mirabolantes.

**Daniel Gonçalves:** Ement 3 horas seguidas, né? Tipo, às vezes ag de manhã, outra de tarde, outra no dia seguinte.

**Mateus Teixeira Castro:** Esse esse feriado eu peguei também para até mandar para vocês ali. Foi assim, eu tava meio perdidaço aqui nos projetos que é muita coisa ali. Ah, que top. Aí eu peguei, eu fiz um tipo uma IBIN aqui, eu peguei as paradas do Rando, quero entender como é que funciona ponto a ponto. E aí tem perguntas, tem depois tem que desenhar e aí eu mando pro Cláudio aí ele validava com amigo.

  
  

### **00:27:44**

  

**Mateus Teixeira Castro:** Aí sim eu consegui entender o fluxo agora. Lógico, sei, não sei tudo, mas pelo menos o desenho do fluxo de como funciona, pegar uma tarefa até ela chegar em staging agora. Eu pelo menos isso já tenho já no meu amcho que agora eu consigo até eh ajudar mais ali no na nas plan e agora até tá plening demorar mais, já que vocês gostam de planing longa, né? Consigo até ajudar também a deixar ela as plan mais longas também.

**Daniel Gonçalves:** Não, beleza. É contribuição sempre bem bem-vinda aí de ideias. Vê que você mandou algumas coisas também, né, Aleff? É na sexta à tarde. Ч.

**Aleff Alves Porto:** Então, eu tava vendo aquele vídeo ali. Eu vim mais ou menos ali e basicamente acho que os caras lá querem fazer fe

**Manoel Jose De Freitas Neto:** Че?

**Aleff Alves Porto:** fizeram algo que que a gente quer, né? Acho que eles criaram tipo uma plataforma lá que tem meio que o ciclo de vida do do do Harnes em si, né?

  
  

### **00:28:44**

  

**Aleff Alves Porto:** Desde o começo até o final. Ah, aí, mas é tipo assim, talvez a gente ter poder pegar como base algumas coisas ali, que eu acho que o objetivo deles é o mesmo.

**Daniel Gonçalves:** Tipo que eles fizeram uma factory, né?

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** É, tem tem coisas acontecendo de de factory mesmo, velho. Tip, tem todo toda segunda-feira eu tenho um um uma parada aqui de de tendências semanais, né? Então, tipo, ó, essa semana tem o GitHub, a gente me viram lá que tem o Watch and Fix, ele é legal para c\*\*\*\*\*\*, o Copilot Fusion que ele roteia modelos por tarefa. Então o próprio GitHub faz essa parada. Eh, o Copile, o Code Rapt lançou umas paradas aqui diferentes também. O o DVE, o vocês conhecem o o D, o Devin, ele tá fazendo as paradas massa também, ó. Да. Па. de custo por per mergeado.

  
  

### **00:30:01**

  

**Manoel Jose De Freitas Neto:** Isso aí, isso aqui seria legal, hein, a gente fazer colocar isso no zelador, inclusive, o que pode estar contando qualidade de forma generosa. E aí o Devin, isso aí por conta que o Devin também pegou, o Devin revu agora só conta um achado como resolvido, se foi corrigido no código. Ó, isso aqui, isso aqui é massa, viu? Ó, o a gente a gente hoje não não tem essa métrica não de saber se aquela aquele achado do do K foi realmente foi realmente corrigido, né?

**Aleff Alves Porto:** Então eu subi um um PR para tipo tentar achar isso, que é tipo se o acionável do do find foi aceito,

**Manoel Jose De Freitas Neto:** Pô,

**Aleff Alves Porto:** que é se o eh o chi comentou se teve PR naquele eh commit

**Manoel Jose De Freitas Neto:** aí é fácil.

**Aleff Alves Porto:** push naquele bloco depois do comentário, então ele tá contando como aceito e só teve Tive comentário não

**Manoel Jose De Freitas Neto:** Massa.

**Aleff Alves Porto:** conta. E sim, só resolver o trash também não.

  
  

### **00:31:07**

  

**Aleff Alves Porto:** Mas assim, pode ter espaço para melhoria, não é LLM que tá fazendo ali, é tipo determinístico mesmo.

**Manoel Jose De Freitas Neto:** Vou te mandar essa, eu vou te mandar essa treta aqui. Preciso dar uma lida.

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** Eu acho que vale a pena a gente a gente pegar.

**Aleff Alves Porto:** na boa, porque isso é importante mesmo. Tem um ponto também que eu ainda não tô querendo travar, mas se a gente começar a ter muita reclamação de muito, muito comentário, eh, deixar o Chic comentar só de request change, porque hoje ele tem ele ele comenta mesmo sem bloquear o PR, então talvez isso vai diminuir bastante os comentários.

**Manoel Jose De Freitas Neto:** É, eu acho que se pá, a gente pode criar um modo, um modo lá do que ele é um modo meio que shadow e não shadow, sabe? Tipo isso ele realmente ele não comenta,

**Aleff Alves Porto:** É,

**Manoel Jose De Freitas Neto:** não tem aquele mod o X não tem aquele modo que ele ele não comenta,

  
  

### **00:32:11**

  

**Aleff Alves Porto:** ele grava no banco.

**Manoel Jose De Freitas Neto:** mas ele ainda assim faz o review pra gente pegar umas pra gente ter

**Aleff Alves Porto:** Aí,

**Manoel Jose De Freitas Neto:** umas pegar umas ideias dessa aí.

**Aleff Alves Porto:** é, faz sentido também. Boa.

**Daniel Gonçalves:** Isso aí que você monta. É um digest que você pega de fontes assim C.

**Manoel Jose De Freitas Neto:** Uhum. Eu tenho um da gestías. Deixa eu mostrar para vocês aí. que eu faço no Grock Bot, mas não dá. Eu fazia isso pelo cloud, pelo pelo cloud. Per, deixa eu aqui, pô, pelo mo muito mais engraçado e muito mais legal. Yeah. Eh,

**Daniel Gonçalves:** New York Times. Fonte,

**Manoel Jose De Freitas Neto:** hã.

**Daniel Gonçalves:** a fonte do New York Time.

**Manoel Jose De Freitas Neto:** É, então,

**Mateus Teixeira Castro:** Ô,

**Manoel Jose De Freitas Neto:** tipo,

**Mateus Teixeira Castro:** já pode fazer mais.

  
  

### **00:33:12**

  

**Manoel Jose De Freitas Neto:** aqui, é, então aqui eu tenho o que que acontece aqui? Eu tenho os meus agentes, né? Aí aqui esse cara aqui, todos os meus agentes, eles geram um jornal por dia todos os dias, né? Segunda, a sexta. E esse cara aqui, ele vai lá buscar tudo e cria um e cria um jornal mesmo. Então, cinco cadernos, é o caderno do TDH, caderno da Dora, caderno do Pierre, caderno do Ninja e caderno do Fint. Aí, esse aqui é o meu caderninho do TDH. A minha, o que é que eu faço? O que que eu preciso fazer no dia? O que é que tá para fazer aqui? Que que por que eu preciso me preparar e assim por diante. Aí aqui, esse aqui é o caderno que mais vai interessar a gente, que é o caderno do Dora, da Dora.

  
  

### **00:34:03**

  

**Manoel Jose De Freitas Neto:** Ela todos os dias pela manhã, ela ela abre algumas ilhas aleras que eu tenho e o TDR e o hacker e o hacker news. E aí ela vê e me fala as notícias de que tem, sabe? Então é que ela monta e ela monta nesse formato de jornal mesmo, sabe? A gente a gente teve para ela os negócios de jornalismo e tudo mais. Aí beleza. Caderno do P é um caderno de reuniões de tarefas para eu fazer. Caderno do ninja, caderno do Fint, é outras paradas também. Aí tem esse Steve, que é o meu meu bote de meu bote produtor, que ele vai, né,

**Mateus Teixeira Castro:** Você

**Manoel Jose De Freitas Neto:** vai também algumas fontes aqui e fica procurando coisas interessantes, sabe? Aí ele me dá as fontes, me dá aqui tudo.

**Mateus Teixeira Castro:** tá rodando isso aí, eh, local ou ou

**Manoel Jose De Freitas Neto:** Não, esse aqui é o Grock bot.

  
  

### **00:35:16**

  

**Mateus Teixeira Castro:** é que eu tô com o projeto aqui no meu PC aqui. Eu tô até configurando aqui. tem um Mac Mini. E aí eu tô configurando aqui um um uns modelinho dele de IA aqui. E aí eu tava tipo da questão de estudo e aí eu tava querendo fazer mais ou menos a mesma mesmo rolê, só que o meu Mac Mini ele é um pouco mais fraco, ele é um um M2 de 8, ou seja, não dá para rodar aqueles modelos absurdos que a galera tá rodando. Aí eu acho que para isso talvez ele conseguiria rodar até para me mandar também para não ficar acopladar o projeto aqui da perceu aqui daquele

**Manoel Jose De Freitas Neto:** É, mas mas tu parar para ver isso daqui é um Isso daqui você pode pegar o Hermes e botar uma uma payatinha nele,

**Aleff Alves Porto:** Yeah.

**Manoel Jose De Freitas Neto:** sei lá, um big max da vida, que é bem barato. E aí ele vai fazer isso com você.

**Mateus Teixeira Castro:** Da hora.

  
  

### **00:36:10**

  

**Manoel Jose De Freitas Neto:** Eu tenho, eu tenho essas, eu tenho essas paradas. Eu, eu tinha, eu vou, eu fui migrando cada, eu fui migrando esse, esse fluxozinho, né? Eu fazia no chat de PT, depois eu fazia no prof Cláudio. Aí eu fui, eu tenho no Hermes rodando aqui na minha máquina e eu botei no Brock Bot.

**Daniel Gonçalves:** É muito bom. Eu tenho uma skill que eu pego para ter um podcast de um assunto que eu quero ver. Aí às vezes eu escuto ele enquanto eu tô, sei lá, treinando, fazer alguma coisa. Eh, mas outros eu só jogo a skill e ela já tem um preparo ali do tipo, ah, dado esse assunto, o que que a gente conseguiria aplicar isso dentro da factory, dado do nosso nossa estratégia, sabe? Aí tem um detalhe ali para o que que é um assunto que é perene, tipo isso aqui é durador ou que que é só um finding de um estudo só daquele mês, por exemplo, só

**Manoel Jose De Freitas Neto:** Legal.

  
  

### **00:37:28**

  

**Daniel Gonçalves:** beleza.

**Aleff Alves Porto:** Eu

**Daniel Gonçalves:** Acho que é isso, pessoal. É, vocês tm algum aviso pra semana? Semana mais curta, fim de aula. É isso.

**Manoel Jose De Freitas Neto:** Semana que vem impressa, né?

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** É tristeza.

**Mateus Teixeira Castro:** Vai.

**Aleff Alves Porto:** não, eu vou no dezembro.

**Manoel Jose De Freitas Neto:** É,

**Daniel Gonçalves:** Aí

**Manoel Jose De Freitas Neto:** eu infelizmente estarei indo aí. Eu e Dani estare estaremos indo aí nos dois.

**Daniel Gonçalves:** é Mateus vai ver nesse aí também.

**Mateus Teixeira Castro:** É, eu não sei se de o de dezembro ainda tá meio que aberto ainda, porque eu não sei se a minha vai nascer,

**Manoel Jose De Freitas Neto:** Ah, meu amigo, você não vai não.

**Mateus Teixeira Castro:** se não vai. Então, nós estamos,

**Manoel Jose De Freitas Neto:** Você não,

**Mateus Teixeira Castro:** a gente foi,

**Manoel Jose De Freitas Neto:** você não vai não,

**Mateus Teixeira Castro:** a gente foi no médico,

**Manoel Jose De Freitas Neto:** minha amig.

**Mateus Teixeira Castro:** a gente foi na obstetra sexta.

  
  

### **00:38:15**

  

**Mateus Teixeira Castro:** Aí, tipo assim, ela pegou e falou assim: "Ó, eh, a chance de dar cego agora final de dezembro tá tá grande já, porque ela tá já tá encaixada, já tá no jeito, já tá tipo bem formada, tal".

**Daniel Gonçalves:** Mas esses vão ficar em São Paulo, né? Tipo região de São Paulo. Oh.

**Manoel Jose De Freitas Neto:** Mas vocês vão ficar até dezembro,

**Mateus Teixeira Castro:** É,

**Manoel Jose De Freitas Neto:** até o final de dezembro mesmo.

**Mateus Teixeira Castro:** não. Então a gente não tá vendo ainda se a gente vai ficar até agora, porque assim, se ela porque a gente tá indo para São Paulo semana que vem com tudo pronto, porque a gente vai ficar tipo semana que vem inteira e volta no outro sábado, vai sábado agora e volta só no outro. Então isso já vai est com 35 semanas, acho 36. Então, ou seja, já tem um risco. Se ela nascer em São Paulo,

**Aleff Alves Porto:** เ

**Mateus Teixeira Castro:** aí a gente vai se estender até dezembro, porque aí não compensa a gente pegar, tipo, pegar viagem com o neném com 15 dias de vida.

  
  

### **00:39:04**

  

**Manoel Jose De Freitas Neto:** Так.

**Mateus Teixeira Castro:** Não compensa. A gente vai ficar por conta, a mãe dela já mora em São Paulo, então a gente já vai tá indo, a gente tá já tá indo meio que preparado, né, com as paradas tudo do carro, mala, neném, pandeirinha, tudo já segurado já para aí. Vamos ver no tristeza.

**Aleff Alves Porto:** Ou vai nascer paulista? Já pensou?

**Manoel Jose De Freitas Neto:** Ô, vai não, pô. Não, não, em dezembro vai não, velho. Porque, pô, vai. Você tem que tá do lado foi mulher,

**Mateus Teixeira Castro:** Não é o de é,

**Manoel Jose De Freitas Neto:** velho.

**Mateus Teixeira Castro:** então de dezembro a gente tá olhando ainda se vai como é que vai tá as coisas, porque como falei ela tá na casa da mãe dela, então assim pode ser que toda acredita liga, ó, menino tá nascendo aqui. Aí ó, sai correndo de lá, mas ela vai tá,

**Manoel Jose De Freitas Neto:** Então aí

  
  

### **00:39:51**

  

**Mateus Teixeira Castro:** a gente vai estar lá junto, senão vai ficar aqui. Aí, tanto que quando saiu a como que fala a do ano que vem, né,

**Manoel Jose De Freitas Neto:** bom dia.

**Mateus Teixeira Castro:** tipo os os dias do ano que vem,

**Manoel Jose De Freitas Neto:** que vem

**Mateus Teixeira Castro:** a gente até olhou, tipo assim, pô, se ela nascer em novembro, aí tipo em fevereiro dá para ir com ela, dá para ela ir, senão a de fevereiro eu não vou não vou conseguir porque ela vai est muito, muito novinha e tal, aí eu não devia de fevereiro, mas se ela nascer em novembro já dá para ele, porque ela fui na casa da mãe dela também, fica de boa. Até bom paraa família também conhecer a neném também, mas vamos ver como é que vai ser aí. Tô, tô meio ansioso, cara. Tô meio aquele frio,

**Manoel Jose De Freitas Neto:** Ка.

**Mateus Teixeira Castro:** aquele frio na barriga. Como é que vai ser?

**Daniel Gonçalves:** Não, mas vai dar bom.

**Mateus Teixeira Castro:** Vai dar. Já deu. Já tá tudo certinho já, graças a Deus. Essa semana eu devo começar a mexer no quartinho dela aqui chegar a tinta essas paradas já chegou tudo, né? A gente comprou te cômodo já chegou, só que a gente não montou nada porque a gente não pintou o quarto ainda. Então pintar o quarto essa semana e aí assim montar as coisas.

**Manoel Jose De Freitas Neto:** É, mas confi Vai dar tudo certo.

**Mateus Teixeira Castro:** Amém.

**Daniel Gonçalves:** Beleza,

**Manoel Jose De Freitas Neto:** Mas é isso.

**Daniel Gonçalves:** então pessoal,

**Manoel Jose De Freitas Neto:** Embora então.

**Daniel Gonçalves:** embora.

**Aleff Alves Porto:** Valeu,

**Daniel Gonçalves:** S.

**Manoel Jose De Freitas Neto:** Valeu. falou, gente.

  
  

### **A transcrição foi encerrada após 00:41:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
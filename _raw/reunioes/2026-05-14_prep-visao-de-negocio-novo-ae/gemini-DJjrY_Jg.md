# ð Observações  

 mai. 14, 2026

## Prep: Visão de negocio Novo AE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [Prep: Visão de negocio Novo AE](https://calendar.google.com/calendar/event?eid=MGIxc3F0ODA4NHJqaGg0Mjcya2ZlMnEwY3IgbHVjY2FzLnNwZXJhbnppbmlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?usp=drive_web&tab=t.fpftw28h29oo) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1xLPTmh2OHtvMWi8m62mP3CtfVXGM4TaQ68SJS3foFEw/edit?usp=meet_tnfm_email) 

  
  

### Resumo

Reunião definiu visão estratégica para arquitetura Autoequity através de ajustes na orquestração e foco em escalabilidade.  
  
**Arquitetura e Jornada Cliente**  
A equipe discutiu a transição da orquestração determinística para lógica probabilística visando maior flexibilidade na jornada não linear. Decisão tomada: estruturar pontos estratégicos em slides para alinhamento executivo sobre o futuro da arquitetura.  
  
**Otimização e Políticas**  
Debateu-se a fragmentação das políticas de crédito para evitar o modelo limitante de verificação única. Agentes de Inteligência Artificial foram identificados como solução para gerenciar cenários complexos mantendo a consistência multicanal.  
  
**Estratégia de Rollout**  
Ficou definido o teste de novos perfis com baixo volume no segundo trimestre para garantir estabilidade. O terceiro trimestre será reservado para expansão massiva baseada em performance e conversão.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Luccas Speranzini\] Comparar Roadmap: Verificar o alinhamento do roadmap até o final do ano com a visão futura discutida.
  - \[Luccas Speranzini\] Preparar Slides: Organizar o conteúdo da discussão em 3 slides para a reunião com Sérgio.
  - \[Luccas Speranzini\] Solicitar Ajuda: Avisar Tatiana Nogueira caso precise de ajuda para desenvolver os slides.

  
  

### Detalhes

  - **Contexto e objetivos da reunião**: Lucaas Speranzini introduziu o objetivo do encontro, que é alinhar a visão de futuro sobre a ótica de negócio e solução de arquitetura para a área de Autoequity, abordando um horizonte de longo prazo além do cronograma de fim de ano ([00:00:00](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.ws7s9kw4rpuh)). Tatiana Nogueira pontuou a distinção entre desejos e previsões de mercado, e o grupo concordou em focar em desafios claros antes de validar o alinhamento com o roadmap atual ([00:01:21](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.xcs7kkibxms1)).
  - **Desafios arquiteturais e comportamentais do cliente**: Luccas Speranzini apresentou três pilares fundamentais para o futuro da arquitetura: a não linearidade da jornada do cliente, que frequentemente apresenta comportamentos em espiral; a multicanalidade, exigindo consistência entre interfaces como WhatsApp e web; e a complexidade na completude de informações para decisões de crédito ([00:02:18](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.9iylfw5i1hvm)). A equipe discutiu que o modelo atual, que demanda cerca de 50 informações para avançar na jornada, deveria evoluir para um espectro mais contínuo e menos determinístico ([00:03:39](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.5x2cwfsmtu3r)).
  - **Capacidade da arquitetura atual**: Aurelio Saraiva afirmou que a base da arquitetura, chamada de E M C E, já está preparada para suportar refluxos e mudanças na garantia, mas ressaltou que o orquestrador não opera de forma totalmente automática. Foram identificadas dependências estruturais fixas, como a necessidade de CPF, placa de veículo e cadastro, que devem ser obrigatoriamente respeitadas para o progresso do negócio ([00:05:58](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.q5px92jiywcs)).
  - **Lógica de orquestração: Determinística versus Probabilística**: A equipe debateu a transição de um modelo de orquestração determinístico para um probabilístico. Luccas Speranzini argumentou que codificar regras para milhares de combinações de cenários de forma sequencial é ineficiente e de difícil manutenção, sugerindo a adoção de uma lógica estatística ([00:07:50](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.vgcpb3sngrck)). Aurelio Saraiva explicou que, embora o orquestrador atual seja determinístico, ele permite gerenciar tarefas de modo que agentes de Inteligência Artificial possam decidir a melhor sequência de execução para o usuário, mantendo os parâmetros de segurança do fluxo de negócio ([00:08:56](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.sgca123uweay)).
  - **Estudo de caso: Mudança de garantia e refluxo**: O grupo analisou o cenário prático de um cliente que deseja alterar sua garantia após o início da jornada ([00:11:47](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.sal3od91hq3t)). Aurelio Saraiva esclareceu que, atualmente, o sistema requer a reexecução de etapas como a análise de crédito, mas pontuou que o processo poderia ser otimizado para reaproveitar dados já coletados, como a biometria, desde que não ocorram alterações drásticas na proposta ([00:12:52](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.b793cljgg12r)).
  - **Fragmentação de políticas de crédito**: Discutiu-se que o modelo atual de políticas, classificado como "Big Bang" por verificar todas as informações simultaneamente, é um fator limitante. Aurelio Saraiva e Luccas Speranzini concordaram que fragmentar essas políticas ao longo da esteira permitiria maior flexibilidade, notando que a autonomia dessas mudanças também depende de diretrizes do time de risco ([00:13:58](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.c54l8uc85r31)).
  - **Gestão de múltiplos cenários**: A equipe analisou o desafio de gerenciar centenas de milhares de cenários possíveis de jornada ([00:15:21](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.baawmohik9ad)). Aurelio Saraiva admitiu que o processo atual de mapeamento de fluxos é ineficiente e requer esforço manual para codificação ([00:17:22](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.1b794rjbdysb)). Tatiana Nogueira sugeriu a implementação de um sistema de monitoramento que auxilie a identificar novos cenários, permitindo que eles sejam incorporados gradualmente às regras do orquestrador ([00:18:21](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.w68fbgekrray)).
  - **Flexibilidade da arquitetura com agentes**: Luccas Speranzini reconheceu que a arquitetura atual é bem estruturada e centraliza as dependências de regras ([00:20:11](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.vq4x6qm7isea)). Aurelio Saraiva explicou que a estrutura permite experimentação, onde agentes de Inteligência Artificial poderiam, futuramente, substituir ou complementar o componente orquestrador, preservando a fonte da verdade sobre o estado da operação ([00:22:08](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.6qn00k4neijs)).
  - **Integração de multicanalidade**: Foi confirmado que o sistema permite a manutenção do estado da proposta independentemente do canal utilizado pelo cliente, seja web ou WhatsApp ([00:25:11](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.90c551ipws5a)). Aurelio Saraiva reforçou que, embora a infraestrutura base esteja conectada, será necessário construir agentes específicos para cada canal, garantindo que as interações persistam as informações corretamente na plataforma ([00:26:16](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.cmvb1znjlblq)) ([00:27:58](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.r5pzh1yy1r5a)).
  - **Critérios de completude para geração de contratos**: Tatiana Nogueira e Aurelio Saraiva debateram a validação da completude de informações, sugerindo que a arquitetura deveria focar em "artefatos" ou estados (como renda validada) em vez de apenas concluir etapas macro. Eles concordaram que essa mudança de mentalidade permitiria uma verificação mais granular e flexível antes da emissão de contratos ([00:28:52](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.d0acrl6ix5lv)).
  - **Preparação de material para reunião com Sérgio**: Lucaas Speranzini decidiu organizar os pontos discutidos em três slides para apresentar ao Sérgio, com o objetivo de alinhar a visão de futuro sem negligenciar o roadmap de curto prazo. O grupo reconheceu a ausência de definições técnicas detalhadas sobre o "como", mas concordou que este é o fórum adequado para essa articulação estratégica ([00:30:31](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.3pziifr2hfvt)).
  - **Riscos de mudança de rota e foco estratégico**: Aurelio Saraiva expressou preocupação sobre o risco de mudar o foco estratégico neste momento, o que poderia comprometer o avanço da nova arquitetura e da Inteligência Artificial até o final do ano ([00:32:42](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.cv3iyruaol0)). Luccas Speranzini enfatizou que o objetivo não é alterar o cronograma de final de ano, mas conduzir uma discussão paralela essencial para evitar problemas futuros e garantir a viabilidade sistêmica ([00:34:29](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.h6ktn13vfcok)).
  - **Estratégia de rollouts para o segundo e terceiro trimestres**: Tatiana Nogueira alinhou a estratégia para o segundo trimestre, focada em testar novos perfis com percentuais baixos, reservando o terceiro trimestre para rollouts massivos ([00:37:58](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.wjdjkhrc8mo7)). Aurelio Saraiva reforçou que a prioridade no segundo trimestre é aumentar a quantidade de casos de uso atendidos na nova esteira para garantir estabilidade, baseando a expansão em performance e conversão ([00:38:57](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.8bcr24n1m2oq)). A pendência da Cédula de Crédito Bancário mãe foi identificada como um esforço necessário em ambas as arquiteturas, exigindo coordenação entre os times de contrato e de modernização ([00:41:31](https://docs.google.com/document/d/1lqolPZti3BJMkXPhfynn6di-XxGXFP9dJKUDJjrY_Jg/edit?ouid=108913238464406425154#heading=h.3iw2duqxeidf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=FB8ia0n-LHfP2Bda1s4xDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## Prep: Visão de negocio Novo AE - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Eh, não, só você reclamando. Geminis.  
**Luccas Speranzini:** A gente, eu vou dar contexto aqui para você que eu já dei contexto para Tati e aí vamos dar aí, tá? Na última MFL de Auto a gente fez uma conversa que basicamente levei um pouco do compilado de tudo que a gente tá fazendo enquanto produto de tecnologia que impacta Autoequity. Então tinha a arquitetura, tinha o os agentes lá de seos, tinha o principalmente sobre a ótica de originação, tem o novo arranjo de CCBs que a gente tá construindo, enfim, tem seis coisas lá que a gente tá tocando. Eh, e aí em algum momento caiu numa discussão de se a gente tinha claro qual que era a visão do do futuro sobre a ótica de negócio. O Sérgio foi bem enfático nisso sobre a a ótica de negócio, de como a gente achava que esse produto ia se comportar no futuro e e como é que a gente tava reagindo isso enquanto solução de arquitetura. aquela pergunta famosa, armadilha do Sérgio, que é impossível de responder porque mas enfim, a gente tem tentar criar um um frame aqui para para tá bem alinhado sobre como a gente pensa. E aí ficou  
   
 

### 00:01:21

   
**Tatiana Nogueira:** E uma coisa,  
**Luccas Speranzini:** um  
**Tatiana Nogueira:** uma coisa é o que eu quero e outra coisa é o que eu acho que vai acontecer, porque é diferente, né?  
**Luccas Speranzini:** É,  
**Tatiana Nogueira:** Acho que o que a gente tá desenhando nem não necessariamente vai acontecer.  
**Luccas Speranzini:** mas eu acho que isso,  
**Tatiana Nogueira:** a gente vai ter que acompanhar.  
**Luccas Speranzini:** mas aí eu acho que vamos esquecer um pouco aqui, Tati, a o roadmap até o final do ano. Acho que a gente tá falando no horizonte mais longo. Acho que é é dar clareza que a gente sabe dos nossos desafios e como  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** a gente acha que essa arquitetura deveria reagir. Depois de ter essa clareza aqui entre nós três, eu voltaria pro nosso roadmap até o final do ano e ver o que que tá matching e o que que não tá matching, sabe? Mas vamos tentar tá bem claro aqui sobre o que a gente pensa aí. Ô, ô, Aurélio, o que que o que que eu acho, Lucas? Eh, deixar essa conversa muito aberta é muito ruim. a gente só vai ter uma discussão filosófica que não vai ajudar muito.  
   
 

### 00:02:18

   
**Luccas Speranzini:** Então, tô tentando aterrizar ela em três aspectos eh específicos do cliente pra gente pensar aqui sobre como a gente acha que a nossa arquitetura deveria reagir, quais são esses e acho que são três aspectos eh super importantes que a gente quer resolver pro futuro. Quais são esses três aspectos? a gente já meio que falou sobre eles, tá? Mas mas vamos lá. Um, o cliente muda de opinião ao longo da jornada e cria essas idas e voltas eh não sequenciais, né? Então, a jornada de um cliente sob a ótica comportamental, ela não é sequencial, normalmente ela é um espiral. Então, exemplo prático, é muito comum eu receber uma oferta, mandar os documentos, fechar uma pasta e depois disso eu pego e falo: "p\*\*\*, mas na verdade esquece, quero quero mudar a minha proposta, quero menos dinheiro, quero uma colocar uma outra garantia, quero mudar". E isso gera um refluxo por causa do cliente, por causa da decisão do cliente. Então, primeira primeira pergunta aqui é como como a nossa arquitetura quer vai reagir a isso, tá? Vou falar as três aqui, depois a gente reage a cada uma delas.  
   
 

### 00:03:39

   
**Luccas Speranzini:** A segunda, que também a gente já falou bastante que é a multicanalidade. É super comum o cliente falar: "p\*\*\*, comecei aqui pela tela, agora eu vou querer ter uma dúvida mais específica. for pro WhatsApp, tenho, consigo voltar aqui para tela, consigo voltar paraa tela e a nossa jornada tá sendo reagindo de forma atualizada, independente do canal que ele tá se servindo. e três, eh, que aí eu acho que também é aí é o é o ponto talvez mais complexo. Eh, e esse também a gente veio veio discutindo nos nas discussões mais recentes,  
**Aurelio Saraiva:** Угу.  
**Luccas Speranzini:** que é sobre a completude das informações para poder rodar uma decisão. Aí volta naquela nossa conversa, Aurélio, que a gente teve lá na salinha no Inperson, que é na prática a gente tem três grandes milestones, é oferta, gerar um, gerar uma oferta, gerar um contrato e gerar um desembolso, né?  
**Aurelio Saraiva:** Sì.  
**Luccas Speranzini:** E e hoje a nossas e aí eu acho que é muito mais sobre construção das políticas no crio do que qualquer outra coisa, mas hoje as nossas nossas políticas elas são muito mais eh engessadas do que a gente gostaria. Então, a gente precisa de 50 informações para gerar uma oferta.  
   
 

### 00:04:54

   
**Luccas Speranzini:** a gente precisa de 50 informações para gerar um contrato. E na verdade a gente acha que isso poderia ser um espectro mais contínuo e menos determinístico, a ponto de eu precisar de uma, duas informações e já conseguir gerar oferta pro cliente, por mais que essa oferta ela possa mudar ao longo do tempo. E a gente não tá no desenho das políticas, não no desenho da arquitetura, no desenho das políticas. a gente não tá preparado para isso sobre a minha sobre a minha perspectiva.  
**Aurelio Saraiva:** Uh.  
**Luccas Speranzini:** E então são esses três pontos que eu queria tentar aterrizar, tá? para tentar ter uma conversa mais direcionada e e mostrar como a gente tá reagindo a cada um deles ou como a gente pensa arquitetura para cada um deles, qual é a solução para cada um deles.  
**Aurelio Saraiva:** Tá? Eh, bom, vou reagir aqui. Ah, a solução que a gente tem hoje, tá? Eh, esse talvez é um ponto que a gente eh a gente talvez não está conseguindo ou tá claro sexo, mas a gente tá querendo questionar o tempo inteiro, tá? Assim, eh, todos os cenários que você citou aí, todos esses supostam nova arquitetura, tá?  
   
 

### 00:05:58

   
**Aurelio Saraiva:** a gente pode,  
**Luccas Speranzini:** a base dela,  
**Aurelio Saraiva:** a,  
**Luccas Speranzini:** né?  
**Aurelio Saraiva:** a base dela tá ali, tá, tá preparada, tá de uma forma que eu posso, eu posso ter refluxos, eu posso mudar a garantia, eu posso mudar eh trocar a proposta, né? E tudo isso tá sendo orquestrado pelo orquestrador. É automático? Não, não é automático. Não posso simplesmente do nada ali assim,  
**Luccas Speranzini:** Perfeito.  
**Aurelio Saraiva:** o cliente é aleatório, ó, quero mudar a garantia se eu não configurei esse tipo de us case no orquestrador, tá? Então, eh, a gente precisa configurar, eh, tem engamento em termos da da ponto não tem engciamento, tá? Então, a gente consegue não tem acoplamento, na verdade, né? A gente consegue fazer essa essas mudanças. Claro,  
**Luccas Speranzini:** É,  
**Aurelio Saraiva:** existe existe acoplamentos estruturais que a gente não consegue sair, tá? Por exemplo, eh, cara, eu preciso, eu preciso de um CPF da pessoa.  
**Luccas Speranzini:** sim.  
   
 

### 00:06:50

   
**Aurelio Saraiva:** Eu não consigo avançar no negócio se não tiver uma, uma pessoa cadastrada. Eu não consigo avançar se não tiver a placa do carro cadastrada,  
**Luccas Speranzini:** Sì.  
**Aurelio Saraiva:** né? Eu não consigo, por exemplo, fazer o desembolso. Eu não passei para o processo ali de Então, eu tenho eh dependências estruturais, né? Eh, que elas precisam ser respeitadas, né? Agora, e essa flexibilidade assim, ah, troca garantia, troca proposta, agora pede documento, agora não pede documento. Isso de certa forma a a a arquitetura que que a que a gente desenhou, que é o que tá rodando aqui, a emoecer, ela tá flexível. o suficiente para isso aí,  
**Luccas Speranzini:** É, deixa eu só acho que perfeito,  
**Aurelio Saraiva:** tá?  
**Luccas Speranzini:** porque aqui a gente concorda, acho que eu tô 100% concordando que a base tá preparada. Aí depois você tem um um nível acima da base, que é como a gente vai criar essa série,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** essa série de use cases de uma forma mais eh eficiente dentro das regras do orquestrador.  
   
 

### 00:07:50

   
**Luccas Speranzini:** Desse exemplo para TAT da outra vez que a gente falou, você pode pegar e p\*\*\* e rodando e cada vez que você encontra um use case novo, você vai lá e escreve no código do orquestrador que quando acontecer isso, você vai ter que seguir essas regras. Esse é um um jeito para mim ineficiente de de lidar com isso, porque se a gente quer ir cada vez mais para um caminho de hiperpersonalização de  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** jornada, você cada vez mais tem combinações de variáveis diferentes que te geram milhares de jornadas possíveis. Então, para conseguir chegar nessas milhares de jornadas possíveis, cara, a gente vai demorar um cacete de anos aqui para conseguir escrever cada uma das se é é uma sequência de IFS aqui interminável, é ruim de gestão, é ruim de manutenção, é ruim de tudo, né? Então tem tem talvez uma conversa que para mim é mais complexa do como escrever a partir de agora, que a gente já tem a base as regras no orquestrador, as regras de fluxo no orquestrador, que é uma uma lógica menos determinística, tipo a sequência vai ser essa se acontecer tal coisa. E é uma lógica mais estatística, né?  
   
 

### 00:08:56

   
**Luccas Speranzini:** Então eu vou juntar as diferentes os diferentes parâmetros e vou sair com uma resposta, um output da combinação desses parâmetros,  
**Aurelio Saraiva:** Uhum.  
**Luccas Speranzini:** entendeu? Se sai de um lugar mais determin determinístico para um lugar mais probabilístico,  
**Aurelio Saraiva:** Sim. Tá legal. Eh,  
**Luccas Speranzini:** né?  
**Aurelio Saraiva:** bom, nesse ponto específico aí, né, por exemplo, um uma orquestração não determinística, tá? Que isso a gente não tá preparado, tá? O orquestrador ele é eh eh eu não diria que ele é estático, ele é dinâmico dentro da da das combinações. Por quê? Porque existe restrições de negócio hoje, né, de fluxo, regras que são determinadas por risco, outras coisas assim. Então, eh, tá meio amarrado, tá? Eh, existe, existe certos grupos eh assim, o orquestrador ele orquestra tarefas, tá? Então, poderia brincar de orquestrar essas tarefas regularmente, tá? O que que daria para ser hoje eh não determinístico, tá? Eh, o orquestrador ele libera uma série de tarefas de algum momento, que é um monte de tarefas pro usuário, tá?  
   
 

### 00:10:04

   
**Aurelio Saraiva:** Olha só, o usuário precisa fazer biometria, documentoscopia, coletar dados bancários e endereço e renda. Ou seja,  
**Luccas Speranzini:** Perfecto.  
**Aurelio Saraiva:** tá aqui cinco tarefas ao mesmo tempo, tá? Eu posso colocar um processo de orquestração usando o agente, tá? tá um dizer paraa gente, mas poderia ser qualquer coisa, tá? Eh, que vai, com base nessa cinco tarefa, ele vai decidir em em perfil do cliente qual que é a forma que ele vai coletar isso aí, se ele vai coletar dados de bancado primeiro, se ele vai coletar biometria,  
**Luccas Speranzini:** Yes.  
**Aurelio Saraiva:** copia, ele pode fazer a bagunça que ele quiser ali, né, em cima. Por quê? Uma vez que eu concluo essas cinco etapas, quem determina o fluxo do negócio é o orquestrador. O orquestrador é determinístico. Ou seja, quando essas cinco etapas foram concluídas, né, ele vai dar sequência na na nas etapas. Ou seja, eu tenho um guarda reios, né, que o eh que o fluxo o fluxo não determinista, né, eh por mais bagunçado que ele seja, ele não vai quebrar mais negócio,  
   
 

### 00:11:01

   
**Luccas Speranzini:** É isso. Fala,  
**Aurelio Saraiva:** tá?  
**Luccas Speranzini:** Tati.  
**Aurelio Saraiva:** Então a gente tem essa essas diferenças aí, tá?  
**Tatiana Nogueira:** Será que aqui, Lucas, não entra aquele tema que a gente deixa morrer do motor de convencimento?  
**Luccas Speranzini:** É parte sim, parte não, só para estressar um pouco, mas sim, sim. Acho que é bem por aí a inteligência que a gente vai precisar construir, ela tá aí, né?  
**Aurelio Saraiva:** Sì.  
**Luccas Speranzini:** Mas como acoplar isso dentro da arquitetura é uma dúvida que eu tenho também, mas só para estressar um pouco mais aqui, vamos pegar um eu gosto de pegar caso prático para tentar estressar, tá? Vamos fazer aquele caso prático lá que eu fiz com você, Tati, que é imagina o cenário, Aurélio e aí é um corner case, tá? Então esquece que e e provavelmente a gente vai discutir muito corner case aqui  
**Aurelio Saraiva:** Mhm.  
**Luccas Speranzini:** e a gente pode até discutir depois o quanto que a gente quer estar preparado para todos os corner cases possíveis, né? Mas enfim, eh, imagina o seguinte cenário. Eu tenho um usuário que entrou com uma garantia a ele foi aprovado,  
   
 

### 00:11:47

   
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** recebeu uma oferta, ele seguiu paraa documentação, fez biometria, fechou pasta. Depois de tudo isso, ele vai lá e fala: "p\*\*\*, quer saber?" "Não quero. Quero mudar minha garantia. Eu não quero usar aquela garantia". Quero usar a garantia B. Vamos parar aqui. Como é que o orquestrador vai entender isso? Como é que ele tá preparado para entender o que fazer depois dessa desse evento que mudou completamente as etapas posteriores? Ele tem que voltar necessariamente,  
**Aurelio Saraiva:** Tá.  
**Luccas Speranzini:** porque se mudou a garantia, ele vai ter que rodar política de novo, ele vai ter que rodar oferta de novo,  
**Aurelio Saraiva:** Eh,  
**Luccas Speranzini:** ele vai ter que ver que que informações adicionais ele vai precisar de novo para fechar a pasta para poder emitir um contrato. Então, como que o orquestroador ele entende isso hoje? Eu sei que hoje ele não entende, né?  
**Aurelio Saraiva:** hoje el não entende, tá?  
**Luccas Speranzini:** Mas como é que a gente acha que ele tem que entender?  
**Aurelio Saraiva:** Hoje ele não entende, tá?  
   
 

### 00:12:52

   
**Aurelio Saraiva:** Hoje, por exemplo, se a gente troca, se a gente troca garantia, né, a gente notifica isso ao orquestrador, né, e a gente tem etapas que a gente fga, digamos assim, que olha, se houver uma mudança drástica, né, uma mudança bruta, né, de de tipo de garantia, né, a etapa de análise de crédito, talvez eu tenha que rodar, proposta do cliente, eu tenha que executar novamente, né, e possivelmente a a QY si do do cliente, né, do contrato, eu tenho que executar novamente, tá? Mas a gente poderia esquipar automaticamente biometria, porque biometria é diferente, documentoscopia também é diferente, comprovante de renda às vezes é diferente. A não ser que eu tenha uma mudança de valor muito grande em termos da proposta, talvez eu tenha que pedir pro cliente um comprovante adicional de de renda, né? Dados bancários seria igual,  
**Tatiana Nogueira:** E se você precisar, né, de comprovação de renda  
**Aurelio Saraiva:** tá? Eh,  
**Tatiana Nogueira:** Não.  
**Aurelio Saraiva:** o contrato é cancelado automaticamente, eh, e gerado novo contrato, né? Ou seja, teoricamente a gente tá falando muito mais das políticas aqui, tá?  
   
 

### 00:13:58

   
**Aurelio Saraiva:** E a gente poderia fragmentar mais as políticas para não rodar muita coisa que é igual. O ponto é que as nossas políticas,  
**Luccas Speranzini:** Perfeito.  
**Aurelio Saraiva:** né, de até uma discussão que eu tava tendo esses dias, a gente tem política big bang,  
**Luccas Speranzini:** Isso.  
**Aurelio Saraiva:** sabe?  
**Luccas Speranzini:** Esse é o ponto.  
**Aurelio Saraiva:** Sabe,  
**Luccas Speranzini:** Isso.  
**Aurelio Saraiva:** a gente tem uma política lá que verifica tudo,  
**Luccas Speranzini:** Absolutamente tudo.  
**Aurelio Saraiva:** 1 milhão de coisas,  
**Luccas Speranzini:** É.  
**Aurelio Saraiva:** sabe? E eu, em vez de eu fragmentar ela ao longo da esteira para eu reaproveitar o processo,  
**Luccas Speranzini:** É.  
**Aurelio Saraiva:** não, eu executo tudo novamente, tá? Então, eh, hoje eh a alimentação também tá na nas políticas. Então, se o tipo de motores criar 20 políticas, a gente colocar ao longo da jornada ali, a gente coloca um orquestrador. Se ele colocar uma só, eu tenho. Então assim, algum algumas flexibilidades que a gente vai ter, né, em termos da orquestação, ela vem da do time de risco, tá?  
   
 

### 00:14:44

   
**Aurelio Saraiva:** Então,  
**Luccas Speranzini:** Sim.  
**Aurelio Saraiva:** o time de risco para determinar o quanto flexível a gente vai crescer.  
**Tatiana Nogueira:** Não. M.  
**Aurelio Saraiva:** Aí esse entra naquele ponto também da da proposta que a gente comentou no Imperson, lembra que olha,  
**Luccas Speranzini:** Uhum. Uhum. Uma  
**Aurelio Saraiva:** hoje o time de risco recebe 10 campos lá para gerar proposta. Ah, mas por que que eu não posso gerar uma proposta com três valores?  
**Luccas Speranzini:** coisa.  
**Aurelio Saraiva:** Porque o time, o time de risco não deixa, o time de modelagem não deixa. Não é a limitação da arquitetura. A arquitetura ela precisa da qual que é o PMT, qual que é o valor aprovado, qual que é a taxa de juro e o E7. Como ele chegou nesse valor?  
**Luccas Speranzini:** Ja.  
**Aurelio Saraiva:** Para mim não interessa. Ele foi com dois campos, 10 campos.  
**Luccas Speranzini:** Não é uma discussão de arquitetura, né? Isso que você tá me falando assim, né? Essa discussão que eu tô propondo aqui é uma discussão de produto,  
   
 

### 00:15:21

   
**Aurelio Saraiva:** É.  
**Luccas Speranzini:** né? E aí dentro de produto entra política, entra decisão de jornada pro cliente, a experiência que ele vai ter, o quanto que a gente quer dar de flexibilidade para ele ou não. A gente pode decidir também qual que é esse espectro, mas enquanto a arquitetura tá falando,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** não, já tô preparado. Mas mas eu só deixa eu estressar rapidinho na na desculpa, Tati, só para estressar no pegando esse exemplo aqui que eu peguei, né, de p\*\*\*, gerou um refluxo, volta para trás. Esse é um caso, né? Então, é isso que eu tô querendo trazer. Esse é um caso, mas esse é o primeiro caso que veio na minha cabeça. Devem ter uns 250.000 casos aí que vão aparecer. Eh,  
**Aurelio Saraiva:** Угу.  
**Luccas Speranzini:** como que a gente quer escrever as regras no orquestrador para que a gente seja eficiente na construção desses 250.000 casos, entendeu? Então, para mim tem uma diferença de como escrever esse código no orquestrador.  
   
 

### 00:16:22

   
**Luccas Speranzini:** Imagina que você tem políticas flexíveis, tá? você você resolver esse problema da política, mas para o orquestrador saber o que fazer em determinado cenário,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** tem duas formas de fazer isso. Ou eu vou deixar bem claro num IF gigantesco, ifas coisas acontecendo, ele vai fazer essas, ele vai tomar essas decisões, vai voltar para cá e aí ele vai ter que fazer, ele vai reaproveitar tudo que ele já tem e algumas coisas ele vai ter que fazer de novo. Mas como é que eu eu escrevo isso? Como é que eu faço isso de uma forma menos eh artesanal, que é o jeito que a gente construiu primeiro a base inicial, que é uma sequência de 10, 12 etapas. Como é que eu escrevo isso de uma forma menos artesanal e de uma forma mais probabilística, que é a minha minha provocação.  
**Aurelio Saraiva:** Ah, eh,  
**Luccas Speranzini:** M.  
**Aurelio Saraiva:** não sei, tá, ô Lucas, assim, ô, hoje, hoje eu não tenho essa, essa resposta aí, tá? Hoje o que acontece, tá? Eh, hoje o orquestrador ele precisa ser determinístico, tá?  
   
 

### 00:17:22

   
**Aurelio Saraiva:** Hoje, eh, esse esse é o fluxo, tá? Se eu tenho um fluxo dentro dele, só tenho 20 fluxos, né? Eu tenho que ter mapeado esses fluxos ali, tá? Dentro do orquestrador não necessariamente é um grande eh sequência de ifs, tá? Ou seja, eu tenho eu tenho etapas, né, que reagem a determinadas ações, né, e, ou seja, ela reage a a a certas ações e se algo mudar, ela volta a ficar num estado, digamos assim, pendente, ou seja, se ela entra no estado pendente, ela gera novamente uma eh uma reexecução, tá? Então, assim, dentro do orquestrador, não necessariamente é um IF como 1 milhão de IF, como você citou, tá? Tem if, mas não é dessa forma, tá? Eh,  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** só que alguém precisa eh definir esse esses corn case, tá? Então assim, você falou de um case, tá? Alguém tem que mapear os 200 de corn case que que você citou, sabe? E aí é isso, pode ser numa planilha,  
   
 

### 00:18:21

   
**Tatiana Nogueira:** Ja.  
**Aurelio Saraiva:** pode ser algum documento estruturado e a gente pode simplesmente codar, tá? Então esse é um processo que é ineficiente hoje,  
**Tatiana Nogueira:** Era  
**Aurelio Saraiva:** tá? Eh, nesse sentido aí  
**Luccas Speranzini:** É, é. Não, eu acho que aí  
**Tatiana Nogueira:** exatamente essa provocação que eu ia fazer, Lucas, rapidinho, eh, de como que a gente consegue chegar nisso que você falou. Assim, na minha visão, acho que não tem muito como fugir de ter os cases lá e a gente teria um,  
**Luccas Speranzini:** อ  
**Tatiana Nogueira:** nem sei se chama de guard rail, mas assim, eh, eu vou ter os principais que a gente já conhece lá, que daí são IFS entre aspas, porque eu vou falar: "Ah, mudou renda, mudou garantia, tem que voltar para crédito, né? algumas regras assim, eh, e fugiu desses cenários, ele não sabe o que fazer, ele vai jogar o cliente para fazer tudo, repetir tudo. Tô dando um exemplo aqui, eu sei que é ruim, mas enfim, a gente teria algum cenário de não sei o que fazer, eu jogo para para algum para alguma fluxo, para algum fluxo. Só que eu acho que isso a gente poderia monitorar para chegar nessa visão que você falou.  
   
 

### 00:19:16

   
**Tatiana Nogueira:** Então, que nem tá, a gente tá falando do controlador de voos ali lá pros agentes, eh, talvez teria que ser um agente mesmo ali no orquestrador que daí ele vai aprender, a gente vai ter esse controlador de voo, que somos nós, sei lá, e v a gente vai acompanhando ali os casos que forem surgindo. Ah, isso aqui deu, deu guard rail, tá bom? Então, vou incluir na minha na regra do orquestração. Eh, eu só vejo esse caminho assim por enquanto. Eu vou deixar esse tido para Aurélio para ver se tem alguma outra solução técnica. Mas eu acho que seria um pouquinho disso assim,  
**Luccas Speranzini:** É que é é e eu não acho que é um tiu pro  
**Tatiana Nogueira:** pensando para hoje.  
**Luccas Speranzini:** Aurélio, eu acho que é um tiu para todos nós, porque aqui é onde a gente se encontra enquanto tecnologia e negócio e produto, sabe? É, é exatamente nesse desenho.  
**Aurelio Saraiva:** É uma barreira de negócio, não é uma barreira só de técnica esse  
**Luccas Speranzini:** Isso, isso. O, o que o Aurel tá falando aqui é, cara, eu já dei um um uma arquitetura super plataformizada aqui a ponto de eu conseguir reagir.  
   
 

### 00:20:11

   
**Luccas Speranzini:** Ou seja, o que o que o que vocês já fizeram, que é muito legal, é vocês já colocaram toda a dependência da orquestração do fluxo no orquestrador. Isso é muito bom. Antigamente era, se eu quisesse mudar numa uma regra de fluxo, eu precisa, você precisava mudar em 13 lugares diferentes dentro do core, que era uma bagunça, né? meu entendimento que vocês fizeram foi: "p\*\*\*, agora eu compartimentei esse negócio e coloquei todas essas dependências de regras dentro de um lugar só e é ali que eu vou desenhar. Agora, como desenhar isso? É aqui que eu acho que é um um problema nosso enquanto produto, tecnologia e negócio. É nosso, a gente precisa pensar como como escrever isso de uma forma mais eficiente, tá? Acho que esse aqui é um é um bom é um bom ponto pra gente deixar aqui como asterisco. Tipo, sabemos que existem formas mais eficientes para lidar com eh multicenários e hoje a solução que a gente tem não é a mais eficiente, porque se a gente fosse fazer hoje, a gente ia desenhar os os multicenários lá, mapear os multicenários, colocar numa planilha e ele ia reagir a essa planilha.  
   
 

### 00:21:14

   
**Luccas Speranzini:** Não é o melhor jeito, né? Tá, seu ponto tá tá claro aqui,  
**Aurelio Saraiva:** Tá.  
**Luccas Speranzini:** mas tá claro para vocês o desafio também,  
**Aurelio Saraiva:** É o Sim.  
**Luccas Speranzini:** né?  
**Aurelio Saraiva:** Não, tá claro.  
**Tatiana Nogueira:** Sim,  
**Aurelio Saraiva:** Tá.  
**Tatiana Nogueira:** eu vou pensar.  
**Aurelio Saraiva:** E eu acho que assim,  
**Tatiana Nogueira:** Ah.  
**Aurelio Saraiva:** um outro ponto também que a gente pode deixar claro é que eh por mais que a gente tem esse cenário do orquestrador, ele ser determinístico, né, com esse com esses parâmetros aí, tá? Eh, o orquestrador é apenas uma pecinha dentro da da arquitetura, tá? Eh, todo o resto reage a tarefas, tá? Agora,  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** quem vai determinar qu qual que é a próxima tarefa, tá? a gente pode trocar, ou seja, eu posso substituir o orquestrador, tá, por um agente de A fazendo processo não determinístico, tá? A gente poderia, a gente consegue fazer isso aí, inclusive fazer teste AB, olha, ou seja, metade do fluxo vai pro pro agente e metade vai pro pro determinístico, tá?  
   
 

### 00:22:08

   
**Aurelio Saraiva:** E na ponta lá na interface do cliente, lá no leador ou talvez lá no no WhatsApp, né, ele tá consumindo os componentes de plataforma que são base, tá? Então a gente consegue fazer experimentações nesse nível aqui,  
**Luccas Speranzini:** Perfeito.  
**Aurelio Saraiva:** tá? Eh, futuramente é magicamente a gente vai não, a gente vai ter que codar o agente para se conectar a à estrutura,  
**Luccas Speranzini:** Sim,  
**Aurelio Saraiva:** mas eh não significa que eu tenho que reescrever a arquitetura inteira. Eu não tenho que refazer documento ou refazer política,  
**Luccas Speranzini:** mas é,  
**Aurelio Saraiva:** refazer outras coisas.  
**Luccas Speranzini:** deixa eu ver se eu entendi. Vou falar com as minhas palavras do que você tá falando. Pô, você já conseguiu apontar tudo pro orquestrador para para quando quando exige uma decisão de qual é a próxima tarefa, você já conseguiu apontar que todo mundo volte pro pro orquestrador a ponto dele te dar essa essa essa decisão. O que você tá falando é você pode  
**Aurelio Saraiva:** Isso é que é que não é que assim hoje é que hoje assim o orquestrador eh a  
**Luccas Speranzini:** falar.  
   
 

### 00:22:58

   
**Aurelio Saraiva:** gente tem uma camada ali que é longation, tá?  
**Luccas Speranzini:** Aham.  
**Aurelio Saraiva:** Ela é o estado eh a fonte da verdade sobre uma operação,  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** tá? Eh, e o orquestrador ele orquestra o estado da da longation, tá? Então, ela que é que é a fonte a fonte verdade,  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** então eu poderia ter uma uma outra camada aqui que é um agente gerenciando o estado da longation, sabe? Mas assim,  
**Luccas Speranzini:** Sim.  
**Aurelio Saraiva:** o o long continua sendo igual, ou seja, continua tendo as steps, continua tendo processo, tá? Porque a arquitetura, eh, uma coisa que a gente se atve muito aqui é vamos trabalhar com arquitetura baseada em tarefas, ou seja, eu tenho tarefas eh determinística, ou seja, eh análise de crédito, seleção de oferta, seleção de garantia, seleção de residência, ou seja, eu tenho pecinhas, que são tarefas que eu posso brincar de Lego do jeito que eu quiser. E e quem gerencia esses leg, né, é o orquestrador  
**Luccas Speranzini:** Sim,  
**Aurelio Saraiva:** hoje.  
   
 

### 00:23:54

   
**Luccas Speranzini:** sim. E aí você poderia colocar um agente orquestrador ao invés do componente orquestrador para  
**Aurelio Saraiva:** Orquestrando orquestrando dessas  
**Luccas Speranzini:** fazer, tá? Tá beleza?  
**Aurelio Saraiva:** tarefas.  
**Luccas Speranzini:** Não tá claro. Beleza. Então isso isso ataca o ponto tanto o ponto três quanto o ponto um, que é o ponto três era sobre a completude das informações para gerar as políticas. Quanto o ponto um do desse espiral do cliente que a gente precisa reagir de de n formas diferentes a depender do cenário. Isso são muitos é é multifatorial aqui. Então é multicenários. Então você poderia ter muitos cenários aqui que a gente precisaria lidar. Eh, sobre multicanalidade, só para estressar um ponto aqui que também queria validar com vocês, é, acho que a gente tá muito bem eh alinhado de que o  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** canal vai refletir, independente do canal, ele vai refletir o estado atual da proposta, estado atual do cliente, né? Então, então do jeito bem burro aqui que eu que eu entendo é ele consulta lá no Application, o application sabe qual que é o o estado da proposta, ele volta e ele vai ter essa capacidade de falar, ó, você tá aqui e você tem que fazer ou orquestrador, não sei, vai, você tem que fazer essas coisas.  
   
 

### 00:25:11

   
**Luccas Speranzini:** Então ele tem essa capacidade de reagir independente do canal. A gente vai, a gente tá construindo dessa forma. Eu sei que hoje ele é mono, monocanal, né, mas paraa frente ele vai ser assim. Eh, aí a minha dúvida acho que é sobre o hibridismo, né, de dele poder ir pro canal e depois voltar pro outro. A gente tá preparado para isso. Então, imagina que eu eu comecei na tela, eu fui pro WhatsApp, depois eu voltei pra tela, a tela tá reagindo igual, né? Tipo, não tem problema nenhum. Ela vai reagir de acordo com mesmo com as evoluções que eu tive no WhatsApp.  
**Aurelio Saraiva:** Correto? Isso sim. Tá. Eh, eu posso eu posso começar o fluxo na web, aí simplesmente eu abandonei, tá? Aí eu fui impactado por uma mensagem de WhatsApp. Aí essa mensagem de WhatsApp perguntava: "Ah, qual que é o seu documento para seguir?" O cliente vai seguir e vai mandar o documento via WhatsApp. Ele tá seguindo via WhatsApp ali, tá? E aí, eh, ele pode também abandonar, receber um outro impacto ou ele pode voltar pra web para fazer a biometria.  
   
 

### 00:26:16

   
**Aurelio Saraiva:** E, ou seja, o estado da proposta, ela se mantém igual, independente do canal, né? Eh, e é tudo reaproveitado e compartilhado entre si, tá? Ou seja, não tem consistência entre canais, tá? Eh, o ponto de atenção aqui, tá, Lucas, que eu acho que também quer deixar claro,  
**Luccas Speranzini:** Boa.  
**Aurelio Saraiva:** é o canal eh canal web, existe um desenvolvimento que é o Leadfor que tá tá sendo desenvolvido atualmente ali, tá? Pelo time daquetura.  
**Luccas Speranzini:** Aha.  
**Aurelio Saraiva:** O canal de outro canal, por exemplo, WhatsApp, tá? Eh, alguém precisa construir os agentes para interagir, alguém precisa construir ali esse esse processo,  
**Luccas Speranzini:** Uhum.  
**Aurelio Saraiva:** tá? Esse esses agentes,  
**Luccas Speranzini:** Sim,  
**Aurelio Saraiva:** isso a gente não está olhando,  
**Luccas Speranzini:** sim,  
**Aurelio Saraiva:** eles vão se conectar na mesma base, tá?  
**Luccas Speranzini:** sim.  
**Aurelio Saraiva:** Então é isso, é só isso que a gente precisa garantir que tá todo mundo bem alinhado,  
**Luccas Speranzini:** Não, isso é aquela conversa que a gente vai ter com o Decker para garantir que a gente isso é isso,  
   
 

### 00:27:02

   
**Aurelio Saraiva:** tá?  
**Luccas Speranzini:** isso faz parte da migração do agente de sales pro pra nova arquitetura. como ele vai fazer isso, como é? Porque uma vez que a gente consegue construir essa camada de conexão do agente paraa nova arquitetura, o que você tá me dizendo é tá resolvido, porque ele sempre vai consumir,  
**Aurelio Saraiva:** M.  
**Luccas Speranzini:** se feito, certo, né? Sempre vai consumir do estado mais atualizado da proposta. Então ele vai conseguir pegar essa evolução.  
**Aurelio Saraiva:** Sim.  
**Luccas Speranzini:** Mas acho que a arquitetura também tem que responder às vezes com a evolução que acontece no WhatsApp, né? Aí acho que isso também precisa ver como é que vocês vão reagir.  
**Aurelio Saraiva:** Como assim? Dá um exemplo aí. Eu não  
**Luccas Speranzini:** Ele subiu um documento no WhatsApp, ele mudou uma uma informação no mudou a renda dele,  
**Aurelio Saraiva:** entendi.  
**Luccas Speranzini:** mudou a garantia, pediu para mudar a garantia, enfim, qualquer coisa que ele mude, isso deveria gerar um uma conexão para é ida e volta. Acho que tá tá tá subentendido,  
**Aurelio Saraiva:** É, é o o ponto que tem quando ele faz o upload,  
   
 

### 00:27:58

   
**Luccas Speranzini:** né?  
**Aurelio Saraiva:** tá? Eh, de um documento, isso o agente ele precisa concluir uma uma tarefa,  
**Luccas Speranzini:** Tá,  
**Aurelio Saraiva:** sabe?  
**Luccas Speranzini:** tá.  
**Aurelio Saraiva:** Concluir uma tarefa. Olha, o cliente já finalizou essa tarefa de o piloto de documento, então isso vai automaticamente por questador. Questador vai decidir o próximo próximo etapa. Ah, o cliente quis no WhatsApp mudar a garantia.  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** Isso ele vai ter que persistir essas informações num componente plataforma com agente, tá? Ele vai ter permissão escrita e isso vai fazer com que o orquestrador reaja a uma alteração de garantia para fazer uma uma mudança de fluxo, tá? Então, no final o agente, tá, ele tá sempre escrevendo os componentes de plataforma e os componentes de plataforma estão sendo sempre reagindo, né, a às alterações. Então, eh,  
**Luccas Speranzini:** Tá  
**Aurelio Saraiva:** essas alterações podem vir da web ou pode vir de WhatsApp,  
**Tatiana Nogueira:** Ó,  
**Luccas Speranzini:** perfeito.  
**Tatiana Nogueira:** e até pensando no ponto anterior,  
**Aurelio Saraiva:** tá?  
**Tatiana Nogueira:** talvez seja isso, Aurélio.  
   
 

### 00:28:52

   
**Tatiana Nogueira:** Acho que o orquestrador tá muito pensando nos componentes, nas etapas. Talvez o orquestrador tem que tá pensando mais nos, não sei se é artefato que a gente fala, mas de tipo, ó, eh, para renda estar validada, eu preciso, eh, de ter feito a consulta em crédito e validado o documento. Foi feito isso, foi? Beleza, então tá validado, sabe? Não, tipo, ah, concluiu a etapa de análise de crédito, então posso ir para a renda, entendeu?  
**Aurelio Saraiva:** Isso, na verdade é,  
**Tatiana Nogueira:** Não sei se já tá tá bom.  
**Aurelio Saraiva:** na verdade já já tá assim hoje, tá? Eh, a gente tem separado ali tarefa,  
**Tatiana Nogueira:** Não é por etapa.  
**Aurelio Saraiva:** ou seja, tem tarefas de coleta, ou seja, o usuário precisa me fornecer essa informação e outra coisa é a análise, tá? Então, a análise ele roda em outro momento e eu posso decidir no orquestrador em que momento eu rodo análise. Eh, e aí eh, no determinado momento da jornada eu tenho uma série de tarefas que são flexíveis, que o usuário pode fazer na ordem que ele quiser, tá? E o orquestrador ele ele sabe exatamente, olha, eh, quando todas essas tarefas aqui foram concluídas,  
   
 

### 00:29:49

   
**Tatiana Nogueira:** Tá.  
**Aurelio Saraiva:** significa que eu posso gerar o contrato,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** tá? Então, ele ele já tem essa  
**Tatiana Nogueira:** E é, não é nem isso, né? Tipo, eu sei que eu tenho todas as informações para gerar um contrato.  
**Aurelio Saraiva:** inteligência.  
**Tatiana Nogueira:** É isso que eu tô falando, sabe? Né? Tipo, ah, eu concluí as etapas, eu posso gerar o contrato. É, eu tenho as informações para gerar um contrato,  
**Aurelio Saraiva:** Isso, isso é hoje a gente tá muito mais macro,  
**Tatiana Nogueira:** entendeu?  
**Aurelio Saraiva:** ou seja, eu tenho que coletar dados pessoais, só que o restrador não faz distinção do tipo,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** eh, eu coletei nome, e-mail e telefone, tô dando um exemplo aqui, sabe?  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** Não, né? Ele fala coletar dados pessoais. Então,  
**Tatiana Nogueira:** É, então não posso rodar no youror customer.  
**Aurelio Saraiva:** eh,  
**Tatiana Nogueira:** Acho que é tipo isso, entendeu? baseada nas informações, o que o que que eu posso fazer ou não.  
   
 

### 00:30:31

   
**Aurelio Saraiva:** Угуm.  
**Tatiana Nogueira:** Acho que talvez essa mentalidade já ajuda a gente a desenhar melhor. Ô Lucas, como que você quer fazer paraa reunião com Sérgio assim? Eh, vamos marcar outro papo. Acho que uma boa,  
**Luccas Speranzini:** Eu eu sinceramente eu queria na  
**Tatiana Nogueira:** né?  
**Luccas Speranzini:** verdade botar essa conversa aqui de uma forma mais organizada em três slides. Acho que eu posso fazer aqui,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Tati.  
**Tatiana Nogueira:** Tá.  
**Luccas Speranzini:** Eh, e vamos discutir. Eu não acho que a gente precisa fazer. Acho que eu vomitei várias coisas aqui que estavam na minha cabeça.  
**Tatiana Nogueira:** Угу.  
**Luccas Speranzini:** Acho que vocês pegaram. Eh, no fim do dia, eu acho que a gente tem clareza para onde a gente quer ir e dos problemas que a gente tem, mas a gente tem pontos de atenção sobre como reagir de forma mais eficiente. É isso. Para todos os três pontos que eu que eu falei aqui. pro primeiro ponto, tá? Muito sobre como desenhar essas regras no de fluxo de uma forma mais multifatorial e multicenários, eh, que não exija fazer uma por uma, como a gente falou, sobre aquela questão da completude que impacta a política.  
   
 

### 00:31:45

   
**Luccas Speranzini:** tem o ponto de de atenção de como as políticas hoje são mais engessadas e fazem tudo de uma forma mais eh é  
**Tatiana Nogueira:** sequencial, né?  
**Luccas Speranzini:** sequencial, mas ela ela ela agrupa muito as regras ao invés de fazer regras eh individuais.  
**Tatiana Nogueira:** Угу.  
**Luccas Speranzini:** Então, como que a gente quebra isso também? E o terceiro ponto da multicanalidade é é mais um ponto de abstenção no momento que a gente for e construir essas conexões com outros canais tipo WhatsApp, garantir que eles estão reagindo do lugar certo, né?  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Reagindo e fornecendo informação pros lugares certos.  
**Tatiana Nogueira:** E os agentes,  
**Luccas Speranzini:** Mas aí eu acho isso.  
**Tatiana Nogueira:** né?  
**Luccas Speranzini:** Então para mim é isso e a gente tem essa  
**Tatiana Nogueira:** Uhum. Ó, tá bom.  
**Luccas Speranzini:** discussão.  
**Tatiana Nogueira:** A única coisa que eu acho que o Sérgio vai perguntar o como e o como a gente não tem ainda tão claro, né?  
**Luccas Speranzini:** É, estamos em em desenvolvimento. Eh,  
**Tatiana Nogueira:** Sì.  
**Luccas Speranzini:** essas conversas são para isso,  
**Tatiana Nogueira:** Tá bom.  
**Luccas Speranzini:** sabe?  
   
 

### 00:32:42

   
**Aurelio Saraiva:** Eh O um ponto que eu trago de preocupação, tá? Eu acho que assim, a gente tem que ter essas discussões, tá? E ela é extremamente importante aí pra gente entender o futuro do processo, tá? Eh, o que eu tenho o que eu tenho preocupação é se eh o quanto a gente tá a gente quer colocar esforço para querer mudar isso até o final do ano, tá? Por quê? Porque eu acho que para mim isso eh se eu quiser mudar isso até o final do ano, a gente começa a trazer muito risco, né, para execução de qualquer frente, sabe? Eu não vou avançar nem bem pela IA, sabe? E eu não vou avançar nem bem pela nova arquitetura, ou seja, vou chegar no final do ano com um monte de experimentação e coisas parlamentar. Por quê? Porque o esforço é muito alto de muitas mudanças, tá? Então eu só tenho preocupação, né, o quanto que eh que a gente vai trabalhar uma visão para 2027 em diante, ou seja, coisa que a gente tem que tá preparado ali assim, né? Eh, ou quanto que a gente eh vai querer mudar a rota do do processo inteiro aqui, tá?  
   
 

### 00:33:46

   
**Aurelio Saraiva:** E isso para mim, eh, na minha visão, é um risco bem grande. Por quê? Né?  
**Luccas Speranzini:** Eu  
**Aurelio Saraiva:** Porque se eu se o final do ano, né, a gente não consegue migrar a nova arquitetura, né, eh, pronto, ali, cara, eu vou ter a operação de alto, ela vai est dividida. Eu vou ter metade,  
**Luccas Speranzini:** concordo.  
**Aurelio Saraiva:** eu vou ter metade de pessoas trabalhando na alta,  
**Luccas Speranzini:** Não.  
**Aurelio Saraiva:** na nova metade. Não dá para trabalhar na nas duas ao mesmo tempo, sabe? Eu tenho dobro de esforço,  
**Luccas Speranzini:** E e eu eu concordo.  
**Aurelio Saraiva:** um monte de  
**Luccas Speranzini:** Eu eu acho que assim,  
**Aurelio Saraiva:** coisa.  
**Luccas Speranzini:** essas conversas elas servem para duas coisas, tá? Uma é, cara, eu tô vendo um negócio aqui que é um problemão que depois que eu construir,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** chegar no final do ano lá e tenho ter arquitetura aqui, eu vou eu vou me deparar com esse problemão e vou falar assim: "p\*\*\*, vou ter que voltar atrás".  
   
 

### 00:34:29

   
**Luccas Speranzini:** Se a gente encontra esse problemão, a gente sim deveria parar e mudar a rota. Se não é um problemão, é tipo, é uma evolução, não deveríamos mudar a rota. Então,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** essas conversas elas servem para isso, assim, tipo, p\*\*\*\*, tem um negócio aqui que a gente tava pensando completamente diferente do que essa nossa visão de futuro. Então, fodeu.  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** Se fodeu, para, não vamos ficar só porque a gente tem uma meta de terminar o final do ano, não vamos continuar insistindo no erro. Não acho que a gente tá nesse ponto, tá? Então não muda. A outra coisa, eh, a gente tem que começar a falar sobre isso. Isso não impacta no desenvolvimento até o final do ano, mas a gente tem que começar a falar sobre isso,  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** porque são problemas extremamente complexos no diagnóstico, não necessariamente na implantação, mas no diagnóstico. É que a gente tá falando agora assim, a gente nem tem a mínima p\*\*\* ideia de como resolver o problema um aqui que a gente falou aqui, que é como desenhar isso de forma algorítmica e não de forma sequencial que a gente tá desenhando.  
   
 

### 00:35:24

   
**Aurelio Saraiva:** Угу.  
**Luccas Speranzini:** Isso não é um problema só de arquitetura, isso é um problema de produto que tem que envolver outras pessoas, que a gente precisa construir esse esse esse grupo de trabalho  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** para estipular quais são as nossas potenciais soluções para daqui a talvez seis meses a gente começar a colocar eh implementação no jogo. Mas, entendeu, eu eu tenho na minha cabeça muito claro que tem duas conversas rolando em paralelo, tá? A conversa um é a conversa de preciso terminar até o final do ano para não garantir que eu tenho duas duas arquiteturas rodando em paralelo, que isso é uma problema de manutenção gigantesco e a gente precisa garantir que a gente consegue fazer isso. E tô muito comprado com vocês nessa. Tenho falado isso. Agora tem a outra que eu queria continuar fazendo e a gente tem que ter conseguir quebrar esse cérebro em dois e p\*\*\*  
**Aurelio Saraiva:** Угуm.  
**Luccas Speranzini:** vamos pensar pro futuro. Tá falando da do que a gente vai fazer em 2027, do que a gente vai fazer em 2028. É, é como é que a gente vai lidar com esses problemas, porque são problemas que são perenes ao comportamento humano.  
   
 

### 00:36:23

   
**Luccas Speranzini:** O humano muda de decisão ao longo do processo. O humano quer se servir em diferentes canais. O humano quer às vezes ver uma oferta não assertiva e a gente precisa saber como a gente quer lidar com isso, né? Então acho que é essa essa que é a que é a discussão,  
**Aurelio Saraiva:** Tá legal.  
**Luccas Speranzini:** tá?  
**Aurelio Saraiva:** Deixa eu só reagir rapidinho. Tati, assim, eu concordo 100%. Tá, tá louca, né? Assim, eu para mim a gente tem que ter a discussão até para saber se se a gente precisa fazer pequenos ajustes agora na rota pra gente suportar alguma algumas evoluções que a gente tem no futuro, tá? Eh eh minha preocupação é como que a gente passa a visão e as pessoas que às vezes vão estar no fórum que a gente vai acabando envolvendo, tá? Por quê? Porque eh daqui a pouco aparece alguém de XPT lá de uma área lá assim, não, num monográfico lá foi decidido o que a gente tem que fazer. Então começa a mudar e não, o Sérgio mandou, o Lucas mandou e começa aí. Aí o que acontece, tá, Lucas?  
   
 

### 00:37:14

   
**Aurelio Saraiva:** Eu gasto um esforço gigante no dia a dia, tá? Eh, recolocando as pessoas na rota, tá? Por quê? Porque a gente fez uma reunião que a gente fez só, a gente só tá discutindo o futuro, garantindo que a gente tá na rota, garantindo as ideias, alguém interpretou alguma coisa lá, não. Eh, é uma decisão que a gente tem que mudar a rota e mudar completamente aqui. E aí é, aí eu começo um esforço, é, é só, é só isso aí, tá?  
**Luccas Speranzini:** Estamos olhando. Estamos olhando.  
**Aurelio Saraiva:** Dá pra gente.  
**Luccas Speranzini:** Mas assim, no final do dia, a palavra da decisão do que a gente vai fazer tá nesse fórum, tá? Produto líder do projeto,  
**Aurelio Saraiva:** Uhum.  
**Luccas Speranzini:** tá tecnologia líder do projeto e tá o líder do de negócio aqui. Então assim, pode qualquer um falar, a gente vai sentar, discutir e explicar,  
**Aurelio Saraiva:** perfeito.  
**Tatiana Nogueira:** É isso. É um pouco em linho o que eu ia falar,  
**Luccas Speranzini:** tá?  
**Tatiana Nogueira:** tá, Lucas? Mas não com essa preocupação.  
   
 

### 00:37:58

   
**Tatiana Nogueira:** Mas talvez no slide vha a pena a gente colocar eh o que a gente já tá planejando, assim. Então, por exemplo, você falou dos pilares, multicanalidade já tá no nosso radar. Então, tipo, um chequezinho de tipo, ó, esse vai entrar, esses dois a gente tá discutindo, a princípio não vai entrar, tem que entrar, né? Daí acho que talvez tira um pouco dessa ansiedade.  
**Luccas Speranzini:** Tá  
**Tatiana Nogueira:** E aí eu só queria aproveitar, eu sei que já estourou bastante tempo,  
**Luccas Speranzini:** bom.  
**Tatiana Nogueira:** mas eu queria aproveitar para ter mais clareza de um ponto com você, Lucas, e com com o Aurélio, que é um ponto que o Aurélio vem trazendo e não tava muito claro para mim, mas eu concordo com a Aurélio. Queria ver se você tá alinhado com isso. Eh, a nossa estratégia aqui e em Q2 é trazer novos perfis, mas todos vão ser percentuais baixos. Então, a gente continua com foco de testar arquitetura para vários perfis, então vistoria, renda, residência, topup, parcerias. E aí em Q3 a gente se preocupa em fazer rollout de perfil ouro, em fazer rollout de vistoria, enfim. Eh, isso tá alinhado com você a gente seguir esse caminho,  
   
 

### 00:38:57

   
**Aurelio Saraiva:** Tá,  
**Luccas Speranzini:** Essa qual é de  
**Aurelio Saraiva:** deixa eu deixa eu reparar,  
**Tatiana Nogueira:** tá? Yeah.  
**Aurelio Saraiva:** deixa eu eu complementar aqui,  
**Luccas Speranzini:** vocês?  
**Aurelio Saraiva:** né? Eh, o que eu comentei é assim, eu acho que a nossa preocupação em Q2, né, eh ele não deveria ser em aumentar o percentual de rollout na nova, tá? O nosso o nosso foco em Q2 é aumentar eh a quantidade de use cases que a gente consegue atender da na nova estea, tá? Então eh para quê, né? Para que a hora que eu começar a trabalhar com rollout, eu tô trabalhando com 1%, agora eu vou para 5, agora eu vou para 10, né? Eu tenho o máximo de us case, né? Em si. Eh porque aí eu consigo fazer um rollout mais massivo, de forma mais estável, né? do que vamos fazer o eh perfil ouro,  
**Luccas Speranzini:** Угуm.  
**Aurelio Saraiva:** aí aumenta o perfil, aí coloca a residência, aí aumenta e faz rollout, aí coloca eh eh vestoria, aumenta e faz o rollout, né?  
   
 

### 00:39:54

   
**Aurelio Saraiva:** Então assim, eh é trabalhar numa esteira onde a gente aumenta a quantidade de us case, né? Ou seja, a gente tá aumentando percentuais ali e número de pessoas que eu tô validando cada us, né? E aí Q3 a gente foca e vamos aumentar agora a presença da de da nova esteira, né? já com muito mais us case, ou seja, né? Eh, eu não preciso fazer  
**Luccas Speranzini:** Isso, isso é para,  
**Aurelio Saraiva:** fallback.  
**Luccas Speranzini:** eu tô com isso, esse frame na minha cabeça de evolução, tá? Acho que a gente chegou a falar em algum momento, mas é eh são dois eixos aqui, né? Então, quando eu vou expandir os case e como é que eu vou expandir para dependo do percentual do próprio use case, né? E aí para mim a pergunta que responde cada uma delas é aqui que acho que é a principal pergunta que vocês têm que se fazer é tô aprendendo suficiente sobre a esteira. Qual o próximo público leg? Então é é isso que vocês estão falando. Cara, eu preciso aprender mais. Eu preciso aprender se a minha arquitetura ela ela consegue eh reagir aos diferentes  
   
 

### 00:40:51

   
**Tatiana Nogueira:** atende todos os públicos,  
**Luccas Speranzini:** cases. É beleza. Vai vai andando aqui, não tem problema nenhum.  
**Tatiana Nogueira:** tá  
**Luccas Speranzini:** O que vai fazer eu subir aqui é essa pergunta que é mais factual para mim.  
**Tatiana Nogueira:** bom?  
**Luccas Speranzini:** ela a performance do público funcionando é melhor que baseline. E aí isso faz eu aumentar, né? Porque isso a gente também definiu como como um parâmetro importante.  
**Tatiana Nogueira:** A  
**Luccas Speranzini:** É tipo, eu só vou fazer a migração quando eu tiver sem impacto para para pro produto,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** né? Então,  
**Tatiana Nogueira:** Tem daí talvez precisa aumentar um percentual para conseguir ter um volume e responder isso,  
**Luccas Speranzini:** p\*\*\*,  
**Tatiana Nogueira:** né?  
**Luccas Speranzini:** e aí tudo bem,  
**Tatiana Nogueira:** Tá bom.  
**Luccas Speranzini:** mas assim,  
**Tatiana Nogueira:** É o meio termo,  
**Luccas Speranzini:** eu só vou pro 100% quando eu só vou pro 100% quando eu tiver  
**Tatiana Nogueira:** então.  
**Luccas Speranzini:** eh apto enquanto conversão e performance.  
**Tatiana Nogueira:** Maravilha. Tá bom. Minha única dor disso,  
   
 

### 00:41:31

   
**Luccas Speranzini:** E  
**Tatiana Nogueira:** Raurella, é CCB mãe. Então,  
**Luccas Speranzini:** aí?  
**Tatiana Nogueira:** tenho o plano de todo mundo ter CCB mãe em Q2. Então, vai ter que fazer na arquitetura atual e na nova.  
**Aurelio Saraiva:** Isso não tem como fugir, tá?  
**Tatiana Nogueira:** Não tem como  
**Aurelio Saraiva:** Vai ter que é, vai ter que eles vão ter que fazer,  
**Tatiana Nogueira:** fugir.  
**Aurelio Saraiva:** tá? Mas não impacta tecnicamente a frente de arquitetura aqui, tá? Do modernização,  
**Tatiana Nogueira:** É, mas  
**Aurelio Saraiva:** porque uma vez que porque isso vai impactar o time de contract,  
**Tatiana Nogueira:** daí  
**Aurelio Saraiva:** né? Eh, e são dois times diferentes, né? Então o time de Catelhol vai tá colocando, né,  
**Tatiana Nogueira:** então Tatelha vai ter que fazer,  
**Aurelio Saraiva:** na est antiga,  
**Tatiana Nogueira:** mas não tá.  
**Aurelio Saraiva:** vai ter que colocar lá e a gente vai adotar a medida que tiver pronto,  
**Tatiana Nogueira:** Tá bom,  
**Aurelio Saraiva:** tá? Mas é um problema,  
**Tatiana Nogueira:** beleza.  
**Aurelio Saraiva:** a gente precisa coordenar aí,  
   
 

### 00:42:07

   
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** mas é,  
**Tatiana Nogueira:** eu acho ruim,  
**Aurelio Saraiva:** mas não é um problema só de modernização,  
**Tatiana Nogueira:** mas enfim, não tem como fugir,  
**Aurelio Saraiva:** tá? Eh,  
**Tatiana Nogueira:** não. Sim,  
**Aurelio Saraiva:** envolve o cartão,  
**Tatiana Nogueira:** não é modernização.  
**Aurelio Saraiva:** envolve todo,  
**Tatiana Nogueira:** É isso.  
**Luccas Speranzini:** p\*\*\*\*,  
**Tatiana Nogueira:** A gente vai ter uma agenda mais tarde  
**Aurelio Saraiva:** todo.  
**Luccas Speranzini:** eu acredito que eu perdi meu perdi meu fatum aqui só porque eu falei bem dele.  
**Tatiana Nogueira:** disso.  
**Luccas Speranzini:** Ele não apareceu.  
**Tatiana Nogueira:** Não grav não.  
**Luccas Speranzini:** p\*\*\*  
**Aurelio Saraiva:** Ele não entrou não.  
**Luccas Speranzini:** que pariu.  
**Tatiana Nogueira:** Mas não gravou.  
**Luccas Speranzini:** Ele não entrou.  
**Aurelio Saraiva:** Não, não entrou.  
**Luccas Speranzini:** Bom,  
**Aurelio Saraiva:** Eu liguei a  
**Luccas Speranzini:** mas tava transcrevendo o outro.  
**Tatiana Nogueira:** É, tava tá bom aí,  
**Luccas Speranzini:** Pô,  
**Tatiana Nogueira:** Lucas. você vai precisar de ajudar no slide,  
**Aurelio Saraiva:** transmissão.  
**Luccas Speranzini:** caraco.  
**Tatiana Nogueira:** então você me fala, tá? Eu posso te ajudar aí,  
**Luccas Speranzini:** Tá bom.  
**Tatiana Nogueira:** mas você me avisa.  
**Luccas Speranzini:** Terminado. Obrigado, pessoal.  
**Aurelio Saraiva:** Valeu,  
**Tatiana Nogueira:** Obrigada, gente.  
**Aurelio Saraiva:** gente.  
**Tatiana Nogueira:** Falou.  
   
 

### A transcrição foi encerrada após 00:42:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
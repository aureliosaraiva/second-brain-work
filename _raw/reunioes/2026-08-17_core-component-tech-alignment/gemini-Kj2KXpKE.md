# **ð Observações**  

 ago. 17, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA4MTdUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?usp=drive_web&tab=t.wf47yilaj3n9) 

  
  

### **Resumo**

A reunião discutiu estratégias de testes de pressão, ajustes em fluxos síncronos e melhorias na governança técnica.  
  
**Estratégias de testes e dados**  
A implementação de validação síncrona na aplicação para prevenir falhas em mudanças de dados foi definida como estratégia principal. Sinais assíncronos complementam esse bloqueio para garantir a integridade.  
  
**Melhorias operacionais e governança**  
Ajustes em tempos de espera e monitoramento de filas foram alinhados. A equipe busca automatizar processos para reduzir a gestão manual sobre erros de outros times.  
  
**Monitoramento e relatórios técnicos**  
A criação de um monitor para o orquestrador visa mitigar 3 erros não determinísticos. O relatório de testes agora inclui análises generativas avançadas com planejamento para Integração Contínua.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Estruturar refluxo de dados: Desenvolver estrutura para gerenciar o refluxo de mudança de dados. Implementar estratégia de bloqueio na aplicação e consulta síncrona para garantir consistência.
  - \[Renato Filippelli\] Atualizar documentação de filas: Atualizar a documentação das filas. Solicitar ao Claudinho que escreva o texto macro.
  - \[The group\] Monitorar timeout de veículos: Acompanhar o erro de timeout na análise de veículos após a alteração de políticas feita pela equipe de risco.
  - \[Renato Filippelli\] Investigar falha de validação: Investigar erro em inspection skip validation que está travando o processamento. Analisar o chamado aberto para a equipe de risco sobre variáveis ausentes.
  - \[Mateus Alcova\] Revisar material de filas: Revisar o material sobre filas que foi atualizado.
  - \[Marcelo Rodrigues (Marcelinho)\] Validar relatório com Tati: Apresentar o relatório de testes para Tati para definir ajustes necessários.

  
  

### **Detalhes**

  - **Relatório de Pressure Test e Verificações Iniciais**: Renato Filippelli, Marcelo Rodrigues (Marcelinho), e Mateus Alcova iniciaram a reunião discutindo o progresso do relatório de pressure test. Marcelo Rodrigues (Marcelinho) confirmou que já existe uma versão inicial do relatório que está passando por refinamento, a qual já identifica cenários de teste não cobertos por meio de uma análise combinatória ([00:01:19](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.fs18w4zdcs25)).
  - **Fluxo de Mudança de Dados na Low Application**: Marcelo Rodrigues (Marcelinho) abordou a implementação do refluxo para mudança de dados na Low Application. A estratégia envolve a criação de um indexador eficiente para monitorar alterações de ativos. Marcelo Rodrigues (Marcelinho) ressaltou que depender apenas de eventos assíncronos é insuficiente, sendo necessário implementar um mecanismo de travamento (lock) na Low Application para evitar que contratos sejam gerados caso ocorram mudanças simultâneas, exigindo uma validação síncrona ([00:04:30](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.xetodz1oqdqg)).
  - **Desafios Técnicos na Sincronização e Bloqueio**: O grupo debateu a melhor estratégia para rastrear alterações de versão de ativos ou pessoas. Renato Filippelli sugeriu que a Low Application deveria comparar as versões em vez de apenas ouvir eventos. Marcelo Rodrigues (Marcelinho) expressou preocupação com a performance e a alocação de threads no servidor web, argumentando que endpoints síncronos poderiam causar gargalos se demorassem muito. Eles concluíram que a solução ideal provavelmente combina sinais assíncronos para processamento e uma verificação síncrona obrigatória antes da geração do contrato ([00:06:29](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.15c415r0ye8x)).
  - **Sinalização do Pressure Test**: Quanto ao mecanismo do pressure test, Marcelo Rodrigues (Marcelinho) esclareceu que o foco está em como o sinal de avaliação chega ao orquestrador. Eles consideram necessário tanto o processamento via eventos durante a execução quanto uma avaliação síncrona final para garantir a integridade do processo ([00:12:04](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.qbgailkom166)).
  - **Melhorias na Documentação e Logs**: Marcelo Rodrigues (Marcelinho) propôs alterar os monitores para exibir descrições em português, em vez de inglês, e incluir links diretos para troubleshooting. O objetivo é facilitar a análise de logs e fornecer contexto para pessoas sem conhecimento técnico sobre os processos ([00:12:53](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.x8cvl9u34m14)).
  - **Gestão de Filas e Timeouts**: Mateus Alcova mencionou a necessidade de documentar o processamento da Dead Letter Queue (DLQ). Além disso, Mateus Alcova informou que a equipe de P Risk aumentou o timeout para a análise de veículos de 12 para 22 segundos, destacando a importância de monitorar esse ajuste para garantir a estabilidade do sistema ([00:14:05](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.tk5iub6gr97)).
  - **Identificação e Solução de Erros**: Os participantes discutiram erros atuais no ambiente de produção. Uma feature flag específica da Zapi está impedindo o avanço de leads na etapa de formalization analysis, e Renato Filippelli está investigando o caso. Adicionalmente, foram reportados erros persistentes na inspeção de skip validation e um erro referente às "minhas variáveis" no mecanismo de risco, que Marcelo Rodrigues (Marcelinho) explicou ser causado por requisitos de saída obrigatórios ([00:15:49](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.cjokimsuk2ot)).
  - **Governança de Equipe e Responsabilidade**: Houve uma discussão sobre a dificuldade de governança, com Renato Filippelli e Marcelo Rodrigues (Marcelinho) expressando frustração por terem que atuar como "babás" de outros times, monitorando canais e abrindo chamados para erros que deveriam ser geridos pelos responsáveis. Embora estejam realizando esse trabalho manualmente, eles buscam automatizar processos e incentivar a maturidade dos outros times ([00:19:17](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.yqzlfz3nskwn)).
  - **Monitoramento do Orquestrador**: Mateus Alcova e Marcelo Rodrigues (Marcelinho) acordaram sobre a necessidade de criar um monitor para o application orchestrator após a identificação de três erros de não determinismo no Temporal. As instâncias problemáticas foram descartadas e o ajuste está sendo integrado em produção ([00:21:40](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.78xhxms5wz0h)).
  - **Estrutura e Funcionalidades do Relatório de Pressure Test**: Marcelo Rodrigues (Marcelinho) apresentou os detalhes do relatório de pressure test, que inclui visões de negócio e técnicas, com glossários para leigos. O relatório detalha a execução passo a passo, a análise combinatória e uma suíte generativa adversarial que verifica regras, como a prevenção de abertura de tarefas antes de suas dependências ou após o encerramento da esteira. O sistema também permite o uso de "seeds" para tornar os testes randômicos reproduzíveis ([00:22:47](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.okrscptuclvd)).
  - **Visão Executiva e Entrega Futura**: Sobre a entrega futura dos relatórios, Marcelo Rodrigues (Marcelinho) explicou que, embora hoje sejam gerados via comando make, a intenção é integrá-los ao CI. O relatório atual já fornece uma visão clara do que está sendo testado e quais cenários faltam. Marcelo Rodrigues (Marcelinho) planeja revisar o material com Tati para alinhar melhorias e garantir que o contexto de negócio esteja documentado ([00:27:27](https://docs.google.com/document/d/1h63zscRk7XbOLHbx6oxb_CXTp3SGpQdFjmrKj2KXpKE/edit?ouid=108913238464406425154#heading=h.x4xpnti5o7gg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rS-Av-pYi3_QNmFQN08oDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **core-component- tech alignment - Transcrição**

### **00:01:19**

  

**Renato Filippelli:** Hello.

**Marcelo Rodrigues (Marcelinho):** É

**Renato Filippelli:** Beleza.

**Marcelo Rodrigues (Marcelinho):** bem monte de ajuste lá nos relatórios. Tá saindo aí.

**Mateus Alcova:** E aí, pessoal? Bom

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renato Filippelli:** Bom dia.

**Mateus Alcova:** dia,

**Renato Filippelli:** Querem ver o áudio da maré? Não, não. Pera aí, deixa eu ver. Yeah.

**Marcelo Rodrigues (Marcelinho):** ficar gravado aí, mano. M.

**Renato Filippelli:** Boa. Bom, vocês têm algum ponto para trazer? Pessoal, eu sinceramente acho que na segunda eu fico muito tempo sem pensar no trabalho. Eu não deixei nada anotado pra gente falar

**Mateus Alcova:** Tá certo, mano. Pensando aqui

**Renato Filippelli:** aqui.

**Mateus Alcova:** também.

**Marcelo Rodrigues (Marcelinho):** É pior que eu também. O meu foco aqui tá sendo essas coisas aí também do pressure test.

**Renato Filippelli:** Pressure test.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Verdade, Marcelinho. Como que tá isso aí? Tá aí,

  
  

### **00:04:30**

  

**Marcelo Rodrigues (Marcelinho):** tá aí o relatório já aqui, ó. Já temos um relatório já versão inicial e só refinando agora.

**Mateus Alcova:** ó.

**Marcelo Rodrigues (Marcelinho):** Inclusive o relatório ele já mostra até o que não está coberto,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** cara. Ó que legal o que o teste tá falhando, tá faltando fazer, né? de teste,

**Mateus Alcova:** Que legal,

**Marcelo Rodrigues (Marcelinho):** ele já faz a análise combinatória e vê,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** ó, esse cenário que não foi nem testado.

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Eh, deixa eu pegar aqui. Eh, mas a ideia é que eu vou começar também essa semana a ver que nessa até o final dessa semana tem que fechar aquele eh, refluxo por mudança de dados. Então eu vou pensar bastante nessa estrutura aí,

**Mateus Alcova:** Так.

**Marcelo Rodrigues (Marcelinho):** né? Eu tava pensando em algo na low application pra gente ter um indexador eficiente do que que mudou, né? Então quando você altera um dado, por exemplo, a gente vai eh criando conforme vindo, vai chegando a necessidade, né?

  
  

### **00:05:29**

  

**Marcelo Rodrigues (Marcelinho):** Então, por exemplo, ah, agora é só de asset, tá? Mas Low Application vai escutar o evento de asset, ela vai ver se tem uma L application relacionada, aquele asset que mudou, e ela vai emitir um evento falando: "Olha, tive uma mudança aqui. Eu vou vou ver melhor esse cenário, porque que acontece? Eh, o evento não é suficiente porque ele é assíncrono, né? Quando a gente chega ali que a gente quer validar, por exemplo, eu não posso, em hipótese alguma rodar a avançar na esteira, eh, tipo gerar o contrato se eu tive uma mudança nesse meio tempo. Então, a gente precisa ativamente meio que fazer, acho que são duas coisas em um que a gente vai ter que pensar, né? Dá o lock de alguma forma no L application, fala: "Olha, a partir daqui você não pode mexer em nada". Ela entra nesse estado de lock, aí o orquestrador vai lá e consulta sincronamente. E aí teve mudança? Teve? Ah, não teve. Dessa forma a gente consegue garantir isso.

  
  

### **00:06:29**

  

**Mateus Alcova:** Nossa\!

**Marcelo Rodrigues (Marcelinho):** Então é tipo end point de consulta e não só evento. É um end point que você vai ativamente pergunta: "Olha, da versão, eu tô com essa versão aqui, ó, para essa mesmo que teve alteração aí no meio, teve uma mudança especificamente de asset, por exemplo. E aí algum handp que responda isso pra gente? Quais são as mudanças daqui? Na verdade, ele ele vai responder, né? Entre a versão 5 e 7, qual é a qual é a mudança aí que vocês têm? Ah,

**Mateus Alcova:** про

**Marcelo Rodrigues (Marcelinho):** teve mudança disso. Tô pensando algo

**Renato Filippelli:** Marcelinho, eu acho que pensando no mesmo problema que a gente tem com Person, eh,

**Marcelo Rodrigues (Marcelinho):** sentido.

**Renato Filippelli:** talvez uma estratégia mais interessante seria não ser tão inteligente assim de ficar ouvindo eventos de assets, mas a LAP entender se teve um a L application entender se teve mudança da version a partir daí ele ele direcionar para um talvez para uma análise de um orquestrador, sabe? Então o caminho assim, tipo, em vez de a gente ler os lister, né, de assets para todos os assets e a low application fazer o filtro,

  
  

### **00:07:29**

  

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** eh, talvez a entrada, né, desse o gatilho seria comparar as versions. A LAP tem uma inteligência de comparar das versions que estão sendo alteradas se teve alteração de version de um de um objeto. Então,

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Renato Filippelli:** podendo ser assets ou podendo ser person.

**Marcelo Rodrigues (Marcelinho):** não, eu confundi. Não faz sentido nem escutar esse evento lá. Mas o que que eu pensei, tá?

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** Eu acho que eu eu pensei também nessa hipótese da gente comparar uma com a outra, só que não vai ser tão simples, porque a gente vai ter que conhecer cada detalhe de cada mudança, entendeu? Aí eu vou ter que saber todos os nós da

**Renato Filippelli:** acho que é você você diz de saber só para

**Marcelo Rodrigues (Marcelinho):** lata.

**Renato Filippelli:** saber a versão.

**Marcelo Rodrigues (Marcelinho):** É porque assim, por exemplo, para asset, eu acho que é mais tranquilo, né? manter esse tracking. Eh,

**Renato Filippelli:** para person também, porque é um recurso flora em teoria, né? Acho que você tá dizendo que são os atributos soltos da Lap,

  
  

### **00:08:29**

  

**Marcelo Rodrigues (Marcelinho):** e exato.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Os atributos soltos, sabe?

**Renato Filippelli:** Ah,

**Marcelo Rodrigues (Marcelinho):** Eu não

**Renato Filippelli:** mas eu acho que, tipo,

**Marcelo Rodrigues (Marcelinho):** se

**Renato Filippelli:** a base de comparação e teoria não muda a versão anterior com a nova, ter que fazer um merge, um DIF, né?

**Marcelo Rodrigues (Marcelinho):** de qualquer forma ter que fazer, né? É que minha preocupação é essa,

**Renato Filippelli:** Ah,

**Marcelo Rodrigues (Marcelinho):** porque imagina o quanto que vai custar isso ali na hora, entendeu? Já pensei em deixar indexado isso.

**Renato Filippelli:** é o que que eu vejo que talvez derivar para uma fila isso aí não não atrapalha.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Yeah. o processo eh da API de atualização, né, e derivar para uma fila,

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Renato Filippelli:** fazer esse

**Marcelo Rodrigues (Marcelinho):** Verdade. É, aí é que a treta quando a gente coloca o negócio assíncrono,

**Renato Filippelli:** processamento.

**Marcelo Rodrigues (Marcelinho):** aí a gente vai ter que barrar depois lá no final, porque em algum momento a gente vai ter que fazer esse SC.

  
  

### **00:09:16**

  

**Marcelo Rodrigues (Marcelinho):** Eu não posso gerar o contrato enquanto eu não tiver certeza da comparação. Você já processou todas as filas para essa LAP? Aí vai ter essa treta.

**Renato Filippelli:** Talvez o orquestrador tem que esperar essa resposta, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Ou ele se para esse processo,

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Renato Filippelli:** talvez.

**Marcelo Rodrigues (Marcelinho):** Talvez até ele ele ser um syn ali ou um end point dedicado ali para isso. É que o ruim do end point é que ele vai alocar coisa. Vou ter que pensar direitinho nisso daí. End point não é a melhor solução para coisas que demoram muito tempo,

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** porque você aloca uma fatiazinha da trad do web server lá. O web server ele tem lá, vamos supor 10 sete trads na entrada. Na verdade, ele o cara que responde o web server, ele é bem rápido, né? Ele é meio vai e imagina como fosse singleão mesmo, tipo uma trad, né? Ele vai processando rapidinho e aí ele bota uma fila em memória e essa fila em memória ela vai disparando para alguns workerzinhos que aí sim tem várias trads.

  
  

### **00:10:16**

  

**Marcelo Rodrigues (Marcelinho):** Então você tem lá aquela, você abrir lá o coiso do spring, né? Tem acho uma set, né? Geralmente que ele abre. E aí você tem que ser rápido ali. Se você tá alocando muito tempo ali, esperando a comunicação com a outra, você tá alocando uma dessas sete trades aqui, ó, para trabalhar nisso, entendeu? Por isso que é ruim trabalhar coisa simpl assim dessa forma, mas de

**Renato Filippelli:** É, eu eu vejo essa operação assim falando de application não tão pesada. De fato, ela vai ter que fazer,

**Marcelo Rodrigues (Marcelinho):** boa.

**Renato Filippelli:** tipo, fazer um select na version atual e version anterior e a partir de texto puro fazer alguma comparação. Eu acho que é mais complexo a gente definir a regra de fato, mas a execução acho que não é tão custosa,

**Marcelo Rodrigues (Marcelinho):** Mas é que vai ter,

**Renato Filippelli:** sabe?

**Marcelo Rodrigues (Marcelinho):** não é uma versão necessariamente. Quando você chegar lá na frente, pode ser que a última versão registrada da LAP que eu tinha o meu tracking foi a versão CCO e a pessoa fez mais cinco alterações, por exemplo. Aí eu vou ter que ter um delta de cinco.

  
  

### **00:11:12**

  

**Marcelo Rodrigues (Marcelinho):** Então vou ter que passar a versão a versão vendo o que que você mudou,

**Renato Filippelli:** Tá,

**Marcelo Rodrigues (Marcelinho):** o que que você mudou, que você mudou. Você

**Renato Filippelli:** tá, entendi.

**Marcelo Rodrigues (Marcelinho):** mudou.

**Renato Filippelli:** Não é tipo um antigo pro novo, pode ser N, né, no caminho.

**Marcelo Rodrigues (Marcelinho):** Isso pode ser N. E ficar recomputando cada coisinha também acho que não vai ser eficiente,

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** né? Por isso que acho que a gente escolheu um marco assim, olha, vai assinar o contrato agora, tá? vai assinar, eu mando um sinal lá de bloqueia a lap agora, ninguém pode mexer nessa parada, a gente já garante isso. E aí, nesse tempo, a gente já aciona esse cara para ir computando. Aí esse cara computa, vê o que que mudou e a gente faz a verificação lá, porque não adianta, a gente vai ter que fazer esse forque aí, né, o negócio. Beleza, tudo assíno, lindo, maravilhoso. Só que agora não tem jeito, a gente vai ter que fazer um negócio aqui para garantir que não teve alteração, né?

  
  

### **00:12:04**

  

**Marcelo Rodrigues (Marcelinho):** E aí tem essa duor. a dualidade, né? Tem que pensar direito, né? É um mundo de coisas ali para pensar, né? Sobre esse assunto, né? Isso que é meio complicado. Mas do pressure test é mais pelo sinal,

**Renato Filippelli:** Mhm.

**Marcelo Rodrigues (Marcelinho):** né? E como que vai ser feito isso. Olha, teve um sinal, eh, então não é nem pensar tanto nesse mecanismo de bloqueio, apesar de me preocupar, esse mecanismo de bloqueio é mais focar em como que esse sinal chega no orquestrador. É que uma coisa impacta na outra também, né? Se a gente for falar, ó, o sinal vai chegar por evento, é um jeito. Mas se a gente for falar, olha, agora nesse momento, eu vou precisar fazer essa avaliação, é outro jeito. E acho que a gente vai ter que fazer os dois mecanismos, né? Um que é tipo, tá no meio do processo, tá chegando o evento aqui. Opa, vou chamar de novo.

  
  

### **00:12:53**

  

**Marcelo Rodrigues (Marcelinho):** Já para adiantar a parada aí, roda de novo lá.

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Só que no final, quando chegar lá, como você tá chegando esses eventos assíncronos, aí eu vou lá e rodo de novo. E aí de forma síncrona, né? Tipo, parei o processo e é isso. Eu tenho que intergelhar direito isso.

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** Eu acho que essa hã Ah, outra coisa, lembrei, eh, eu fiz uma proposta ali de uma mudança, cara, para pra gente trocar os monitores para escrever em português ao invés de inglês,

**Renato Filippelli:** Mhm.

**Marcelo Rodrigues (Marcelinho):** porque a gente tá atuando aqui, é mais fácil fazer em português mesmo, né? A gente não tem nenhum time internacional, né?

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** E a gente colocar na descrição o links já direto paraa coisa. Então, quem não tem contexto, já tem uma breve explicação do que tá rolando e já tem links ali que você clica e já abre lá no trouble shooting. Isso me ajudou também, porque putz, aí eu tenho que navegar, clicar lá, achar onde que tá o PM.

  
  

### **00:14:05**

  

**Marcelo Rodrigues (Marcelinho):** Esse daí você bota, você clicou ali dentro, cria cinco links lá, né? Ele já manda o filtro certinho lá do log. Então você só abre, olha o log e já consegue entender o que tá rolando.

**Renato Filippelli:** Boa. Ja.

**Marcelo Rodrigues (Marcelinho):** Mas no futuro talvez a gente nem precise usar isso, né? E se apropriar for ler, né? Da fase via MCP.

**Mateus Alcova:** Boa. Ah, deixa eu ver que dá para trazer aqui também. Eu acho que tem um ponto lá, né, da DLQ, né, de tá reprocessando, né, Renato. Talvez é mais ver isso como vai ficar também pro próximo sniper. Eh, documentar esse processo, talvez.

**Renato Filippelli:** Sim.

**Mateus Alcova:** esse ponto o pessoal lá de ã P Risk o eh subiu a na parte de políticas ali de autoecity, né? Eh, principalmente do veículo, análise do veículo, eles subiram o pouco o timeout ali de partir de 12 para 24. E aí seria bom a gente estar de olho também nessa parte. 24 22. Desculpa, não tem que consultar aqui para rever.

  
  

### **00:15:49**

  

**Mateus Alcova:** Seria bom a gente acompanhar para ver se deu tudo certinho.

**Marcelo Rodrigues (Marcelinho):** Boa. E teve um caso a mais, né, que você pegou lá, né, Renato, que é a Zapi, né, que tava

**Renato Filippelli:** É, eu não sei, eu não tô acompanhando de perto esse Zap aí, que processo que é esse,

**Marcelo Rodrigues (Marcelinho):** zoando.

**Renato Filippelli:** mas o pessoal ligou, acho que na sexta alguma feature flag de consultar alguma coisa de asset desapei e tá com erro também, mas eu abri uma trad ali pra gente tentar identificar esse caso.

**Marcelo Rodrigues (Marcelinho):** Aí ele tá impactando que o lead não avança na esteira por causa disso, esse lead com essa especificidade aí.

**Renato Filippelli:** Ele tá parando em formalization análisis, tá dando erro no processamento da mensagem. A regra como bate em assets, né? Ele tá travando ali, não tá processando o resultado da política.

**Marcelo Rodrigues (Marcelinho):** Entendi. Sì.

**Renato Filippelli:** A gente começou a reunião. É, em teoria rodei aqui. Será que não rodei o redrive? Deixa eu tentar de novo. Mas eu vou pegar o seu docum.

  
  

### **00:17:02**

  

**Renato Filippelli:** Ã, saiu. Oxe,

**Marcelo Rodrigues (Marcelinho):** У

**Renato Filippelli:** sei lá. Eh, eu vou pegar seu documento, Mati, nem eh para eu atualizar a parte das filas, eu vou pedir pro Claudinho montar um texto. Acho que fica mais fácil ali de pelo menos macro,

**Mateus Alcova:** Beleza,

**Renato Filippelli:** a gente vai direcionando os pontos e vai entrando no detalhe cada vez que a gente for avançando.

**Mateus Alcova:** tá bom? Eh, bom,

**Renato Filippelli:** M.

**Mateus Alcova:** deu eh foi resolvido o erro em eh deixa eu ver aqui, pera aí. na etapa de ownership validation, né, do do veículo. Não, aparentemente hoje, deixa eu ver ontem. É, ontem ocorreu um caso só de erro, então tá bem consistente. É, esse um caso aqui é cara, esse negócio de time out é complicado, né? Mas o que tá travando agora, pelo que eu tô vendo aqui na dashboard, é um inspection skip validation.

**Renato Filippelli:** É, tá dando erro.

**Mateus Alcova:** E ele entendi.

**Renato Filippelli:** Eu até abri um chamado ali também para F ris Risk. Tá dando erro de minhas variáveis lá no no D.

  
  

### **00:18:27**

  

**Marcelo Rodrigues (Marcelinho):** Vixe,

**Mateus Alcova:** Eh,

**Renato Filippelli:** Não, aí eu não sei que que pode ser.

**Mateus Alcova:** ah, tá.

**Marcelo Rodrigues (Marcelinho):** minhas variáveis tá dando de novo é mão usada do de motores para estacionar na

**Mateus Alcova:** Eh,

**Renato Filippelli:** Eh, qu

**Marcelo Rodrigues (Marcelinho):** mão.

**Mateus Alcova:** nossa,

**Marcelo Rodrigues (Marcelinho):** Minhas, é porque que acontece o driver lá obrigado ter um driver,

**Mateus Alcova:** velho.

**Marcelo Rodrigues (Marcelinho):** minhas variáveis como saída, pelo menos tem que sempre sempre ter um output que é justamente para falar,

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** você aprovou, reprovou e acho que eles mexeram alguma coisa aí de novo usou isso aí.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** A gente teve esse problema aí da outra

**Mateus Alcova:** Caraca, que

**Marcelo Rodrigues (Marcelinho):** vez.

**Renato Filippelli:** Deixa eu marcar a galera então, que talvez pode começar.

**Mateus Alcova:** f\*\*\*.

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** Eh, deixa eu ver quem que eu marco. Risk

**Mateus Alcova:** É, pelo que pelo que eu pude ver, o sniper tem que tá bem de olho nesses erros aí. Tá criando tickets para plataformas, né?

  
  

### **00:19:17**

  

**Marcelo Rodrigues (Marcelinho):** Então, mas sabe que é o pior,

**Renato Filippelli:** é um orquestrador.

**Mateus Alcova:** para cri.

**Marcelo Rodrigues (Marcelinho):** cara? Sabe qual o pior?

**Renato Filippelli:** É um Achei que você ia falar outra

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** É que a gente é babá da galera porque tem um radar lá

**Renato Filippelli:** coisa,

**Marcelo Rodrigues (Marcelinho):** dentro.

**Renato Filippelli:** babá.

**Mateus Alcova:** Oh louco.

**Renato Filippelli:** Foi mal, a minha mente tá acelerada já de manhã.

**Marcelo Rodrigues (Marcelinho):** A gente é babar da galera lá, cara. Tem que ficar pegando na mão. Eles têm um canal lá que fica alertando, cara. Deixa eu ver se eu eu lembro que me colocaram nesse canal aí. Deixa eu ver onde que tá aqui agora. Só que o pessoal, tipo, nem olha, sabe? Fica lá dando erro. Tem um monte de coisa de benefits lá que vira e mexe da Eva. Ninguém fala nada. Ixe, que eu não lembro agora aqui.

  
  

### **00:20:20**

  

**Marcelo Rodrigues (Marcelinho):** É, enfim, não tenho aqui o Mas o pessoal não olha o grupo lá. Esse é o problema. Aí a gente tem que ficar empurrando aqui

**Mateus Alcova:** Tem que ficar criando chamado aqui do nosso lado. Faz parte.

**Marcelo Rodrigues (Marcelinho):** desse jeito aí. É, o jeito é se tiver muito trabalho ali, cara, a gente coloca um alerta ali e fala: "Olha, rouba motores, mas abrir item

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** aí".

**Renato Filippelli:** acho que assim,

**Mateus Alcova:** Ah.

**Renato Filippelli:** o a gente de fato vai ter que fazer manual e automatizando aos poucos para melhor pra gente, mas aí não, acho que essa parada de de os times ficarem responsáveis, a Yeah. consegue tentando conversar em paralelo, sabe? Mas, infelizmente quando acontece eh dói assim, eu entendo que deveria ser responsabilidade deles, mas muitas coisas a gente ainda não tem essa essa maturidade, sabe? Por exemplo,

**Marcelo Rodrigues (Marcelinho):** é que é um processo de governança.

**Renato Filippelli:** erro de cri erro de erro de crio assim, né, do da política, cara, eles mostram quando a gente abre chamado e fala que tá com erro, eles mostram, ó, tá dando erro desde as 9 da manhã, tá?

  
  

### **00:21:40**

  

**Renato Filippelli:** E aí, tipo,

**Mateus Alcova:** Hm.

**Renato Filippelli:** a gente precisou abrir um chamado para avisar eles, mas eles tinham monitor que de fato já tava com erro. Eu não, é isso que é meio estranho ainda, mas fechou, galera. Acho que por hoje é isso. Vamos, eu vou atualizar o o seu material lá, Mat, que agora ficou seu, tá? Quem quem pega é o Aí eu vou eu

**Mateus Alcova:** material do mate.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** Beleza. Eh,

**Renato Filippelli:** aviso para vocês darem uma revisada.

**Mateus Alcova:** fechou. A gente vai criar um monitor também, né, Marcelinho, do application orchestrator, né? Porque deu um erro lá no temporal de três erros de não determin, né, reception lá.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** E aí a gente viu que na sexta que eh tava emitindo errado ali pro

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** data do Dog, né, o fazer o monitor funcionar, né, a questão dos logs e tal. Aí mergeando esse ajuste,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** já tem um monitor certinho lá em Prod.

  
  

### **00:22:47**

  

**Marcelo Rodrigues (Marcelinho):** É. E aquele determ não determ acho que foi do que eu esperava mesmo,

**Mateus Alcova:** Aí.

**Marcelo Rodrigues (Marcelinho):** sabe? Que eu subia, falar: "Ah, isso aí vai ser descartado mesmo se der, não vai ter impacto." E realmente pegaram três só pra gente evitar uma fiture flag à toa lá, né? Porque senão ia ter que remover de novo.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Então já manda a senha. E aí só fui lá e encerrei, tá? As instâncias, as lápis estão descartadas, tá tudo certinho.

**Mateus Alcova:** Top. Beleza, galera.

**Marcelo Rodrigues (Marcelinho):** Show. Acho que é isso. Ah, o quer quer ver o relatório rapidinho,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** manda

**Marcelo Rodrigues (Marcelinho):** Ó, essa aqui é a visão detalhada. Ele é determinístico, tá?

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Isso aqui é gerado via código mesmo.

  
  

### **00:23:28**

  

**Marcelo Rodrigues (Marcelinho):** A gente consegue colocar nociais se precisar. Hoje é manualmente gerado. Então aqui, ó, os cenários determiníficos. Eu não sei porque colocou esse nome cenário determínico, mas beleza, porque tudo é determinístico, mas enfim. Ah, é por causa da dos adversariais que não são determinísticos, né? Eh, então é assim, ó. Verificação, isenção de comprov. Então ele traz uma visão mais de negócio, né? Ó. O Incoming skip validation, ele traz esse texto amarrado lá. Ele tem um o dicionário dele ali para o glossário, né, que aí traz para quem não entende tecnicamente o que que é isso, ó, tem a descrição aqui. Então, quando recebe o recusado, beleza, aprovado, passou. Então é que mostra qual que é o cenário. Então dada uma solicitação de empréstimo nova, quando o fluxo avança até verificação de isenção de comprovante de renda lá e o teste registra recusado para essa verificação, então a solicitação termina como concluída.

  
  

### **00:24:31**

  

**Marcelo Rodrigues (Marcelinho):** E aqui o detalhe técnico, ó. Então o que que foi a ação do teste com a reação que foi observada no sistema? Então ele chegou até aquele ponto. Para ele chegar até aquele ponto, ele foi avançando, avançando, ó. Então ele cria o verical, o teste vai lá, cria o verership validation approved. O sistema abre um monte de step paralelo. Aí ele vai completando, tá vendo, ó? E aí no final ele vem aqui, ó, step, tá? Contracting completed onbarding completed que o teste põe. E aí ele verifica o status, a status da lap foi para Dan. Então aqui deu o cenário,

**Mateus Alcova:** Ah, que que da hora,

**Marcelo Rodrigues (Marcelinho):** tá? Ele tem um detalhamento de todo,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** exatamente com todo o cenário que foi aqui na visão técnica e na visão mais de negócio aqui, ó.

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** E aí se tiver falha, ele vai ficar ali, né? Aí você pode filtrar aqui, ó, falha, né?

  
  

### **00:25:24**

  

**Marcelo Rodrigues (Marcelinho):** Ele vai ter coisas aqui, ó. Então, consegue ver. E aqui embaixo é a suí generativa adversarial, que é o a combinação ali, né? Então, essa verificação aqui ela é mais complicada, por isso que ela não tem itens ali. Então, o que que ele verifica, ó? e que tá habilitado lá. O orquestrador não inicia duas vezes a mesma etapa, nenhuma etapa nova é aberta depois do despecho terminal, tipo o encerramento da nova esteira. Você encerrou o líder na nova esteira, não tem mais nenhum nenhuma abertura de tarefa aí e nenhuma etapa é aberta antes de suas dependências. Então você não vai rodar um antes do outro.

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** É isso que ele verifica nesse adversarial. E aí o que que ele olhou? Essa aqui é a lista do que que eles que ele foi, o que que ele fez, né? Então não é uma meta de cobertura porque aqui é randomizado. É um teste randomizado. Eventualmente ele vai testar isso, eventualmente outros, mas ó, ele validou additional date bacin autorization, todos esses daqui, ó, que ele rodou os testes aí tentando fazer essas três avaliações.

  
  

### **00:26:26**

  

**Marcelo Rodrigues (Marcelinho):** E aqui as decisões não validadas, ó, o que que a gente não tem teste hoje? O cálculo do plano de parcela. Então, etapa sem validação de recusa, a gente não colocou cenário de recusa aqui porque o teste aqui eu o teste eu deixei como ele tá hoje. Eu só gerei o relatório. Então o teste hoje não tem a cobertura total mesmo. Ele tá faltando esses daqui. Como ele essa parte do relatório assim, ele é mais parametrizado, né? Algumas coisas ele consegue fazer análise combinatória e consegue ver que tá faltando. E aqui só a configuração aí das coisas, né? Como é que foi? Não. feitas. Aí um negócio legal é que quando isso aqui dá erro no adversarial aqui, é que nem um deu erro, né? Ainda bem. Mas quando dá erro, ele te dá o se, o se do do randômico,

**Mateus Alcova:** Hum. Se testar você.

**Marcelo Rodrigues (Marcelinho):** porque aí você porta esse sed lá para conseguir testar, porque senão é random que precisa você vai ficar testando até achar o erro.

  
  

### **00:27:27**

  

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Às vezes vai dar erro, às vezes não. E aí com o C do Randle R ele tu consegue pegar, tá? E aí tem um outro relatório que é a visão executiva, ó. Beleza? Ó, aqui é uma visão mais sumarizada, tá? Esse aqui é assim, não foi pedido, mas é uma visão que eu acho que seria melhor assim para pra galera entender, sabe?

**Mateus Alcova:** Sim, entendo.

**Marcelo Rodrigues (Marcelinho):** aqui fora aí.

**Mateus Alcova:** Marcelin, eh, como que vai ficar essa questão dos da geração desses reports?

**Marcelo Rodrigues (Marcelinho):** Fal

**Mateus Alcova:** Tipo, talvez como que eles vão ficar você v vai subir isso no link, vai ter um processamento ali, como que como que você pretende,

**Marcelo Rodrigues (Marcelinho):** a pensar ainda nessa entrega.

**Mateus Alcova:** tá?

**Marcelo Rodrigues (Marcelinho):** Eu olhei só assim do ponto de da geração do relatório em si sobre demanda. Então, a princípio, você sobe lá e dá um make, ele vai gerar esse relatório,

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas depois a gente pode colocar no CI,

**Mateus Alcova:** Aham.

  
  

### **00:28:30**

  

**Marcelo Rodrigues (Marcelinho):** só que tem que configurar credencial de um usuário específico, né, para esse sistema.

**Mateus Alcova:** Faz sentido.

**Marcelo Rodrigues (Marcelinho):** Não precisa só evoluir essas coisas.

**Mateus Alcova:** Uhum. Legal.

**Marcelo Rodrigues (Marcelinho):** E a gente vai ver também se faz sentido esse tipo de visão também lá pro pessoal lá, mas aqui traz uma visão de negócio para tranquilizar o pessoal lá sobre isso. Eh, o que que tá sendo testado exatamente? Eh, então, ó, tem, apesar desse texto aqui, ó, isso aqui é gerado e atualizado com um número real, né? Então,

**Mateus Alcova:** Okay.

**Marcelo Rodrigues (Marcelinho):** ó, eh, ele leva ali em 29 etapas, né? Então, el tem essa parte mais explicativa também. E a regra padrão é qualquer decisão negativa encerra a solicitação que é encaminhada para este anterior e nenhuma etapa nova é aberta depois disso. Essa é a regra padrão. E aí tem cinco exceções. Ah, verificação de isenção. E aqui essas daqui estão testadas, ó. Então tão nove conforme esperado e seis não testadas, que é aquele lá que a gente falou, mas o relatório também tá apontando aqui, né?

  
  

### **00:29:31**

  

**Marcelo Rodrigues (Marcelinho):** E são seis itens, ó. cinco aqui e um aqui, ó, de coisas que a gente não tá testando. E aqui é exceção, ó, verificação, isenção de comprovante de renda pelo sistema. Com a decisão recebida de recusada, o que que acontece, ó? Ele abre e coleta. Isso aqui que ficou zoado. Eu só preciso ajustar isso aqui que eu tô vendo agora. Abre e coleta do comprovante de renda. E o que que é abre e coleta, né? Então tem que melhorar só esse texto. Mas é basicamente pede o comprovante de renda pro cliente,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** entendeu? Então tá conforme esperado e assim vai, ó. Então você consegue ter uma visão do que que foi, quais são as regras aqui e e um pouquinho do contexto do negócio, porque o pessoal que tá lá não conhece nenhum negócio, não sabe nem a complexidade que a gente tem. E aqui pelo menos fica documentado, né?

**Mateus Alcova:** Nossa\!

  
  

### **00:30:16**

  

**Marcelo Rodrigues (Marcelinho):** E regra aqui estrutural também, nenh uma etapa que é aquela do adversarial, né? Ó, uma falha técnica nunca encerra a solicitação, nem conclui a etapa. O fluxo aguarda resolver o problema. Foi a única última atualização que a gente fez lá, né? E aqui não foi testado,

**Mateus Alcova:** Ка.

**Marcelo Rodrigues (Marcelinho):** precisa criar. Mas aí depois quando a gente evoluir isso daqui para ser parametrizável, aí esse cara não vai nem mais fazer sentido, porque ele sempre vai ter automaticamente tudo.

**Mateus Alcova:** Olha

**Marcelo Rodrigues (Marcelinho):** É porque hoje o código ele tá testado código a código, assim, tipo linha a linha escrita, né? O disparo do teste em si. E aí ele gera um Jonário que alimenta isso daqui, esses dois relatórios.

**Mateus Alcova:** só, entendi. É com base nos testes até também.

**Marcelo Rodrigues (Marcelinho):** Isso tudo baseado no teste que tá lá. Então que você rodou, ele ele faz um journal, né, que a gente fala, ele fica emitindo, olha, rodei tal coisa, rodei tal coisa, rodei tal coisa.

  
  

### **00:31:16**

  

**Marcelo Rodrigues (Marcelinho):** E aí, com base nisso, você tem um tem um módulozinho ali só de geração de relatório que ele pega isso daí e ele chama o relatório específico do produto. Ah, então quero gerar um relatório de autoec. Ele chama o formatador do relatório de Autoe você consegue ter variações por produto,

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas a endin toda é compartilhada.

**Mateus Alcova:** Que legal.

**Marcelo Rodrigues (Marcelinho):** Mas é isso, acho que esse é uma visão aí. Vou mandar ela também. Não consegui falar com a Tati ainda. Depois eu vou mostrar para ela para ver o que que a gente ajusta daqui. Mas é como essa parte aqui é só a geração do HTML aí é de boa. O contrato do Jon é bem completo, né? Então tem tudo, mas tá tudo na do lá do tá no PR que eu tive que acabei aumentando bastante o PR ficou meio grande, tá? Mas aqui tem todo toda essa parte aí do que acho que já tinha subido antes. É que foram perres anteriores porque ele não tem aqui, mas ele tem o detalhe aqui de como que é. É isso. Acho que é isso.

**Mateus Alcova:** Топ.

**Marcelo Rodrigues (Marcelinho):** Fechou

**Mateus Alcova:** É isso,

**Marcelo Rodrigues (Marcelinho):** só.

**Mateus Alcova:** então. Até já já, galera.

  
  

### **A transcrição foi encerrada após 00:32:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
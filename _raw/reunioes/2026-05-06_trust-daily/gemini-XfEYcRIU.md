# ð Observações  

 mai. 6, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MDZUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?usp=drive_web&tab=t.tv47bwcsu5ci) 

  
  

### Resumo

Reunião abordou fluxos de alertas, status de desenvolvimento e resolução de desafios em microsserviços via migrações.  
  
**Gestão de alertas Serasa**  
Equipe decidiu centralizar alertas no time de Components devido ao alto volume de alarmes falsos. O objetivo é melhorar a eficácia técnica do monitoramento.  
  
**Status de desenvolvimento técnico**  
Desenvolvedores concluíram testes em staging e progrediram em novos microfrontends. Decidiu-se bloquear tarefas obsoletas de mapeamento para priorizar a migração de sistema.  
  
**Desafios de comunicação arquitetural**  
Falhas no roteamento de mensagens exigem migração total para novos sistemas de comunicação. Equipe reforçou necessidade de concluir treinamentos obrigatórios de LGPD.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Mudar Distribuição E-mail: Perguntar a Thiago sobre como mudar a lista de distribuição de e-mail do Serasa, direcionando alertas para a equipe Components.
  - \[Guilherme Malinski\] Organizar Épico: Buscar melhor organização para as tasks e stories dentro do épico de biometria e documentoscopia.
  - \[Gustavo Akira Uekita\] Pesquisar Massa Dados: Verificar no TOC a disponibilidade de massa de dados de documentos de renda e residência para backtest de OCR. Responder a Guilherme sobre a existência da massa de dados para empréstimo.
  - \[O grupo\] Concluir Treinamento: Realizar o treinamento obrigatório de LGPD até a próxima quinta-feira.
  - \[Gustavo Akira Uekita\] Acompanhar Chamado: Fazer acompanhamento do chamado aberto com a equipe Communication. Verificar o progresso sobre a migração de mensagens (Hermes) para T Flex.

  
  

### Detalhes

  - **Discussão Sobre Alertas de Documentoscopia e Biometria**: Erika Miwa Takahama levantou a questão dos problemas de documentoscopia devido ao recebimento de diversos e-mails de alerta da Serasa. Gustavo Akira Uekita esclareceu que os alertas da Serasa são frequentemente alarmes falsos, com apenas cerca de 20 erros no máximo hoje de manhã, e que os problemas reais de frontend geralmente se relacionam com permissão de câmera em \*webviews\* ([00:00:00](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.socz0tcu3h3d)). Luiz Morais notou que os alarmes falsos tornam os e-mails ineficazes, levando a equipe a se acostumar a ignorá-los ([00:02:00](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.msosu2l8st1j)).
  - **Revisão da Responsabilidade e Eficácia dos Alertas**: Luiz Morais sugeriu que a equipe converse com a Serasa para alinhar que os alertas sejam enviados apenas após uma quantidade determinada de erros, e que incluam uma Análise de Causa Raiz (RCA) para maior utilidade ([00:03:01](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.bdvg2eoipyy)). Gustavo Akira Uekita lembrou que a comunicação técnica sobre documentoscopia e biometria agora é responsabilidade do time de \*Components\*, e não mais da equipe atual. A equipe concordou que o grupo de e-mail que recebe esses alertas deveria ser alterado para incluir apenas o time de \*Components\* ([00:04:00](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.q151719axd83)).
  - **\*\*Atualizações sobre Tarefas de Desenvolvimento e \*Spikes\*\*\***: Luiz Morais informou que um membro da equipe (Thiago) precisará realizar uma \*daily\* em outro local, mas que o \*Spike\* de \*feature\* está quase concluído, permitindo o início das tarefas incluídas no último refinamento ([00:04:00](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.q151719axd83)). Gustavo Akira Uekita mencionou que já concluiu os testes em \*staging\* da CAF e os colocou em \*Done\*, embora aguarde a análise do controle de cota de biometria ([00:10:12](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.boij4iomv0bl)). Luiz Morais comentou que criou 36 testes focados em biometria para o \*Spike\* ([00:06:01](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.o4qn2jl8jz9y)).
  - **Esclarecimento de Tarefas e Mapeamento de Documentos**: A equipe discutiu uma tarefa de mapear e documentar a resposta de documentos não estruturados da Serasa, que parecia duplicada ou obsoleta ([00:06:01](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.o4qn2jl8jz9y)). Luiz Morais, Gustavo Akira Uekita e Guilherme Malinski não tinham certeza da necessidade ou propósito da tarefa, mas presumiram que poderia se referir a documentos estruturados. A decisão foi pausar e bloquear a tarefa para focar na migração, até que pudessem esclarecê-la com Henrique ([00:09:13](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.gj5trf5bi6xp)).
  - **Organização de Épicos e Dúvidas sobre Massa de Dados para Teste**: Luiz Morais agrupou as \*tasks\* de biometria e documentoscopia em um único épico, mas encontrou dificuldades ao tentar dividi-las em \*stories\* ([00:10:12](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.boij4iomv0bl)). Guilherme Malinski expressou a necessidade de realizar um \*backtest\* de OCR com a Bruna, mas notou a falta de documentos de renda e residência no \*Docum\* para uma grande massa de dados. Gustavo Akira Uekita se comprometeu a verificar se existe alguma massa de dados disponível por tipo em \*Docum\* para auxiliar nos testes ([00:11:22](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.7av9c94x716w)).
  - **Progresso em Microfrontend e Desafios de Arquitetura**: Gustavo Akira Uekita iniciou o trabalho na criação do novo microfrontend (MF), tendo concluído o \*setup\* inicial, mas encontrando um pequeno \*bug\*. Luiz Morais alertou sobre a necessidade de cuidado com a documentação do B D S para evitar a implantação em produção sem o devido processo. Gustavo Akira Uekita considerou a capacidade de implantar diretamente em produção um erro de arquitetura, enquanto Luiz Morais reconheceu o gerenciamento em \*monorepo\* como um desafio ([00:13:14](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.acqonviq61qj)).
  - **Problema de Comunicação com o Cliente (Home)**: Gustavo Akira Uekita relatou uma preocupação do time de Home sobre a mudança nas mensagens de comunicação, que, em vez de irem para o T Flex (o novo padrão), estão sendo roteadas pelo antigo método \*Mor Communication\* ([00:14:26](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.kmqq5kdnanwz)). Isso ocorre porque o \*Hermes\* (o método utilizado) está fora do padrão atual, resultando em históricos separados e confusão para a operação e os clientes. Gustavo Akira Uekita abriu um chamado para o time de \*Communication\*, mas acredita que a solução definitiva será a migração total para o novo sistema, descontinuando o \*Hermes\* ([00:15:49](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.37fqebte9t50)).
  - **Lembrete de Treinamento de LGPD**: Gustavo Akira Uekita lembrou a todos sobre o treinamento obrigatório de LGPD, que tem como prazo a próxima quinta-feira. A equipe brincou sobre o costume de deixar tarefas para a última hora, mas a conclusão foi que não se deve esquecer de realizar o treinamento ([00:18:33](https://docs.google.com/document/d/1SJlll5QvIw9x5H0gIVMG6vkOyAtyKrmINWHXfEYcRIU/edit?ouid=108913238464406425154#heading=h.y12lyn6ui9hy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=F3bh7NQ2Yz7mfNG9aQWhDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 6 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** Bom, tudo bem?  
**Erika Miwa Takahama:** Tudo bom vocês?  
**Gustavo Akira Uekita:** Bom, eh,  
**Erika Miwa Takahama:** Tá rolando o problema de documentoscopia? Tá rolando o problema?  
**Gustavo Akira Uekita:** quer o qu problema de documentoscopia  
**Erika Miwa Takahama:** Não, por não só porque eu tô recebendo um monte  
**Gustavo Akira Uekita:** component?  
**Erika Miwa Takahama:** de e-mail da Serasa hoje de manhã.  
**Gustavo Akira Uekita:** Ah, tá.  
**Erika Miwa Takahama:** É aí, aí o Lucas tava fazendo uma reunião com ele agora, ele falou que tava rolando algum problema. Aí eu falei: "Putz, deve ser esses e-mails que eu tô recebendo então". E aí ele falou que ele não tá recebendo esses e-mails. Eu falei: "Ué, por que que eu tô recebendo?"  
**Gustavo Akira Uekita:** são eh são duas coisas diferentes, eu acho. E provavelmente o que tá chegando nes deve ser algum problema de frontend,  
**Erika Miwa Takahama:** Ah.  
**Gustavo Akira Uekita:** deve ser alguma coisa com relação permissão de câmera, que eu tava conversando com Gabriel essa semana tá rolando muita coisa de web viw. principalmente lá para time de benefícios, né, que eles têm que a web viw tem problemas com permissão, né, de câmera, etc.  
   
 

### 00:02:00

   
**Gustavo Akira Uekita:** ter algumas limitações. Isso dificulta bastante noss a nossa vida em produção.  
**Erika Miwa Takahama:** Se  
**Gustavo Akira Uekita:** E o das serasa às vezes tem uns uns alerta falso. Eh, tipo, hoje de manhã não teve tanta coisa, tipo, ah, foi sei lá,  
**Erika Miwa Takahama:** Ótimo.  
**Gustavo Akira Uekita:** uns 20 erros no máximo. Ontem, ontem à noite teve alguns problemas com Sero, mas aí e também não é tanta coisa assim, mas por causa que o volume de noite é bem abaixo do que o volume de manhã de  
**Erika Miwa Takahama:** Gente,  
**Gustavo Akira Uekita:** tarde.  
**Erika Miwa Takahama:** para que que serve então esses e-mails se está dando nome falso?  
**Gustavo Akira Uekita:** Às vezes eles dão um alarme correto, às vezes dão um alarme falso porque, tipo, é,  
**Erika Miwa Takahama:** Galera louca.  
**Gustavo Akira Uekita:** são poucos erros. É que a gente reclamou tanto que eles não davam mensagem nenhuma, que eu acho que eles qualquer mensagem é mensagem.  
**Erika Miwa Takahama:** que é mensagem, então, toda mensagem.  
**Luiz Morais:** É, nem é falso, acaba não sendo muito efetivo,  
**Erika Miwa Takahama:** Entendi.  
**Luiz Morais:** né? Não tem muita utilidade.  
   
 

### 00:03:01

   
**Luiz Morais:** A gente, nós estamos,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** nós estamos nos acostumando a ignorar, né?  
**Gustavo Akira Uekita:** é esse é o  
**Luiz Morais:** Foi uma coisa para eles, foi uma coisa para eles mostrarem.  
**Gustavo Akira Uekita:** problema.  
**Luiz Morais:** Ó,  
**Erika Miwa Takahama:** Jesus.  
**Luiz Morais:** nós estamos vendo aqui porque a gente tava reclamando que ele não tava reagindo. Eu não sei se vocês estão vendo agora colocar no automático, eles não estão vendo, mas realmente é uma coisa que daqui a pouco vai ficar só para atrapalhar, eu  
**Erika Miwa Takahama:** É obsoleto, né? Vou vou até desligar as notificações desses e-mails assim,  
**Luiz Morais:** acho.  
**Erika Miwa Takahama:** porque era hoje de manhã, sei lá, 7, 8 horas da manhã, recebendo um monte de e-mail. Eu falei: "Gente, que isso? Nem comecei a trabalhar eu recebendo esses m de e-mail".  
**Gustavo Akira Uekita:** Ah, ontem à noite também.  
**Luiz Morais:** Eu acho que é válido a gente com Eu acho que é válido a gente conversar com eles, talvez. alinhar que eles mandem certo a partir de determinada quantidade de erro e mande um RCA para ser mais útil, porque do jeito que tá é como se só tivesse mostro para inglês ver,  
   
 

### 00:04:00

   
**Gustavo Akira Uekita:** É, é o o único,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** a única questão, né, pessoal, que tecnicamente quem faz essa comunicação não é mais a gente, é o time de components agora que é responsável por isso. Tanto que se tiver algum problema relacionado a documentoscopia, biometria, é com eles. Agora a gente dá um suporte, mas não necessariamente que a gente é responsável mais,  
**Erika Miwa Takahama:** podia, é, podia mudar, né?  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** Eu acho que o grupo de e-mail que tá recebendo esses alertas assim para ser só eles e tirar a  
**Luiz Morais:** О.  
**Erika Miwa Takahama:** gente  
**Gustavo Akira Uekita:** Tem que até porque só tá sugando meu e-mail.  
**Erika Miwa Takahama:** também.  
**Gustavo Akira Uekita:** Se for ver tem uns 30 últimos dois dias já do Ser sobre essas coisas. Então surge bastante perguntar pro Thago se ele vem  
**Guilherme Malinski:** Bom dia. falando, eu fiquei com vergonha de atrapalhar.  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Tranquilo.  
**Guilherme Malinski:** No.  
**Luiz Morais:** colocou lá no grupo, aquele chat que nós três estamos que ele vai precisar fazer a dela cinco hoje. Ele colocou aqui, já tem uma reunião sobre o fecha e o Spike tá quase finalizado.  
   
 

### 00:06:01

   
**Luiz Morais:** Amanhã acredita que pode começar a atacar as tarefas eh que eu incluí no último refine, imagino que seja desse spike que ele tá falando aqui. A gente tá marcado para hoje uma passagem de conhecimento do orquestrador quem atuei mais, só para passar contexto, na verdade. E é isso.  
**Gustavo Akira Uekita:** Aproveitando já vai aí.  
**Luiz Morais:** Ontem sobre o Spike criei as 36 testes. ouvir para apenas as de biometria, como a gente tinha conversado, preenchir todos os bares com todos os conteúdos, as referências sobre ass, que em outros tempos demoraria muitas horas, mas eu fiz rapidinho com o Claudinho, embora tenha estourado o limite dele. Eh, depois voltando para essa de mapear, puder abrir aí eh aqui, né? Mapear documentos, mapear e documentar resposta. Eh, essa aí eu tirei um tempo vendo documentações para pegar um pouco mais de contexto, porque quando ela foi feita muito rápida, acho que uma, chegou nem duas semanas a implementação da CAS. Eu estava no orquestrador e já não atuei muito nela. Aí depois que vi documentações, fui verificar a questão do tava falando de documentos não estruturados, sem se tá verifiar e tudo levantando. O Aira falou que parece que o o não estruturado já tá mapeado.  
   
 

### 00:07:52

   
**Luiz Morais:** E aí ficou a dúvida se precisa levantar seria o estruturado ou o OCR que não estão aí no Aí você sabe sabe tirar essa dúvida aí ou melhor esperar o Henrique chegar tá falando de não estruturado. Não verif misturando um pouquinho com estruturado, trocandoinha aí.  
**Guilherme Malinski:** O, qual que é o a pergunta? Não  
**Gustavo Akira Uekita:** É,  
**Guilherme Malinski:** entendi.  
**Gustavo Akira Uekita:** basicamente é que ele tá perguntando, ó. A gente já mapeou os os documentos não estruturados, as respostas do fornecedor e a gente e a gente tem essa tarefa aqui de mapear,  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** documentar resposta do acerto, só que tá escrito aqui em cima documentos não estruturados,  
**Luiz Morais:** Não.  
**Gustavo Akira Uekita:** só que a gente já tem isso aqui, a gente já mapeou tanto que isso aqui tá sem pai, tá? Não tem um pai para, não tem um épico para essa tarefa. Eh, então eu acredito que não seja documentos não estruturados se não entrava naquela na no épico da CAF.  
**Guilherme Malinski:** É que ali tá documentoscopia e o não estruturado. Não,  
**Gustavo Akira Uekita:** É.  
**Guilherme Malinski:** eu não sei essa tarefa.  
   
 

### 00:09:13

   
**Guilherme Malinski:** Foi o Henri que escreveu, não sei.  
**Luiz Morais:** Acho melhor deixar Tá pausado aí mesmo, block a gente foca na migração ou tem alguma  
**Guilherme Malinski:** A, mas é, eu não sei o que que é ela. Não faço nem ideia para para que que é isso aí.  
**Luiz Morais:** dependência?  
**Guilherme Malinski:** Documentar o quê? A, a, o spike que a gente fez da do  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** OCR.  
**Gustavo Akira Uekita:** não passou a menor ideia.  
**Luiz Morais:** Resposta. Tu acredita que seja o tipo de retorno  
**Gustavo Akira Uekita:** Eh, deve ser alguma coisa em relação a docum a mapeamentos de  
**Luiz Morais:** deles?  
**Gustavo Akira Uekita:** de fields, né, tipos, quais são os os campos que retornam. Eu acho que é de documentos estruturados, mas assim, eh, não posso dar certeza.  
**Luiz Morais:** Se ninguém lembra disso daí, o que tá precisando disso daí? O que vocês acham? Deixar pausado, focar na migração, quando a gente chegar a gente esclarece e já faz junto com  
**Guilherme Malinski:** Pode deixar pausado aí. Deixa aí. Eu vou ajustar esse aí também. Tá  
   
 

### 00:10:12

   
**Gustavo Akira Uekita:** É que se não e também tá assim,  
**Guilherme Malinski:** sempre.  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** é porque a gente mesmo que a gente quisesse realmente fazer alguma coisa, quando a gente fosse abrir PR, por exemplo, para esse cara aqui, não ia passar.  
**Guilherme Malinski:** Tá bom. Então pode deixar ele bloqueado aí. Quando a gente que voltar a gente pergunta.  
**Gustavo Akira Uekita:** Oh.  
**Luiz Morais:** Falando em época, eu coloquei as tesques biometria e documentoscopia dentro de um único app. Tentei criar stories para dividir as duas, mas tem um bloqueio aí depois, Gu, se você achar uma organização melhor.  
**Guilherme Malinski:** Tá  
**Luiz Morais:** Puxei já essa daí.  
**Guilherme Malinski:** bom.  
**Luiz Morais:** Puxei hoje ainda. Tô iniciando. Tô iniciando  
**Gustavo Akira Uekita:** Boa do que eu acho que era só que foi para  
**Luiz Morais:** ela.  
**Gustavo Akira Uekita:** Doni ontem.  
**Guilherme Malinski:** Isso.  
**Gustavo Akira Uekita:** E da minha parte eu já coloquei para Doni os testes em stagem da CAF, né? Por causa que eu deixei um tempo pro pessoal analisar os os documentos. Qualquer coisa, escrevam os comentários lá nos nas documentações que eu escrevi, mas os testes já foram concluídos, deu tudo certo.  
   
 

### 00:11:22

   
**Gustavo Akira Uekita:** Ã, do controle de cota de biometria. Tô esperando o pessoal dar uma olhada, reagir um pouco. Vou falar  
**Guilherme Malinski:** M. Cara, desse daí do dos testes que você fez no CR,  
**Gustavo Akira Uekita:** aqui.  
**Guilherme Malinski:** eu tenho uma dúvida, mano. Eh, eu tô querendo fazer um back teste com a Bruna para ela mandar uma grande massa lá e a galera validar lá também o OCR do lado deles, tá? Só que eu acho,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** e você vai me confirmar que eu acho que eu dei uma olhadinha já, a gente não tem documento de renda e nem de residência em  
**Gustavo Akira Uekita:** Olha,  
**Guilherme Malinski:** docums,  
**Luiz Morais:** F  
**Gustavo Akira Uekita:** eu posso até pesquisar aqui para te dar uma certeza,  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** mas assim que eu saiba,  
**Guilherme Malinski:** Não tem,  
**Gustavo Akira Uekita:** a maioria dos que eu saiba não tem,  
**Guilherme Malinski:** né?  
**Gustavo Akira Uekita:** mas eu vou dar uma pesquisada aqui,  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** já te e te respondo depois ter a gente tem alguma massa de dados para emprestar.  
**Guilherme Malinski:** Tá, porque lá em alto ia demorar duas semanas para alguém conseguir priorizar para poder puxar esse relatório para mim, essa massa aí de documento.  
   
 

### 00:12:24

   
**Guilherme Malinski:** E não dá para esperar tudo isso. Aí eu ia falar pra Bruna abrir manualmente lá alguns leads, tal e baixar e enviar aquele,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** sabe?  
**Gustavo Akira Uekita:** Beleza. Eu vou dar uma olhada se a gente tem. Eu consigo pesquisar por tipo lá em toc.  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** Caso não tem, caso não tenha, eu já te falo já. E a gente aí fica bem complicado se não tiver igual como  
**Guilherme Malinski:** Tá bom. Fala não de boa.  
**Gustavo Akira Uekita:** era.  
**Guilherme Malinski:** Aí eu pego uma uns 10 só, sabe? 10, 20 ali no máximo.  
**Gustavo Akira Uekita:** Hum,  
**Guilherme Malinski:** Aí eu peço para ela pedir ajuda pra galera lá.  
**Gustavo Akira Uekita:** hum.  
**Guilherme Malinski:** A gente manda daí.  
**Luiz Morais:** Duplica os arquivos  
**Gustavo Akira Uekita:** Ô,  
**Guilherme Malinski:** É de boa.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** sim. Eh, em relação ao controle de cota, a gente já tá, eu tô esperando o pessoal dar uma olhada no Spike. Qualquer coisa, comentem, falem alguma coisa que achar.  
   
 

### 00:13:14

   
**Gustavo Akira Uekita:** Eh, e do criar MF novo mono eu puxei hoje de manhã. Eh, já só tô com um bugzinho lá que eu tô vendo o que que é, mas já consegui instalar o repositório, já fiz todas essas coisas que em relação ao setup. Foi rapidinho. Eh, o C às vezes se perde bastante em relação a setup, mas é normal.  
**Luiz Morais:** É, tu viu aquela doc que eu passei? Tem que ter aquele cuidado lá no B de S, senão a gente manda pra produção da  
**Gustavo Akira Uekita:** Eh, eh,  
**Luiz Morais:** hora.  
**Gustavo Akira Uekita:** para mim aquilo é um erro de arquitetura, sendo bem sincero, a gente ter permissão de fazer aquilo. É meio estranho a gente poder mandar pra produção sem passar por esteira nenhuma e sem ter permissão nenhuma tecnicamente, porque eh querendo ou não, a gente não tem nenhum tipo de permissão especial, né? Se for ver, beleza. Se for um step ou um principal, né, para fazer tepl direto, vai que tem uma emergência, mas a a gente conseguir fazer aquilo ali é meio estranho.  
**Luiz Morais:** É um dos desafios de mono é essa gestão aí Corones.  
**Gustavo Akira Uekita:** Sim. E é bem estranho,  
   
 

### 00:14:26

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** mas faz parte.  
**Luiz Morais:** só para ficar registrado na transcrição, a minha tese que eu falei é essa aí, é a da criação do módulo, também chamado de package, que é onde fica as as os componentes de UI e os clientes.  
**Gustavo Akira Uekita:** Sim, o meu é o tesque de criar monet mesmo, que é o setup lá de configuração barra é configuração barra setup de 20, que cada microfront pode ter um setup diferente, etc. Beleza. Algum posso dele, pessoal? Eu só tenho um que é em relação a uma  
**Luiz Morais:** Kom.  
**Gustavo Akira Uekita:** reclamação lá de Não é uma reclamação exatamente, mas é uma uma dúvida lá do pessoal de home que eles vieram perguntando porque a gente se era possível a gente trocar em vez de as nossas as mensagens ir pelo MDA de communication irem para T Flex, né, que agora é o padrão. É, eu expliquei para eles que o a gente utiliza o Hermes, o Hermes está fora do padrão agora.  
**Luiz Morais:** aquele sídio, né?  
**Gustavo Akira Uekita:** Exato. O Hermes está fora do padrão e que por causa disso ele vai pelo antigo método que é pelo Mor Communication.  
   
 

### 00:15:49

   
**Gustavo Akira Uekita:** Eu abri um chamado para time de communication para ver se tem alguma coisa que a gente possa fazer, mas eu já expliquei que provavelmente a gente não tem ação nenhuma em relação a isso até a gente migrar essa biometria via para isso.  
**Luiz Morais:** Pior que talvez pode fazer diferença questão de Williamo. É, por exemplo, quando vai por ele, entra no mesmo chat que o atendente tá e aí se for por outro canal pode ficar as mensagens separadas. Isso pode ser uma flexão transtorno.  
**Gustavo Akira Uekita:** Eh, na verdade é é isso que tá acontecendo atualmente, né, que mudou o número. Então, tecnicamente tá tendo essa ficção. É, o impacto é realmente na quando o cliente vê e pra operação em si também que fica meio confuso que o histórico não fica em dois lugares diferentes praticamente. Eh, vai ter dois tipos de histórico, mas não impede a operação de trabalhar, né? É só um uma percão a mais.  
**Luiz Morais:** dificulta é o que pode, eles podem considerar um defeito do nosso produto, acabar transferindo isso, já que o nosso produto que faz a fachada, né,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** a nossa solução e a gente conseguisse alguma forma de resolver  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** esse pode parecer que é trust que tem essa dificuldade,  
   
 

### 00:17:07

   
**Gustavo Akira Uekita:** Eu tô com Sim, sim, sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eu eu eu abri o chamato lá pro time de communication. Vou ver se eles me respondem, mas qualquer coisa vai ser só migrando mesmo para eles e a gente eh descartando Hermes, né? Mas não sei, eu acho que ainda a gente vai precisar ter coisas por tempo também do Hermes pra gente fazer  
**Luiz Morais:** Aí vale a gente ficar de olho que o Hermes já tá causando transtorno,  
**Gustavo Akira Uekita:** algumas.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Ah, não que antes não desse também, né? já deu bastante transstorno aqui dentro de trust, mas assim, eh, tá funcionando, é só uma questão de melhorias e possivelmente algumas ficções de home, mas como home é uma é um fluxo bem pequeno e também bem específico, acho que não tem tanto impacto. É bem específico mesmo, tipo, o time de home ele utiliza uma, eles nem desenvolveram, tipo, um client mesmo, um potlin, etc. Eles usam make para fazer a automação em relação às essas chamadas, porque você já ter bastante problema. Beleza, pessoal? É isso.  
   
 

### 00:18:33

   
**Gustavo Akira Uekita:** Mais alguma coisa?  
**Luiz Morais:** No,  
**Gustavo Akira Uekita:** Não esqueçam de fazer o treinamento da LGPD lá,  
**Luiz Morais:** não.  
**Gustavo Akira Uekita:** que é obrigatório. Eh, tem até quinta que vem, se eu não me engano. Fiquem tranquilos. Eu só vou  
**Guilherme Malinski:** Flávio, pô, você falou que é semana que vem,  
**Gustavo Akira Uekita:** lembrar.  
**Guilherme Malinski:** então vou deixar pra semana que vem, né? Deixar para  
**Luiz Morais:** O problema do prazo é esse.  
**Gustavo Akira Uekita:** Só não esqueçam de fazer.  
**Luiz Morais:** Deixar pra última hora. Tô no prazo  
**Gustavo Akira Uekita:** É só não esqueci de fazer. É  
**Guilherme Malinski:** que eu fazia com o trabalho da faculdade,  
**Gustavo Akira Uekita:** isso.  
**Guilherme Malinski:** você não tem noção, cara.  
**Luiz Morais:** longo.  
**Guilherme Malinski:** Vou tudo para meia-noite entregar no dia seguinte ali. Você é  
**Gustavo Akira Uekita:** Ah, quem nunca?  
**Guilherme Malinski:** louco.  
**Gustavo Akira Uekita:** Teve uma vez, tinha até prova que eu fazia, era 3 horas da manhã assim, eu acordada fazendo prova.  
**Guilherme Malinski:** Eu também estudando, mano. Meu Deus do céu, mano. Tinha que ser muito. Nossa, era muito burro, cara. Chegava tudo cabaçado para fazer o negócio, mano. Tudo cansado. É de brincadeira.  
**Gustavo Akira Uekita:** quebrado.  
**Guilherme Malinski:** Que vi, hein? Mas boa, fechou.  
**Gustavo Akira Uekita:** Bom,  
**Guilherme Malinski:** Ô Gu, aí não esquece de ver lá,  
**Gustavo Akira Uekita:** fecho.  
**Guilherme Malinski:** tá? Daí você dá um alô ali, daí eu já sigo com a Bruna lá. Se não der, tá, eu já mand agilizada.  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Valeu.  
**Gustavo Akira Uekita:** Valeu, pessoal. Bom almoço e bom trabalho.  
**Luiz Morais:** Valeu, pessoal.  
**Erika Miwa Takahama:** Gente,  
**Guilherme Malinski:** Valeu para vocês também.  
**Luiz Morais:** Ups.  
   
 

### A transcrição foi encerrada após 00:19:51

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
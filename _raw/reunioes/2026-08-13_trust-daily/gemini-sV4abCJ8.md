# **ð Observações**  

 ago. 13, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MTNUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?usp=drive_web&tab=t.i4gauu2jlk64) 

  
  

### **Resumo**

Revisão de infraestrutura técnica, alinhamento de processos de deploy e decisões sobre fluxos de autenticação.  
  
**Otimização de ambiente Kubernetes**  
Implementação de comandos kubectl para reinicialização e escala reduz custos. A refatoração do SDK aumenta a resiliência contra instabilidades.  
  
**Fluxo e qualidade técnica**  
Integração do MiniApp exige atualização no MobileCore para controle de dependências. Testes devem ocorrer em dispositivos físicos via TestFlight.  
  
**Definição sobre fraude**  
A equipe decidiu delegar as regras de fraude ao time especializado para evitar acoplamento no código de trust.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Reagendar Reunião: Realizar o agendamento da reuniao zonal para garantir o alinhamento dos testes.
  - \[Luiz Morais\] Finalizar Testes Stage: Concluir a bateria de testes de integracao no ambiente de homologacao.
  - \[Luiz Morais\] Realizar Testes Producao: Executar os procedimentos de teste de integracao no ambiente produtivo.
  - \[Luiz Morais\] Criar Card Refatoracao: Abrir uma nova tarefa no gerenciador de projetos para a refatoracao do setup do kit de desenvolvimento de software.
  - \[Luiz Morais\] Agendar Revisão: Agendar uma reunião com Erika Miwa Takahama para revisar o front-end do projeto.

  
  

### **Detalhes**

  - **Solução de problemas técnicos no Kubernetes**: Luiz Morais e Gustavo Akira Uekita discutiram dificuldades recentes com instâncias de \`deploy\` que apresentavam comportamentos de travamento. Gustavo Akira Uekita recomendou realizar reinicializações de ambiente via \`kubectl\` em vez de pipelines para reduzir custos e evitar a necessidade de renovar configurações e credenciais desnecessariamente ([00:04:32](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.592oigp5jb9)). Para casos em que os \*pods\* permanecem travados na fila, Gustavo Akira Uekita orientou executar os comandos \`scale 0\` e \`scale 4\` para forçar a matança dos processos e, em seguida, retomar a operação ([00:05:54](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.ewxqowy4pn88)).
  - **Processo de integração entre MiniApp e MobileCore**: Gustavo Akira Uekita esclareceu o fluxo de trabalho do \*MiniApp\*, enfatizando que ele não realiza \*deploy\* direto em produção. Para que alterações sejam refletidas, é necessário realizar uma integração no \*MobileCore\*, e a atualização só ocorre quando a nova versão é explicitamente alterada nas configurações do \*Yarn\* dentro do \*MobileCore\* ([00:11:12](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.9qug1pqtt4ba)). Esse procedimento garante um controle maior sobre as dependências e evita que alterações não testadas impactem o ambiente de produção ([00:13:15](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.adujuuovs4fm)).
  - **Status das tarefas e alinhamento de front-end**: Luiz Morais informou que concluiu o provisionamento da \*Mobile Key\* e a atualização dos tipos de documentos no fluxo de integração, resolvendo bloqueios anteriores no \*design system\* da Acreditas ([00:14:09](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.sz7xea46vi1z)). Atualmente, Luiz Morais está focando na validação das telas no ambiente \*staging\*, comparando os elementos de layout com o protótipo no Figma para identificar possíveis divergências que necessitem de ajustes ([00:15:44](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.a8a2eg62sh4f)).
  - **Otimização de automação e revisão de código**: Luiz Morais e Gustavo Akira Uekita discutiram a necessidade de refinar os agentes de automação. Eles observaram que algumas solicitações de \*pull requests\* (PRs) automatizados estavam resultando em excesso de engenharia e alterações desnecessárias que impactavam contratos e múltiplos consumidores. Luiz Morais enviou um PR para otimizar esses agentes, visando reduzir o custo de revisão e o tempo gasto pela equipe em tarefas de baixo valor agregado ([00:17:07](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.mjd9dgp24p1)).
  - **Cronograma e priorização da demanda Certa**: Luiz Morais projetou finalizar os testes de integração do fluxo "Certa" até o final da semana, com a possibilidade de estender para o início da próxima devido à complexidade da autenticação e das variáveis de segurança ([00:19:21](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.g5cwaa9s00iw)). Sobre a funcionalidade de benefícios, a equipe decidiu mantê-la em espera para priorizar a conclusão da demanda atual, embora tenham considerado a possibilidade de realizar as tarefas em paralelo, caso surja uma urgência maior ([00:20:20](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.ovlf5jlrdpt3)).
  - **Refatoração arquitetural para resiliência do SDK**: Luiz Morais propôs refatorar o momento em que o SDK é configurado, movendo-o para um passo posterior à escolha do tipo de documento (físico ou \*upload\*), em vez de inicializá-lo logo no começo do fluxo ([00:21:12](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.2lrgfqfnqhq)). O objetivo é aumentar a resiliência do sistema, permitindo que o usuário proceda com o envio de documentos mesmo que o serviço "Certa" ou o SDK apresentem instabilidades ([00:22:43](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.ntwdsqhwlhrx)) ([00:24:27](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.5r7qpv83lrx7)). Gustavo Akira Uekita concordou com a melhoria, classificando-a como uma tarefa rápida de otimização (\*quick win\*) ([00:22:43](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.ntwdsqhwlhrx)) ([00:25:24](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.s47rfk4ph21f)).
  - **Definição sobre drivers e políticas de fraude**: A equipe discutiu problemas na leitura de campos de política pelo driver da "Certa". Gustavo Akira Uekita apresentou opções, como modificar o driver ou a construção da entidade, mas ponderou sobre os riscos de acoplamento e vazamento de domínio ([00:27:25](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.pznk554kp6rq)) ([00:29:31](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.y0el1mrprq8q)). A decisão final foi enviar o caso para o time de fraude, pois estes possuem a responsabilidade e o conhecimento necessário para definir as regras sem que a lógica fique oculta no código de \*trust\* ([00:30:21](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.p96l4wsipnv)).
  - **Procedimentos de teste e garantia de qualidade**: Gustavo Akira Uekita detalhou o fluxo de testes, que envolve testes locais, seguidos de testes de integração no \*MobileCore\* usando o comando \*release\* para gerar artefatos ([00:32:33](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.7czgih29fqu3)). Os testes devem ser executados em múltiplos dispositivos físicos, com validação adicional em ambiente de pré-produção via \*TestFlight\* antes do envio final ([00:33:40](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.1ljr0q5y8tz1)) ([00:36:46](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.by19o0h3n5it)).
  - **Validação de interface com o front-end**: Erika Miwa Takahama solicitou que Luiz Morais envie um vídeo ou agende uma breve conversa para demonstrar as telas finalizadas assim que o fluxo de integração estiver completo, permitindo uma revisão visual da interface implementada ([00:37:35](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.moz3ybd5zcfe)).
  - **Realidade dos deploys em produção**: Os participantes discutiram que os \*deploys\* em produção para dispositivos móveis são manuais e seguem uma liberação gradual, o que pode levar tempo para que todos os usuários recebam a versão atualizada ([00:38:29](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.x30wizak2b00)). Embora o ciclo padrão de atualizações seja semanal ou quinzenal, a equipe ressaltou que situações de erros críticos demandam \*deploys\* emergenciais, os quais são executados no mesmo dia para correção imediata ([00:40:26](https://docs.google.com/document/d/1e7mudhf02_6xATf53sMfxOMAnO4CrzWpucKsV4abCJ8/edit?ouid=108913238464406425154#heading=h.gdvdg2533g4d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mC6soIRiS47H9CCOGPQuDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 13, 2026

## **\[Trust\] Daily - Transcrição**

### **00:02:36**

  

**Luiz Morais:** Bom dia, Erika. Beleza.

**Gustavo Akira Uekita:** Bom dia, Luiz. Tudo bem? Beleza. Joia, cara.

**Luiz Morais:** E o Thaago não vem, né? Será que o N vai vir?

**Gustavo Akira Uekita:** Ah, provavelmente o Henrique vem. Se ele não recusou, eu tô vendo aqui que ele não recusou a reunião, provavelmente ele vem. Normalmente quando o Henrique não vem ou ele avisa lá no lá no dislike, ou ele já recusa logo a reunião.

**Luiz Morais:** É isso. É bom do Henrique. Ele é bem bem rápido nessa questão aí.

**Gustavo Akira Uekita:** Ele é bem rápido de fazer isso. Tipo, ontem ele

**Luiz Morais:** Eu vacilei ontem. Eu vacilei ontem, rapaz. Desculpa.

**Gustavo Akira Uekita:** foi

**Luiz Morais:** Era para ter te avisado. Foi em cima da hora. Agora, mano, tu vai precisar me perdoar de novo hoje porque caiu 4 anos a ano hoje.

**Gustavo Akira Uekita:** Ah, não, tranquilo.

**Luiz Morais:** Aí não dá, né?

**Gustavo Akira Uekita:** Não sendo que nenhum tem tá tranquilo, cara.

  
  

### **00:03:29**

  

**Gustavo Akira Uekita:** Só me avisar antes que a gente remarca,

**Luiz Morais:** Tá, foi mal, cara.

**Gustavo Akira Uekita:** não tem problema

**Luiz Morais:** Ó, desculpa aí. Porque eu na hora de voltar pro almoço,

**Gustavo Akira Uekita:** nenhum.

**Luiz Morais:** aí deu aquela dor de cabeça, eu pedi para tu para me carro. Aí depois teve uma situação que tive que sair na rua que eu não voltei, já tava muito em cima e aí não deu tempo preparar nada para dele. Eu disse: "Poxa, agora não dá certo não entrar na na ona assim se preparar nada e não ia ser

**Gustavo Akira Uekita:** Não, tranquilo.

**Luiz Morais:** pronto",

**Gustavo Akira Uekita:** A gente remarca assim,

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** é só me avisando, me avisando antes, eu já remarco, vejo um horário, etc. A grande, a única coisa é minha, é só mandar uma mensagem para mim que eu já resolvo as coisas aqui do desse do meu lado e já a gente já vê.

**Luiz Morais:** É, ontem naquela ontem eu eu peguei da rua atrapal foi meio atrapalhado. Sitação aqui tem uma situação pessoal aqui.

**Gustavo Akira Uekita:** Sem problemas. O

**Luiz Morais:** Eu crio umas coisas no se bich uma as cabeça de gado fugiva.

  
  

### **00:04:32**

  

**Luiz Morais:** Fugiu não, eu tive que falar com o pessoal, mas depois eu compensei o

**Gustavo Akira Uekita:** Uhum. Ah, tranquilo.

**Luiz Morais:** horário.

**Gustavo Akira Uekita:** Relação ao horário, menos é o de menos. que entregando as coisas é o

**Luiz Morais:** Até 10 horas. O cucu,

**Gustavo Akira Uekita:** importante.

**Luiz Morais:** acredita também tava ajudando, fazendo um deploy para pegar. Gravação trava. Eu entrei pelo clube CTL lá do Play Sport também não foi. Hoje foi de primeira, na verdade o K9S.

**Gustavo Akira Uekita:** Ah, hoje eh quando for para fazer restart nos inv nos ambientes, cara, eu recomendo sempre fazer via CUB CL, tá? Porque gasta menos dinheiro.

**Guilherme Malinski:** E aí, galera? Bom

**Gustavo Akira Uekita:** Se precis a gente tem só dar um restart no

**Luiz Morais:** Bom dia,

**Guilherme Malinski:** dia,

**Gustavo Akira Uekita:** deployment, já receta as variáveis de ambiente. Então não tem que passar nem por questão de pipe, etc. que passar pela pipe só para fazer eh, como se fala, para renovar as credenciais, ou seja, renovar as configurações, não faz muito sentido.

  
  

### **00:05:54**

  

**Luiz Morais:** Consome consome o actions, né? Boa,

**Gustavo Akira Uekita:** É.

**Luiz Morais:** boa, boa, boa,

**Gustavo Akira Uekita:** Eu tenho,

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** se você quiser o comando para fazer o restart,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** eu tenho aqui que você só faz um restart no deployment. Fazendo restart do deployment, ele já vai pegar as novas configurações que você acetou no

**Luiz Morais:** acho que eu rodei aqui.

**Gustavo Akira Uekita:** cleditas.

**Luiz Morais:** Depois vou rever ontem aqui o que eu rodei para ver se é o mesmo, mas ele tava travando. Acho que tinha tava engasgado no processo.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Eu entrei pelo CL também ficava só create creating starting

**Gustavo Akira Uekita:** a quent

**Luiz Morais:** alguma coisa assim e aí eu tentava é eu acho que tava travando algum processo

**Gustavo Akira Uekita:** conner

**Luiz Morais:** travado e eu não tinha permissão para dar reboot mais forte aí ele acho que ele destravou sozinho e destravou sozinho e hoje foi falar com medo,

**Gustavo Akira Uekita:** quando for assim se tiver travad dá um scale zer um scale

**Luiz Morais:** né?

**Gustavo Akira Uekita:** 4 aí você força ele matar todos os potes depois dele Depois você volta pro esqu, isso já resolve a maioria dos casos, tá?

  
  

### **00:06:59**

  

**Luiz Morais:** Já tinha dois pod travad cre bem meia

**Gustavo Akira Uekita:** É, se você vê que travou,

**Luiz Morais:** hora era 10 e por é mesmo.

**Gustavo Akira Uekita:** só mata.

**Luiz Morais:** Não tava dando para matar não. Tava tava não aceitava. Ficava na verdade ficava esperando processar tivesse na fila do processo lá.

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Aí hoje destavou

**Gustavo Akira Uekita:** é que quando ficar na fila é bem capaz de ser alguma questão de intermitência,

**Luiz Morais:** sozinho.

**Gustavo Akira Uekita:** etc. Normalmente eu dou um scale zero para já destravar se for uma questão em

**Luiz Morais:** É.

**Gustavo Akira Uekita:** prod. Se for uma questão stage, faço uma análise um pouquinho mais mais parruda para verificar se não não teve nada em relação ao código. Se não tiver, eu só ou restarto o deploy ou do scale zero, scale 4. Depende muito do que que deu errado.

**Luiz Morais:** que vai entrar. Não, o ping dele aqui. É o Gui, ó Gui, gostei do corte, hein?

**Guilherme Malinski:** Oi.

**Luiz Morais:** mut.

**Guilherme Malinski:** Não, não ouvi.

**Luiz Morais:** Gostei do corte.

  
  

### **00:09:00**

  

**Guilherme Malinski:** Ô, valeu, mano. Cortei faz uns dias já.

**Luiz Morais:** Eu vou fazer um mais baixinho aqui no meu também.

**Guilherme Malinski:** Ah, mano, eu se eu pudesse eu cortava o cabelo uma semana assim, uma semana não.

**Luiz Morais:** Poxa, é o meu com duas semanas fica bem esquisito,

**Guilherme Malinski:** O meu também,

**Luiz Morais:** cara.

**Guilherme Malinski:** cara. Corto. Dá uma semana ele já tá crescendo tudo já. Já fica

**Luiz Morais:** Interessante que minha cabeça e minha cabeça fica grande por causa de uma bicharia de nada aqui.

**Guilherme Malinski:** cheio.

**Luiz Morais:** Dois mm que corta depois minha cabeça parece que fica mais.

**Guilherme Malinski:** A minha também cabeça fica quadrada. Fica bem

**Luiz Morais:** É,

**Guilherme Malinski:** quadradona. O Henrique acho que ele tá em outra,

**Luiz Morais:** não.

**Guilherme Malinski:** tá? Deve tá acabando daqui 3 minutos. Eu não sei se a gente vai começar aqui

**Luiz Morais:** Ah, tá aqui. Acredita esse mickin.

**Gustavo Akira Uekita:** Tá certinho. É rapidinho dele de hoje tecnicamente. Mas tem só eu e o Luiz.

  
  

### **00:09:55**

  

**Luiz Morais:** É, é como a minha conclusão. Não,

**Guilherme Malinski:** О.

**Luiz Morais:** não. Poxa, não sei se eu, eu queria deixar a minha mais pro final para ver se ele entra aqui, porque é mais conclusivo aqui. Talvez ele queira ver, porque ele tava até perguntando sobre quando terminado e tudo. Puxar aqui.

**Guilherme Malinski:** F.

**Luiz Morais:** Eh, tu queria deixar tem algum problema para o teu no início aqui, né? Ou não?

**Gustavo Akira Uekita:** Não. É,

**Luiz Morais:** Vamos embora.

**Gustavo Akira Uekita:** dá mais tranquilo. Eh,

**Luiz Morais:** Esse a J aqui quem é automation com gira bote aqui.

**Gustavo Akira Uekita:** eu já passei a e é a automação do giro aqui às vezes dá uma bugada bem boa. Eh, em relação às minhas tarefas, eu já mandei algumas para Don, como adicionar o novo provider único na parte de mobile BFF. Já fiz também a questão de adicionar o a Único também no na interface do mobile shard modules junto com a parte de presentes. Eu tô com a tarefa de presente lives dentro do seu é o spike inicial. Eh, eu tô já colocando a parte do provider dentro do mini app de mobile.

  
  

### **00:11:12**

  

**Gustavo Akira Uekita:** Isso, ela é uma é um pré-passo pra gente colocar as coisas no mobile core, que é assim que eu ia de acompanhar a política. Eh, eh, a tarefa do mobile core é aquela que tá introduta. Eh, esse a mobile autentication é um pré-passo para do mobile core para a gente colocar toda a parte de providers dentro do próprio core. Lembrando que o MinP não faz deploy de nada tecnicamente. O que a gente tá passando neste momento é só um pré-passo. Todos os mini apps antes de entrar em produção,

**Guilherme Malinski:** Ja.

**Gustavo Akira Uekita:** eles têm que entrar dentro de uma biocore. A única coisa que faz deploy em app é o mobile core. Então, tecnicamente os os PRs que realmente valem são só no mobile

**Luiz Morais:** o

**Gustavo Akira Uekita:** core,

**Luiz Morais:** o mobile core eh puxa lá o código e conter a gente,

**Gustavo Akira Uekita:** mas

**Luiz Morais:** né? Então só vale o deploy quando ele faz gente,

**Gustavo Akira Uekita:** isto exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Tem nem se não tiver nenhum se não tiver a parte de inclusão dentro de uma biocore,

**Luiz Morais:** О.

  
  

### **00:12:16**

  

**Gustavo Akira Uekita:** nenhuma modificação no app vai pra produção dos mini apps. Tanto que não dá nem para testar direito dos mini apps. A gente só consegue ver as

**Luiz Morais:** E me diz uma coisa,

**Gustavo Akira Uekita:** telas.

**Luiz Morais:** que isso aí tô tô tem mais contexto, que é o primeiro projeto que vou pegar aqui nesse nesse report.

**Gustavo Akira Uekita:** Uhum. Pode

**Luiz Morais:** Eh, vai ser rápido, viu, Gu? Não vou segurar dele não.

**Gustavo Akira Uekita:** perguntar.

**Luiz Morais:** Eh, se por acaso alguém de outra squad fizer algum o mobile core, ele puxa o que a gente fez e não textou ainda. Só pra gente ver o procedimento.

**Gustavo Akira Uekita:** Não. O que que acontece no Min? Você tem versionamentos, certo? Você tem o 0.18, 0.17, 0. 19. O que que acontece? O mobile só vai pegar esse nova versão quando modificar diretamente essa versão dentro do mobile core. Ou seja, você tem que ir lá no dentro do Yarn e colocar a nova versão do MinP para puxar. Então, independente de como tiver na parte de isso

  
  

### **00:13:15**

  

**Luiz Morais:** a nova versão do Minia, né? Se alguém quiser a nova versão nova versão global lá do mobile core,

**Gustavo Akira Uekita:** da nova versão do Min e a nova versão global do core

**Luiz Morais:** não puxa não.

**Gustavo Akira Uekita:** tanto faz. Ela não

**Luiz Morais:** Fica puxando igual a a a é um é um package de dependência,

**Gustavo Akira Uekita:** eh

**Luiz Morais:** né? Ele não puxa a dependência nova se a gente não for lá e dizer: "Olha, eu quero a dependência nova de biometria,

**Gustavo Akira Uekita:** isso isso não não tem impacto.

**Luiz Morais:** né? Boa, top". Não, tá boa. Procedimento muito bom.

**Gustavo Akira Uekita:** Por exemplo, se o time de, por exemplo, a gente fez uma modificação no mobile authentication, se a gente não puxar dentro do mobile core,

**Luiz Morais:** Ótimo.

**Gustavo Akira Uekita:** não vai pra próxima, não vai para próximo deploy de de app.

**Luiz Morais:** Massa. Isso. Isso é bem legal.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** Aí no pós dele, acho que é bom a gente, na verdade até informar mais como tá o procedimento.

**Gustavo Akira Uekita:** mas o AC deles, tipo, de não ter questões quebrando o app para fazer testes, etc., é bem, ele é bem rígido.

  
  

### **00:14:09**

  

**Gustavo Akira Uekita:** Depois eu explico, mas é bem rígido pra gente não deixar nenhum tipo de bug em produção. Eu o processo deplay em app já é bem moroso, né? Então, eh, depois dele eu explico certinho passo a posto, mas eh é bem seguro, sendo bem sincero.

**Luiz Morais:** Valeu. Acho que o Henrique não vai vir.

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** Vamos. Bora lá. Eh, ontem falar logo essas coisas que eu sei aqui. Eh, resumo para contexto rápido. Eu tô fazendo essa daqui. Teste de integração esteja. Eh, durante os testes, precisei fazer alguns Ps para alguns ajustes. Ele subiu a esses arquivos aqui do SDK. Eh, essa esse provisionamento da Mobile Key também foi até um furo que não tava lá na doc, eu peguei, já coloquei também. Eh, poderia ficar só com eh PR relacionado a essa tesque, mas eu achei melhor deixar separado que fica lá na lista o que foi feito, ajuda mais a futuramente a pessoa a entender. Uma questão fica mais documentada e o custo foi muito pequeno. Eh, essa atualização do tipo de seleção foi o que a gente tinha deixado para depois eh sobre selecionar os tipos de documento.

  
  

### **00:15:44**

  

**Luiz Morais:** Mandei pra Don ontem. Isso aqui foi um dos impedimentozinhos que atrasou porque o pessoal do Costumer Jor Mateus tinha colocado um tipo de bloqueio lá para alguma um recurso que tava barrando o select do design system da Acreditas. E aí a gente depois ele sugeriu trocar para dropd, eu fiz a troca e funcionou. Depois ele vai ver essa questão aí despediu mais rápido assim. H ver o que mais. Eh, isso depois eu falo isso para não misturar esse daqui, tá? Terminar de falar logo esse para não misturar os assuntos. Pronto, eu sigo fazendo uma validação em stage. Já estou, já está tudo habilitado, cliente ADC, secret integração, o app, o, o SDK carregando, já abrindo a câmera, tudo funcionando. Eh, resta agora que eu tô fazendo comparar todos os elementos de layout e todas as telas no fluxo com o protótipo Figman para ver se ainda tem alguma divergência, se precisa mais algum perde ajuste. Eh, eu vou até realocar, reagendar um zonal antes. Caiu 4 anos a ano hoje. Vou reagendar alguns aí para tentar matar logo esse testem. Ah, esse daqui de benéfes eu tinha até conversado em outra daile.

  
  

### **00:17:07**

  

**Luiz Morais:** Eu pausei porque para focar nessa demanda e zerar logo ela. Aí quando terminar eu volto e sigo com a questão do ter seu swap no benefit lead for. Essa outra aqui foi algo rápido que o Aurélio tá colocando uns agentes para fazer achados e mandar PRs. Só que ele tava mandando muito over engener cosmética, muita coisa. Ele tava gastando nosso tempo fazendo escopo grande, escopo que mudava contrato, impactava em outros projetos. Então, peguei, mandei um PR eh para eh otimizar o agente lá para a gente eh isso,

**Gustavo Akira Uekita:** É baixo custa

**Luiz Morais:** ter menos custos, né? porque tava gastando muito tempo da gente para ajudar a refinar também a melhorar o agente.

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Mas foi até uma coisa rápida que ele fez umas 10 linhas só e deu uma melhoradinha. Tem até que mover para já está pular mudando o

**Gustavo Akira Uekita:** Porque antes tava uns PRS que, pelo amor de Deus, nossa senhora,

**Luiz Morais:** contrato que impactar nos 10 consumidores. Isso assim não dá.

**Gustavo Akira Uekita:** eu teve um document que eu quase tive um infarto. falar assim, Jesus, não,

**Luiz Morais:** E quando não era isso, era tipo assim, ficar trocando a mensagem, a mensagem do do teste automatizado não tá boa.

  
  

### **00:18:26**

  

**Gustavo Akira Uekita:** tu deixa.

**Luiz Morais:** A pessoa fica parando para revisar a mensagem do teste automatizado. Quando da erro no teste automatizado ainda mais uma mensagem muito

**Gustavo Akira Uekita:** Teve um som de teste que eu olhei e falei:

**Luiz Morais:** bom.

**Gustavo Akira Uekita:** "Não, gente, isso aqui não dá.

**Luiz Morais:** A gente gastava 10 minutos para ver uma coisa que não valia nada.

**Gustavo Akira Uekita:** Isso

**Luiz Morais:** Mas enfim, esse mas é do processo, né? Teve alguns assim, uns 20%,

**Gustavo Akira Uekita:** a refinamento.

**Luiz Morais:** uns 20% PR. É legal

**Gustavo Akira Uekita:** Sim, tinha tinha uns PR bem interessantes,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** mas eh uns 80% era tipo perfumaria, 100% perfumaria.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Coisas que a gente não pararia para fazer de jeito nenhum.

**Luiz Morais:** É, Gui quer falar alguma coisa ou a gente vai pro pós dele? Aqui também.

**Guilherme Malinski:** Ô Luiz, aí é só para entender a previsão pra gente finalizar essas telas da certa aqui até o fim dessa semana,

**Luiz Morais:** É, a previsão é isso. Vou remarcar o Zam para ver se estejem,

  
  

### **00:19:21**

  

**Gustavo Akira Uekita:** acceler

**Guilherme Malinski:** tá?

**Luiz Morais:** eu já finalizo hoje. Aí subi pra produção. Agora assim, a expectativa, porém a certa,

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** ela tem muitas é diferente dos outros. O fluxo é diferente, tem mais telas, eh, a autenticação, a segurança dela vai no front, vai no back, é muito mais coisas. Então pode surgir impedimentos, principalmente na hora de subir variáveis, o file deles lá pode bloquear coisas que não dá para prever agora, viu? Então a gente pode considerar que talvez desaga aí pro início da semana que vem, mas vou tentar aí matar o teste este hoje e o teste de produção amanhã com essa

**Guilherme Malinski:** Так.

**Luiz Morais:** possibilidade aí de expandir,

**Gustavo Akira Uekita:** Mas é é como o Luiz falou que tem muita coisa que não dá para perver

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** no momento, mas tá de acordo com o previsto entre aspas, né? No máximo deságua paraa segunda que vem.

**Guilherme Malinski:** Não, tranquilo.

**Luiz Morais:** Isso. Tranquilo.

**Gustavo Akira Uekita:** Além disso, tem a questão de que o nosso principal afetado,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** né,

**Guilherme Malinski:** Beleza.

  
  

### **00:20:20**

  

**Gustavo Akira Uekita:** não seria afetado diretamente para essa demanda, né, teria que ainda fazer a parte do dos partes web do de benefícios.

**Luiz Morais:** Benefícios. Isso. Então,

**Gustavo Akira Uekita:** É o principal afet é que é o principal

**Luiz Morais:** essa parte de benefício tá ficando para semana que vem. Aí, aí se tiver muita urgência,

**Gustavo Akira Uekita:** afetado.

**Luiz Morais:** tiver muita urgência aí talvez vá trazer outra pessoa para pegar tocar esses benefícios enquanto eu tô testando o teste, viu?

**Gustavo Akira Uekita:** Hum. Sim.

**Luiz Morais:** E se não puder a parte benefício ficar para semana que vem, vai ficar aí provavelmente do de terça para quinta. Aí se isso for ruim aí dá um toque que a gente vê outra pessoa para tocar isso paralelo, viu?

**Gustavo Akira Uekita:** Eh, é que o ganho tecnicamente seria tipo quase K. equivalente, né? Você quando você entrega aqui, você teria o ganho aqui, mas rodar os dois paralelos pode ter um certo ganho de velocidade, mas eu acho que não é tanto assim para justificar e

**Luiz Morais:** Tem alguns impedimentos também, né? Eu tô ajustando algumas coisas que vai impactando na pessoa,

**Gustavo Akira Uekita:** pausar

**Luiz Morais:** mas a pessoa poderia ficar tá fazendo teste de montagem se carrega, se porque para ele o que vai acontecer internamente não faz muita diferença,

  
  

### **00:21:12**

  

**Guilherme Malinski:** Вот.

**Luiz Morais:** né? Mas de toda forma não dá para testar o end toalmente. Tia que ser o melhor seria em sequência, mas se for ruim e terminar esse de benefício lá do meio pro final da semana que

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** vem, daria pra gente adiantar em paralelo para ver se vai do início até o meio da semana, viu?

**Guilherme Malinski:** Ah.

**Luiz Morais:** Aí conectando po dele nisso, eh, uma coisa que só ficou evidenciada no momento da própria vend, mas só ficou evidenciada no no teste, que é o setup do nosso do nosso SDC, eles são assim que clica em começar, eh,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** antes mesmo da pessoa escolher se vai ser documento físico ou digital,

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** eh, o que não é necessário na certa A gente pode ser escolar o app de melhoria. V mandar um PR de refatoração aqui, só alinhar com vocês para que a gente mude refatur essa forma de fazer o setup, não assim que inicia, mas só depois que a pessoa escolher eh se vai ser upload ou se vai ser documento físico. Aí caso ela escolha o documento físico, é que a gente faz o setup do SDK. Porque se esse é problema, como tava acontecendo aqui nos meus testes, ele tava com problema de configuração e aí eu poderia ir pelo fluxo de upload, mas tava impedido porque por causa do problema da SDK.

  
  

### **00:22:43**

  

**Luiz Morais:** Então faz sentido a gente refaturar isso, porque caso a certa esteja com problema e a pessoa vá fazer a ingestão de upload, a pessoa consegue fazer novamente o mesmo com a certa com problema, né? Porque a gente não usa esse para upload.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Aí todo mundo tá de acordo, né? Acho que isso é uma melhoria.

**Gustavo Akira Uekita:** É, faz sentido. Eu acho que eu colocaria como follow-up mesmo de melhoria. Só deixa inscrito e também deixe que não modifique nada no Ser por causa do CAS a gente faz pré-load por causa de algumas questões, algumas belas questões de performance do Seras.

**Luiz Morais:** Isso. Eh, foi por isso que eu já não fiz de primeira porque tem um certo costozinho.

**Gustavo Akira Uekita:** Mais uma.

**Luiz Morais:** Vou deixar um só uma um card mesmo dentro do próprio é aí talvez seja questão de um dia ou menos meio-dia para fazer isso daí, mas eu acho que é uma baita melhoria porque mesmo se a certa cair,

**Gustavo Akira Uekita:** A

**Luiz Morais:** serasa cair, todo mundo cair, ah, a gente, aliás, se acerta não cair no back, né, na análise,

**Gustavo Akira Uekita:** é que se todo mundo cair não tem como fazer nem

  
  

### **00:23:45**

  

**Luiz Morais:** a gente ainda consegue fazer captura e análise tranquilo, aumenta muito a resiliência.

**Gustavo Akira Uekita:** nada.

**Luiz Morais:** Isso, aumenta muito a resiliência. um caminho com menos ponto de falha, né?

**Guilherme Malinski:** E aí,

**Luiz Morais:** Então

**Guilherme Malinski:** nesse momento que a gente consegue fazer essa melhoria,

**Luiz Morais:** faz

**Guilherme Malinski:** o analista consegue Okay. Ele dá o documento manualmente também lá, né,

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** de document.

**Luiz Morais:** isso aí acho que não vai pôr na lista, né?

**Gustavo Akira Uekita:** eh, não vai estar na lista,

**Guilherme Malinski:** Como é que é?

**Luiz Morais:** Não vai ser aprovado automaticamente.

**Guilherme Malinski:** Fala de

**Gustavo Akira Uekita:** né?

**Guilherme Malinski:** novo.

**Gustavo Akira Uekita:** É, é que assim, a a parte da analista você tá falando pós,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** pós primeira inserção, né? Tipo, o cliente já passou,

**Guilherme Malinski:** Ele colocou o documento e aí a certa

**Gustavo Akira Uekita:** a certa caiu, tá?

**Guilherme Malinski:** caiu.

**Luiz Morais:** não. No caso seria se a certa tiver caído antes de fazer a ingestão de documentos.

**Gustavo Akira Uekita:** Угуm.

  
  

### **00:24:27**

  

**Luiz Morais:** Então é um caminho que não precisa dar certo para fazer a ingestão, que é o upload. É nosso,

**Guilherme Malinski:** Tá.

**Luiz Morais:** né? Então,

**Guilherme Malinski:** Uhum.

**Luiz Morais:** nesse caminho aí, a forma que a nossa arquitetura do Min tá hoje, eh, ele chama o SDK mesmo se for fazer upload, que no caso não precisa dar certo. Então, a gente vai precisar refatorar para que a gente não a gente chame o SDK só mais à frente, só se realmente for precisar dele. E assim, se ele tiver com problema, mas a gente for por um fluxo, o cliente, o usuário for por um fluxo que não precisa dele, não vai fazer diferença. Hoje se tiver problemas, mesmo se o usuário não precisar dele, você vai impedir. Mas é uma questão arquitetural do Min e agora faz sentido a gente refatorar isso daí.

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** Será que fica meio feliz?

**Gustavo Akira Uekita:** Eu acho que eu só deixaria fora do épico por causa que ele tecnicamente não conta como definition

**Luiz Morais:** Melhor subir logo. É melhor subir logo porque não é tranquilo.

**Gustavo Akira Uekita:** of.

**Luiz Morais:** É rápido. Não é rápido assim.

**Gustavo Akira Uekita:** Ah,

  
  

### **00:25:24**

  

**Luiz Morais:** É de um a dois dias para fazer isso daí,

**Gustavo Akira Uekita:** não é que não faz parte é que não é faz parte do definition of da tarefa em C.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Para mim é uma melhoria tipo queen.

**Luiz Morais:** Isso também pode atrasar a entrega porque isso leva de um a dois dias porque é uma refaturção arquitetural aí do

**Gustavo Akira Uekita:** Exato. É,

**Luiz Morais:** FR.

**Gustavo Akira Uekita:** eu acho que é um eu deixaria como quicken para pra primeira definition ofer da do que si é colocar a CAF. Então, tecnicamente já estaria a CAF já em produção e o KQ são é exatamente para isso. São atividades rápidas que a gente ganha com a gente ganha performance ou qualquer coisa em relação relacionado aos nossos

**Luiz Morais:** Perfeito. Mas falando mais no alto nível já para linguagem mais de negócio,

**Gustavo Akira Uekita:** caps.

**Luiz Morais:** essa refatoração vai fazer com que mesmo que todos os SDC estejam fora, a captura ainda funcione, porque nós temos um caminho que não precisa de nenhum SDK.

**Guilherme Malinski:** Да.

**Gustavo Akira Uekita:** o upload da c específico

**Luiz Morais:** problema que hoje se a gente se

**Gustavo Akira Uekita:** funcione.

**Luiz Morais:** tiver, mas em tese a gente tá usando o orquestrador, então a gente se todo mundo cair no fronte a gente vai jogar para esse caminho e aí mesmo que todos os

  
  

### **00:26:27**

  

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** SDC caia agora, a gente tem um caminho que o nosso orquestrador vai jogar e não vai mais ter problema.

**Gustavo Akira Uekita:** mas vamos rezar para que não aconteça, tá pessoal? Vai acontecer uma hora, mas vamos rezando para não acontecer, né? Não vamos.

**Luiz Morais:** Isso,

**Gustavo Akira Uekita:** Cenário catastrófico nunca é

**Luiz Morais:** isso. Então, só resumindo e concluindo,

**Gustavo Akira Uekita:** legal.

**Luiz Morais:** já encerrando, não me prolongar muito. Então, depois que a gente aplicar isso daí, mesmo que todos os SDC de captura caiam, ainda consegue fazer a captura.

**Gustavo Akira Uekita:** Sim, é o upil.

**Luiz Morais:** Boa. Isso é upload.

**Gustavo Akira Uekita:** Ok. Ка. Captura captura normalmente é captura,

**Luiz Morais:** É, é um upload. É, é em tes. É a ingestão, né? A inestão,

**Gustavo Akira Uekita:** captura de física,

**Luiz Morais:** a ingestão do documento.

**Gustavo Akira Uekita:** eu só tenho um póst dele rápido que é a questão de política. A política dá certa. A gente, eu conversei com a Bruna ontem, a gente já fez alguns testes de driver, eh, tá com alguns, tá com algumas questões de que alguns campos não estão sendo consumidos de forma correta pelo CRI.

  
  

### **00:27:25**

  

**Gustavo Akira Uekita:** Eu dei uma tabela de opções para eles. Quais caminhos a gente pode seguir? Eles estão discutindo entre eles para ver qual o caminho é melhor pro momento. Eh, só para dar uma um contexto rápido, a gente tem que fazer uma atualização ou no driver da certa ou no driver de documentoscopia, na verdade da do crio para pegar as informações da certa ou a gente teria que modificar como a gente tá fazendo a parte de construção do evento ou mesmo da entidade aqui dentro de Trust. Com certe a entidade ia ter alguns fazer aqui dentro de Trust teria alguns impactos em relação à parte de primeiramente seria uma representação ruim, teria algumas coisas, por exemplo, a recomendação seria o monte de informações com catenados, que não seria exatamente uma recomendação. teria outros problemas também, como por exemplo, uma das opções também seria pegar a primeira recomendação da certa e defini-la como a recomendação, mas não é o correto.

**Luiz Morais:** Mas você acha que é melhor de deixar para eles decidirem,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** não é o correto por não seria o mais o melhor por causa que poderíamos deixar outras informações de fora. O melhor dos mundos seria que realmente se a modificar o driver, porém a gente tem o custo de tempo.

  
  

### **00:28:41**

  

**Gustavo Akira Uekita:** Aí eu deixei uma tabela quais são os impactos,

**Luiz Morais:** Deixa só entender,

**Gustavo Akira Uekita:** o tempo.

**Luiz Morais:** desculpa aí, interromper só uma pergunta aqui. Então,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** a o tradeoff aí é entre a gente eh eh inferir,

**Gustavo Akira Uekita:** O tradeoff é

**Luiz Morais:** a gente decidir e e dar um e e transformar isso numa conclusão ou mandar para eles,

**Gustavo Akira Uekita:** tempo.

**Luiz Morais:** mandar pro drive lá para o pessoal da política. Todo o drive decidia.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** Então tem um tradeoff aí entre a gente ter menos acoplamento, menos dependência, né? Mas a gente precisaria gerenciar essa essa as regras aí ou a gente mandar para

**Gustavo Akira Uekita:** A gente tem dois tradeoff. A gente tem dois tradeoffs,

**Luiz Morais:** eles.

**Gustavo Akira Uekita:** na verdade. A gente tem tradeoff de tempo. Primeiro por causa que o tempo da transúia é bem maior que o nosso tempo de desenvolvimento.

**Luiz Morais:** É também bem maior. Aí a dependência aumenta,

**Gustavo Akira Uekita:** A gente tem o tradeofe.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** A gente tem o tradeoff conceit conceitual, que é a parte de recomendação.

  
  

### **00:29:31**

  

**Gustavo Akira Uekita:** a gente teria que pegar toda a parte de resultados da CAF e a gente teria que fazer uma recomendação em cima disso, ou seja, a gente teria que conhecer os resultados da CAF, o que não é necessariamente que acontece hoje.

**Luiz Morais:** Esse aí não é papel de

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** fralde.

**Gustavo Akira Uekita:** É por isso que eu tô falando tradeof com Trust, porque isso é a gente estaria infringindo uma divisão de de

**Luiz Morais:** Domínio,

**Gustavo Akira Uekita:** domínio e a gente teria outro tradeoff que seria pegar o primeira recomendação e

**Luiz Morais:** tá? Eu não.

**Gustavo Akira Uekita:** ignorar o resto. Okay.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** O que seria uma uma falsa poderia causar falsos positivos ou negativos. Na verdade,

**Luiz Morais:** acho que é muito foro.

**Gustavo Akira Uekita:** falsos falsos

**Luiz Morais:** Acho que é melhor mandar paraa fraude, fraude decidir lá,

**Gustavo Akira Uekita:** negativos.

**Luiz Morais:** apesar do acoplamento maior, mas faz o certo e fica funcionando certo. A gente ficar decidindo

**Gustavo Akira Uekita:** Sim, por isso que eu mandei para eles,

**Luiz Morais:** aqui

**Gustavo Akira Uekita:** ó, tem essa tabela aqui possível de coisas que a gente pode fazer.

  
  

### **00:30:21**

  

**Luiz Morais:** que vocês acham.

**Gustavo Akira Uekita:** Minha recomendação é X.

**Luiz Morais:** Desculpa aqui que

**Gustavo Akira Uekita:** Hum. Minha recomendação é fazer pela transúion mesmo, por causa que isso evita acoplamento,

**Luiz Morais:** falei.

**Gustavo Akira Uekita:** evita eu dei os motivos, mas eu falei assim, ó, essas são as possibilidades da gente seguir. Partei, coloquei o Henrique também na conversa. E é isso em relação a essa parte de drivers,

**Luiz Morais:** Eu acho que tem que mandar para eles que o papel é deles. Não é questão de a gente não querer aceitar, mas a questão que funciona melhor.

**Gustavo Akira Uekita:** mas

**Luiz Morais:** A gente ficar administrando essa regra que é deles. tem vazamento de domínio, a gente pode, eles podem mudar alguma coisa, o critério deles e isso ficar escondido aqui no código e não ser bom para a governança futura. Vocês Gui e Érica entenderam ver alguma objeção?

**Guilherme Malinski:** Acho que não, ô Luiz. Eu acho que é de fraude mesmo a responsabilidade ali do sobre o driver,

**Luiz Morais:** É melhor,

**Guilherme Malinski:** né?

**Luiz Morais:** senão pode ser rápido agora e depois futuramente dá problema. Se a regra fica escondida no código.

  
  

### **00:31:28**

  

**Gustavo Akira Uekita:** É, tem tem questões,

**Guilherme Malinski:** Sim.

**Gustavo Akira Uekita:** por exemplo, quando a a parte do se mudar algum tipo de código na na CA,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** a gente vai ter um problema dentro de trust que a gente pode não salvar mais os documentos por causa que quebrou alguma regra interna. Não é muito saudável ficar fazendo muitas regras internas em trust, que a ideia sempre foi a questão da política.

**Luiz Morais:** Boa. Perfeito. Pronto. Fechado, né?

**Guilherme Malinski:** Fechou.

**Luiz Morais:** eu tenho outro pós dele aqui,

**Gustavo Akira Uekita:** Fechou.

**Luiz Morais:** é mais sobre procedimento de teste no móble. Não é muita coisa de acho que o procedimento vai isso vai falar tocar em qualidade também talvez interesse a todo mundo. Eh, só que antes de falar o trof queria pedir paraa Kira eh eh contextualizar como tá hoje porque ele

**Gustavo Akira Uekita:** Так.

**Luiz Morais:** conhece mais esse contexto aí. Eu conheço mó já tem muitos anos de experiência no móvel, tem um pós MBA em mob, mas atuei pouco nesse projeto ainda. Aqui se puder contextualizar como tá o procedimento de teste hoje. Teste que eu falo é alterou, testou, subiu para produção.

  
  

### **00:32:33**

  

**Luiz Morais:** Como é que a gente valida que não vai ter regressão?

**Gustavo Akira Uekita:** Temos,

**Luiz Morais:** Como é que a gente valida a PIP nova? Yeah.

**Gustavo Akira Uekita:** eh, vamos lá. A gente tem, a gente tem o caminho, dois caminhos principais. Quando você faz uma modificação dentro de um mini quando você faz uma modificação dentro de um min, você primeiro você faz os testes locais como tod como toda feature que você faz, né? Ou seja, todas as modificações que você tiver feito, você fazer uma um teste local para você entender se não teve nenhum tipo de quebra, se a feature tá funcionando da forma que você esperava. E se tiver alguma modificação de tela, você faz um screenshot e deixa dentro do PR, tá? Normalmente você não coloca screenshots sem ter modificação de tela por questões de primeiro não poluir o PR, segundo porque tecnicamente o teste de integridade não é dentro do miniP. O teste de integridade em si do fluxo é dentro do mobile core. Quando você tem um um PR no mobile core para

**Luiz Morais:** Vai mandando os PR, vai mandando os PR quando for envolver mobile core.

**Gustavo Akira Uekita:** você teste de integração.

**Luiz Morais:** Aí faz o o teste end to final, né?

  
  

### **00:33:40**

  

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** Marc evidências.

**Gustavo Akira Uekita:** Isso. Quando você tá lá no mobile core, você tem um caminho só. Você faz per mobile core, certo? para ou subir a versão do MinP ou para você fazer realmente uma nova função dentro do Mone Bio Core. E você tem um comando chamado barra release. O barra release é para você criar os artefatos para você fazer os testes em stage de de integridade, tanto para outras pessoas testarem além do seu dispositivo, ou seja, fazer mais de um dispositivo é a recomendação sempre, tá? Então, tipo, você fez no seu dispositivo, sei lá, o no seu Android, Samsung e, por exemplo, o Henrique vai fazer no iOS dele, no iPhone dele. Tem mais o Charlie, por exemplo, que tem o iPhone também. Isso já garante que o fluxo funcione em diferentes dispositivos. O teste, o teste de integração em si, né, os testes endão em vários dispositivos. Os testes de integração em si estão dentro do web, né? Os testes unitários, testes de integração, você tem que escrever em relação a coisas possíveis, tá? A gente não pede teste de integração de SDK porque não faz sentido.

  
  

### **00:34:56**

  

**Gustavo Akira Uekita:** Não tem como testar o SDK, né? Infelizmente, eh,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** junto com os testes de integração também dos nossos próprios SDK, não funciona, não funciona no web e eu não funciona no mobile também. Hã, e temos algumas limitações, mas são poucas. Em rela os o próprio barra relases com os com os artefatos já liberam maioria dos testes em

**Luiz Morais:** entendi.

**Gustavo Akira Uekita:** trend.

**Luiz Morais:** Tá bem legal. Agora me diz uma coisa. aquele de authentication,

**Gustavo Akira Uekita:** Ele é o mini app.

**Luiz Morais:** ele tá assim também ou ou ele é ele é min também,

**Gustavo Akira Uekita:** Ele é um mini app.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Ele é um mini app que ele vai gerar uma nova versão. Depois da nova versão,

**Luiz Morais:** Mesma mesmo procedimento,

**Gustavo Akira Uekita:** testa no mobile cor.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** testado no mobile core. Beleza, aí sim é um candidato a se tornar produção. para se tornar produção, é só terça-feira,

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** normalmente de manhã com teste de rollout progressivo.

  
  

### **00:35:56**

  

**Luiz Morais:** boa. Isso aí também é perigoso.

**Guilherme Malinski:** M.

**Luiz Morais:** Por isso que a gente tem que ter Cuidado porque se der subir alguma coisa errada demora para corrigir.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Mas um resumo bem alto nível. Eh, então o não não ocorre o deploy e não

**Gustavo Akira Uekita:** o end to end em

**Luiz Morais:** não ocorre o deploy release como nos outros eh repositórios, imediatamente no MG. MEGE tá totalmente desacoplado,

**Gustavo Akira Uekita:** No.

**Luiz Morais:** exceto no caso de mobile core. Aí quando faz o deploy mobile core e inclusive lá na dependência que puxa o mini app eh atualiza é que faz aí o procedimento hoje tá para fazer o teste aí quando vai

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** fazer essa esse esse me aí esse release final,

**Gustavo Akira Uekita:** Fala,

**Luiz Morais:** né?

**Guilherme Malinski:** Valeu,

**Gustavo Akira Uekita:** Gu.

**Luiz Morais:** Faz o teste.

**Guilherme Malinski:** galera.

**Luiz Morais:** Valeu,

**Guilherme Malinski:** M.

**Luiz Morais:** Gi. Testing.

**Gustavo Akira Uekita:** Aí você faz o teste.

**Luiz Morais:** Tá aí. Outra marca.

**Gustavo Akira Uekita:** É sim. Aí você faz o teste an final, além de que você vai ter outras pessoas fazendo teste ante final,

  
  

### **00:36:46**

  

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** tanto pelo time de mobile,

**Luiz Morais:** Não, tá

**Gustavo Akira Uekita:** o time de você vai ser o nosso time fazendo os test junto com os time de mobile também por causa que

**Luiz Morais:** perfeito.

**Gustavo Akira Uekita:** eles vão ter que aprovar esse SPR e possivelmente e também você sempre tem um teste de pré-flit, tá? Então, antes mesmo de entrar para produção,

**Luiz Morais:** Pen

**Gustavo Akira Uekita:** eh, a gente tem o test flight,

**Luiz Morais:** ali

**Gustavo Akira Uekita:** se eu não me engano. Aí, aí o teste flight a ele é um teste de pré-produção, é um ambiente de pré-prod.

**Luiz Morais:** que lá o lá depois que já tá lá só libera para alguns usuários específicos,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Aí tem o teste prépr,

**Luiz Morais:** Então tá perfeito.

**Gustavo Akira Uekita:** depois tem depois tem a deployment em prot.

**Luiz Morais:** Tá.

**Gustavo Akira Uekita:** O deployment em beleza.

**Luiz Morais:** Valeu, Érica.

**Gustavo Akira Uekita:** Le o deploy prod é

**Erika Miwa Takahama:** Só posso fazer um comentário rapidinho? Eh, Luiz, quando você eh tiver fazendo os testes e finalizar as interfaces,

  
  

### **00:37:35**

  

**Gustavo Akira Uekita:** poquito

**Erika Miwa Takahama:** se você conseguir mandar um vídeo, marcar um papo comigo, aí a gente fala para eu ver a o front.

**Luiz Morais:** Tá,

**Erika Miwa Takahama:** Pode ser,

**Luiz Morais:** eu te chamo. Eu estou, eu consegui ontem,

**Erika Miwa Takahama:** tá?

**Luiz Morais:** final de ontem fazer a consegui vencer todo o fluxo de navegar todo o fluxo. Agora eu já notei umas diferençazinhas do do protótipo, coisas básicas, a questão de de de imagem, espaçamento. Vou mandar uns persustes. Quando eu sentir que não tem mais nada a fazer, eu te chamo para ver se você percebe mais alguma coisa,

**Erika Miwa Takahama:** Beleza,

**Luiz Morais:** viu?

**Erika Miwa Takahama:** fechou. Obrigada,

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** B

**Luiz Morais:** Erica. Então, valeu aquira. Foi mais entendimento,

**Gustavo Akira Uekita:** eh a e também eh

**Luiz Morais:** mas tava tá ótimo. Perfeito.

**Gustavo Akira Uekita:** os deployments de prod de Eles são manuais,

**Luiz Morais:** Tá muito muito

**Gustavo Akira Uekita:** tá? É tudo manual,

**Luiz Morais:** isso daí não tá muito mais

**Gustavo Akira Uekita:** não é automático.

  
  

### **00:38:29**

  

**Gustavo Akira Uekita:** Então, tipo assim, se você faz depo não espere que o app gereva versão automaticamente.

**Luiz Morais:** enfim.

**Gustavo Akira Uekita:** Ele só acontece via manual

**Luiz Morais:** Tem que subir lá o o banda.

**Gustavo Akira Uekita:** em Aham. terça-feira pelo time de app. O time app vai lá, pega o novo bando, sobe pra produção, sobe para pra loja, a loja verifica e aí sobe.

**Luiz Morais:** é mais seguro, né? Mas não é nada prático.

**Gustavo Akira Uekita:** No, no. prático. Eh, eh, sendo bem sincero, a gente tem, por exemplo, hã, para você ter todos os usuários forçados a entrar na versão nova, ou seja, na versão que você atualizou agora, você tem que esperar 10 versões. E sabe quanto tempo demora normalmente isso? 3 meses. Ou seja, o o impacto em app ele é mais como se fala gradual. E vamos falar.

**Luiz Morais:** Subir um bug lá, se ti que corir um bug três vezes ferrado,

**Gustavo Akira Uekita:** Nossa,

**Luiz Morais:** né, mano?

**Gustavo Akira Uekita:** é, eu já subi um bug em em prod,

  
  

### **00:39:39**

  

**Luiz Morais:** Que testar.

**Gustavo Akira Uekita:** mas a

**Luiz Morais:** E por isso por isso vale a pena a gente cobrir.

**Gustavo Akira Uekita:** gente

**Luiz Morais:** Eu acho que faz sentido a gente cobrir eh eh teste w automatizado, né?

**Gustavo Akira Uekita:** Ah, sim. Mas é isso daí a gente tem que discutir com time também,

**Luiz Morais:** Mas de quem é?

**Gustavo Akira Uekita:** por causa que eles são mais e eles que comandam essa parte

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** de end, etc. lá no Babai Core, porque a gente é muito responsável pelo Miniep,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** É, seria mais no nosso mesmo, né? As nossas telas para ver se nossas telas não quebrou nada.

**Gustavo Akira Uekita:** É, sim.

**Luiz Morais:** Esse quebrar três meses para poder

**Gustavo Akira Uekita:** Problema é o FK sempre.

**Luiz Morais:** consertar

**Gustavo Akira Uekita:** Ah, não. Quando tem um problema, normalmente o time de app cancela o deplayer.

**Luiz Morais:** eles.

**Gustavo Akira Uekita:** É, cancela a versão, pula pra próxima. Não é recomendado,

**Luiz Morais:** Não, quando tiver um problema assim meio oculto,

**Gustavo Akira Uekita:** tá?

  
  

### **00:40:26**

  

**Luiz Morais:** só revela como algum fluxo específico e aí o usuário demora duas semanas para alguém reclamar e ninguém percebeu nada e aí já subiu outras versões que não pode tirar. Aí eu imagino que eles devem dar uma acelerada, não é possível, né?

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** Mas também é um constrangimento que não é legal

**Gustavo Akira Uekita:** Uma não.

**Luiz Morais:** fica fica

**Gustavo Akira Uekita:** Tipo assim, quando tem deploy emergencial é no dia.

**Luiz Morais:** legalmente a gente no dia,

**Gustavo Akira Uekita:** Deploy emergencial é no dia.

**Luiz Morais:** né? Boa, boa.

**Gustavo Akira Uekita:** A a a deploys normais são a cada uma semana,

**Luiz Morais:** Mas também aí fica bom evitar porque fica muito aquela

**Gustavo Akira Uekita:** duas semanas.

**Luiz Morais:** coisa tá mandando coisa errada aí.

**Gustavo Akira Uekita:** É, fica chato. Fica

**Luiz Morais:** A gente vai ter que parar nossa nossa nossa agenda aqui para poder atender corrigir

**Gustavo Akira Uekita:** chato.

**Luiz Morais:** uma falha de

**Gustavo Akira Uekita:** Ah, cara, a recuperação de conta deu tanto problema.

**Luiz Morais:** texto.

**Gustavo Akira Uekita:** Mas só que não é nem fso, mas a gente deu deu, a gente deu corda porque a gente tinha que terminar.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Eh, então cara, mas fica tranquilo,

**Luiz Morais:** tá ótimo.

**Gustavo Akira Uekita:** é um processo bem legal e e o end a gente faz depois que a gente tiver um tempinho.

**Luiz Morais:** Muito bom. Valeu.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Muito bom. Akira.

**Gustavo Akira Uekita:** até mais.

**Luiz Morais:** Valeu. Obrigado aí. Até mais. Co?

**Gustavo Akira Uekita:** Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:41:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 abr. 14, 2026

## \[Monografico\] CJ Tools

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com.br)

Anexos [\[Monografico\] CJ Tools](https://calendar.google.com/calendar/event?eid=N3NnbHM5dWhrb2l1ZG9kZGQyZWhpazdlcG0gZ2FicmllbGEubWFycXVlczFAY3JlZGl0YXMuY29t) [\[Monografico\] CJ Tools - 2026/04/14 16:03 GMT-03:00 - Recording 2](https://drive.google.com/file/d/1yFsKkFFOIf1DiQTRDzIONh0igyjEyt2C/view?usp=drive_web) [\[Monografico\] CJ Tools - 2026/04/14 16:03 GMT-03:00 - Recording](https://drive.google.com/file/d/1YYimag3oDg-BUoprf8Ey5k5QV3JdHQsQ/view?usp=drive_web)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?usp=drive_web&tab=t.p5dl3i3e82qb) [Gravando 3](https://drive.google.com/file/d/1Jzzm0960BPyMD6e3EqxJaqRiUCAzk-iC/view?usp=drive_web) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/18O8NwbsCC-fSFAEQFKcs8XeKFLsFaDJW3IgomjYatjQ/edit?usp=meet_tnfm_email) [Gravando 2](https://drive.google.com/file/d/1yFsKkFFOIf1DiQTRDzIONh0igyjEyt2C/view?usp=drive_web) [Gravação](https://drive.google.com/file/d/1YYimag3oDg-BUoprf8Ey5k5QV3JdHQsQ/view?usp=drive_web) 

  
  

### Resumo

A discussão sobre o futuro operacional com IA para autosserviço de clientes, delineou-se a necessidade de um novo portal unificado temporário, essencial para a transição da arquitetura legada.  
  
**Visão Operacional e Agente IA**  
O problema operacional atual é a fragmentação de sistemas e a falta de rastreabilidade, sendo a visão futura um agente de IA para executar tarefas com a Grayzone para transbordo humano. O autosserviço é prioritário, com o agente entrando em um loop infinito antes do humano atuar como supervisor do sistema.  
  
**Novo Portal Essencial e Unificado**  
A nova arquitetura Autoecit exige um portal de operações para entrar em produção, e a decisão é construir um novo portal unificado temporário, pois o MDO legado está acoplado ao core. O novo portal exporá componentes core como person, asset, documents e lapis, cobrindo 80% a 90% dos casos de uso até o final do ano.  
  
**Estratégia de Rollout e Descoberta**  
A estratégia de rollout será bifucada, direcionando casos simples para a nova arquitetura e mantendo casos complexos na legada até a solução ser desenvolvida. É crucial realizar um discovery aprofundado para validar se o portal intermediário pode ser feito sem perdas de produtividade, especialmente em funcionalidades complexas como gestão de filas e comunicação.

  
  

### Próximas etapas

  - \[O grupo\] Desenvolver Protótipo: Criar protótipo rápido portal intermediário. Validar usabilidade funcionalidades com Renato.
  - \[Gabriela Marques, O grupo\] Apresentar Proposta: Apresentar proposta portal operação na próxima reunião. Incluir comparação detalhada com MDO existente.
  - \[O grupo\] Reforçar Rollout: Reforçar plano rollout modernização arquitetura. Assegurar alinhamento com portal de operações.
  - \[O grupo\] Analisar Cobertura MDO: Definir porcentagem funcionalidade MDO necessária novo portal. Identificar casos de uso prioritários para cobertura 80% a 90%.
  - \[O grupo\] Comparar Portal Futuro: Detalhar hipótese funcionalidade portal futuro controlador aéreo. Comparar visão do futuro com portal operações de 90% de cobertura.
  - \[Gabriela Marques\] Agendar Apresentação: Obter data com Tati. Agendar reunião para compartilhar material legal com todos.
  - \[Renato China\] Preparar Pré-teste: Elaborar pré-teste sobre componentes fixos. Demonstrar funcionalidade dos novos componentes.

  
  

### Detalhes

  - **Problema Atual e Visão de Futuro**: O problema atual da operação envolve sistemas diferentes para consultores, ferramentas próprias para cada time e falta de rastreabilidade, dificultando integrações. A visão de futuro é uma operação agêntica, que idealmente não dependerá de telas de interface de usuário (UI), mas incluirá um "transbordo para a operação humana" chamado "Grayzone" ([00:00:00](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.xzsfabedmoah)).
  - **Função do Agente de IA e Autosserviço**: O agente de IA executará tarefas, e a Grayzone será usada por humanos no portal de operações. Antes da intervenção do agente, a prioridade é o autosserviço: se o cliente puder se autosservir, a tarefa é concluída; caso contrário, o agente entra em um "loop infinito" para tentar resolver, e o humano atua como supervisor do sistema ou entra e sai do fluxo para ajudar ([00:01:17](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.ia7kkds9w1ag)).
  - **Papel do Supervisor Humano**: O humano não é um transbordo do agente, mas sim um supervisor do sistema, provendo apoio para monitorar o desempenho, alertas, e entrando no sistema para ajudar. A metáfora utilizada é a do "controlador aéreo", que pode corrigir a rota do agente ou, em outro cenário, assumir o controle ([00:02:23](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.rjf3ky2ji95h)).
  - **Prioridade da Nova Arquitetura e o Portal de Operações**: A nova arquitetura de Autoecit não pode operar sem um novo portal de operações. O problema atual é a necessidade de desenvolver um novo portal para viabilizar a nova arquitetura, o que é um passo necessário para ela entrar em produção ([00:03:38](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.vnr4jo3l9e26)).
  - **Motivação para um Novo Portal Unificado**: A escolha de desenvolver um novo portal unificado, em vez de integrar ao MDO existente, se deve ao fato de que o MDO está totalmente acoplado ao \*core\* do sistema. O MDO e o \*core\* são inseparáveis, impedindo a acoplagem de tarefas específicas, como vistoria, sem usar todo o ecossistema do \*core\* ([00:04:53](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.mzq972uxycsc)) ([00:09:21](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.66495n7o0o4w)).
  - **Escopo e Duração do Novo Portal**: O novo portal unificado será uma solução temporária, embora a necessidade de sua vida útil seja incerta ([00:04:53](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.mzq972uxycsc)). Ele será construído para cobrir apenas o necessário para migrar a esteira atual, não sendo uma cópia completa do MDO ([00:10:18](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.tb8cljo8opa8)).
  - **Componentes Expostos no Portal Unificado**: A ideia inicial do portal unificado é expor informações de componentes \*core\*, como "person", "asset", "documents" e "lapis". A exposição destas informações dos componentes \*core\* está pronta, e a ideia é que as unidades de negócio parametrizem o portal para a operação ([00:11:27](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.gog2lad6xvbm)).
  - **Complexidade da Operação e Autosserviço**: A operação atual é densa porque o cliente não consegue se autosservir. O portal de operações deve ser cada vez mais simples à medida que o autosserviço funcione melhor ([00:13:05](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.qzt2nqkvgndo)).
  - **Estratégia de Rollout e Transbordo de Tarefas**: O início será pelo fluxo de autosserviço do perfil ouro, e elementos que fogem desse perfil serão priorizados para transbordo ao operador ([00:14:28](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.9mhxtyhkxy93)). Se a nova arquitetura não estiver pronta para o modelo agêntico, é necessário que o portal de operações melhorado consuma as novas APIs para evitar perda de originação ([00:20:35](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.sp7rpssm9iwe)).
  - **Prazos para a Nova Arquitetura e Portal de Operações**: A nova arquitetura deve estar pronta por volta de setembro ou outubro ([00:16:03](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.h000i580kkn3)). A equipe de arquitetura tem o escopo de refazer o portal de operações, e o objetivo é que ele cubra 80% a 90% dos casos de uso até o final do ano ([00:38:44](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.d5bghlr6ps4)) ([00:45:14](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.6kb9d6z6mp8a)).
  - **Estratégia de Bifurcação (Rollout)**: A estratégia será migratória: o funil é unificado no começo ([00:42:09](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.2uka2s64bgq)). Após a pré-qualificação (\*Pós PQ\*), os casos mais simples (os \*use cases\* "bonitos") serão direcionados para a nova arquitetura, e os casos complexos (\*edge cases\* ou \*use cases\* "feios") permanecerão na arquitetura legada até que a nova arquitetura resolva o problema ([00:43:10](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.bd2cy7lrbeu4)) ([00:45:14](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.6kb9d6z6mp8a)).
  - **Necessidade de Discovery Aprofundado**: É necessário realizar um \*discovery\* rápido para validar se o portal intermediário pode ser feito sem perdas de produtividade, especialmente em funcionalidades complexas como gestão de filas e comunicação ([00:21:29](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.nbuiohr0a6tf)) ([00:45:14](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.6kb9d6z6mp8a)). O \*discovery\* precisa cobrir o que é necessário do MDO, o que na prática pode ser um refazimento dele, focado na eficiência ([00:30:34](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.bsaqtxmqewdk)) ([00:47:30](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.9y3osefwfipm)).
  - **Próximos Passos e Proposta de Nova Reunião**: A equipe propõe trazer uma nova proposta de portal de operações em uma próxima reunião, incluindo a comparação de telas com o MDO atual ([00:47:30](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.9y3osefwfipm)). O \*rollout\* da modernização da arquitetura e do portal precisa acompanhar-se mutuamente ([00:48:30](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.lpfto34cfto4)).
  - **Foco no Essencial e Limpeza de Features**: O novo portal de operações deve ser eficiente e ter apenas o que o consultor precisa ([00:47:30](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.9y3osefwfipm)). Há \*features\* no MDO que não são mais usadas, como campos de preenchimento (ex: "motivo da rejeição") que não levam a lugar nenhum, e estes campos não serão replicados ([00:50:24](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.7skhu7qly0sf)).
  - **Análise da Conversão de Ouro e Necessidade de Consultor**: Tulio Coelho Lemos Freitas destacou que, embora o produto "ouro" seja bom por ser triplo, a conversão ainda requer a assistência de um consultor. Atualmente, apenas 0,2% dos clientes conseguem o serviço sozinhos, o que indica que algo mais, além do consultor, precisa ser compreendido para resolver essa dependência. Eles precisam garantir que o novo portal de operações atinja 80% de migração até o final do ano, ao mesmo tempo em que desenvolvem uma solução que funcione no futuro ([00:58:13](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.6a1h2cinifg3)).
  - **Discussão sobre o Caso Ouro e o Refluxo**: Tulio Coelho Lemos Freitas explicou que o "caso ouro" é aquele em que não há como provar a renda, e o refluxo, que pode ser complexo, talvez exija a vistoria. Para identificar e tratar esses casos, eles precisam da jornada ponta a ponta da nova arquitetura, algo que está sendo finalizado nesta semana. A meta é entender como resolver o refluxo, como, por exemplo, o caso do cliente ouro com refluxo, dentro da nova arquitetura ([00:59:26](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.qoh8yqjkuo42)).
  - **Integração de Descoberta de Dados com a Equipe de Modernização**: Gabriela Marques informou que a PM de Modernização de Auto, a Tati, está conduzindo toda a descoberta e a coleta dos dados necessários ([00:59:26](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.qoh8yqjkuo42)). Tulio Coelho Lemos Freitas ressaltou que se o cliente levanta a mão, ele cai no "mcoro", e se houver um refluxo que se conecta com as etapas do serviço triplo, esse cliente não poderá passar pelo novo portal. Se as funcionalidades, incluindo as da sessão tripla, não estiverem contidas na nova plataforma, eles não conseguirão cobrir o serviço, o que torna a compreensão dos \*building blocks\* do portal essencial ([01:00:29](https://docs.google.com/document/d/12G8II9qjnAtUlU4TtqKgDF5JuiNjFl5g5tXCjKsM3f4/edit?ouid=108913238464406425154#heading=h.7czvj0g4tvvp)).
  - **Cronograma de Entrega do Portal de Auto e Próximos Passos**: Gabriela Marques detalhou que o portal de Auto está dividido em duas entregas, com a primeira parte, focada na formalização (o \*discovery\* atual), prevista para o Q2, e a segunda, voltada para o atendimento ao cliente, prevista para o Q3 . Eles decidiram que Gabriela Marques verificaria com Tati uma data para apresentar o material completo a todos os participantes . Tulio Coelho Lemos Freitas sugeriu que Renato voltasse para fazer um \*press test\* e discutir como as funcionalidades operariam em cenários de exceção .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6VMg58WcAjq9_c_t7iakDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de abr. de 2026

## \[Monografico\] CJ Tools - Transcrição

### 00:00:00

   
**Tulio Coelho Lemos Freitas:** Uhum. Então, acreditas, ela foi se moldando organicamente e cada time foi construindo suas próprias soluções com várias ferramentas. Então, esse é um problema atual que já existe e a gente vem aos poucos resolvendo também. O destino final é uma operação agêntica. Então, um pouco do onde estamos agora, né? Qual que é o problema? sistemas diferentes para consultor. A gente tem eh cada time com sua própria ferramenta e não tem rastreabilidade, eh tem alguns barreiros para integrações e etc. um passo necessário para isso, pra gente chegar onde a gente quer chegar lá na frente, que é o o a operação agêntica, eh a unificação do portal para que a gente tenha esse rastreamento, a gente tenha eh essa restribilidade dos dados de padronização de API pra gente chegar eh nesse ponto. E aí um pouco do que a gente tá fazendo na modernização da arquitetura eh com Autoecit, seguros, etc. e outras deus eh depende desse passo que a gente tá fazendo agora. E a nossa nosso destino final é ter uma operação agêntica que não dependa de telas, eh, sem interface, né, de Uy, mas que tenha um lugar, né, um transbordo paraa operação humana, caso dê errado, chamada Gayzone.  
   
 

### 00:01:17

   
**Tulio Coelho Lemos Freitas:** Então, um pouco do fluxo ali desenhado, a gente tem o agente de A que vai executar, tem a Grayzone, onde o humano vai utilizar a tela do portal de operações, que é um pouco que a gente tá construindo para atuar. E aí o F continua é mais ou menos queria só falar um negócio, tá? Estou contando várias, tá? A gente acha que o fluxo é eh tento com a gente, se não consegue vá para e na verdade é que devia ser entra num loop com um agente, um loop infinito onde o a gente tenta fechar e algum momento determinado vemos que o consultor ou humano pode ajudar a fazer algo. Ele entra e sai. Só que tem um passo anterior que é o autosserviço, que a gente tá fechando como princípio para tudo. Primeiro tenta se autosservir. Se ele não, ele pode se autervir. Não precisa de um agente. Ele se autosservir. Beleza, acabou. Se ele não conseguir com agente, aí o agente entra no loop infinito e aí o humano no final. Não, mas o conceito é que o humano não é o transbordo doente, o humano é o supervisor do sistema.  
   
 

### 00:02:23

   
**Tulio Coelho Lemos Freitas:** O apoio, o apoio sim, para a primeira tem um sistema, não comand control para olhar, monitorear como todos os está performando, alerta, etc. ou não é que a gente transborda humano, é que o humano monitoreando performance monitora, monitora e entra a gente faz a metáfora do controlador aéreo. Isto não é um controlador aéreo, isto é outra coisa isto é um um humano que é parte necessária no fechamento de uma transação em determinados perfis. O controlador aéreo não isso, control aéreo o que faz? Aéreo está lá, não está nada. Eu vi facendo ou a gente vai que não consigue continuar tal aí de repente o mano v alguma coisa e fala p\*\*\* vou corrigir isto e ele pode corregir por exemplo mudando o comportamento da gente não ele entrando, senão mudando o comportamento da gente esta que está aqui muda a instrução específica para aquele cliente estou vendo que uma coladesta isso. Olha que legalidade entrou a falar com cliente a mentalidade não foi antes. Ele não entrou a a ele entrou para falar assim, corrige a rota do agente, corrigente fazer isso aqui, ó. Olha aí.  
   
 

### 00:03:38

   
**Tulio Coelho Lemos Freitas:** Então ele ele nem sei ele fez o controlador aéreo que foi avião vira para a direita e aí o piloto virou para a direita. E depois tem outra opção que aí é a metafísica onde o controlador aéreo entra na cabine, fala: "Me dá o controle da cabine, piloto". Sim. E aí o piloto entra contra cab e o e o humano ele vira vira para a direita. Essa metáfora não está descrita aqui. Aqui está feito do jeito que a gente sempre está tentando. Perfeito. Mas é é importante colocar também que isso não, a gente não tá falando só paraa construção dos agentes. A gente tá falando também para viabilizar. Esse é o problema. Vamos a partir o problema en partes porque o primeiro problema realmente no non não é que agora os consultores ten que usar diferentes ferramentas e idealmente estouros não mudou. O problema é que a gente está criando uma nova arquitetura de auto que não pode operar, os consultores não podem operar por MDO. Então não podemos ter em produção a nova arquitetura até ter un novo portal de operações, não? E que facemos novo portal de operações vamos a fazer vamos a ferramentas, non?  
   
 

### 00:04:53

   
**Tulio Coelho Lemos Freitas:** O problema é que un cargado un bot que no va a poderotar arquitetura hasta el nuevo portal de opera no portal de opera un paso necesario para poder arquitetura ao mesmo tempo corta o mesmo que conversa previa vida corta porque quando a gente mude a operação idéntica os agentes non van a facer braços vamos a ter o o sistema control para o controlador aéreo E mas eu gostaria entender isso porque antes de caminar a o que que é esse portalicado temporário, eu gostaria de entender com vocês qual é esta missão de futuro porque senão eu não sei qual é o ponto intermédio não se estão não é o intermédio é um precisamos é um parks não é é um tema temporal não eh se a se a nova arquitectura de alto vai estar pronta para votar eh setembro MD precis teremos por porque a nova arquitectura se criou se dese para traballar con MDO porque queremos matar MDO sentido no futuro entendí una nueva arquitectura para tal parece pouco extraño eu entendi que no arquitectura meu Mas quando eu parto de uma nova arquitetura, por isso plugar em alguma coisa, isso é porque a escolha é não plugar no medo, senão plugar em outra coisa porque qual é a línea de raciocínio para vez de plugar no MDO, que implica uma serie de parxes plugar enutra coisa que implica desenvolver esa raía creando una arquitectura nova basada en estrutura legal, non?  
   
 

### 00:06:49

   
**Tulio Coelho Lemos Freitas:** em terminos de arquitetura dos sistemas não a gente cria uma arquitetura nova pensando no futuro e iso está claro agora para operar essa arquitetura nova é preciso colgar ela em algum lugar algum lugar para que un consultor consiga operar agora a curto praz iso a pregunta é por iso non se já queo que construir isto porque non aproveito que construído no mdo una boa pregunta então para acabar e o ponto Porque se o que eu estou construindo como algo novo está olhando para o que eu vou precisar depois me parece perfecto. Se o que estou tentando facer é colocar algo temporário, aí já não entendo tan bem.  
**Aurelio Saraiva:** Так.  
**Tulio Coelho Lemos Freitas:** Sim, eu acho que é o segundo porque de operações não tem a visão elétrica ser algo temporário para mes, um ano você pode comentar porque a necessidade de ter um portal não era usar directamente para os próximos meses.  
**Aurelio Saraiva:** Так. Eh, o motivo assim, não é o o MDO em si, tá? Esse não é o problema. O problema é que é o seguinte, a gente tem um vários fluxos ainda que a gente não consegue automatizar, tá? A gente não a gente não não a gente não aprendeu como é que a gente faz automatização de renda automatizada.  
   
 

### 00:08:10

   
**Aurelio Saraiva:** A gente não sabe ainda como que a gente faz a vistoria. vistoria ainda depende do consultor entrar no site da da vistoria, pegar o laudo e fazer o processo manual do nosso lado. A gente não tem. Então a gente tem algumas tarefas aqui, tá? Que depende de way zone, que a gente depende de uma de uma ação humana para poder fazer o processo, tá? Não significa que vai ser assim para sempre. Significa que a gente não tem tempo hábil, né, para tombar toda a operação de autoeity para nova arquitetura, né, e resolver 100% do fluxo automatizado. Então, a gente precisa transbordar alguma coisa para pra operação ainda resolver. Então, tá nesse cenário aqui, tá, Sérgio?  
**Tulio Coelho Lemos Freitas:** Não está entendido que se tem que transbordar para operação e sempre não existe o mundo de não tem transbordo para operação. Sempre vai ter que ter um talo para operação, embora seja um cliente só. Hã? Mas a pregunta não é essa. A pregunta é por que queremos, segundo estou entendendo desta página, desenvolver um novo portal unificado que é começado desde zero ao invés de plugar em um no MDO existente.  
   
 

### 00:09:21

   
**Tulio Coelho Lemos Freitas:** Qual é o motivo  
**Aurelio Saraiva:** O o MDO existente,  
**Tulio Coelho Lemos Freitas:** dele?  
**Aurelio Saraiva:** ele tá todo acoplado ao coro, toda a estrutura ligada assim. Eu não consigo ir ali acoplar eh uma tarefa específica de vestoria na plataforma sem que eu utilize todo o ecossistema do core. Isso tá totalmente acoplado.  
**Tulio Coelho Lemos Freitas:** Entendido entendido.  
**Aurelio Saraiva:** Não tem não. Assim o MDO e o cor é uma coisa só.  
**Tulio Coelho Lemos Freitas:** Mas qual é o custo desenvolver um portal desde zero para operar a plataforma desde zero completa? Acho que é mais barato do que você ter que operar. Não tenho problema, só que não tenho pressão em ter que entregar em setembro e fazer um trabalho posta de criação de rin e só ten entender qual é o tamanho do problema. O punto era fazer um un MP ou mínimo funcional sabendo que a vida vai ser corta, não? Esse era un poco oamento. Vamos lá perguntar, qual é o tamanho do MVP? operações que sempre vai ser  
**Aurelio Saraiva:** É, a A gente quer,  
**Tulio Coelho Lemos Freitas:** um  
   
 

### 00:10:18

   
**Aurelio Saraiva:** a gente vai construir somente aquilo que é necessário pra gente tombar esteira atual. A gente não quer fazer uma cópia do MDO atualmente, ô Sérgio, porque assim, o MDO ele ele foi todo projetado.  
**Tulio Coelho Lemos Freitas:** mas que non estou tentando fazer uma apología do para nada. Non é iso,  
**Aurelio Saraiva:** Sim.  
**Tulio Coelho Lemos Freitas:** não é iso qual é o tamaño? do que a gente quer construir nesse portal unificado,  
**Aurelio Saraiva:** Eu  
**Tulio Coelho Lemos Freitas:** não é para ser algo tão grande. São as decisões  
**Aurelio Saraiva:** não consigo quantificar.  
**Tulio Coelho Lemos Freitas:** assistidas.  
**Aurelio Saraiva:** Não tem essa codificação, Sérgio. Ja.  
**Tulio Coelho Lemos Freitas:** A gente hoje tem uma operação e essa operação está cheia de coisas, tá cheia, tá? agendamento, reagrendamento, reflucos, filas de trará tanto fácil montar algo para algo temporário, gente matado em medo tempo fica un pouco chocado com esse negócio e ao mesmo tempo preocupado e não eu não estou só quero garantir, eu não estou propondo ir para um lugar ou para outro, estou querendo entender.  
   
 

### 00:11:27

   
**Gabriela Marques:** Deixa eu, deixa eu tentar ajudar aqui. Aí o Aurélio Macam se eu falar besteira, eu entendo que assim, a ideia desse desse portal que a gente tá chamando de unificado, a princípio seria a gente expor informações de alguns componentes, que é person asset documents e lápis. E pelo que eu entendo, essa exposição desses dessas informações que tem dentro desses core components, ela tá pronta. Agora, a ideia seria qualquer unidade de negócio que queira utilizar esse esse portal, vir aqui e trabalhar nas parametrizações pros times de operação conseguirem minimamente ter um MVP para poder fazer a operação andar.  
**Tulio Coelho Lemos Freitas:** Turma é que não é assim, não é razoável. Temos uma operação de 150 pessoas que fazem R 140 milhões de reais. Ou vamos a te dar algo muito básico, te vou dar acesso ao persono e tal. E agora me define o que que precisa para operar. Se é todo preciso para operar tudo. Senão o que que vamos fazer? Sab me parece um pouco estranho no ó o que que é o básico 140 pessoas que estão trabalhando em remoto e tocando 250.000 blitz. Eu não sei como definir o que que é o básico porque não é um tema de que não vai manter isso quanto tempo iso a tele ter um sistema completo porque sempre vai ter um x% dos clientes que não vamos conseguir fazer com a gente  
   
 

### 00:13:05

   
**Tulio Coelho Lemos Freitas:** próximo for de forable futur então não sei como funciona isto esse pedido estou meio que anticipando o problema aqui estou tentando meio que entender qual é a solução que vocês dariam a essa situação porque não tem senão poder ter um produto mínimo por um prazo de 60 dias. Não estou falando de um ano. Ingentar não tem 300 milhões de reais para fechar por um produto mínimo  
**Gabriela Marques:** que é que eu acho que isso aqui caminha muito junto também de  
**Tulio Coelho Lemos Freitas:** parece.  
**Gabriela Marques:** toda a questão de modernização de arquitetura e de alto serviço. Eu acho que hoje a gente tem uma operação que ela é muito densa, porque o cliente ele não consegue se autosservir. Hoje a gente criou features dentro da operação que resolvem problemas que deveriam ser resolvidos pelo próprio cliente na jornada, que é toda aquela questão, vou chamar aqui, de refluxo. Então, eu acho que isso aqui tá super acoplado com essas entregas de autoepit, de seguros. A medida que a gente tiver um autoserviço, que ele funcione, a ideia é que, de fato, esse portal ele seja cada vez mais simples.  
**Tulio Coelho Lemos Freitas:** É, e a ideia é a gente começar pela por esse esse fluxo de autoserviço do do dos no caso de do perfil ouro e a gente começar a trabalhar na nos elementos que começam a fugir desse perfil ouro.  
   
 

### 00:14:28

   
**Tulio Coelho Lemos Freitas:** quando a gente chegar e tiver algum refluxo, alguma coisa, alguma decisão que a gente precisa transbordar pro pro operador, essa tive foi ser priorizada para pr pra gente ir avançando, trazendo mais vídeos para dentro da terra uma arquitetura antiga MDO e uma arquitetura nova como essa com a gente começaria para aí. Sim, uma eu falei assim, cara, se virar o MTO, se tudo que tá lá tá aqui, não dá para comparação, não vai perder dinheiro. Vamos para original. Eu falei para todo mundo hoje o a serviço a conversão do auto serviço do cliente hoje é 0,2%. Por exemplo, enquanto não constrai a gente ou enquanto a gente não mudar essa conversão agêntica para tudo, a gente vai precisar manter as pessoas lá a não ser que estão para decisão que não vai obar, entendeu? Então é é foi a última coisa que a gente tem entre a gente. Parece um bem de básico. A gente pretender ter uma nova arquitetura que se plua no infinito a ter uma operação com 99% aencia de a gente que não cumple requerimento, não? desde o punto de vista de de datas e qual é a a data vai ter a nova arquitetura de auto se você falei setembro, mas não tenho certeza Aurélio, você sabe qual é o mês que a gente deveria ter 100% nova  
   
 

### 00:16:03

   
**Aurelio Saraiva:** Eh, eu não tenho a data exata, mas é o por setembro,  
**Gabriela Marques:** É entre É setembro e outubro.  
**Tulio Coelho Lemos Freitas:** ao menos setembro outubro  
**Aurelio Saraiva:** setembro mais ou menos eu tenho que falar  
**Gabriela Marques:** É setembro, outubro.  
**Tulio Coelho Lemos Freitas:** será outubro não outubro e é uma data outra data é data que está disponível arquitetura arquitetura data é quando a gente quer ter um modelo de venda OK. Não, mas é objetivo de mas poderia ser primeiro que no próximo  
**Aurelio Saraiva:** É só que o só que ô Ricardo,  
**Tulio Coelho Lemos Freitas:** ano.  
**Aurelio Saraiva:** por exemplo, aí a Factory tá trabalhando nos agentes em cima da arquitetura antiga.  
**Tulio Coelho Lemos Freitas:** enanto antes de sesión de quando sem consultor não modelo de passar nunca vai ser práticas eu assumo que nos próximos 3 anos vamos a manter operação aunta é passar de 525 construtores de venda 125 119 119 eu acho que a gente não reduz por 40 no próximo do ano mais 40 próximo do ano como números para 40 sim eu acho que no próximos do anos teremos sempre mais de 40 consultores. Mas deixa só entend um negócio e com esses graças, mas a experiência o mercado o mercado que está fazendo um período tipicamente de 6 meses é automatizar 80% de produto e agarrar automatizar un centomando entre 80 e 95%.  
   
 

### 00:18:05

   
**Tulio Coelho Lemos Freitas:** Então estou indo à parte. Posso colocar um pouco? Eu adoraria a nossa data, vamos imaginar que seja outubro para fazer um tombamento de 100% dos clientes rodando na escena nova. Se a gente constrói nesse portal, mesmo que seja temporário que vai est rodando em outubro, os os consultores eles montam um portal para é o que o cara trabalha num cambiar por isso que eu tava você já tava zod e fazer todas as integrações que precisa a minha pergunta segundos. Vou abordar a minha agora a primeira é eh nova arquitetura afronta. Certo? Eh, a gente quere ter ano, começo do ano próximo novo modelo rodando que si vamos a reducir de 120 a 40 ou a 50 como base o modelo idéntico que as pessoas van a ser más orquestradores de que consultores de entra outubro e primeiro que o próximo ano podemos ter 3 meses, 4 meses, 5 meses. Então esse passo é tan corto que o que quea que estemos facendo debería estar pensado para o modelo de primeiro que próximo mas a minha conversa começou por isso. Qual é a visão de a ferramenta que vai ser usada poros controladores aéreos depois?  
   
 

### 00:19:38

   
**Tulio Coelho Lemos Freitas:** E partindo isso estou disposto a ir para trás para ver o que que é o primeiro que construiu. Então, mas o o ponto é justamente esse a visão. O ponto o ponto que você estava falando é eu tenho hoje um MDO e preciso uma ferramenta para viabilizar que a turma pegue alguma coisa. Pensando Mas deixa eu tentar fazer a história aqui rapidinho. Me dá 2 minutos. Quando a gente estava discutindo aqui o material, era justamente isso. A nossa visão de futuro é um mundo onde os agentes que fazem as vendas e que resolvem os problemas, que a gente não sabe quando vai chegar isso, como a gente tá trabalhando para que seja o mais rápido possível. Certo. Nesse mundo a gente, ele vai consumir todas as APIs que nós estamos fazendo na nova arquitetura via uma camada de NCP. Mesmo assim, nesse mundo que a gente vai chegar em algum momento, nós vamos ter seres humanos ainda, certo? Vai ter pelo menos, sei lá, um ser humano como controlador de voo lá. Então, algum portal para uma pessoa olhar terá que ter no futuro. Só que nós não estamos falando sobre isso aqui.  
   
 

### 00:20:35

   
**Tulio Coelho Lemos Freitas:** A diferença é uma coisa é criar um portal de operações para consta criar um comer para eu vou chegar lá. Não é sobre isso que está aqui. E a gente claramente quando a gente estava montando essa esse story técnic aqui, a gente falou sobre isso. Nós não nós não vamos discutir isso aqui. Só que nesse o que acontece até o outubro discutir o qu negócio é a gente não se preparou para discutir isso agora. Nós podemos fazer discussão em outro momento. Aí em outubro nós vamos entregar a nova arquitetura. E aí, Ricardo? Por hipótese, imagina que a gente não consiga chegar nesse mundo agente com em janeiro. Imagina que isso vai ficar muito lá na frente. Logo, para entregar essa arquitetura em outubro, que é o projeto que a gente tá rodando em paralelo, eu entendo que a gente precisa ter alguma coisa para os seres humanos olharem, pra gente não perder originação, certo? Vai perder, cara. Calma, mas deixa eu terminar rapidinho. Eu eu preciso de preciso do ser humano que hoje isso tá na MDO.  
   
 

### 00:21:29

   
**Tulio Coelho Lemos Freitas:** Eu não entendi o problema da gente desenvolver alguma coisa nesse intering que que esteja pronto em outubro, o portal de operações que a gente tem hoje melhorado, que olha só, a gente vai est vinculado no Migel, mas ele vai consumir as APIs e todas as informações que a gente tem nos componentes, como por exemplo da Long Application. Isso. Por que que isso é um problema? Isso não é um problema, cara. Isso não é um problema. Se isso funcionar hoje, não vai perder produtividade. Beleza, problema garantir isso o problema desenhar em conjunto para ter isso cura toda a funcionalidade de operação a tomar mais tempo que a gente está pensando. Porque é complexo, tem que aterrizar o cara, tem que gerar todas as filas que a gente faz hoje. A T tá integrada no LDO, a comunicação, como ele fala hoje, tá diferente de um jeito X, Z. A lista do vai de isso. Isso não é simples. Isso demorou. O painel de controle do MDO na hora que ele fala de quantas vezes eu vou ligar pro cliente fazer que ele vai fazer.  
   
 

### 00:22:28

   
**Tulio Coelho Lemos Freitas:** É que eu acho que talvez a gente não porque ou a gente vai fazer um lip frog pro modelo de venda agente que é o ponto que o Ricardo tá colocando. Esse é um cenário. O outro cenário é a gente não vai ter um lip frog e a gente vai ter que ter uma solução de intermediário. A gente vai ter que trabalhar numa solução intermediária que não vai perder bem. Não, mas o meu punto é, eu eh atrasaria a nova arquitetura antes de começar a criar um novo portal que temos dúvidas nesta mesa e se é tan fácil ou não é tan fácil o risco da operação e que o risco pode ser grande e que a tomar o má tempo desenvolvimento então o poderíico vai estar aí e tal sobre todo eso como a gente foca o tempo a energía de desenvolvemento nos próximos meses eu acho que focar energia em criar algo que que não é pela frente eu preferi focar em o modelo do futuro e como sempre  
**Aurelio Saraiva:** Ô,  
**Tulio Coelho Lemos Freitas:** construir no quarto  
**Aurelio Saraiva:** ô, Ricardo. Oi. Eh, eu acho que assim, nesse ponto, eu acho que a gente tá divergindo em estratégias de programas, tá? Porque, por exemplo, a frente de Afector tá construindo soluções em cima do legado, sabe?  
   
 

### 00:23:43

   
**Aurelio Saraiva:** enquanto a gente tá trabalhando na modernização, assim, se você quer que a gente foque, né, e atrasar a arquitetura e olhar paraa estrutura gêntica, né, o time de afecto deveria estar trabalhando em conjunto com a nova arquitetura aqui para construir  
**Tulio Coelho Lemos Freitas:** Dí está construindo nada para  
**Aurelio Saraiva:** solução.  
**Tulio Coelho Lemos Freitas:** operação produzado ainda. de factor está recorrendo o caminho para aprender como fazer o modelo idéntico. Não estamos  
**Aurelio Saraiva:** Sim, mas Sim, mas ele tá se conectando ao ele tá se conectando ao legado,  
**Tulio Coelho Lemos Freitas:** criando  
**Aurelio Saraiva:** não tá se conectando ao a à arquitetura nova, tá se conectando ao legado,  
**Tulio Coelho Lemos Freitas:** eu acho que o  
**Aurelio Saraiva:** sabe? Aí aí o que acontece aí eles vão trabalhar,  
**Tulio Coelho Lemos Freitas:** caminho  
**Aurelio Saraiva:** eles vão trabalhar seis meses lá para construir uma solução, né? Eh, que depois vai ter que ser refeita porque tem que se conectar a nova arquitetura.  
**Tulio Coelho Lemos Freitas:** eu acho que a solução que minimiza o nosso risco de negócio aqui e que não bagunça os programas em paralelo é desenvolver um portal intermediário da melhor maneira possível para não bater na operação, que essa era a nossa você falou sobre o programa de base, essa era a nossa hipótese inicial.  
   
 

### 00:24:48

   
**Tulio Coelho Lemos Freitas:** Pode ser também pode ser porte, mas eu acho que esse é o caminho de solução que coloca menos risco negócio, porque nova isso merec aqui entender um pouquinho mais, né? que para para uma pergunta mais para garantir moving part que tenho bom arquitetura na aula antiga o o portal de operações versus o MDO. Sim, é o ferramenta para o experiências de usuário em canal digital e modelo de agentes. Essas são as quatro coisas que eu estou mexendo. A experiência do usuário era algo que estava mapeado e a gente falou não mexa na experiência do usuário, vejan como está porque senão vai ser uma bagunça, tá? um projeto que vai ser grande a arquitetura nova ou antiga, agora falo eh o modelo de UMDO, a gente pensava que ia ter uma solução de futuro que não ia ter MDO, isso que estou percebendo, tá? Aí vamos aí. E aí depois o último aqui que é o modelo de agentes que a gente sabia que íamos a ver e que a tese original era estes agentes se van a aprovar agora com arquitetura antiga e depois com arquitetura nova. Aurélio, eu acho que isso estava mapeado. O a gente hoje está atacando a arquitetura antiga e depois atacará a arquitetura nova.  
   
 

### 00:26:12

   
**Tulio Coelho Lemos Freitas:** É como não fazer assim. É como fazer assim.  
**Aurelio Saraiva:** Não, e aí que tá, não, e aí que tá, a gente sabe que esse ponto, né? Mas o ponto é que é eh eh o que eu tô divergindo aqui é é que não faz sentido a gente atrasar a arquitetura de modernização, sabe? Olhando pro futuro que a gente não sabe exatamente ainda, né? Eh, por quanto tempo, sabe? Esse que é o ponto. A gente precisa modernizar antes disso.  
**Tulio Coelho Lemos Freitas:** a provocação era para pensar e o futuro para atrás como se falou de hoje para Eu vou ter que ter uma aula final vai ter uma arquitetura única. Sim. Só a camada de os agentes consumidos são uma série de controles aéreos lá dentro, tá? Mas mas vou p vou fazer isso, tá? Uma camada MCP e vai ter experiências de clientes e vai ter controladores aéos. de e a todo meio que plado no mesmo e iso é o que estou meio que tentando buscar os consultores eles están acisando aí en base a unha portal de controladores, non? Aquí teño os agentes iso está ficou claro para mim.  
   
 

### 00:27:31

   
**Tulio Coelho Lemos Freitas:** Agora a gente falou sobre o que que era essa arquitetura nova e se eu não lembro errado, essa arquitetura nova não era algo começado com piece of paper, senão que era tenho já uma série de componentes e eu vou ir adicionando outros componentes aqui dentro. Então se isso é assim, porque estou cachando tantação para plugar o que chamamos como arquitetura nova no MDO, sendo que ela já está plugada no MDO, porque a arquitetura nova é uma evolução da arquitetura antiga. Então é isso perdo, não estou conseguindo entender. Entendendo entendo que os novos componentes que a gente está criando para ter arquitetura nova funcionalidades do cor que forman parte do propio mdo por estar acoplado. Ja.  
**Aurelio Saraiva:** Sim, a gente tá eh eh a arquitetura atual, Sérgio, ela é altamente, o MDO é altamente acoplado ao core, né? assim, a gente não consegue ali logar os novos componentes de plataforma sem depender do do legado, né? a gente precisa separar esse processo porque senão a gente sempre vai ficar dependendo da de uma estrutura aqui de dados que a  
**Tulio Coelho Lemos Freitas:** Mas aí você, mas Aurélio, você arruma um problema que você não estar acoplado MMD,  
   
 

### 00:28:36

   
**Aurelio Saraiva:** gente  
**Tulio Coelho Lemos Freitas:** mas criar outro problema que me tenho que acoplar outro lugar, tenho que me conectar a outro lugar. Esse lugar ainda não existe.  
**Aurelio Saraiva:** mas a gente vai se conectar ao novo,  
**Tulio Coelho Lemos Freitas:** Então eu nome não existe.  
**Aurelio Saraiva:** não vai se conectar ao legado.  
**Tulio Coelho Lemos Freitas:** A gente não tem definido, não tem ninguém que sentou a abunda e falou eu vou ter isto, não existe. Então o MD mesmo tenho algo, eu tenho uma dificuldade que trabalho. Pode insistir, cara, eu não estou defendendo o MDO. Estou tentando falar que o MDO eu tenho um destination e eu tenho que fazer toda uma série de  
**Aurelio Saraiva:** Mhm.  
**Tulio Coelho Lemos Freitas:** integrações que são no C. que no outro modelo não tenho nada, não tenho aqui um projeto de como vou estar gerenciando a operação no futuro como controlador de voo. Não, não, não, não só como controlador de nem como operação atual. intermediário. É que não é intermediário,  
**Aurelio Saraiva:** No.  
**Tulio Coelho Lemos Freitas:** é que sempre vou ter uma operação. Vamos partir como isso.  
   
 

### 00:29:34

   
**Tulio Coelho Lemos Freitas:** A gente este projeto de nova arquitetura não estava associado ao modelo agêntico. Não, isso é falso. Sim, a gente não estava associado não estava. Essa nova arquitetura a tinha pensado ela para se pluar nas nossas experiências atuais que são uma experiência e a na web, experiência no app, uma experiência do consultório, isso tá desde o começo. Agora a gente está trazendo um modelo agente que vem funcionado.  
**Aurelio Saraiva:** Uhum. Correto.  
**Tulio Coelho Lemos Freitas:** Concordamos ou não concordamos? Então, como estava previsto resolver o problema junto ao que tô perdido, mas eu tô chamando de portal intermediário.  
**Aurelio Saraiva:** 100%  
**Tulio Coelho Lemos Freitas:** Essa essa evolução do portal atual de hoje para alguma coisa que plugue na nova arquitetura. É isso que eu tô chamando de intermediário. Portal atual. A gente tem isso que que é um portal no MDO que é fragmentado, que tem uma série de problemas. A gente desacopra o MDMDO, constrói um portal novo que vai consumir as APIs novas da arquitetura nova pro consultor usar.  
   
 

### 00:30:34

   
**Tulio Coelho Lemos Freitas:** É isso que eu tô chamando de intermediário. O que o Renato tá falando é isso é complicado para cacete. Vocês estão simplificando um problema que eu não acho que vocês vão conseguir resolver. É isso. A nossa hipótese era essa que você que você falou que é uma hipótese inocente. O que eu vou não tô falando para acabar a discussão agora não. Eu queria colocar como proposta a gente fazer um protótipo rápido desse portal intermediário para validar com o Renato e a gente entender se nós estamos confortáveis em seguindo esse caminho a distinção dos requerimentos é o MDO. Então você pode checar com o Renato, mas mais do que checar com o Renato e as funcionalidades usadas em MDO você vai cobrir se ou não. Então isso na prática é refazer o MDO porque vai refazer e posso falar posso falar que refazer melhor, mas é que quando você fala refazer melhor, falando do ponto de vista de fronte, OK, mas no back não, porque o back já vai est todo desacoblado. Perfeito. Que hoje o me deu é um um um macarrão de código, tudo junto do corte.  
   
 

### 00:31:30

   
**Aurelio Saraiva:** Não, não, não, não, não, não, não,  
**Tulio Coelho Lemos Freitas:** Deixa  
**Aurelio Saraiva:** não. Assim, o MD hoje é acoplado ao backend, tá? Ele é acoprado ao qual assim,  
**Tulio Coelho Lemos Freitas:** isso.  
**Aurelio Saraiva:** é uma coisa só,  
**Tulio Coelho Lemos Freitas:** Vamos então tá,  
**Aurelio Saraiva:** não existe frontend  
**Tulio Coelho Lemos Freitas:** mas vamos beleza. Então vamos a a falar então,  
**Aurelio Saraiva:** só.  
**Tulio Coelho Lemos Freitas:** portanto, de definition of da arquitetura. Para a arquitetura poder estar funcionando, eles têm que provar nas diferentes experiências que a gente tem. Isso com a premisa de partida não vamos a criar novas experiências, senão vamos ter experiência. Agora estão falando, não, não, mas que o MDO não me quero plugar lá dentro porque ele não é um fronte, beleza? Vou ter que criar um fronte que seja igual que o MDO desde pontista de fronte para colugar essa nova arquitetura. Então, basicamente essa nova arquitetura que criou a prova do algodão dela fala na Espanha ou a validação de que a arquitetura nova funciona é pluga isso na UX de www.  
   
 

### 00:32:21

   
**Tulio Coelho Lemos Freitas:** pluga isso na UEX do aplicativo, pluga isso dentro de um novo portal que tem que responder a todas as necessidades do MDO atual e pluga isso no que a turma Factory está acontecendo. Isso que estão falando. Sim. Que senão eu não podia, eu não sei se não qual era a estratégia para criar uma nova arquitetura. O entendimento que a gente tinha era arquitetura nova, não é? Isto foi frase de faixo humano turma. A arquitetura não é uma arquitetura nova, é uma melhoria sobre a arquitetura atual. Meu, se a melhoria da arquitetura atual é retira o mdo mas não resolve por algo, pô, se é fácil resolver uma arquitetura e retirar 90% do uso da funcionalidade e então se vira aí. A causa raíz dessa discussão é que os leads que hoje estão atendidos dentro dos portes, eles ficam só dentro do corpo e toda essa esse desenho de low application documents que a gente tem, eles hoje eles só tem informação replicada para o que a gente tá tentando fazer é que eles sejam a fonte da informação. Isso faz com que o MDO vai entendi. É, eu entendi.  
   
 

### 00:33:36

   
**Tulio Coelho Lemos Freitas:** Esse é o grande que a gente entendi. E a gente falando de alguns vezes é essa intervalo que assim eu vamos lá tomar prazos aqui em Q3. A gente teria a a a cidade do reachão. Não, não é, já tá já tá amanhã já tá em produção. Sim. E aí, aí eu lembro você falando, pô, eu preciso de não sei quanto tempo fazer discovery do MDO. Você já fez isso do na verdade não é do MDO, é da do decisor assistivo, que é o que tá nessa coluna do M. comentario porque eu problema quando a gente fala de medo estamos falando do portal actual que están usando o medo na verdade una parte de front consultor as diferentes ferramentas una parte grande de PAC que o PAC do front incorpora componentes de cor que están acopladas e que agora van a estar fora na nova arquitetura. Então o o cortar o que a gente está falando no replicar MD na integrada etcera. Eamos ter um front porque iso porque tenemos una parte de B que debería ser pequena que o porqueo vai conectar con plataforma de component. alin o ponto é o ponto é a frase que a Gabi trouxe é vou colocar um o portal que vai dar acesso ao persono ao assim que não se pode gerenciar uma operação.  
   
 

### 00:35:10

   
**Tulio Coelho Lemos Freitas:** Hoje é uma operação com aqui tem acesso a três coisas, tem regras, caracterização, tem movimentos, tem eh disparos, tem toda uma série de coisas que se isso está na no que chamamos a plataforma, beleza? Mas a intuição isso não está na plataforma.  
**Gabriela Marques:** Deixa eu, deixa eu não, uma dúvida para ver se eu se eu entendi. Eu acho que da parte de backend, todo mundo concorda aqui que esse portal intermediário, digamos assim, ele vai ser diferente, né? Totalmente diferente do MDO. É um backend que vai consumir componentes, é tudo desacoplado, é diferente do que existe hoje do MDO. Eu tô entendendo que o principal ponto aqui é o que vai tá exposto paraa operação trabalhar.  
**Tulio Coelho Lemos Freitas:** Uh.  
**Gabriela Marques:** É muito mais o fronte, tipo assim, o que o que que o consultor e eh parte de carterização, o que que vai est exposta ali para que a gente consiga continuar a operação dentro da arquitetura nova? É  
**Tulio Coelho Lemos Freitas:** Não sei, não sei,  
**Gabriela Marques:** isso.  
**Tulio Coelho Lemos Freitas:** eu vou insistir, tá? O portal a efeitos de usuário é o mesmo que a web. Verdade que você pela mudança da arquitetura não vai mudar a experiência da web,  
   
 

### 00:36:20

   
**Aurelio Saraiva:** Что?  
**Tulio Coelho Lemos Freitas:** certo? web tem um lead, um de préqualificação lá, ele cusá está aprovado, tem uma oferta, tem um app de documentos, tudo isso é experiência web, certo? Verdade que você vai criar uma nova arquitetura e vai pluar essa experiência? Efeitos práticos, o mesmo que o usuário que está falando que ele precisaria do MDO. Ele lá no MDO, no MDO visão usuário, não visão arquitetura de client que tem lá dentro. E tem os consultores, ligações, tem WhatsApps, tem caracterização, tem réguas, tem todo esse tipo de WhatsApp.  
**Gabriela Marques:** Entendi. Что?  
**Tulio Coelho Lemos Freitas:** Isso independentemente do que que tem por detrás, é uma experiência de usuário que é necessária replicar, usuário interno. Qual é a proposta de vocês sobre como se cria essa essa essa essa experiência? Eu não posso,  
**Gabriela Marques:** Tá  
**Tulio Coelho Lemos Freitas:** não vai ter porque vai ter um monte. Você tem seria seria pr para GR Zone,  
**Gabriela Marques:** entendido?  
**Tulio Coelho Lemos Freitas:** né, que a gente tá falando, né, e não para toda a experiência que aí se tornaria um projeto tamanho.  
   
 

### 00:37:42

   
**Tulio Coelho Lemos Freitas:** Pergunta aí como você quer tocar essa experiência da GRON. Não,  
**Gabriela Marques:** Não é tudo? É tudo.  
**Tulio Coelho Lemos Freitas:** o projeto mas você quer tocar isso?  
**Gabriela Marques:** É,  
**Tulio Coelho Lemos Freitas:** Como vocês querem tocar? Como vocês querem que a gente faça isso?  
**Gabriela Marques:** é.  
**Tulio Coelho Lemos Freitas:** Como vocês querem, desculpem a pergunta, como vocês querem implementar arquitetura nova sem resolver esse problema? Mas aqui,  
**Gabriela Marques:** Ô Túlio,  
**Tulio Coelho Lemos Freitas:** ó,  
**Gabriela Marques:** a proposta é diferente do que tá aqui.  
**Tulio Coelho Lemos Freitas:** eu arquitetura nova, arquitetura nova, não, talvez daqui de CJ, mas arquitetura nova está bem. Então você não arquitetura nova, beleza? arquitetura nova, como vocês esperam resolver o problema de não ter uma ferramenta de tour para que a operação faça isso pode ser isto a primeira vez que estamos pensando nisso a ideia era não tínhamos mapeado isto no começo um projeto de um ano a ideia  
**Aurelio Saraiva:** Na verdade tinha, tá Sérgio, assim, lá em dezembro a gente tava lá,  
**Tulio Coelho Lemos Freitas:** era  
**Aurelio Saraiva:** a gente já tava considerando que teria seria refeito o portal de operações, né, no caso MDO, para essa desestrutura.  
   
 

### 00:38:44

   
**Tulio Coelho Lemos Freitas:** acho que quem Quem refaría  
**Aurelio Saraiva:** O ponto é que o próprio time de  
**Tulio Coelho Lemos Freitas:** iso?  
**Aurelio Saraiva:** arquitetura tá tá tá sim.  
**Tulio Coelho Lemos Freitas:** Arquitetura no arquitetura.  
**Aurelio Saraiva:** Não, tá tá dentro do escopo. Tá dentro do escopo do do time.  
**Tulio Coelho Lemos Freitas:** Então dentro do entregar em setembro está refazer o portal.  
**Aurelio Saraiva:** Tá refazer o portal também.  
**Tulio Coelho Lemos Freitas:** Perfeito.  
**Aurelio Saraiva:** O ponto, o ponto, o ponto, Sérgio.  
**Tulio Coelho Lemos Freitas:** Então o ponto que está falando é para fazer o portal estava como três linhas não como 30 linhas.  
**Aurelio Saraiva:** Ó,  
**Tulio Coelho Lemos Freitas:** Esse é o  
**Aurelio Saraiva:** não, beleza. OK. Não, não estava,  
**Tulio Coelho Lemos Freitas:** ponto.  
**Aurelio Saraiva:** tava como três linhas, não tava como treta linha. O portal de operações está incluso a gente refazer, tá? O que acontece hoje, tá?  
**Tulio Coelho Lemos Freitas:** Eu acho que o novo portal estava previsto o que não estava previsto é que depois vamos a mudar ao novo modelico que vai ser diferente.  
   
 

### 00:39:26

   
**Tulio Coelho Lemos Freitas:** que no entendro estamos faltan cinco meses. Sim, na entrega de setembro temos um novo portado que funciona para a operação actual estamos no núcleo, tá? Estamos no núcleo e no mínimo temos arquitetura nova, todo a operação funcionando, não chegue prejuízo e a poso construir acima. Perfeito. E aí o negócio de de ter a o for controlador aéreo e demais tem uma evolução que já está todo na nova arquitetura. Preocupamento. Sim. Não, o meu o meu único ponto quando eu vi isso pela primeira vez foi essa parte do desenvolvimento da nova arquitetura esse portal de operações. Tenamos enenta que a vida vai ser corta. Não sei se não vai ser necessariamente corta, não se eh bom, pode ser que seja corta, mas pode ser uma vida que uma vida evolutiva que é essa vida como ha sido concebida agora que é para a construtora atual operando da mesma maneira para mesma experiência que agora vai ser a evolução tem que ser importante porque vai mudar muito aí aí um jeito de pensar poderia ser por entramos aí a ver a definição diso que está para setembro e ver se tem coisas dado que o tanque em setembro que estava pensado para fazer uma réplica do MDO do MDO de Front para entrar em setembro será que a gente já pode trazer algum dos conceitos de controle aéreo atrasamos um mês mais e entregamos mais mas esperemos que só quero avaliar porque não está tendo uma resposta clara e quizás é porque não está claro mais no timing de setembro  
   
 

### 00:41:06

   
**Tulio Coelho Lemos Freitas:** outubro está pensado pegar todas as fichas que estão hoje no MDO e replicar em um novo portal Não. Sim ou não?  
**Aurelio Saraiva:** Não, não, não, não tá, não tá. Pera aí, pera aí, pera aí. Vamos lá,  
**Tulio Coelho Lemos Freitas:** Deixa o falar também.  
**Aurelio Saraiva:** Sérgio.  
**Tulio Coelho Lemos Freitas:** Deixa eu falar e depois fala primeiro,  
**Aurelio Saraiva:** Tá bom.  
**Tulio Coelho Lemos Freitas:** depois Gabi, depois tá. Eh, a gente não fez um grande levantamento de todas as fitas necessárias dos MDOs para e tanto isso como um projeto. A abordagem que se tomou foi vamos construir a experiência eh que é possível fazer com a mínima interação ou nenhuma interação do serviço do uso do cliente final. E para cada novo case que a gente for convocando, a gente vai revisando e construindo a interface mínima que o operador precisa ter para habilitar aquela novo us case, aquele novo perfil de usuário. Mas eu não entendo como se implanta isso, porque você teria uma antiga e um MDO antigo para o 90% dos casos que teria que estar plogado na arquitetura antiga e um MDO novo progado na arquitetura novo para 10% dos casos.  
   
 

### 00:42:09

   
**Tulio Coelho Lemos Freitas:** Faria um um tombamento, uma faz um tombamento, cara. Não existe isso. Tipo ter uma base do usuário para migrar os usuários que estão migrados que não estão em migrados. Não dá nada isso. Não, não só existe. Não existe. Conforme for migrando a operação naturalmente na nova arquitetura e ela tá sendo eficiente, eu vou desligando essa aqui. É, entendeu? Mas existe você dar um número de clientes num num negó, como chama esse negócio? Blue um autonome ou como é que é?  
**Aurelio Saraiva:** É rol.  
**Tulio Coelho Lemos Freitas:** dois dois grupos 50% dos clientes são usuários registrados micros registrados arquitetura nova ou de usar registrado entra na web e fala quero un crédito iso bate contra aretura antiga ou bate contra aretura nova no começo É porque  
**Aurelio Saraiva:** Está unificado. Isso está unificado,  
**Tulio Coelho Lemos Freitas:** gráfica  
**Aurelio Saraiva:** Sérgio. Isso está unificado. O começo do funil é o mesmo para paraa arquitetura nova e paraa arquitetura antiga.  
   
 

### 00:43:10

   
**Tulio Coelho Lemos Freitas:** tá  
**Aurelio Saraiva:** O que a gente tá,  
**Tulio Coelho Lemos Freitas:** beleza é posto  
**Aurelio Saraiva:** o que a gente tá beforcando é somente a esteira de contratação que envolve a operação.  
**Tulio Coelho Lemos Freitas:** aprovação então ou é antes da aprovação de posto que é antes da  
**Aurelio Saraiva:** Pós PQ, pós PQ. Pós PQ.  
**Tulio Coelho Lemos Freitas:** aprovação.  
**Aurelio Saraiva:** Sim.  
**Tulio Coelho Lemos Freitas:** Então aí teria que aí teria que definir se aquele limite vai para um lugar ou se vai para outro. Não, isso é comum na minha sala que esta clar e então pego e eu falo posto que ele identifiquei o case que é um case bonito e se é um case bonito levo para arquitetura nova. Se é feio, no primeiro momento, se o que é feio, deixa naquitura legal e a gente vai criando, vai aumentando o número de cobertos pela nova eando para lá. E qual seria o planeamento a  
**Aurelio Saraiva:** Sim,  
**Tulio Coelho Lemos Freitas:** arquitectura?  
**Aurelio Saraiva:** essa é essa é a estratégia.  
**Tulio Coelho Lemos Freitas:** Mas então a pergunta Ricardo seria quanto teria 100% migrado?  
   
 

### 00:44:04

   
**Aurelio Saraiva:** S  
**Tulio Coelho Lemos Freitas:** A resposta seria quando 100% dos user cases estejem resolvidos na arquitetura. Inclusive no portal o que define é o portal. O que define não é arquitetura. Arquitetura resolve todos os casos desde o começo ou não? Arquitetura não portal seno arquitetura.  
**Aurelio Saraiva:** a arquitetura não resolve 100% dos casos iniciais.  
**Tulio Coelho Lemos Freitas:** Arquitetura en outubro debería ter todos os componentes desenvolvidos. e outubro vai ter toda a experiência do construtor competente o alargalo vai ser o portal. Então a pergunta é o portal vai começar com caso ouro e funcional limitada,  
**Aurelio Saraiva:** Sì.  
**Tulio Coelho Lemos Freitas:** etc. criando mais quando seria o fechamento do entend do portal estimativamente não sei se é janeiro e março e junho e a a nossa estimativa corrige aí se eu tiver errando aqui de memória, Aurélio, mas a gente tinha colocado de ter o objetivo de ter nesse ano 80% dos casos resolvidos pela nova arquitetura mais no portal. Exato. É certo. Sim. Certo?  
   
 

### 00:45:14

   
**Aurelio Saraiva:** Sim,  
**Tulio Coelho Lemos Freitas:** A nossa meta é 80% dos casos de alclect  
**Aurelio Saraiva:** sim. 80 ou 90%. Tá. Por quê? Porque a gente tem uns 10% lá,  
**Tulio Coelho Lemos Freitas:** resolvido.  
**Aurelio Saraiva:** uns 10, 15% do dos leaders que a gente tem uns ed cases que é muito manual que a operação trabalha e a gente não entendeu bem como é que resolve seu problema  
**Tulio Coelho Lemos Freitas:** Então a resposta seria que a final do ano a gente deveria ter um novo portal de  
**Aurelio Saraiva:** ainda.  
**Tulio Coelho Lemos Freitas:** operações que estaria reticando 80 90% da operação atual ao longo do caminho.  
**Aurelio Saraiva:** Sim.  
**Tulio Coelho Lemos Freitas:** Sim, sim. Todo processo arquiteturas. Se esse se é assim, isso aí se a gente aceita esse caminho, o nosso trabalho agora é montar um discover o mais rápido possível para ter essas etapasadas portal até. Só que na verdade uma desculpa, é que assim a gente começou mais rapidamente possível é uma piada porque o que acontece a a gente pode fazer um discovery de preinterpretação do MDO.  
   
 

### 00:46:21

   
**Tulio Coelho Lemos Freitas:** Isso é uma coisa. Então eu tenho um MDO, agora vou ter um novo portal de operações. Esse é um tipo de trabalho. Depois tem outro tipo de trabalho que vaga 3 anos para frente o que que você precisa. Isso. Esse é outro tipo de trabalho, controlador de voo. Contrador de voo que sempre vai ter alguma exceção. Preciso cobrir essa exceção. Está vendo o primeiro ou o segundo? Não, eu honestamente estava pensando no primeiro, mas mas estou bem efetivamente estou no tema picar porque simplesmente tem processos tem mas o ponto que você colocou e também a gente pode pensar num passo além que é como que vai funcionar o controlador de voo e como é que a gente desenha já como se como posso se inicialmente tem algum jeito de intentar mudar os processos atuais e levar para algo um pouco mais parecido ao que estou pensando para frente Uhum. É o que eu ia falar que a gente falou muito de modernização de arquitetura e o que tava a gente tava mostrando aqui são apenas casos dois homens que é uma pequena parte de tudo que a gente tá falando. Tá.  
   
 

### 00:47:30

   
**Tulio Coelho Lemos Freitas:** Quando você falou assim, então a gente tem que puxar um descobro de como que o que que do MDOV tá lá, eu acho que faço mais parte do escobo de modernização de arquitetura que eles também atuam dentro do portal de  
**Gabriela Marques:** É, deixa eu não,  
**Tulio Coelho Lemos Freitas:** operações.  
**Gabriela Marques:** só vou fazer uma observação e uma e uma proposta. A a modernização de arquitetura, o portal de operações está contido nela.  
**Tulio Coelho Lemos Freitas:** Sc  
**Gabriela Marques:** Se vamos ter todas as features do MDO atualmente ou não, eu acho que vai depender desse discovery que já está sendo feito, porque pode ser que hoje dentro do MDO nós tenhamos features que não são nem usadas. Então, o nosso objetivo é ter um portal de operações que ele seja eficiente e tenha tudo que o consultor precisa para poder eh concluir uma operação.  
**Tulio Coelho Lemos Freitas:** Mas Gabi, desculpa,  
**Gabriela Marques:** E aí de repente diga  
**Tulio Coelho Lemos Freitas:** mas um comprimento, mas aí já nessa visão do controlador de voo futuro, entendeu?  
**Gabriela Marques:** Sim.  
**Tulio Coelho Lemos Freitas:** Essa é o  
**Gabriela Marques:** Aham. Perfeito. Perfeito. E aí eu acho que como o próximo passo aqui numa próxima reunião, a gente pode trazer a nossa a nossa proposta de portal de operação.  
**Tulio Coelho Lemos Freitas:** ajusto.  
   
 

### 00:48:30

   
**Gabriela Marques:** E aí tô falando de tela. E aí a gente pode até fazer uma comparação com o MDO que existe hoje pra gente ver o que fica e, enfim, o que que tá mudando. E junto a isso a gente pode também reforçar como que vai ser o rollout dessa modernização de arquitetura, porque o rollout ele vai ter que acompanhar também o portal, né, e vice-versa pra gente garantir que todos os casos de uso que a gente passe pela pela jornada nova, eles estejam contidos dentro do portal de operação que você entrega.  
**Tulio Coelho Lemos Freitas:** lado vai ser premio e foi concursado e eu acho que se somos capaces de esconder duas preguntas temos primeira pregunta a final do ano 31 deor que a gente pode ter agora de toda la funcional que o consultor no MD que porcentrutores deberían ter 80% 90% mas também entender se é 80% de ser 20%ante que que casos son que comersidades é uma primeira pregunta importante a outra pergunta é esse novo portado de operações que vacinando a 80 90% de cobertura, etcétera. Se agora hoje mesmo a gente tivera que fazer una visão do futuro de ese portal que é outra coisa porque vai ter que atender a necesidades orquestadores tambén vai ter que atender de transbordo a humanos algunos casos qual seria o a maior hipótesis a funcionalidade de portal futuro e como compara con portal de operações que vai acudir esse 90% do MDO va respondendo estas duas preguntas vamos a encontrar quais son os desafios reales,  
   
 

### 00:50:24

   
**Tulio Coelho Lemos Freitas:** não de cobertura operação actual e de desenvolvimento de frente quer falar  
**Aurelio Saraiva:** O, não, não, não. tinha levado ela mão, mas era para complementar a Gabi ali, né?  
**Tulio Coelho Lemos Freitas:** alguém  
**Aurelio Saraiva:** Que assim, eh, a gente vai fazer os as ficha do portal de opera do do MDO, mas uma grande parte do MDO não é mais assim, não tem mais sentido. Os consultores estão preenchendo campos e apertando o botão que não fazem nada, não serve para nada, sabe?  
**Tulio Coelho Lemos Freitas:** aí de novo. Dá um exemplo.  
**Aurelio Saraiva:** tá no código.  
**Tulio Coelho Lemos Freitas:** Dá  
**Aurelio Saraiva:** Eh, a gente tem alguns campos,  
**Tulio Coelho Lemos Freitas:** uma  
**Aurelio Saraiva:** por exemplo, ali que o usuário preenche como motivo da motivo do da análise ou motivo da rejeição. Assim, eu ten eu tenho que pegar exatamente ali, tá, Sérgio?  
**Tulio Coelho Lemos Freitas:** saco.  
**Aurelio Saraiva:** Vai assim motivo da rejeção que assim o consultor tá preenchendo aquela informação e assim ela não tá indo para lugar  
**Tulio Coelho Lemos Freitas:** M.  
**Aurelio Saraiva:** nenhum, sabe? Mas assim, todo dia o consultor preenche essa informação no campo da tabela e ela não é mandada paraa política, não é mandada para lugar nenhum.  
   
 

### 00:51:30

   
**Aurelio Saraiva:** Assim, tem várias situações muito parecidas com essa aí. Por quê? Porque isso aí foram foram vários experimentos que foram feitos ao longo dos anos e ficou lá no no portal e a isso vai limpar, né?  
**Tulio Coelho Lemos Freitas:** está claro e está entendido isso, tá? Tem campos que são não úteis, que não tem uma uso posterior e tal. E a isso provavelmente você não tem que desenvolver. Me parece que criar campos não é a grande complexidade, se a complexidade que vai ser a gestão de fluxos de fluxos que sempre atrapalha para caramba aí na operação, não Aurélio mais que tampouco precisamos aí andar muito mais nisto. Tem aí um processo de de um certo descobre no que que é de fato isto porque nos falta un pouco de linguagem para garantir que temos um alinamento entre todos de que está feito. É, eu fiquei tranquilo na última e com o Aurélio Thago, porque duas coisas, acho que um ficou o entendimento que a gente chegou agora aqui no final de que arquitetura nova, é que eu não tô na conversa de arquitetura nova, então eu não sei o que é arquitetura nova, tá? Então eh, mas eu imagino que seja alguma coisa aí agora Renato acho que você tem que lá para você entender, porque de não depois fal mas um ponto, por que que eu fiquei tranquilo que eu quero dizer?  
   
 

### 00:52:42

   
**Tulio Coelho Lemos Freitas:** Porque eu entendi que a cultura nova é um processo novo, como falou, topo do furior é pequeta aqui que a gente tá falando relacionamento com cliente a conversão, mas aqui eu vou começar a botar na pintura nova, todo mundo quer cliente ouro, cliente que é muito espaço de conversão, que aí sim eu posso ter um portal minimamente diferente do MDO, porque ele vai ser muito mais simples a interação que eu não sei qual é no futuro ainda no final. Enquanto isso, para não penalizar a operação, eu entendi que a gente combinou que o MDO continuaria aqui com a operação. Sim, a gente não vai desligar. DO e aqui continuaria para poder operar. Você começar com 0% vai mudando, vai mudando ideal de ano será 80%. Mas agora aí um pouco mais e a gente tem aí o estamos aí com marquotar a gente para seu trabalho aí aquela pergunta que eu fazer antes o sega na arquitetura antiga e então temos que gerenciar aí a interação entre o agente como transborda para o consultor e com essa complexidade de interação entre agente e consultor em no MDO ou ele já começa a trabalhar sobre o portal no ten definição que me parece ao  
   
 

### 00:53:52

   
**Aurelio Saraiva:** O sea,  
**Tulio Coelho Lemos Freitas:** que dentro do desafio de menos complexo pero iso es como temos a que performan logo como plugan sistemas de bacer tomar mais ou menos temper de performance pagando está cobrindo em outubro vai estar cobrindo 70% vai estar 50 que embora está cumprido ele não está consigo fechado e ele está indo para o consultor Como resolve esse problema com a tua antiga e conversa com ela ou não com o modelo que ten momento paraando para ele poder falar te passo o construtor que o já faz e te volta e isso estamos fando com a turma do bitx com o car essa funcionalidade lá que condutor entra e apaga e a retorna para o o agente. Jogersou, fechou a conversa a volta. Aí o agente continua, transborda, responde, fechou a conversa volta. Isso é uma fisa, isso onde ele coloca. Isso precisamos ter em qualquer caso. Não legal na E mas aí que tendo, se a gente espera ter a a nova. Não, não falo esperar, eu falo e você falando você ten autoservicio, non?  
   
 

### 00:55:46

   
**Tulio Coelho Lemos Freitas:** e e as xornadas de ouro e o você ter audas. O que estamos falando é para eh a jornada ouro vamos a comenzar a ter essa dualidade do proceso. A jornada vai a portal novo o resto vai antigo porque dependendo de que o que o transbordo vai demandar todo o consultor ou consultor o trabalho que o consultor vai ter que facer é estreito. votarot rapidamente a jornada oro ela permite que o cliente faça serviço lugar, né? Não tem que agente. Tá bem, tá bem, tá bom. que não o que consultor que o que resta para fisamento é pequeno isso é o que decide que entendi que 930 assim o que acontece o cara entra lá e o cliente perfeitinho direito R$ 10 entra tal automátic automático muito bom e aí o cliente aí antes não tem 10 14 acabou tudo então não é não ele é um porco ele tem todo um Certo, ele é um ouro porque você não sabe que o final vai falar que ele não quer, que ele quer, ele quer 14.000 todo ouro até o final tá perfeito. Tá perfeito.  
   
 

### 00:57:12

   
**Tulio Coelho Lemos Freitas:** Aí 14 não 14 não. 14 tem que refacer aí esse fluxo de construtor como se faz na arquitetura nova? Onde ele faz? Nesse caso legal arquitetura legal. Sim, mas se que ele já está na nova. Eu quando ele toma uma deve tomar decisão de bifurcação, ele falou este ele vai para novo aí entra na novo e é o que a gente fala. Mas isso não é um problema do sistema de um problema geral. Sim. E aí um um ponto de convivência de dois sistemas em paralelo com funcionários diferentes. Eu boto um cara que eu penso um cara bom, vocês podem pegar as caras que são bons vai ter um 80% embora são perfeitos maravilhoso, 80% tem refluxo. Como ten refluxo preciso ter a capacidade de refluxo não? Isso está no pegar arquitetura nova nova pega isso e bota arquetitura. Não existe. Entendia a questão. Fazem aí o dobro o duplo clique aí porque tem uma certa complexidade. Eu acho que esse ponto a gente precisa fazer um duplo clique, né?  
   
 

### 00:58:13

   
**Tulio Coelho Lemos Freitas:** Esse ponto da que o ouro ele é bom porque ele é triploz só que ele só que a conversão dele ainda precisa de um consultor. Esse é o ponto. Não é que precisa cara que ele não vai. Um tem pendência segmente. O número hoje é 0.2% 2% desse cliente sozinho ao serviço. Ou seja, tem alguma coisa que precisa consultor, precisa de além do consultor é entender o que que é esse pridade de consultor. E aí você pode falar, não é? Que como um cliente que é muito bom, que não tem isso nto nisto, a necessidade de features para esse mundo é menor. Se isso é assim, estamos no lucro. Aí se caso, tá? Só que o problema é que se esse cara tem um refluxo, isso é complexo e me parece que a personagem não tem refluxo, é algo que não é melhor, tá? Tem mais nada lá dentro, mas isso não muda o frame que a gente tá combinando aqui, né? de olhar essas essas duas frentes, como que a gente tem um portal de operações no final do ano com 80% e e que a gente vai conseguir fazer a migração e ao mesmo tempo como é que a gente desenvolve isso olhando pro futuro controlador sempre que as coisas que você na sequência realmente te confirma porque eu insisto, se eu mudo o valor de secar, isso é algo simples de fazer ou é um refluxo clássico que tem todo para ser feito?  
   
 

### 00:59:26

   
**Tulio Coelho Lemos Freitas:** Mas eu vou explicar o caso ouro. OK. Qual é o caso ouro? Então o bom o caso ouro é o que a gente é que a gente não tem como faloria renda e o refluxo não não  
**Gabriela Marques:** Provante.  
**Tulio Coelho Lemos Freitas:** pode ser o refluxo poderia ser ter que tocar vistoria a pesar de que tinha sal eh pode ser pode ser problema então o problema o o ponto o ponto que a gente fez né a gente precisa ter o o a jornada ponta a conta da arquitetura nova para começar a tratar esses identificar e tratar esses casos. Hoje a gente ainda não tinha essa jornada, a gente tá essa semana concluindo os últimos já tinha, mas é que é que a gente pode pegar o caso que acontece hoje, então quantos por ouro que tem refluxo, por exemplo, como que a gente vai resolver esse refluxo na arquitetura nova? É isso. Só dar uma mergulhada nisso.  
**Gabriela Marques:** É. E aí, ô Mazuk, a Tati já tá puxando todo esse discovery,  
**Tulio Coelho Lemos Freitas:** Sou eu.  
**Gabriela Marques:** tá? Todos esses dados. a TAT,  
**Tulio Coelho Lemos Freitas:** Quem  
   
 

### 01:00:29

   
**Gabriela Marques:** a PM de da modernização de autoecit, a gente já tá puxando toda essa parte  
**Tulio Coelho Lemos Freitas:** a gente só assim o cliente ele conversa o seguinte, ele levanta a mão. Então levanta a mão, ele cai no mcoro, não é só refluxo, por exemplo. Então o cliente de serviço levantou a mão, exeço, o problema é se tem um refuso que conecta con etapas da triple sens porque todo o resto da funcionalidade o novo portal precisa ter esse cliente não pode passar por novo portal. É, ele levanta a mão para quê? Então normalmente para engajar, para fazer uma pergunta. Aí se a gente não tá acoplado ao lado do deck, entendeu? Aí ele vai levar gente até o final do funil. Eu não sei o quanto que isso vai ser efetivo. Igual consor se as funcionalidades, inclusive dentro de triple sessão, não está em conteúas dentro da nova plataforma, a gente não vai conseguir cobre. Não, tá bom, tá entendido? Eh, vamos a ter uma, acho que um banho de loja da gente sobre a o que que está, quais são os building blocks do portal e o que que a gente estaríamos construindo e o que que não estaríamos construindo, me parece que seria importante. Pode ser que não perfeito e tal, mas estou muito, me parece que estamos muito longe. Quando a gente consegue isso, Gabi? Você acha? Acho que o primeiro outline a gente até colocou num num slide à frente que a gente não chegou nele, mas tem algumas evoluções.  
**Gabriela Marques:** Não, em em Auto a gente dividiu em duas entregas o portal. Primeira parte em Q2 e a segunda em Q3. A primeira parte do Q2 era mais voltada paraa formalização, que é o descovery que a gente tá puxando agora. link3 era mais voltada para atendimento ao cliente. Deixa eu voltar com a Tí eu eu pego uma data com ela de quando a gente consegue passar um material legal aqui com todo mundo.  
**Tulio Coelho Lemos Freitas:** Aí eu sugeriria que o Renato China do Renato se volva para fazer o presso teste, não? Porque final é tá não entendi que fixo mas isto como funcionará isso como funcionará isso como funcionar para excessal e aí a gente se encontra  
**Gabriela Marques:** fechado. Valeu, Aurélio.  
**Aurelio Saraiva:** ficamos nós aí. Tá.  
   
 

### A transcrição foi encerrada após 01:03:00

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
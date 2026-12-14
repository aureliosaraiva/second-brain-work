# ð Anotações  

 23 de out. de 2025

## Arquitetura: Steering Committee

Convidados [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Arquitetura: Steering Committee](https://www.google.com/calendar/event?eid=NTI2NnFhc3RlaGJhM2RldjM0bmY2NWJudTRfMjAyNTEwMjNUMTMwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [ARQ0001 - Arquitetura de Orquestração](https://docs.google.com/document/d/1i77CHgHruOyG3GR_GvNWxKXp2vt05ZkwvliILoVCb-0/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.s5j7ojhe5au3) 

  

### Resumo

Eduardo Maçan iniciou a reunião pedindo feedback sobre o resumo da discussão anterior, com Sergio Orugian Scudelari Telles e Eduardo Costa confirmando que o resumo capturou a essência. Renato Zannon sugeriu que a equipe precisava aprofundar na definição do status do lead na "L application" e discutiu-se que a "L application" deveria conter apenas status de alto nível, com detalhes mais granulares orquestrados em módulos menores, ideia endossada por Ana Lucia. Eduardo Costa explicou que, atualmente, a "L application" atua como um repositório de dados, e Renato Zannon e Aurelio Saraiva concordaram. Eduardo Maçan e Eduardo Costa destacaram que o valor da "L application" reside no compartilhamento de dados e na definição de contratos padronizados. Renato Zannon expressou preocupação de que o modelo atual se assemelha a uma "coreografia light", e Aurelio Saraiva concordou com a necessidade de padronizar essa distribuição do workflow. Eduardo Costa mencionou que Aurélio Saraiva havia sugerido que a "L application" fosse mais inteligente e propôs que um orquestrador atuasse como uma "fachada" para componentes de plataforma compartilhados. Renato Zannon levantou a preocupação de que, em um modelo de coreografia, um bug na "L application" poderia interromper o fluxo do produto, e Aurelio Saraiva expressou cautela em relação ao orquestrador chamar diretamente os componentes da plataforma. Sergio Orugian Scudelari Telles sugeriu a criação de protótipos ou desenhos ricos para discutir como os diferentes cenários seriam resolvidos e Eduardo Maçan pediu voluntários para dar continuidade ao documento. Eduardo Costa sugeriu que a equipe trabalhasse com algumas premissas e exercitasse cenários. Eduardo Maçan e Renato Zannon discutiram a necessidade de balancear fluxos assíncronos com fluxos síncronos e evitar a criação de múltiplas orquestrações. Sergio Orugian Scudelari Telles se ofereceu para fazer um desenho da visão de benefícios e Edu Costa se comprometeu a resumir as decisões e dúvidas em aberto no documento.

### Detalhes

  - **Revisão do Resumo da Reunião Anterior** Eduardo Maçan iniciou a reunião pedindo feedback sobre o resumo da discussão anterior. Sergio Orugian Scudelari Telles confirmou que o resumo capturou a essência, especialmente sobre a replicação de dados em repouso e em trânsito, e o papel da "L application" como fonte da verdade ([00:00:00](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.7npt1fojaged)). Eduardo Costa também concordou com os pontos, destacando que a "L application" deveria ser a fonte da verdade, mas não ter responsabilidade de orquestrar ([00:03:10](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.5oya6fw36wbe)).
  - **Profundamento na Definição da "L Application"** Renato Zannon sugeriu que a equipe precisava aprofundar na definição do status do lead na "L application", argumentando que o conceito atual permitia muita margem para interpretação e corria o risco de levar a complexidades desnecessárias, como a criação de status excessivos para fluxos específicos ([00:05:24](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.1heej39lgpjk)). Ele usou um exemplo do produto Home, onde uma etapa de "pré-laudo" foi criada fora do core para evitar gastar tempo em avaliações de imóveis em regiões não aplicáveis ([00:07:07](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.vvvkqou0uttf)).
  - **Níveis de Abstração e Flexibilidade da "L Application"** Eduardo Costa propôs que a "L application" deveria conter apenas status de alto nível, enquanto os detalhes mais granulares seriam orquestrados em módulos menores ([00:08:26](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.2avqka8sym1g)). Renato Zannon expressou preocupação sobre a "L application" lidar com a ordem dos processos, preferindo que ela acompanhasse requisitos não ordenados, deixando a ordem para uma camada de orquestração mais maleável ([00:11:45](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.g9hjknfq27fl)). Ana Lucia endossou a ideia de que a "L application" deve ser mais genérica e que a customização do fluxo, incluindo a ordem dos passos, deveria ser responsabilidade de cada produto e canal ([00:13:17](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.xwo1vbtzvqvl)).
  - **Função Atual da "L Application"** Eduardo Costa explicou que, atualmente, a "L application" atua como um repositório de dados, onde as Unidades de Negócio (BUs) inserem informações, mas ela não toma ações automaticamente com base nesses dados ([00:16:10](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.o1tnhitdgj5g)). Aurelio Saraiva e Renato Zannon confirmaram que a "L application" funciona mais como um banco de dados ou um "report" do que um sistema de orquestração inteligente ([00:17:28](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.b0sum9yf4vl4)).
  - **Valor da "L Application" como Componente Compartilhado** Eduardo Maçan e Eduardo Costa destacaram que o valor da "L application" reside no compartilhamento de dados e na definição de contratos padronizados, o que facilitaria a construção de um backoffice unificado e simplificaria a camada ao redor dos produtos ([00:21:34](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.bb82ytb8nul5)). Isso permitiria que as BUs se concentrassem em suas regras de negócio específicas, sem se preocupar com o armazenamento de estado ([00:23:05](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.xsuhec4dm43o)).
  - **Orquestração vs. Coreografia** Renato Zannon expressou preocupação de que o modelo atual, onde os produtos criam passos na "L application" e reagem a esses eventos, se assemelha a uma "coreografia light", resultando em um fluxo de trabalho muito distribuído ([00:23:05](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.xsuhec4dm43o)). Aurelio Saraiva concordou com a necessidade de padronizar essa distribuição do workflow, propondo que um sistema de orquestração centralize as regras, mesmo que não esteja dentro da "L application" ([00:24:54](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.mznhkgf3oomy)).
  - **Sugestões para uma "L Application" Mais Inteligente** Eduardo Costa mencionou que Aurélio Saraiva havia sugerido que a "L application" fosse mais inteligente, reagindo a eventos de outros componentes (como precificação) para salvar dados automaticamente e reduzir o esforço das BUs ([00:25:55](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.oenlv8w8akzu)). Eduardo Costa também propôs que um orquestrador atuasse como uma "fachada" para componentes de plataforma compartilhados, como biometria e análise de documentos, para simplificar as integrações para as BUs ([00:46:20](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.miv9lstcq5i)).
  - **Desafios e Soluções para a Orquestração** Renato Zannon levantou a preocupação de que, em um modelo de coreografia, um bug na "L application" poderia interromper o fluxo do produto ([00:30:18](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.d3ps1bow14u5)). Ana Lucia distinguiu a "L application" como um registro da operação atual e a configuração de etapas como algo separado, onde a ordem dos passos seria definida por produto e canal ([00:31:35](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.7537uryeyskl)). Aurelio Saraiva expressou cautela em relação ao orquestrador chamar diretamente os componentes da plataforma, argumentando que isso dificultaria a adaptação a diferentes canais de comunicação, como web ou WhatsApp ([00:52:33](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.1n4bl9b1t9ie)).
  - **Próximos Passos e Prototipagem** Sergio Orugian Scudelari Telles sugeriu a criação de protótipos ou desenhos ricos para discutir como os diferentes cenários seriam resolvidos ([00:54:16](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.wnmvcx75zr7m)). Eduardo Maçan pediu voluntários para dar continuidade ao documento, sintetizando os pontos discutidos e complementando-os ([00:55:35](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.5d8nh5r4btt6)). Eduardo Costa sugeriu que a equipe trabalhasse com algumas premissas, como a de que a "L application" não é responsável pela orquestração, e que a equipe deve exercitar cenários para entender como os diferentes produtos se encaixariam no novo modelo ([00:56:44](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.7vogachimne6)).
  - **Natureza Assíncrona e Síncrona dos Fluxos** Eduardo Maçan e Renato Zannon discutiram a necessidade de balancear fluxos assíncronos (que exigem interação do usuário, como biometria) com fluxos síncronos (como análise de crédito) e evitar a criação de múltiplas orquestrações ([00:58:04](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.9gs1lz2bdwjo)). Sergio Orugian Scudelari Telles se ofereceu para fazer um desenho da visão de benefícios e Edu Costa se comprometeu a resumir as decisões e dúvidas em aberto no documento ([00:59:32](https://docs.google.com/document/d/1HrU-e8zJ5A6TkVocnZ5ysEDuPZF79cYBpc3ZXzepYP0/edit?ouid=108913238464406425154#heading=h.dki1b89757s5)).

### Próximas etapas sugeridas

  - Eduardo Costa sintetizará os pontos e as dúvidas que ficaram em aberto, complementando o documento de referência.
  - Sergio Orugian Scudelari Telles e Eduardo Costa criarão designs ou protótipos ricos (com base nas premissas acordadas) para produtos como consignado e auto, para serem discutidos na próxima sessão.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rxuLuaz4IW8lkAHVY8aXDxISOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 23 de out. de 2025

## Arquitetura: Steering Committee - Transcrição

### 00:00:00

   
**Ana Lucia:** Olá, tudo bem?  
**Eduardo Maçan:** Olá, bom dia. Bem tudo junto.  
**Sergio Orugian Scudelari Telles:** Bom dia, M. Eu  
**Eduardo Maçan:** Dia lá então.  
**Eduardo Costa:** Bom dia,  
**Eduardo Maçan:** Aurélio não vem. Ele disse que tava com a conflito de agenda. Então vamos de onde a gente retoma? A gente tinha, eu tinha feito lá o resumo. Vocês chegaram a dar uma olhada no se capturou ali a o espírito Да.  
**Sergio Orugian Scudelari Telles:** cheguei a olhar assim, maçã. Eu acho que capturou. Inclusive, eu ia escrever algumas coisas que já estavam escritas, então eu acabei que não adicionei nada, né? Nenhum ponto. Eh, acho que o que eu ia escrever que já tá escrito é a questão da replicação dos dados que a gente falou. Acho que a questão dos dados em repouso ficou e dados em trânsito também ficou muito claro, né?  
**Eduardo Maçan:** e Eu aí eu conto o segredo.  
**Sergio Orugian Scudelari Telles:** De de quem é o dono da informação.  
   
 

### 00:03:10

   
**Sergio Orugian Scudelari Telles:** Eh, que mais? O papel da alcation também. tava bem bem escrito e foi exatamente o que nós falamos.  
**Eduardo Maçan:** Na verdade, eu eu peguei da transcrição texto e só tentei colocar nos tipo tentar pegar um um pedaço que sei lá, o Zanão falou, outro pedaço que a Nalu falou e essas duas coisas são similares e parecem fazer  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Eduardo Maçan:** parte dessa dessa sessão aqui.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** Mas acho que a mágica é usar a transcrição do do Gemini e pedir para ele e e pegar ali do do dos pontos ali da síntese dele ali, de repente fazer umas perguntinhas a mais ali para ele sintetizar o diferente, alguma coisa que não ficou e linkcar o o histórico depois, né? Acho que é acho que ser um parece funcionar bem, né?  
**Sergio Orugian Scudelari Telles:** S Uhum.  
**Eduardo Maçan:** enquanto prática. А  
**Eduardo Costa:** É, mas dos pontos que estão no documento ali, eu também concordo ali, né, em relação a L application, ser a fonte da verdade, mas não ter a responsabilidade de orquestrar.  
   
 

### 00:04:24

   
**Eduardo Costa:** Eh, o ponto que a gente conversou dos eventos transacionais analíticos e a parte de replicação aí que o Sérgio comentou já. M. Aha.  
**Sergio Orugian Scudelari Telles:** E da orquestração também, né? De orquestração a coreografia. Acho que todo mundo tá confortável com isso, né?  
**Eduardo Costa:** Sim.  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Eduardo Maçan:** Só quem quem surgiu aqui. É o Aurélio mesmo ou é o Fátomo do Aurélio?  
**Renato Zannon:** É só o Sarai aqui.  
**Eduardo Maçan:** Waltergo.  
**Renato Zannon:** Hum. Eh, sobre o Sim, agora dá o mais boa.  
**Sergio Orugian Scudelari Telles:** Trem.  
**Aurelio Saraiva:** Oi, gente, vocês me escutam?  
**Sergio Orugian Scudelari Telles:** Sim.  
**Aurelio Saraiva:** Ah, não. Beleza. Eu tô no trem aqui, então tá bem ruim.  
**Renato Zannon:** Fechou.  
**Aurelio Saraiva:** Bļe.  
**Eduardo Maçan:** Então acho que Ja.  
**Renato Zannon:** Boa. Eh, eu ia só colocar uma reflexão. Eu concordo com tudo que foi foi escrito e dito até agora.  
   
 

### 00:05:24

   
**Renato Zannon:** Eh, mas pegando no cenário ali da Lication, eu acho que a gente ainda precisa aprofundar um pouco mais, eh, no sentido de, eu não discordo do que tá escrito, mas acho que tem muita margem paraa interpretação no que tá escrito ainda. Eh, e aí eu acho que a gente precisa conseguir destrinchar um pouco melhor ainda o que que a gente quer dizer com o status do lead, eh, que que é regra de negócio, que que não é, eh, que que é operação, o que que não é, porque eu acho que aí ainda tem muita margem pra gente acabar jogando temas que são, na verdade, de fluxos específicos e querer jogar olhar na lo application e usar ela como o principal eh a única máquina de estado possível para um produto, tentar usar ela como o único, a única fonte de status e querer criar 87 status diferentes dentro dela para por conta disso.  
**Sergio Orugian Scudelari Telles:** M.  
**Renato Zannon:** Eh, e aí eu ia eu tava pensando, eu ia trazer um exemplo aqui para debate eh, de um caso que eu peguei vários anos atrás, eu confesso que eu nem sei se existe ainda, mas na época foi fonte de bastante discussão, que é no produto de home, eh, a gente tem uma etapa que é de laudo, né, que é bastante complexa, burocrática e tal, eh, e que é ou pelo menos era bem lá na frente da esteira, né?  
   
 

### 00:07:07

   
**Renato Zannon:** Então, a pessoa já tinha passado por crédito, etc. E às vezes acontecia da gente fazer o laudo e ver que a pessoa não tava numa região que não era aplicável, eh não fazia sentido pra gente. A gente gastou maior tempo para descartar a pessoa lá na frente. E aí foi instituída uma etapa com o melhor nome do mundo que é a pré-laudo, que é uma etapa que a gente faz logo no comecinho, logo pós a PQ, que olha basicamente resumo da história, tá? pelo menos como era no passado, a gente olhava a a o endereço da pessoa no Street View e aí com base no Street View a gente decidia eh se aquela região, a fachada do imóvel, etc, já seria o suficiente pra gente descartar aquela operação. E a gente já falava que não era aplicável. Eh, a gente jogava, ó, boa, muito boa, não sabe também. Eh, então, e a gente jogava essa esse cara no Camunda, tá? E e eu confesso que eu acho esse isso como um caso de sucesso do Cama, a gente ter conseguido criar essa essa essa etapa que era absurdamente manual, tá? Era literalmente a pessoinha que puxava a tesca, ia lá, executava.  
   
 

### 00:08:26

   
**Renato Zannon:** Eh, mas tem isso uma forma que a gente não precisava alterar o core, etc., para para conseguir permitir isso. Meu receio da forma que a gente tá desenhando a low application é a gente não deixar estrito o suficiente a ponto das pessoas acharem que etapas como essa deveriam ser algo que a low application traqueia pra gente saber que a pessoa já passou pelo pré-eludo ou não, por exemplo.  
**Eduardo Costa:** Então, mas neste caso, vamos pensar num cenário que talvez d, não sei se era o caso, mas às vezes dentro da etapa de pré-laudo tem uma série de ações que são feitas, vários estatus que ele pode ir progredindo, né? Aí eu não sei se uma ideia inicial de low application era ele ter os status, mesmo que alguns deles seja algo mais alto nível, sabe? do tipo está em fase de pré pré-laudo. Talvez ele não saiba diretamente responder os detalhes ali dentro de pré-laudo, porque isso vai est em um contexto menor, orquestrado ali, num módulo menor, como você comentou, mas pelo menos no alto nível ele saberia dizer os detalhes, né, para que se alguém precisasse ter uma visão geral assim da da application mesmo que é autonível, ele saberia responder. Eh, mas do jeito que você falou, eu concordo, né?  
   
 

### 00:09:48

   
**Eduardo Costa:** se lê ali ao pé da letra, pode ficar essa dúvida do tipo, todos os micro etapas eu precisaria colocar em low application ou só alguns steps principais, então talvez alguns exemplos e e aí se tiver mais de um produto pra gente colocar ali algum exemplo, acho que ajudaria assim na hora que tivesse uma a uma documentação final com a com a diretriba. M.  
**Eduardo Maçan:** a gente consegue ter um subconjunto comum ou cada BU, cada realidade é completamente diferente das demais, porque a gente poderia dividir isso em dois em dois níveis hierárquicos, né? um que seria o, sei lá, os grandes, eh, steps ali da até a o fim da da originação e um espaço para cada produto, para cada BU, eh, colocar ali o, sei lá, o registro de que momento dentro do step aquilo tá. E aí assim teria uma parte que seria ter uma curadoria maior, que são essa parte do, sei lá, da do do da máquina de estados que fica gerenciada pela pela pelo application.  
**Renato Zannon:** Eu  
**Eduardo Maçan:** E essa outra parte que basicamente seria delegada pro produto, não faz sentido.  
**Renato Zannon:** acho que faz sim. Eh, eu acho que tem, na verdade, bastante coisa que é incomum dá para distrair. Eh, eu acho que meu ponto de dificuldade de conseguir passar, de traçar a linha, se a gente tá falando que a lo application é algo que eh tem uma série de requisitos que precisam acontecer para para for para que aquele empréstimo termine só, ou se ela também tem uma noção de ordem.  
   
 

### 00:11:45

   
**Renato Zannon:** Então, por exemplo, quando a gente fala de status, para mim remete a eu saber que crédito vem antes de jurídico, por exemplo, e eu ter isso implícito, porque tô falando um status único que me diz em qual fase que eu tô e aí tem uma noção de ordem. ou se eu tô falando que a application deveria ter cara uma série de requisitos não ordenados que ela tá acompanhando se foram completos ou não, mas ela não me diz qual que é o próximo passo. não me diz, eh, não tem essa noção de ordem. a gente deixaria essa noção de ordem para uma camada de orquestração no nível do produto até generalizável, mas enfim, eh, fora da Lication, que é um pouco mais maleável, porque a o receio é aqui é a gente acabar deixando muito hardc mexer com frequência na Lua Application, porque produto tal resolveu inverter um passo com outro.  
**Eduardo Costa:** E é uma preocupação válida, porque assim, no primeiro momento, a gente pode imaginar que tem etapas que são comuns e que devem seguir uma ordem que é, sei lá, eh, a o cadastro e a origem do lead. Aí depois pode ter a parte de crédito, depois tem formalização, depois contrato junto com pagamento. Mas a gente já tem exemplos eh no caso de Autofim, por exemplo, que o contrato ele é gerado eh e até assinado antes de um processo de formalização.  
   
 

### 00:13:17

   
**Eduardo Costa:** Então é uma etapa diferente que para alguns perfis de clientes eles fazem essa antecipação. Inclusive já foi algo discutido para ser feito em Autoecity também de mudar essa ordem entre contrato, formalização. Então, eh, tem etapas que tendem a ter em todos os produtos, mas, eh, a gente pode entrar nesse perigo mesmo de inessar muito e não flexibilizar essa essa ordem, né, de colocar uma caixinha antes da outra, alguma coisa assim.  
**Eduardo Maçan:** Rome, desculpa, Rome tem até uns casos de que o desembolso é feito antes do final, né? Um desembolso parcial.  
**Renato Zannon:** Tem casos de quê?  
**Ana Lucia:** É, eu acho que aí a gente começa a levar uma questão de regra de negócio para dentro da LAP, que eu não acho que deveria ser o caso. Eu acho que a LAP ela tem que ser mais genérica mesmo e a gente pensar de alguma forma em termos de solução, de que cada produto customiza o seu fluxo. O que vem antes, o que vem depois, isso precisa ser customizável. Eu acho que tem que ser customizável por produto e por canal. Pode ser que se eu tô numa interação no WhatsApp, sei lá, eu percebo que a conversão ou funciona melhor os passos serem numa determinada ordem, se o cliente tá na web ou no aplicativo, a ordem influencia, sabe, no lead time ou no engajamento, alguma coisa assim.  
   
 

### 00:14:47

   
**Ana Lucia:** Então eu não eu não associaria steps direto na LAP, sabe, como pré-requisito de ordem.  
**Eduardo Maçan:** Acho que se a gente fizer eh essa divisão de alguns steps que são ali dentro da uma uma lógica na Láp e outra fora, a única coisa que eu me preocuparia é que a gente olhando para uma LP a gente tivesse alguma noção do do estado dela dentro da do produto, né? Tipo que isso tivesse marcado lá. Eh, não necessariamente a gente controlando, mas que se alguém perguntasse pro dono do do domínio como é que tá o que que você tá enxergando do estado dessa requisição aqui? ele vai dizer: "Ah, tá parado na fase de não sei quê de home. Foi a última atualização que eu tenho, que a gente tem essa visibilidade, né, do do passo que acontece fora do nosso controle, mas não controle sobre esse passo." Acho que é a única coisa que a gente precisaria ter garantir aqui, tanto que é uma visibilidade e um conhecimento nos dois sentidos, né?  
**Renato Zannon:** Er  
**Eduardo Maçan:** Da lap para fora e do produto para para dentro. Yeah.  
**Eduardo Costa:** É pouco.  
**Eduardo Maçan:** Mas eu eu tendo a votar com a com a Nalu. Eu acho que assim eh eu não vejo muito a gente engessando, sabe?  
   
 

### 00:16:10

   
**Eduardo Maçan:** não tem muita oportunidade de engessar o processo dentro da lá.  
**Eduardo Costa:** É, hoje, acho que até o que Aurélio comentou aqui no chat, né? Hoje é possível inserir essas informações na LAP, status. Ele tem um subcurso de steps, que é o que o Sérgio tá mostrando aí, mas ele puramente recebe os dados e ele não toma ação a partir daquilo, né? Aquilo serve para as BU eh inserirem os dados e a partir daquilo elas constróem regras internas dentro de cada sistema. E aí muda muito como cada produto tá usando isso hoje. Então, por exemplo, o caso aí do produto do consignado, é usado o step para que eles construam ali um um fluxo de workflow interno e saber as etapas e tudo mais, só que usado de uma forma mais alto nível ou talvez é uma característica do produto de não ter tantas etapas, porque os produtos de alto, de equity, fin, eles também armazenam nos steps o tudo que tá acontecendo e chega a ter mais de 30 a 40  
**Apresentação de Sergio Orugian Scudelari Telles:** O sea,  
**Eduardo Costa:** steps. Então acaba sendo algo muito granular, né? Inclusive em casos que tem repetição, quando uma análise de crédito acontece cinco vezes dentro de uma mesma proposta, toda vez que começa e termina, ele insere também.  
   
 

### 00:17:28

   
**Eduardo Costa:** Então lá em alto é é usado no como se fosse eh um dado bruto, né? Eu puramente vou colocando tudo que acontece, mas aí depois do lado da BU algo tem que ser construído para interpretar tudo aquilo que aconteceu, para decidir o status atual, construir algum workflow interno. Então hoje o que a gente tem é um repositório de dados, né? Então hoje application realmente não tem essa inteligência de tomar alguma ação a partir do que tá sendo inserido ali nos stacks.  
**Renato Zannon:** alto hoje. Então, Edu, só para só para pegar, confirmar que entendi. usa mais como uma forma de report do que aconteceu. É, tipo, estou avisando pro mundo que esse step foi completo e se não, mas não internamente pra tomada de decisão.  
**Eduardo Costa:** Auto equity. Sim, ele usa mais como um reporte e aí depois dá, ele constrói algumas visões, mas autofim usa pro seu workflow interno. Então toda vez que um step novo é inserido, ele inclusive reage a isso para falar assim: "Ah, foi inserido um step dizendo que eu comecei aqui uma parte de rastreador, então eu tenho que fazer alguma coisa". Então, eh, depende do produto, né? Uns estão usando só para ter histórico e outros estão usando de fato como eh a fonte do dado paraa construção ali do do workflow interno dele.  
   
 

### 00:18:52

   
**Eduardo Costa:** M.  
**Aurelio Saraiva:** Mas, mas eu acho que assim, vale citar que esse aqui, né, eh, fim, tomar decis, ou seja, não é dentro da LA que tem essa regra, fora da L, acontece com outro produto, ela reage aos eventos, às alterações,  
**Eduardo Costa:** Isso.  
**Aurelio Saraiva:** mas eh não necessariamente J  
**Eduardo Costa:** Isso. Tem uma tem uma PI de autofim, autofim API, que ela reage aos eventos de steps del application e ela toma as decisões do que tem que ser feito ali. Então, a orquestração para autofim tá no sistema de autofim. Low application serve só como repositório de dados.  
**Renato Zannon:** Mas eh quem cria esses steps de autofim na lap, tá?  
**Eduardo Maçan:** Ja.  
**Eduardo Costa:** É, o sistema é de alto fim também.  
**Renato Zannon:** Eh, então, é, eh, não entendi muita diferença prática, assim, muito ganho, na verdade.  
**Eduardo Costa:** É como se o banco de dados tivesse outro sistema. É puramente isso.  
**Renato Zannon:** É, é.  
**Sergio Orugian Scudelari Telles:** E acho que o exemplo que você deu Z no começo é um exemplo quando a gente usa Lap como banco de dados. Vou guardar tudo lá. Eh, para mim é isso.  
   
 

### 00:20:14

   
**Sergio Orugian Scudelari Telles:** E e é exatamente o que o documento tá dizendo, que que a gente não não vai ser feito, né?  
**Renato Zannon:** É, mas é o o caso de Autofim, por exemplo, para mim não vejo muita diferença se não fosse uma orquestração interna ali. Não não teve muito ganho de tal usa da láia só o fato de ser algo compartilhado, né? É, respondendo, respondendo Aurélio aqui.  
**Eduardo Costa:** É porque lá atrás os esses componentes de plataforma eles foram criados com essa ideia de eh ser mais rápido para ver novos produtos. E aí a fim acho que foi até o primeiro caso, né, onde ele nasceu 100% plugado da plataforma. Mas até hoje o que a gente tem para esses componentes de plataforma é um repostório de dados, onde já tem uma definição de contrato, onde os dados têm que ser inseridos. Eh, inclusive esses componentes hoje eles nem tção de dados. O que a gente tá começando a inserir agora é no componente de pessoa, né, em persons. Mas é isso. Acho que lá atrás a gente deu o primeiro passo, mas a gente não avançou, sabe? Então, o application ainda continua sendo só um banco de dados, assim como asset, sem ter muita inteligência. Aí eu acho que o que a gente tá discutindo agora para o quanto application deve evoluir é seria o próximo passo mesmo.  
   
 

### 00:21:34

   
**Eduardo Maçan:** Mas eh o valor tá justamente no no compartilhamento e na e na definição ali do do dos protocolos, né, dos contratos que a gente tem, né?  
**Eduardo Costa:** É, por exemplo, se a gente for construir agora um backofice unificado lá em Customer Journer Tools, se os produtos estão inserindo todos os dados em plataforma em asset application, vai ser muito mais fácil de construir uma experiência única ali de telas, etc.  
**Eduardo Maçan:** Exatamente. Então, acho que  
**Ana Lucia:** E isso eu acho louco, né? Porque assim, mas você sabe, eu trabalhei com parte de backoffice no wall, quantidade de produtos do é gigantesca. O backoffice era um só. Não, não tinha isso. Ah, porque meu produto é diferente. Não, todo, no caso lá todo produto era uma assinatura, assim como aqui todo produto é empréstimo, né? Aí tinha uma coisa que era muito específica, tipo, ah, vê quanto da caixa de e-mail da pessoa que assinou caixa de e-mail tá em uso, sei lá. Aí é um link, mas o a casca era a mesma para todos os produtos e a gente tá falando na época que eu tava mais de 80 produtos, né? Yeah.  
**Eduardo Maçan:** É, então eu acho que assim, só aí a gente já traz uma justificativa válida pra gente ter a a Lap, não cada produto cuidando do seu próprio armazenamento de estado, porque, né, a gente com com isso a gente simplifica fica a camada toda ao redor.  
   
 

### 00:23:05

   
**Eduardo Maçan:** Me parece que a a o domínio ali, né, a LAP, ela é esse eh esse armazenamento flexível, o contrato de como você cria e altera esse esses dados e a o o esquema dos eventos, né? Acho que a delimitação da arquitetura da Láp me parece ser esse, não sei se o o que a gente tava discutindo antes era a gente deveria ter um motor de orquestração dentro da LAP ou a orquestração acontece fora  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** e a gente só provê os mecanismos para isso e a e paraa gestão da da das longs. Eu tendo achar que e esse escopo aqui de de dos mecanismos e dos contratos me parece ser justificativa suficiente para ela existir.  
**Renato Zannon:** O que é A única coisa que para mim parece um pouco estranha nesse modelo é que a gente vem falando que a gente quer fazer o orquestração, mas esse modelo de o próprio produto cria uma step na lap e reage a esse evento é quase uma coreografia light assim, eh, porque fica de um jeito bastante distribuído qual que é o workflow do produto. É, eu tô tentando aqui a Pode falar,  
**Aurelio Saraiva:** Eh, não vou com esse ponto, já fica fica muito distribuído, tá? Mas eu acho que esse é o ponto que a gente tem que resolver, tá?  
   
 

### 00:24:54

   
**Aurelio Saraiva:** É parabonizar essa distribuição do workflow, porque hoje cada produto tem sua próprio serviço paraação, tá? Eh, se a gente cria uma máquina de estado, algum sistema de ajustação, a gente centraliza a regra, por mais que cada produto tem sua própria regra de seu próprio ponto, mas pelo menos eu tô centralizando em um único ponto. Não necessariamente eu acho que tá dentro da LAP, né? A LAP para mim ela só eh continua sendo repositório de dados, né? Eh, com pequenas regras, avaliações, mas eh o workflow ele tá trabalhando lado a lado para lá padronizado ali, né? Não sei se ficou claro aqui.  
**Renato Zannon:** É, a internet tá boa, na verdade tá mais ruído o ambiente do que problema da internet, mas tá Tá dando para entender?  
**Aurelio Saraiva:** Ah,  
**Ana Lucia:** Mas acho que o Zanão tá fazendo uma coisa que eu adoro, porque eu sou muito visual. Acho que já não tá desenhando.  
**Renato Zannon:** É, eu tô tentando, né? Não, nunca me garanto muito nos desenhos, não.  
**Eduardo Maçan:** Pois é, é, essa era uma provocação que eu ia fazer a hora que a gente começou ali, se já, se a gente já tinha coisas suficientes para começar um rabisco, né?  
   
 

### 00:25:55

   
**Renato Zannon:** No.  
**Eduardo Maçan:** Porque acho que é um um documento falando sobre recomendações de arquitetura sem caixinhas e flechinhas. Não é o documento  
**Eduardo Costa:** É, tem algumas coisas que até o Aurélio já trouxe de sugestão que é para low application ser um pouco mais inteligente, mas que ela não orquestraria o fluxo, que por exemplo, hoje as BUUS precisam salvar os dados na Low application, só que todas as BU quando elas fazem um um uma análise de creche, depois rodam ali uma precipitação, elas precisam pegar esses dados e jogar lá na low application todas. Então, as alguns fluxos do application, ele já poderia fazer de forma automática, sabe? Ele poderia reagir a eventos que Pricing fez um cálculo novo. Eh, se tivesse padronizado o externo ID, o identificador da L application, ele já poderia salvar o a referência, o resultado desses cálculos para reduzir um pouco algum desses dados que hoje são são precisam ser feitos por todo mundo, né? principalmente nesse contexto de crédito e de precificação e até alguns dados ali que a gente acaba inserindo sempre que um contrato é gerado, um de efeito, etc. É validação de bancárias, mas vai lá não.  
**Renato Zannon:** Não, não, só só na verdade eu tô confirmando o meu entendimento aqui pr para ver se faz sentido que eu interpretei até que você falou que seria um modelo mais ou menos assim, né?  
   
 

### 00:27:34

   
**Renato Zannon:** A gente tem dois serviços, bom, pode até ser o mesmo serviço, enfim, dependo do produto que um faz a criação do step dentro da lapage ao fato dessa desse desse step criado, só que os dois estão aqui dentro, certo? Eh, eu tô, se é isso aqui mesmo, eu tô usando esse cara aqui quase como um substituto do Cafka diretamente do tipo, não faria muita diferença eu substituir esse cara por um tópico no Cafka. Eh, só que o nome disso aqui é coreografia, não é orquestação.  
**Eduardo Maçan:** O que mudaria de orquestração para coreografia aí é o fato de você ter dois serviços ou um serviço.  
**Renato Zannon:** Não, não, não é só isso.  
**Eduardo Maçan:** No.  
**Renato Zannon:** Eh, é, é que em orquestração eu tenho um cara que tá tomando a decisão de qual que é o próximo passo, que a máquina de estado tá tomando a decisão. aqui, talvez aqui mais clas. Eh, eu tô não, justo, mas só para só para tentar deixar pelo menos o meu raciocínio claro aqui, aí vocês me corrigem.  
**Sergio Orugian Scudelari Telles:** É, mas Aham. Eu acho que o Mação foi feliz na na provocação.  
**Eduardo Maçan:** О.  
   
 

### 00:28:48

   
**Sergio Orugian Scudelari Telles:** Uhum. Uhum.  
**Renato Zannon:** Eh, mas eu poderia ter um nesse modelo aqui, esse cara criando um terceiro e aí eu faço essa continuação.  
**Sergio Orugian Scudelari Telles:** Угу.  
**Renato Zannon:** Eu faço essa continuação aqui de um jeito que não tem nenhum lugar que tá tomando a decisão. Eh, ele é pensado para um modelo em que eu tenho essa informação de forma distribuída.  
**Eduardo Maçan:** Sì. A minha, o meu comentário foi que se a gente dissesse, "Você precisa fazer tudo isso no mesmo serviço, essas regras e essa orquestração estaria no mesmo serviço, estaria no lugar, mesmo que você esteja usando mensagens para e não uma chamada síncrona, sabe? É mais foi mais um uma questão conceitual.  
**Renato Zannon:** Não, eu e eu eu entendi seu ponto. que para mim a grande diferença não é só onde tá localizada a regra, mas é o fato de o trigger pro novo, pro novo stack começar a ser um evento que tá vindo de fora. Então eu não tenho uma tomada tentando diferenciar aqui. Se eu tivesse um único cara que tá tomando a decisão sobre o que que acontece depois do quê, eu esperaria que toda a iniciativa partisse daqui.  
   
 

### 00:30:18

   
**Renato Zannon:** Enquanto que nesse cenário eu tenho mesmo que fosse um serviço só, eu tenho iniciativa partindo daqui que joga paraa LP, que a LAP pode ou não publicar um evento e eu recebo esse evento e aí eu reajo a esse evento. Então a a o fluxo ele fica truncado.  
**Eduardo Maçan:** Sim, tem tem diferença.  
**Renato Zannon:** Se eu se eu tenho um bug na lap, é, eu quebrei meu produto no meio do jeito, desse jeito aqui.  
**Eduardo Maçan:** Sim, isso tem razão. se perde uma mensagem, o o serviço qualquer que seja não toma o próximo passo.  
**Renato Zannon:** Sim, exato. Ele tá sendo, ele tá reagindo a algo que tá acontecendo de fora, né? Tá aí, eh, e eu acho que isso aqui é meio que o pior dos dois mundos, na verdade, porque a gente não tá com a flexibilidade do eh que a gente teria com uma coreografia, mas também não tá  
**Sergio Orugian Scudelari Telles:** M.  
**Renato Zannon:** com o ponto centralizado de tomada de decisão que a gente tem com orquestração.  
**Ana Lucia:** Eu vou precisar ir para outra. Tinha avisado no começo, mas eh sei lá, pode ser que eu vou falar alguma m\*\*\*\*, mas estamos num foram seguros. Eu acho que na minha cabeça são coisas diferentes.  
   
 

### 00:31:35

   
**Ana Lucia:** Para mim a Lap ela é representação da operação, daquilo que tá acontecendo agora. Tem outra coisa que é a configuração dos steps daquele produto. Vou fazer analogia com as políticas mesmo que a gente tem. Uma coisa é o configurar a política, né, de risco ali. Esses são os steps que tem que passar. Outra coisa, é a política sendo executada e eu salvando o que aconteceu na política. Para mim são coisas distintas. Então eu poderia ter em algum outro, para mim não é a Lap, é alguma outra coisa, onde a gente diz o produto de consignado na web é composto por essas etapas e e o e a ordem é linear, é assim, assim, assado no eh na web, né? No WhatsApp, por exemplo, é diferente porque a parte de biometria é mais atritosa, atritiva, enfim, gera mais atrito e etc. Eu vou mudar a ordem e etc, porque a pessoa vai ter que sair do aplicativo para poder do do WhatsApp e tal, não sei o quê. Então, uma coisa é onde eu organizo o que deveria ser essa ordem, outra coisa é eu ir armazenando a execução do que tá acontecendo. E para minha lá é esse segundo e armazenando o que tá o que tá acontecendo, sabe? M.  
**Eduardo Costa:** Eh, o desenho que você fez aí, Zanão, eh, tem cenário de Altofim que isso acontece, mas ele não é 100%, tá?  
   
 

### 00:33:07

   
**Eduardo Costa:** Então, até isso é misturado. Tem cenário que Autofim reage a um evento do tipo resultado de uma política, ele internamente faz ali um fluxo de orquestração e no final ele insere um step ali. Então, não necessariamente é sempre um para um, sabe? Ele não necessariamente precisa reagir a step para eh tomar uma ação ali de orquestração interna. Só que isso acaba acontecendo em algum momento, porque tem alguns fluxos que sim, o target ali de origem é um step que foi atualizado ou criado.  
**Renato Zannon:** Troch  
**Eduardo Costa:** Então tá meio misturado ali já. A autoe equity é diferente, né? A orquestração é toda interna, toda baseada em eventos e regras internas. E os steps estão sendo usados só para registrar o que aconteceu, né? Então, se steps deixar de acontecer, isso vai em autoecity afetar ali talvez a visualização de alguns dados, a construção de eh algumas visuais de timeline, coisas assim, mas o produto em si continua funcionando. Já no caso de OuFim tem impacto sim, porque tem fluxos que eles dependem da STE para ir adiante.  
**Sergio Orugian Scudelari Telles:** Uhum. Mas aí só uma dúvida. O o desenho foi só porque a gente tava discutindo isso, né?  
   
 

### 00:34:17

   
**Sergio Orugian Scudelari Telles:** Mas a nossa ideia é continuar tipo um saga pattern lá, tipo saga orquestration pattern, ter um serviço único que vai fazer essa orquestração. Ele integra com a LAP, mas ele também integra com outros serviços para ele executar o os passos necessários, OK? A gente poderia classificar um step sendo uma entidade que pode ou não ter relação com a LAP, certo? Pode ser um step só do fluxo que não tem um ID na lap, mas pode ser um step que tem um ID na lap. Pode falar.  
**Aurelio Saraiva:** Eh, eu acho é a gente acreditar de outros componentes de plata que a gente fez no passado aí, tá? Então, uma determinada etapa chama por conta própria document, chama por conta da própria biometria, chama por conta própria política, né? Eh, e meio que a orquestração tava fazendo esse processo e não aplicações, as execuções.  
**Sergio Orugian Scudelari Telles:** Tá cortando você cortou um pouco.  
**Aurelio Saraiva:** Oi. Pegaram?  
**Sergio Orugian Scudelari Telles:** É no não, Orélio cortou.  
**Aurelio Saraiva:** Não, mas é, pegou ponto aí.  
   
 

### 00:35:48

   
**Aurelio Saraiva:** Você entendeu? Entendeu o que eu falei? Eh, eu vou escrever aqui no chat.  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Renato Zannon:** Pô, eu tava eu tava desenhando, Sérgio. Acho que justamente pra gente diferenciar do que a gente quer, que eu acho que o cenário que a gente tem hoje é acho que todo mundo vai concordar que não é ideal, porque fica muito distribuído.  
**Sergio Orugian Scudelari Telles:** Perfeito. Uhum.  
**Renato Zannon:** Eh, eu eu não sei se eu entendi o tava querendo dizer, mas eh eu também não vejo que a LAP precisa se limitar a ter o registro de steps que aconteceram. É bot. Mhm.  
**Eduardo Costa:** É, por exemplo, hoje cabe a cada ABU na sua orquestração interna eh chamar um componente, por exemplo, de plataforma como Trust para iniciar biometria ou para executar uma política de crédito para gerar um contrato.  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Eduardo Costa:** Não sei se é essa, se é isso que o Aurélio não queria que acontecesse.  
**Sergio Orugian Scudelari Telles:** E aí a LAP faria isso?  
**Renato Zannon:** Isso.  
**Sergio Orugian Scudelari Telles:** É porque o que eu entendo que a gente tá criando orquestrador.  
   
 

### 00:37:24

   
**Aurelio Saraiva:** Eh, para mim o produto, para mim o produto faria isso, sabe?  
**Sergio Orugian Scudelari Telles:** Pode falar.  
**Aurelio Saraiva:** O produto produto ele vai, beleza, qual que é a próxima etapa que ele deveria executar e ele vai executar, sabe? Mas quem deveria chamar a IP de P de geometria, tudo mais, é responsabilidade do produto, não, não responsabilidade da autestação, sabe? Porque senão eu vou eu vou eu vou começar a ter que levar muitos dados para dentro da camada de constração, como a gente fez com Camuda, né, para conseguir chamar uma IPI de biometria, por exemplo, sabe? o aumento de mais a complexidade de manutenção  
**Sergio Orugian Scudelari Telles:** E e como seria essa divisão de contexto?  
**Eduardo Maçan:** Eu não sei se eu não sei se ficou claro para mim. Vou vou fazer a outra pergunta aqui enquanto o Aurélio tá se reconectando ali. O, não sei se ficou claro para mim, a ideia seria eh produto disparar algumas coisas e quando o próximo passo fosse alguma coisa da própria plataforma, aí a gente cuidar por dentro da lap, só voltar pro produto quando eh quando tivesse a bola com ele de novo. Porque porque assim, o que você tá dizendo aqui é tipo assim, o produto tem que chamar biometria e atualizar na LAP.  
   
 

### 00:38:53

   
**Eduardo Maçan:** Produto tem que chamar políticas de crédito, depois atualizar na LAP. Eu não entendi se você diz que uma parte disso deveria ser feita por dentro.  
**Sergio Orugian Scudelari Telles:** Eh, o que eu entendi também tem a ver com a sua dúvida, Maçã também, mas que a gente tá falando de três contextos. A gente tá falando do contexto de produto BU, a gente tá falando do contexto do orquestrador, a gente tá falando do contexto da LAP, né? Mas aí como o contexto BU e orquestrador conversariam e o que seria a responsabilidade, é o que para mim ainda não tá claro assim, sabe? Talvez um desenho esclarecesse. Um desenho, por exemplo, que a gente faz de um fluxo, não sei, a gente tem cadastro, tem uma análise de risco. Acho que todo todos os fluxos t isso, né? Como seria isso?  
**Eduardo Costa:** É, eu coloquei ali, eu não sei se o ponto da hora ele era esse, sabe? Porque hoje quando um produto precisa se integrar em biometria, ele vai ter que conhecer o contrato, ele vai ter que saber qual é o serviço, qual que são os dados enviados, o retorno, etc, etc.  
   
 

### 00:40:00

   
**Eduardo Costa:** E essa integração, ela é replicada em todos os produtos. Aí eu não sei se a ideia dele é tipo a orquestração da BO decidiria o que fazer, em que momento, mas ela não sabe como. Ela decide, por exemplo, eu quero executar biometria, mas ela nem sabe qual que é o serviço que executa, qual que é o contrato específico. Ela só e aí eu, aí eu perguntei, né, se seria a low application que construiria toda essa interface e aí ela atuaria por algumas coisas como gat, sabe? Não sei, porque uma coisa, por exemplo, se você pedir paraa L application criar uma biometria, se os dados já estão atualizados, você não precisa passar nada, né? Low application já vai saber acessar ali os dados da do empréstimo da pessoa. Você só chamaria uma rota falando assim: "Executa para minha biometria". Hoje, eh, hoje as Bus eh, elas precisam passar mais dados, porque esses componentes de plataforma elas eles ainda não estão trabalhando só por ID de plataforma. Então, tem um curso maior de integração. Eh, tô tentando eh criar aqui talvez a ideia do do Aurélio para ver se faz sentido.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** Eu não sei se é isso que ele tá tentando trazer também. Eu não.  
   
 

### 00:41:13

   
**Aurelio Saraiva:** Eh, é isso mesmo. Resolção. Eh, tipo flow, eu tenho só uma etapa chamada biometria, só uma etapa chamadacopia, né? Eh, eu posso ter variação de biometria, biometria com eh será essa biometria com oit, sei lá, coisas assim, mas quem executar a requisição pro geometria é a BU. ela vai executar esse processo, ela vai chamar IPI e ela vai passar os dados que ela precisa, mas não é o sistema de orquestação, até porque eh algumas BU eu vou chamar só IPI e algunas BU vão chamar uma um componente de interface, então não dá para orquestação decidir tudo. Ja.  
**Eduardo Costa:** É como se os orquestradores das Beus eles tivessem a disponibilidade de 40 use cases, pequeno, vários bloquinhos, sei lá. Ele não precisaria se preocupar em implementar cada um desses e cases, mas ele tem que se preocupar em como construir ali uma jornada, qual depende de qual, qual é a ordem e etc. Acho que com essa ideia do Aurélio seria simplificar o workflow para ele só saber mesmo a regra ali do fluxo, mas ele não tem que se preocupar em como executar esses us, por exemplo.  
**Sergio Orugian Scudelari Telles:** Hum. Eu acho que a gente tem que, deixa eu posso tentar desenhar  
   
 

### 00:42:49

   
**Eduardo Costa:** ou às vezes não seria nem a lap. A gente poderia ter meio que dois módulos do orquestrador, um módulo que ele é genérico para você poder construir seu suas etapas, as pré-condiuções e tudo mais. E o segundo que englobaria esses us cases já desenvolvidos, né, como se fosse plugin, sei lá, do tipo, ah, se eu quero rodar biometria, eu não preciso me preocupar como roda. O o esse essa essa aplicação do orquestrador, ele já vai ter uma implementação ali padronizada para todo mundo usar. M. Boa.  
**Sergio Orugian Scudelari Telles:** Sei lá. Trust. Eu vou colocar uns nomes aqui, mas pessoal que eu não sei o que é trust, que é decision engine, né? tá tendo as transições, mas acho que um eu tava entendendo que uma das formas era esse fluxo aqui. Tô pondo as hipóteses que estavam na minha cabeça, tá, pessoal? Qual? Eu acho que vocês a gente tá falando disso daqui, né?  
**Eduardo Costa:** No começo, sim, mas eu acho que eu senti que no geral todo mundo achou um pouco estranho a lápis ser uma facade para tudo.  
   
 

### 00:44:57

   
**Sergio Orugian Scudelari Telles:** Uhum.  
**Eduardo Costa:** E o Aurélio também não tinha essa visão. Ele ele entende que alguém deveria ter esse papel de face, mas que isso não deveria estar na BU e não deveria ser em LAP.  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Eduardo Costa:** Então, talvez seria uma parte do orquestrador. É, é, é o que acontece hoje. A diferença é que cada BU tem o seu orquestrador e cada BU no seu orquestrador desenvolve essas facees aí e aí acaba sendo replicado aí em vários lugares.  
**Sergio Orugian Scudelari Telles:** Nossa senhora. Esse daqui eu acho que é mais fácil eu excluir e incluir de novo. M.  
**Eduardo Costa:** Acho que o terceiro caminho, uma coisa que poderia ser boa é que, por exemplo, uma vez que eu tenho resultado de algum desses dessas etapas, eh, a BU não precisaria se preocupar, por exemplo, em se se precisar salvar algum dado hoje na Lap, a BU que ela tem que ela sempre é responsável por isso, né? Talvez se a gente centralizar o acesso a esses essas camadas de plataforma aí, eu não sei se dentro do do próprio ou a própria ALAP, ela já poderia ser responsável por ativamente ela reagir e já salvar esses dados para não a B não ter essa preocupação.  
   
 

### 00:46:20

   
**Eduardo Costa:** Igual o exemplo que eu comentei das da dos cálculos em price, né, que hoje a gente salva lá qual que é a taxa escolhida, etc.  
**Sergio Orugian Scudelari Telles:** Ja.  
**Eduardo Costa:** Mas putz, se de alguma forma isso pudesse ser meio que automático, eu acho que pouparia um pouco o esforço que a BU tem hoje. Ó, tem um texto novo aí do Aurélio. É, acho que é o que eu tinha comentado, né? do orquestrador, ele além de ser uma estrutura para executar, ele teria esse papel de faage para essas etapas compartilhadas, que biometria é algo muito compartilhado, análise de documento, algum processo de validação, mas que a BU ela teria que ter autonomia de decidir quando fazer cada us, qual que é o próximo passo, etc.  
**Sergio Orugian Scudelari Telles:** Seria esse cara aqui ou não? Ou o que muda também que ele conecta na lap.  
**Eduardo Costa:** Eh, é, eu tô na dúvida entre o terceiro e o quarto. Eu não sei se a gente ainda gostaria que a B sempre salvasse dados em Láp. Eu acho que é necessário, né? em algum momento ela vai precisar, mas eu acho que é ou A3 ou A4. A ideia seria que o orquestrador que executasse aí esses passos de trust, price, etc.  
   
 

### 00:48:03

   
**Eduardo Costa:** Eh, a BU poderia pedir para executar biometria, mas ela não sabe como executar, ela não tem a menor ideia. Um exemplo, sim.  
**Eduardo Maçan:** É, a gente só sabe que parâmetros a gente precisa passar junto desse pedido de, né, de biometria e que parâmetros a gente vai receber de volta.  
**Renato Zannon:** é uma possibilidade que eu que eu vejo aqui, mas também não acho que muda fundamentalmente o desenho, eh a gente fazer que o que internamente na plataforma, o orquestrador para lá, a gente tenha cenário de coreografia. Então, por exemplo, ao invés de eu ter que ter um orquestrador que executa em trusth, pega o resultado e a coloca na lap fazer a própria lápis escutar isso internamente de trust e se atualizar.  
**Sergio Orugian Scudelari Telles:** Угуm.  
**Renato Zannon:** Aí a gente é, mas é uma decisão mais local, acho que não muda fundamentalmente a o desenho.  
**Eduardo Costa:** É, hoje isso tá sendo feito em persons. Por exemplo, Persons hoje escuta o resultado de uma biometria e ele se ele se alimenta. Então é uma coreografia ali eh bem específica.  
**Renato Zannon:** M.  
**Eduardo Costa:** Por exemplo, nesse modelo aí, se toda BU quando fosse executar uma política de crédito, passasse por um orquestrador e é o orquestrador que sabe qual é o sistema, que executa uma política de crédito, eh, ajudaria em várias migrações que a gente tem, porque quando a gente precisa mudar ali, enfim, risco, sistema que executa uma política, vai ter que mexer na empresa inteira, porque vários sistemas de todas BU estão indo diretamente nesse componente que executa a política.  
   
 

### 00:49:38

   
**Eduardo Costa:** Se se tivesse essa abstração, a gente só atualizaria ali numa parte, sabe? Eh, e aí a gente deixaria a BU responsável pelo que ela realmente deve ser, sabe? A experiência do produto, né? As regras ali específicas, né? Essas coisas que são em comum, ela não precisa se preocupar.  
**Renato Zannon:** Oi, Dom, deixa eu te perguntar. Eh, pensando em F Whisk, o papel desse orquestrador não é mais ou menos análogo ao de credit experience?  
**Apresentação de Sergio Orugian Scudelari Telles:** Ora  
**Eduardo Costa:** Quando você diz credence é o componente que executa as políticas.  
**Renato Zannon:** Isso.  
**Eduardo Costa:** Então eu entendo que o componente que executa as políticas seria mais um módulo ali dentro, sabe?  
**Renato Zannon:** Não, mas no sentido dele dele orquestrar os outros componentes, sabe?  
**Eduardo Costa:** É, é porque é, eu acho que  
**Renato Zannon:** O que eu tô perguntando enxergar aqui, se a gente não tá criando uma árvore eh muito profunda de componentes que tomam decisões e o outros que são apenas pecinhas de leve.  
**Eduardo Costa:** nesse caso, eh, o componente que executa as políticas, ele teria que só retornar que algo terminou. E a PU teria que decidir o próximo passo, porque, por exemplo, quando a gente fala de análise de crédito, tem produto que que a análise de crédito é executar duas políticas e eu não posso executar as duas de uma vez, tem que ser tem um fluxo interno.  
   
 

### 00:51:09

   
**Eduardo Costa:** Tem produto que eu tenho que executar quatro políticas. Aí eu acho que a chamada de executar cada uma dessas políticas tem a Buk tem que decidir em que momento executar, né?  
**Sergio Orugian Scudelari Telles:** Ja.  
**Eduardo Costa:** Aí o orquestrador ali, ele chamaria só o módulo que executa uma política. E uma vez que a política termina ele fala para B: "Ó, eu terminei de executar isso aqui que você pediu." Mas a responsabilidade ainda de decidir se eu tenho que executar uma próxima política ou ou se eu, sei lá, já vou paraa formalização, ainda ficaria na BU. Não sei se eu se eu respondi, mas é e isso  
**Aurelio Saraiva:** Eh, vou tentar falar de novo aqui. Fala aí. Terminei de falar. M.  
**Eduardo Costa:** eu não sei se tem relação, mas assim, um problema hoje das políticas é que as BUUS elas precisam mandar muitos dados paraas políticas Isso é algo que a gente quer que não aconteça mais. A ideia é que as BU elas possam passar poucos identificadores na hora de executar uma política. Às vezes a partir da low application id você já tem acesso a muito dado. E a ideia é que do lado de FISK a gente disponibilize tipo um driver para crionde ele possa acessar os dados que ele quiser, sabe?  
   
 

### 00:52:33

   
**Eduardo Costa:** Então eu fiz eu também não vou passar por uma política 10, 20, 50 campos abertos. Eu vou passar para ele alguns identificadores e aí cabe a política depois voltar aqui em Furisc e pedir esses dados. Isso vai simplificar bastante a integração e execução das políticas. O a gente tem um caso recente aí do produto de consignado, que é um caso novo e a política que tá sendo rodada lá tem dezenas de atributos.  
**Aurelio Saraiva:** Eh, eu queria queria voltar aquele colega só do do orquestador chamando chamando, sei lá, política, coisa do gênero, tá? Eh, eu acho bem perigoso a gente colocar o orquestador para chamar esses componentes do plataforma, tá? Por quê? Eh, a gente tá assumindo aí que a gente vai canal de comunicação web ou Google. E eu vou ter fluxo diferente, vou ter fluxo diferente pra web, vou ter fluxo diferente de como eu coleto biometria para WhatsApp, fluxo diferente para como como vai fazer no Google, né? Eh, e eu acho muito difícil deixar essas execuções aí de chamad plataforma genéricas suficientes para funcionar em vários canais de eu preciso trazer essa decisão para BU de orquestação de fluxo, né? Eh, não seramento do fluxo, né, mas da execução daquele eh acho bem arriscado a gente chamar os de plataforma diretamente pelo orquestrador, tá?  
   
 

### 00:54:16

   
**Sergio Orugian Scudelari Telles:** OK, deu para entender. chamar asic de plataforma pelo orquestrador. Perfeito.  
**Eduardo Costa:** Mas aí a gente volta um passo antes, que é até um pouco do que a gente tem hoje, né?  
**Sergio Orugian Scudelari Telles:** Eu é, eu acho que seria legal a gente montar um protótipo, né? E eu nem acho de montar todo mundo junto, sabe? tipo montar alguns protótipos com que cada um tem na cabeça, inclusive estrutura do banco, que como que seria, como que chamaria. Eu posso fazer isso baseado no que tem de benefício, sabe? do que eu conheço. Aí as outras eu não conheço, mas seja um desenho, sabe, bem rico de informações e com algumas alguns cases, né, e como eles seriam resolvidos.  
**Renato Zannon:** Eu gosto da ideia. Acho que a gente tá eh alternando entre várias opções aqui, né?  
**Eduardo Maçan:** Acho  
**Renato Zannon:** Sem muita clareza.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Renato Zannon:** Talvez a gente tentar fazer um um trabalho de casa e trazer para discutir ajuda bastante.  
   
 

### 00:55:35

   
**Sergio Orugian Scudelari Telles:** É, tipo, é tipo um teste de mesa, né?  
**Renato Zannon:** Ч.  
**Sergio Orugian Scudelari Telles:** Tipo, nesse cenário, como que eu resolveria? Porque às vezes o que a gente tá discutindo atende alguns cenários, mas não atende todos. E tem entender onde que eles têm falhas, né? A gente não vai acertar na primeira, apesar que com vocês têm a experiência da Creditas e o conhecimento aqui dos fluxos. Então poderia acertar na primeira sim.  
**Eduardo Maçan:** Bom, a gente tá chegando aqui no no fim. Que que a gente deixa então de acionar vezes assim? Tem, eu tenho duas coisas na cabeça. Um, alguém quem se voluntaria para dar uma uma continuidade no documento ali, sintetizar os pontos que a gente colocou e complementar lá. E o dois, qual seria a ideia? Então, a gente faz esse esses designs, protótipos ou desenhos ricos e e volta com eles para para discussão na próxima sessão. No.  
**Sergio Orugian Scudelari Telles:** Sim, acho.  
**Eduardo Costa:** É, eu acho que a gente pode pegar essa ideia, né, de algumas premissas, né?  
   
 

### 00:56:44

   
**Eduardo Costa:** Application não é responsável por orquestração. Eh, a gente precisa ter algum módulo ou sistema de orquestração que as BUUS possam fazer uso, nem que seja ali de uma máquina de estado padrão, alguma coisa nesse sentido. Eh, pode acontecer algumas coreografias isoladas em plataforma para se autoalimentar e talvez fazer um exercício de alto nível, né? como que seria a esteira de um dos produtos que a gente tem hoje nesse modelo. Então, acho que o Sérgio conseguiria fazer uma de consignado. Eu posso tentar fazer um desenho de um de alta assim do tipo como que poderia ser.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** Eh, eu só eu só tô na dúvida, acho que a gente tá na dúvida geral, né, de quem que chamaria a execução da desses componentes de plataforma para executar alguma coisa, né? não seria low application hoje, eh, as próprias BO que chamam e continuaria assim ou se a gente teria alguma camada no meio que já faria essa abstração também.  
**Eduardo Maçan:** Ora, o chamar, eu tava pensando aqui, é uma coisa na minha cabeça, acaba sempre, eu acabo sempre visualizando uma chamada síncrona de API e uma  
**Eduardo Costa:** Acho que a gente pode exercitar os cenários também.  
**Eduardo Maçan:** e um retorno dessa API, mas no fundo a gente tá falando de mesmo de envio de mensagens, né?  
   
 

### 00:58:04

   
**Eduardo Maçan:** Porque assim, tipo, se tem uma eh sei lá, eu vou disparar que eu preciso que o Aurélio faça biometria.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** É, eu não sei como é que acontece hoje a bimetria, mas imagino que a gente tem um fluxo diferente na app e outro fluxo diferente no no E eu ten que ficar esperando o Zanon, né, o sei lá quem que eu usei como exemplo, já esqueci, retornar dessa desse dessa tarefa, independente do canal onde ele escolheu realizar essa tarefa e depois assim, de certa forma, de toda forma acabar tendo que reagir a uma mensagem que vai voltar tá de uma de uma alteração de de estado, de uma compleção de de fase ali, né?  
**Renato Zannon:** É, nesse caso, como precisa de interação do usuário, a gente tá falando de um fluxo inerentemente assíncrono, né?  
**Eduardo Maçan:** Pois é, quando a gente tá falando, sei lá, de uma análise de de crédito, de risco, esse tipo de coisa, são é uma coisa mais síncrono, né, que acho que tem uma resposta quase imediata, né? E a gente tá falando desses dois cenários, uns, alguns que têm um um um tempo grande de reação e outros que têm reação imediata, a gente vai ter que balancear os dois e de alguma maneira na recomendação evitar que a gente crie um monte de orquestrações por aí.  
   
 

### 00:59:32

   
**Sergio Orugian Scudelari Telles:** Eh, sim, eu posso fazer um desenho aqui de tipo do que eu vejo de benefícios e trazer e eu vou presumir que ele vai resolver outros, né, outros produtos Edu, acho que que você falou é um resumo de algumas decisões. Se você conseguisse colocar no arquivo, acho que já ajudaria, sabe? No doc.  
**Eduardo Costa:** Legal.  
**Eduardo Maçan:** M. Boa.  
**Eduardo Costa:** Boa.  
**Sergio Orugian Scudelari Telles:** Eh, e inclusive colocar as dúvidas lá, né? que ficou em aberto.  
**Eduardo Costa:** Vamos ver se o a transcrição ajuda, né?  
**Eduardo Maçan:** E aí assim, vamos vamos linkando todos esses artefatos novos no documento que a gente criou ali de referência. Aí a gente vai mantendo ali o Eu eu adoro o Google, mas eu me perco demais pelo fato dos documentos não serem, sei lá, a gente usa pouca hierarquia no nos documentos, a gente não usa uma estrutura de pastas, né?  
**Sergio Orugian Scudelari Telles:** Mhm.  
**Eduardo Maçan:** Então às vezes eu falei: "Putz, como onde que tava aquele documento que foi a sequência do primeiro documento? Então se a gente puder ir mantendo esses links, seria muito bom.  
**Sergio Orugian Scudelari Telles:** Legal. Igual você colocou no, eu falar no no footer, mas no final do arquivo, né? Os logs, exato, as transcrições e notas ali, né? Uhum.  
**Eduardo Maçan:** Isso.  
   
 

### A transcrição foi encerrada após 01:01:13

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
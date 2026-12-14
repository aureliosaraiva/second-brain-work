# **ð Observações**  

 ago. 10, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=YzloNjZkcGk2c3FtNGI5bmM1Z2owYjlrNzFpNmFiOXA2MHBtYWI5ZzZoaTNpb3I2Y2dzNjZwMzY3MF8yMDI2MDgxMFQxMzMwMDBaIGRhbmllbC5nb25jYWx2ZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?usp=drive_web&tab=t.yne5pinv6jt6) 

  
  

### **Resumo**

A equipe planejou a implementação e definiu a Prova de Conceito para avaliar o desempenho de revisores.  
  
**Planejamento da Prova Conceito**  
A Prova de Conceito foi estruturada para avaliar ferramentas de revisão através de grupos de desenvolvedores selecionados. A iniciativa visa validar a eficácia dos agentes em ambientes controlados.  
  
**Métricas e qualidade técnica**  
O desenvolvimento interno foi identificado como financeiramente mais vantajoso que soluções comerciais. O foco mudou para métricas qualitativas de assertividade, visando reduzir ruído e evitar comentários redundantes de agentes.  
  
**Metodologia de operação técnica**  
Ficou decidido que cada repositório utilizará apenas 1 agente para evitar interferências e sobrecarga. A capacidade das licenças foi validada para suportar o volume esperado de revisões por hora.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Viabilizar Code Rabbit: Falar com Edu e R para viabilizar o CP com Code Rabbit e GH.
  - \[Manoel Jose De Freitas Neto\] Validar Core Components: Conversar com Aurélio sobre a validação de perspí nos componentes centrais.
  - \[Aleff Alves Porto\] Enviar relatório: Enviar relatório do backtest realizado para os membros no canal.
  - \[Evandro Chimatti de Camargo\] Ajustar configurações Code Rabbit: Atribuir corretamente os SIOs no Code Rabbit.
  - \[Manoel Jose De Freitas Neto\] Finalizar PRs: Terminar os três PRs pendentes e iniciar a análise do design system.
  - \[Daniel Gonçalves\] Realizar Pesquisa: Entrevistar 10 pessoas chave sobre o que valorizam em uma revisão de código.
  - \[Daniel Gonçalves\] Analisar Mercado: Realizar um benchmark sobre tendências e abordagens de revisão de código no mercado.
  - \[Daniel Gonçalves, Evandro Chimatti de Camargo\] Estruturar POC: Elaborar material e metodologia para instrumentar o projeto de prova de conceito.
  - \[Aurelio Saraiva\] Liberar Licença: Ceder a licença do Code Rabbit para uso do bot de revisão.

  
  

### **Detalhes**

  - **Atualizações de tarefas e progresso**: Manoel Jose De Freitas Neto informou que está validando um protótipo com todas as mudanças realizadas e planeja finalizar suas tarefas pendentes para submetê-las a revisão. Aleff Alves Porto relatou sucesso na execução de backtests, gerando um relatório que revelou que agentes do Harness estavam utilizando configurações padrão de sessão, resultando em um consumo excessivo de tokens; como solução, sugeriu a alteração para que o revisor utilize o Opus e os construtores utilizem o Sonnet ([00:08:39](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.osdv9egnev9o)).
  - **Tempo de implantação do Code Rabbit**: O grupo discutiu o cronograma de implementação do Code Rabbit, esclarecendo que o processo levou cerca de cinco semanas, corrigindo a percepção de que teria levado três meses ([00:10:59](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.hv3e779afmdl)).
  - **Estratégia para a POC do Code Rabbit**: Daniel Gonçalves propôs utilizar o Code Rabbit, GCA e Copilot para uma prova de conceito (POC). Evandro Chimatti de Camargo sugeriu que um grupo de desenvolvedores avalie os revisores para classificar o desempenho e calibrar a ferramenta, focando em entender o feedback dos usuários sobre o que é bom ou ruim em cada revisão ([00:12:04](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.63m42nofatdc)).
  - **Implementação da POC e feedback**: A equipe concordou em selecionar grupos de trabalho pequenos, como os das equipes de Collections e Platform, para atuar como pilotos. Manoel Jose De Freitas Neto sugeriu realizar reuniões rápidas de trinta minutos para obter uma compreensão profunda da visão desses colaboradores sobre a eficácia dos revisores ([00:14:22](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.h7x08pot2xpy)).
  - **Cadência de entregas e Harness**: Daniel Gonçalves destacou a necessidade de manter uma cadência constante de entregas para o Harness, sugerindo que a inclusão do Design System seja lançada ao longo da semana para incentivar a experimentação pela equipe, evitando que o projeto fique esquecido como ocorreu após a divulgação inicial em junho ([00:20:25](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.va3890auwazy)).
  - **Análise de custos e ferramentas comerciais**: Evandro Chimatti de Camargo analisou que, entre as quatro soluções avaliadas (Copilot, GCA, Code Rabbit e a solução interna), o custo do Code Rabbit é percebido como alto, embora esteja na média de mercado. O consenso é que o desenvolvimento interno (SH) é mais vantajoso financeiramente, pois incorre apenas em custos de token, permitindo que a equipe negocie ou desligue as ferramentas comerciais a qualquer momento caso a solução interna apresente resultados satisfatórios ([00:23:32](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.id0ycy608syd)).
  - **Definição de métricas de sucesso**: Aurélio Saraiva expressou preocupação com o ruído gerado por revisores que abrem muitos comentários, o que pode levar os desenvolvedores a ignorar o feedback. A equipe discutiu que métricas baseadas apenas em threads resolvidas podem ser imprecisas, sugerindo o uso de marcações manuais (como emojis de OK) para medir a qualidade e a assertividade das sugestões ([00:25:33](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.a0sx6jvp55vl)).
  - **Controle de ruído e qualidade**: A equipe discutiu maneiras de equilibrar o volume de comentários gerados pela IA. Evandro Chimatti de Camargo mencionou a possibilidade de limitar artificialmente o número de comentários, enquanto Daniel Gonçalves levantou a questão sobre a criticidade dos apontamentos, sugerindo que a equipe precisa aprender a classificar o que é vulnerabilidade de segurança versus o que pode ser ignorado ou refinado futuramente ([00:27:09](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.47gge88vm8j8)) ([00:39:49](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.cexadyjacxis)).
  - **Objetivo da automação de Code Review**: Aurélio Saraiva definiu que o objetivo final da ferramenta de revisão não é apenas refinar comentários, mas atingir uma taxa de assertividade alta o suficiente para permitir que agentes aprovem Pull Requests automaticamente, reduzindo a carga de trabalho manual de revisão humana para a liberação de merges ([00:31:20](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.l2rgr2gf909f)).
  - **Guardrails e consistência**: A equipe discutiu a necessidade de guardrails para evitar que a IA entre em loops ou faça sugestões que contradigam o propósito do código. Aurélio Saraiva sugeriu que um agente independente poderia analisar a consistência final do Pull Request em relação à descrição da tarefa, garantindo que o agente não alucine ou altere o código desnecessariamente ([00:33:29](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.foe46ul5hwvb)).
  - **Definição de uma "boa revisão"**: Manoel Jose De Freitas Neto defendeu a criação de uma linha de base (baseline) clara sobre o que constitui um bom Code Review, argumentando que sem esse padrão definido, a equipe não consegue avaliar se os agentes estão funcionando conforme esperado ou se estão apenas seguindo padrões aleatórios ([00:37:34](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.31qkil5wtgtv)).
  - **Relevância de ADRs e Style Guides**: Aurélio Saraiva argumentou que as normas de Registros de Decisão de Arquitetura (ADR) e guias de estilo não são universalmente aplicáveis a todos os projetos ou contextos de aplicação. A imposição rígida dessas normas durante a revisão pode aumentar o escopo desnecessariamente e gerar ruído, sendo melhor tratá-las como diretrizes gerais de desenvolvimento do que filtros estritos de Code Review ([00:45:40](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.bharem2looyf)).
  - **Metodologia de coleta de feedback**: Para evitar reuniões ineficientes com muitas pessoas, Daniel Gonçalves decidiu apoiar Evandro Chimatti de Camargo na coleta de dados qualitativos. Eles planejam enviar mensagens diretas (DMs) para cerca de dez colaboradores chave e mais engajados na empresa, pedindo suas opiniões para guiar a instrumentação correta da ferramenta ([00:49:47](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.kbipj71blran)).
  - **Abordagem técnica de análise (Clone vs. Diff)**: O grupo debateu se a IA deve analisar apenas as diferenças (diff) ou clonar o projeto inteiro. Manoel Jose De Freitas Neto defendeu que o clone é necessário para garantir a "verticalidade" da funcionalidade, ou seja, assegurar que o fluxo de ponta a ponta (entrada e saída) não seja quebrado pelo Pull Request, indo além de uma análise superficial de arquivos modificados ([00:55:02](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.snx06ooiwzgk)).
  - **Responsabilidades na revisão de código**: Daniel Gonçalves questiona se o escopo da revisão de código está sendo excessivamente ampliado, sugerindo que a validação de funcionalidades deve ocorrer em ambientes de \*staging\* ou \*preview\* em vez de depender apenas do \*code review\*. Em contrapartida, Manoel Jose De Freitas Neto argumenta que a análise estática pode ser utilizada no próprio \*pull request\* (PR) para identificar regressões e quebras em funcionalidades já existentes, integrando essa validação ao fluxo atual ([00:59:23](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.gkqrsr5ui9nc)).
  - **Estratégia para uso de Autofix**: Aleff Alves Porto propõe a habilitação do \*autofix\* nos \*pull requests\*, exigindo que os desenvolvedores validem as correções sugeridas. O objetivo é mensurar quantos \*pull requests\* o sistema de inteligência artificial consegue resolver e quantos são aprovados pelos desenvolvedores, focando no percentual de sucesso do agente em liberar o PR para \*merge\* em vez de apenas contar o número de correções aplicadas ([01:01:01](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.b25xtvz4s089)).
  - **Desafios com fluxos recursivos de revisão**: Aleff Alves Porto e Aurelio Saraiva discutem o problema de "loops" nos \*pull requests\*, onde agentes de revisão geram comentários excessivos ou redundantes, criando um ruído que faz com que os desenvolvedores ignorem as sugestões. Aleff Alves Porto enfatiza que o fluxo precisa ser calibrado para permitir que o agente resolva o PR de forma autônoma e completa, sem entrar em ciclos infinitos de revisões ([01:02:26](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.khvacloeuzp)).
  - **Interferência entre múltiplos revisores**: Aurelio Saraiva sugere que, durante os testes de instrumentação, outros agentes de revisão devem ser desativados para evitar interferências e sobrecarga de comentários. Manoel Jose De Freitas Neto compartilha experiências onde diferentes agentes (como Code Rabbit e Copilot) entraram em conflito ao comentar o mesmo PR, causando confusão no processo de revisão ([01:03:26](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.v2baeus95nn9)).
  - **Utilidade do GitHub Copilot no cotidiano**: Aurelio Saraiva destaca a utilidade prática do GitHub Copilot para atividades diárias, como resolver conflitos de \*merge\* e renomear elementos diretamente nos \*branches\*, sem a necessidade de baixar o código localmente, reforçando que a ferramenta tem sido eficaz para otimizar o tempo de trabalho ([01:05:53](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.8kj1vk4fo2rs)).
  - **Estratégia de licenciamento e adoção de ferramentas**: Daniel Gonçalves discute a possibilidade de realocar licenças do GCA (GitHub Copilot Assistant) para o Code Rabbit para consolidar a ferramenta de revisão, embora reconheça a existência de resistência cultural. Evandro Chimatti de Camargo mostra-se aberto a testes, e o grupo concorda que o foco deve ser definir uma estratégia interna clara e evoluir a partir dela, em vez de testar múltiplas ferramentas simultaneamente ([01:07:08](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.vx9ucvf4vip)).
  - **Preferências e desempenho de ferramentas**: Aurelio Saraiva relata uma experiência positiva com as integrações do GitHub Copilot e do Code Rabbit, contrastando com o desempenho do Gemini do Google, que é criticado por fornecer informações técnicas incorretas ou inventar modelos inexistentes. Os participantes reafirmam a eficácia do Code Rabbit e concordam em estruturar uma \*Proof of Concept\* (PoC) para validar e definir a melhor solução de mercado ([01:08:27](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.9yytoorql64n)).
  - **Metodologia de testes e segmentação de repositórios**: Daniel Gonçalves e Evandro Chimatti de Camargo definem que, para a PoC, será realizada uma segmentação por repositórios, utilizando apenas um agente (Code Rabbit ou X) por repositório. Essa separação é considerada essencial para evitar a interferência de múltiplos bots e permitir uma análise métrica mais precisa do desempenho de cada solução ([01:11:07](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.sd9thybaxv8i)).
  - **Licenciamento de bots e capacidade de revisão**: Evandro Chimatti de Camargo esclarece que as licenças do Code Rabbit cobrem também os usuários do tipo \*bot\* (como o agente autônomo). É estimado que cada licença suporte uma média de 10 revisões por hora; com 20 licenças, a capacidade total é de 200 revisões por hora. Daniel Gonçalves conclui que o grupo irá documentar a metodologia da PoC e as regras de distribuição de licenças para divulgar os resultados internamente ([01:13:11](https://docs.google.com/document/d/1Oj_dH68dku7ODNPXdN3anjV1jCpuldIifxvOxl-WITY/edit?ouid=108913238464406425154#heading=h.tmdhlobdez1u)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XX5bJImwphg-jrFqg1BrDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:54**

  

**Manoel Jose De Freitas Neto:** E aí, Aleff?

**Aleff Alves Porto:** Opa, fala Manu, tudo

**Manoel Jose De Freitas Neto:** Tudo bom

**Aleff Alves Porto:** bem?

**Manoel Jose De Freitas Neto:** demais,

**Aleff Alves Porto:** Final de

**Manoel Jose De Freitas Neto:** pô. Fica tranquilo,

**Aleff Alves Porto:** semana.

**Manoel Jose De Freitas Neto:** velho. Deus pais, né? Acho que meu moleque, como é que foi o dia dos pais aí? Como é que foi o dia dos pais aí?

**Aleff Alves Porto:** Oi.

**Manoel Jose De Freitas Neto:** Tá tranquilo também?

**Aleff Alves Porto:** Eu não te ouvi. Acho que meu fone tá zoado. Pode ir.

**Manoel Jose De Freitas Neto:** Eita, velho. Como é que foi o dia dos pais aí? Foi

**Aleff Alves Porto:** Ah, boa. Agora entendi. Boa.

**Manoel Jose De Freitas Neto:** tranquilo.

**Aleff Alves Porto:** Ah, foi foi tranquilo. Fui na casa de um de um amigo, passei no voo da minha esposa ali. Foi foi de boa. Comi

**Manoel Jose De Freitas Neto:** É isso, cara.

  
  

### **00:01:57**

  

**Manoel Jose De Freitas Neto:** O importante é isso.

**Aleff Alves Porto:** bastante.

**Manoel Jose De Freitas Neto:** Eu fiz uma churrasco aqui também que era só eu, eu, meu menino, minha esposa e minha avó e p\*\*\*\* com fiz comida para

**Aleff Alves Porto:** Ah, não.

**Manoel Jose De Freitas Neto:** p\*\*\*\*.

**Aleff Alves Porto:** Bom, é bom quando reúne todo mundo assim da hora.

**Daniel Gonçalves:** Opa,

**Manoel Jose De Freitas Neto:** E aí,

**Aleff Alves Porto:** Opa,

**Daniel Gonçalves:** beleza.

**Manoel Jose De Freitas Neto:** belez?

**Aleff Alves Porto:** viu?

**Daniel Gonçalves:** Como é que foram aí de fim de semana?

**Manoel Jose De Freitas Neto:** Problema.

**Aleff Alves Porto:** Bem também. Tá falando aqui com com Manu com demais.

**Manoel Jose De Freitas Neto:** Hum. Como é que foi seu dia dos pais, cara?

**Daniel Gonçalves:** O meu Dara ou nosso é o meu.

**Manoel Jose De Freitas Neto:** Não, o o Eu

**Daniel Gonçalves:** Ah, eu tô morando no interior, né? Aí os meus pais moram em BH. Aí, dessa vez Eu não fui porque daqui 15 dias eu vou lá de novo. Aí eu passei com com a família da minha namorada. Então me fui lá boia no almoço do sogro. Foi bom com

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** lança.

  
  

### **00:03:18**

  

**Manoel Jose De Freitas Neto:** Já já fez isso aí também,

**Daniel Gonçalves:** E o céu como é que foi?

**Manoel Jose De Freitas Neto:** pô. Foi bom, cara. Fal para ela aqui. Eu fiz mais do que do que as coisas. Eu fiz, p\*\*\*\*, mano. Comprei 1 kg de carne do sol e fiz a o kilo inteiro de carne do sol. Tava quatro, tinha três, quatro pessoas só.

**Daniel Gonçalves:** Só é bom,

**Manoel Jose De Freitas Neto:** É bom dema.

**Daniel Gonçalves:** hein?

**Manoel Jose De Freitas Neto:** p\*\*\*\*, mano. Só é bom demais. E aqui, mano, qualquer canal feita feita no dia assim, mor.

**Daniel Gonçalves:** Cara, como que são as coisas, né? Tipo, eu já saí lá de communication, esse problema não é meu mais, mas abriram um BOP para eles. O BOP tem duas linhas, duas frases pequenas e um print que não explica nada com nada. Ele serve esse ide que chegou e falou: "Então vocês podem resolver aí.

**Manoel Jose De Freitas Neto:** Mas marcando tu.

**Daniel Gonçalves:** Não me marcou".

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** Tipo, eles deram um aqui no canal ali que eu ainda tô, sabe?

  
  

### **00:05:22**

  

**Manoel Jose De Freitas Neto:** vivo desse mal

**Daniel Gonçalves:** Aí,

**Manoel Jose De Freitas Neto:** também. E aí, Evandro?

**Daniel Gonçalves:** você tá falando

**Manoel Jose De Freitas Neto:** Ninguém tá te ouvindo, não. Yeah.

**Daniel Gonçalves:** Yeah.

**Evandro Chimatti de Camargo:** Hallo

**Daniel Gonçalves:** Agora sim.

**Manoel Jose De Freitas Neto:** Agora sim.

**Evandro Chimatti de Camargo:** Ja belã

**Daniel Gonçalves:** E aí, tudo

**Manoel Jose De Freitas Neto:** A gente tá estamos falando aqui do dos dos dias dos

**Daniel Gonçalves:** certo?

**Manoel Jose De Freitas Neto:** pais.

**Evandro Chimatti de Camargo:** Entendi. Hum. Foi bom, hein? me presente.

**Manoel Jose De Freitas Neto:** Pô, eu ganhei só um barbeador, velho. Acho que querem dizer alguma coisa.

**Evandro Chimatti de Camargo:** Eu acho que também é uma mensagem oculta, hein?

**Manoel Jose De Freitas Neto:** Pois é, né?

**Evandro Chimatti de Camargo:** Pior ainda se foi da esposa.

**Manoel Jose De Freitas Neto:** Não, foi do filho, né? Mas o filho tem 2 anos. Aí vamos ver.

**Evandro Chimatti de Camargo:** Então foi da

**Daniel Gonçalves:** Tem a turma, né, da da Bárbara na Creditas,

  
  

### **00:06:55**

  

**Evandro Chimatti de Camargo:** esposa.

**Daniel Gonçalves:** né, tipo, tem o Manu, tem o Thago, o Renan ali de alto também, ele cultiva bastante.

**Manoel Jose De Freitas Neto:** Ah, eu sem barba não sou ninguém, velho. Falar para você.

**Evandro Chimatti de Camargo:** Cara, quando sua esposa vira para você e fala: "Não, melhor você manter a barba, você entende o quê?" Pois é, parceiro.

**Daniel Gonçalves:** Boa. Bom, pessoal, antes de entrar na ideia da planning, eu queria só passar pelo board pra gente ver se as tesques que ainda estão do ou que estão no board, elas a gente conduz elas essa semana ou a gente desprioriza de alguma forma, né, que a gente foi trocando bastante ideia ao longo da semana ali. Eu acho que talvez alguma coisa envelheceu. É, tipo, tem cinco carinhas aqui em code review. Eu acho que tá rolando umas trades ali, né, na no canal discutindo sobre esse tema, né? Vocês querem falar alguma coisa deles?

**Manoel Jose De Freitas Neto:** Posso falar do meu aí primeiro? Eh, pô, o meu já tá em codw e tá tudo certo, só que eu tô validando o eu tô fazendo, eu tô fazendo um protótipo com todas as mudanças, né, feitas para validar se tá tudo certo mesmo.

  
  

### **00:08:39**

  

**Manoel Jose De Freitas Neto:** Foi um negócio que eu não tinha feito, mas assim, já tá. Eu acho que hoje eu termino essas três aí,

**Daniel Gonçalves:** อื

**Manoel Jose De Freitas Neto:** aí eu mando paraa frente. Mas eu vou ter que pedir, acho que eu vou, provavelmente vou pedir para vocês rever de novo.

**Evandro Chimatti de Camargo:** CR

**Daniel Gonçalves:** Não. Не.

**Evandro Chimatti de Camargo:** Tomus.

**Daniel Gonçalves:** Esses aqui só dependem de approve, né?

**Evandro Chimatti de Camargo:** É um pano. Pega um pano,

**Daniel Gonçalves:** Olha.

**Evandro Chimatti de Camargo:** por favor,

**Aleff Alves Porto:** Boa.

**Evandro Chimatti de Camargo:** para conseguir

**Aleff Alves Porto:** É, essa aí do do back test é só uma prova só para mandar paraa master ali.

**Evandro Chimatti de Camargo:** F.

**Aleff Alves Porto:** Aí eu consegui rodar o back test. Aí eu gerei até um relatório aqui, a gente descoberta boa. Eh, a principal foi que a gente tem um ro que é meio orquestrado ali no harness e ele pegava defold da sessão da pessoa. Então, se ela tivesse rodando o Ops, eh, eu mesmo rodava o Ops, eh, ele gastava muito token.

  
  

### **00:09:37**

  

**Aleff Alves Porto:** Então, essa foi uma descoberta boa. Eu sabia que todos os agentes ali rodavam,

**Daniel Gonçalves:** อ

**Aleff Alves Porto:** rodavam em sonetê, mas o tava rodando no defult da sessão e aí ele meio que indicou ali fazer uma alteração pro reviewer virar opus e o builder,

**Evandro Chimatti de Camargo:** S.

**Aleff Alves Porto:** os builders virarem high. Aí eu vou até mandar o relatório aqui, mando para vocês do canal ali, mas foi foi massa. Aí esse esse PR ele sobe até um comando. Se alguém quiser rodar local aí quando baixar o o plugin aí é só executar que ele vai fazer

**Daniel Gonçalves:** อ

**Aleff Alves Porto:** meio que um comparativo ali com a abrente local. Aí, aí tem esse do token Meeter,

**Daniel Gonçalves:** Boa.

**Aleff Alves Porto:** eu tô testando ele. Eu subi para colocar o o e-mail e o e a a o repositório. Eu tô

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** testando.

**Daniel Gonçalves:** Beleza. Eh,

**Aleff Alves Porto:** Eita\!

**Daniel Gonçalves:** agora a gente tem que chamar a imprensa, né, que finalmente a gente tem um code rabbit para poder testar, né,

**Evandro Chimatti de Camargo:** Isso. um negócio.

  
  

### **00:10:59**

  

**Manoel Jose De Freitas Neto:** Oi. Demorou isso aí mesmo,

**Evandro Chimatti de Camargo:** Hum.

**Manoel Jose De Freitas Neto:** né, velho?

**Daniel Gonçalves:** ó. Acho que foi

**Evandro Chimatti de Camargo:** Eu não queria que a gente tivesse fechado.

**Manoel Jose De Freitas Neto:** Foi,

**Daniel Gonçalves:** mês.

**Manoel Jose De Freitas Neto:** não foi dois meses não,

**Evandro Chimatti de Camargo:** Certeza.

**Manoel Jose De Freitas Neto:** mano. Que eu lembro do Evandro ter começado isso na impron passado.

**Evandro Chimatti de Camargo:** A gente começou na metade de junho, mas assim que a gente ficou sematura e começou o processo tudo tal.

**Manoel Jose De Freitas Neto:** três meses.

**Evandro Chimatti de Camargo:** Foi um mês, umas cinco semanas.

**Daniel Gonçalves:** É. Aí, ô Evandro, a gente pode discutir isso para planning aqui também, mas eh se para esse piloto, né, do Code Rabbit e também para validar ali o o GCA e a fins, GCA especificamente, a gente pode remover algumas licenças de algumas pessoas lá do GCA e a gente transpõe aqui, porque eu não sei exatamente como que você pensou em validar o Code Rabbit. né? Eu acho que você talvez você vai usar como um contraponto ali do ki ou alguma outra, um outro caminho.

  
  

### **00:12:04**

  

**Daniel Gonçalves:** Eh, não sei, tipo, dá pra gente instrumentar como que a gente quer rodar essa poca aí

**Evandro Chimatti de Camargo:** Então assim,

**Daniel Gonçalves:** sempre.

**Evandro Chimatti de Camargo:** para ser bem sincero na minha visão, que que eu te digo? Eu usaria todos os três, inclusive copilot, eh, para aprimorar o Shi, tá? Mas o que que eu preciso? Eu preciso de uma massa de pessoas que esteja disposta a perder um tempo nas PR, nos nos trabalhos que tiver fazendo para pedir revisão e avaliar o resultado de três agentes diferentes no MMA PR, quatro, entendeu? Pegar a review do Google Assist, pegar a review do Copilot, pegar a review do Gold Ric, pegar a review do Chi e aí das review que recebeu elencado que que foi, qual foi o melhor, qual foi o segundo melhor, terceiro melhor e o pior e trazer pra gente um feedback do porqu o que que foi bom, o que que foi ruim, entendeu? que isso daí é o material que a gente vai conseguir usar para calibrar.

**Daniel Gonçalves:** Eh

**Manoel Jose De Freitas Neto:** Pô, mas aí o f\*\*\*, desculpa, Dan, o f\*\*\* é como que a gente vai fazer isso aí, velho.

  
  

### **00:13:06**

  

**Daniel Gonçalves:** Yes.

**Manoel Jose De Freitas Neto:** Porque se for para se a gente pegar, por exemplo, um ret e aí fazer com que todos eles atuem no mesmo PR, aí vai ficar vai ficar zoado a leitura, vai ser bem difícil.

**Evandro Chimatti de Camargo:** Mas por isso que a gente precisa dessa força para fazer o experimento.

**Daniel Gonçalves:** Eh, eu só seis.

**Manoel Jose De Freitas Neto:** Não,

**Daniel Gonçalves:** Ah, pode,

**Manoel Jose De Freitas Neto:** não, termina aí,

**Daniel Gonçalves:** pode falar.

**Manoel Jose De Freitas Neto:** fala aí.

**Daniel Gonçalves:** É porque eu não sei se os devs que estão em outro contexto, né, tipo em BU, em plataforma ali, acho que eles, eh, eu não sei se a gente vai conseguir esse tempo deles assim de validar três reviewers diferentes e decidir qual que vai usar e tal.

**Evandro Chimatti de Camargo:** Hum. Segunda opção é assim, escolhe dois. dos quatro. Importante é ter pessoas usando diferente,

**Daniel Gonçalves:** Eh,

**Evandro Chimatti de Camargo:** tipo, pega uma avaliando o copilot e o e o GCA, outro avalia o XI e o C R, por exemplo, e a gente ouve todo mundo. E se tiver pelo menos um ou dois de cada contexto fazendo essa essa avaliação pra gente, não sei todo mundo também, já ajuda.

  
  

### **00:14:22**

  

**Evandro Chimatti de Camargo:** melhor do que nada, eu vou est olhando galera usar, mas ter a opinião dele sobre o conteúdo,

**Manoel Jose De Freitas Neto:** Oi.

**Evandro Chimatti de Camargo:** resultado da avaliação, eh, eu acho que é o que vai ajudar a gente a ter uma um resultado mais assertivo.

**Manoel Jose De Freitas Neto:** Então eu vou eu vou fazer, eu acho que vai, eu acho que dá para fazer o seguinte, velho. O,

**Evandro Chimatti de Camargo:** Hum.

**Manoel Jose De Freitas Neto:** lembra que eu te falei lá do daquele R colle Collections que usa o o GC para caramba que eu te mostrei o superp a gente já a gente pode falar

**Evandro Chimatti de Camargo:** Hum. Oi,

**Manoel Jose De Freitas Neto:** com os manos lá para fazer já isso daí de escolher Yeah. de usar o GC e o Code RS, por exemplo, já que eles já estão acostumados com o GC e funciona, ele tá funcionando muito bem,

**Evandro Chimatti de Camargo:** Так.

**Manoel Jose De Freitas Neto:** a gente pode chamar eles e aí o outro a gente pode pegar algum contexto, sei lá, algum contexto diferente, bicho. Pô, eu ia falar service aqui porque que é grande para caramba, mas a gente pode pegar alguém de pro ia falar pro tec, mas aquele corpo point, velho.

  
  

### **00:15:28**

  

**Manoel Jose De Freitas Neto:** Eu posso falar com o Edu aqui pra gente ver a opinião dele. Eu acho que o pessoal pode ir falando bem.

**Evandro Chimatti de Camargo:** Pode ser. Pode ser.

**Manoel Jose De Freitas Neto:** Vou até pegar o Aurélio com Persons, por exemplo, pra gente pegar person para validar.

**Evandro Chimatti de Camargo:** Se a gente tiver também uma massa assim de, sei lá, trs dias, 4 dias de uso, pessoal dando os feedback, já dá uma uma amostra legal pra gente, entendeu?

**Manoel Jose De Freitas Neto:** Dá,

**Evandro Chimatti de Camargo:** Não precisa ser só no final do mês a gente pegar o Não,

**Manoel Jose De Freitas Neto:** dá.

**Evandro Chimatti de Camargo:** acho que já já é válido. Daí eu posso ir fazendo os ajustes no CH em tempo real também.

**Manoel Jose De Freitas Neto:** É o o Code Rabbit. A gente já ligou ali no nos rep que eu tava, né? Dá pra gente,

**Evandro Chimatti de Camargo:** Uhum.

**Manoel Jose De Freitas Neto:** dá pra gente dar uma, dá pra gente até fazer um cruzamento, se pá, velho, porque se a gente pegar o histórico ali do do COD Rabit,

**Evandro Chimatti de Camargo:** Sim.

  
  

### **00:16:24**

  

**Manoel Jose De Freitas Neto:** do que o pessoal acha, mas eu acho que eu acho que isso daí a gente devia fazer alguma coisa síntoma, puxar aí um um canal, não, um canal não, uma agenda de meia hora com cada um. pra gente entender o que que eles quer, pra gente entender a visão dele, sabe? Porque é assim que a gente sabe que não vai rolar.

**Daniel Gonçalves:** para entender a visão deles, tipo, se funciona ou não esse processo. você

**Manoel Jose De Freitas Neto:** Não, isso que o tá falando,

**Daniel Gonçalves:** fala.

**Manoel Jose De Freitas Neto:** tipo, pegar, fazer essa comparação, a visão deles essa comparação, sabe?

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** Um review a fazer aí, ó. Começar meio-dia, acabar seis, juntar todo mundo numa sala.

**Manoel Jose De Freitas Neto:** Não. E aí, aí vai ser complicado.

**Evandro Chimatti de Camargo:** O pessoal de pipa ia gostar, cara.

**Manoel Jose De Freitas Neto:** É pessoal de produto, você tá doido. M.

**Evandro Chimatti de Camargo:** Ai, falando nisso, eu preciso equalizar aqui a os sites do C Rapt, que eu só ativei na sexta-feira com Thago no fim do dia, mas eu não cheguei a eu não cheguei a a atribuir os os síos corretamente.

  
  

### **00:17:48**

  

**Evandro Chimatti de Camargo:** Você falou aí que ativou, me lembrou.

**Manoel Jose De Freitas Neto:** Ó,

**Evandro Chimatti de Camargo:** Ja.

**Manoel Jose De Freitas Neto:** eu vou fazer o seguinte, vou eu vou falar com o Edu. M. E com o, eu vou falar com o Edu com o R, que é o senior ali de de collection,

**Evandro Chimatti de Camargo:** อือฮึ

**Manoel Jose De Freitas Neto:** senior e o principal, né? tão ali tocando depois que eu sair para viabilizar o

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** o CP lá com COD Rabbit e o GH para ele para mim para pegar a visão deles que aí a gente já adianta um lado e aí de repente a gente pode falar com Aurélio para falar com para

**Daniel Gonçalves:** Eu

**Manoel Jose De Freitas Neto:** falar sobre perspí ali do core components.

**Evandro Chimatti de Camargo:** Certo. Tá bom. Pode ser.

**Daniel Gonçalves:** só acho que é curioso. Eu achava que o eu tinha acho que eu pirei aqui. Parecia que a hora ele tava com o negocinho de férias, mas acho que não

**Evandro Chimatti de Camargo:** Acho que ele ficou,

**Daniel Gonçalves:** sei.

**Evandro Chimatti de Camargo:** mas ele já já voltou.

  
  

### **00:19:02**

  

**Manoel Jose De Freitas Neto:** Só esqueceu de

**Evandro Chimatti de Camargo:** É porque ele tinha não, não, porque ele ficou uma semana,

**Daniel Gonçalves:** É.

**Manoel Jose De Freitas Neto:** tirar.

**Evandro Chimatti de Camargo:** ele até trabalhou nas férias dele, tá? Ele veio da Espanha pro para Santa Catarina, ele vai ficar um mês aqui no Brasil. Aí essa semana que ele tirou de férias foi a semana que ele tava fazendo essa esse translado aí.

**Daniel Gonçalves:** Boa.

**Evandro Chimatti de Camargo:** Por isso que o b\*\*\*\*\*\*

**Daniel Gonçalves:** Beleza.

**Evandro Chimatti de Camargo:** trabalhou nas férias.

**Daniel Gonçalves:** Eh, aí tem algumas atividades de que ficaram semana passada, que eu acho que vale a gente puxar, né? Eh, mas aí eu acho que tem algumas pro Aleff aqui que eu acho que já tão mais direcionadas. Eu acho que tem essas duas frentes maiores,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** né? uma que é instrumentar essa questão do code review e continuar

**Manoel Jose De Freitas Neto:** M. M.

**Daniel Gonçalves:** com essa questão ali do do design system no que a gente conversou semana passada.

**Evandro Chimatti de Camargo:** Так.

**Manoel Jose De Freitas Neto:** Ah, sim, sim. Eu vou fazer isso terminando esses três, esses três aqui, eu já eu já começo a entender como é que ficou o design system, essa instrumentação.

  
  

### **00:20:25**

  

**Manoel Jose De Freitas Neto:** E aí eu já vejo os avanços que tem que fazer ali e vejo o que que a gente pode colocar aí de

**Daniel Gonçalves:** Uhum. Beleza. Eu acho que depois, não hoje,

**Manoel Jose De Freitas Neto:** tudo.

**Daniel Gonçalves:** porque já saiu um release ali do do grill feito pelo Aleff. Eh, mas ao longo da semana, talvez quarta ou quinta, eu acho que a inclusão do design system já vale também um release, assim, que aí e eu acho legal assim,

**Manoel Jose De Freitas Neto:** Para caramba.

**Daniel Gonçalves:** tipo, a gente começar a ter cadência de entregas, que aí a galera começa a experimentar mais o nosso harners também,

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** porque essa coisa de pá, a gente divulga uma vez lá em junho e depois nunca mais. Aí o povo vai inventando outros caminhos, né?

**Aurelio Saraiva:** E aí, gente,

**Daniel Gonçalves:** É,

**Aurelio Saraiva:** tudo bom?

**Daniel Gonçalves:** a gente falou três vezes e invocou.

**Aurelio Saraiva:** Sério?

**Evandro Chimatti de Camargo:** Aham.

**Aurelio Saraiva:** Ah,

**Evandro Chimatti de Camargo:** Eu falei o Aurélio tá tá um tempo em Santa Catarina,

**Aurelio Saraiva:** brincadeira.

**Evandro Chimatti de Camargo:** aí deu 30 segundos.

  
  

### **00:21:24**

  

**Evandro Chimatti de Camargo:** Você chegou e que veio entrou,

**Aurelio Saraiva:** Cheguei mais rápido.

**Evandro Chimatti de Camargo:** né?

**Aurelio Saraiva:** É o frio.

**Evandro Chimatti de Camargo:** Entendi. Tá frio aí aqui.

**Aurelio Saraiva:** Ah, tá um pouquinho agora, mas tá bom. Não tá tão frio assim.

**Evandro Chimatti de Camargo:** Aqui tá quente, mano. Tá triste. Acabou o

**Daniel Gonçalves:** Eh, mas a gente tava conversando,

**Evandro Chimatti de Camargo:** inverno.

**Daniel Gonçalves:** farei o negócio aqui. É, a gente tava conversando, Aurel era do sobre que agora finalmente a gente tem licenças do Code Rabbit pra POC.

**Aurelio Saraiva:** Aí sim, finalmente saímos daqui.

**Daniel Gonçalves:** É,

**Evandro Chimatti de Camargo:** Aha.

**Daniel Gonçalves:** aí a gente tava pensando em como que a gente consegue instrumentar essa poque, porque eu acho que eh tem o revisor da Creditas agora,

**Aurelio Saraiva:** Yeah.

**Daniel Gonçalves:** né, que é o que o Evand tá construindo que ali. E eu acho que a gente deveria usar o Code Rabbit, o GCA e o Copilot como aprendizados ali pra gente melhorar essa ferramenta, sabe? Aí a gente tava entendendo aqui como que a gente pode, tipo, instrumentar esses testes mesmo, sabe, de de review.

  
  

### **00:22:32**

  

**Daniel Gonçalves:** Aí o Evandro e Manuto tiveram algumas ideias aí.

**Aurelio Saraiva:** Tá, eu vou dizer que eu eh tem a gente tem um monte de ferramenta de revisores aí, tá? E assim, cara, no dia a dia, vou dizer para vocês, isso tá me irritando de um nível, gente,

**Evandro Chimatti de Camargo:** Pera o

**Aurelio Saraiva:** eh, absurdo, porque assim, cara,

**Evandro Chimatti de Camargo:** quê?

**Aurelio Saraiva:** a gente tem perros, tá abrindo 40 trads, sabe? Eh, no final do dia eu ignoro o a revisão de tanta coisa, ou seja, o compal abre tanta coisa, né? Eu eu eu ignoro. Aí vem lá o o de segurança também abre um monte de coisa. Aí vem o novo do K eh Qi ali, né? K eh também abre o monte aí. Aí agora a gente vai ligar o o Rapt, cara. Vai abrir mais do monte e o e a gente vai ignorar. Não sei. Eu não sei o que que eu dou prioridade. É tanta coisa no PR que começa a se

  
  

### **00:23:32**

  

**Evandro Chimatti de Camargo:** Então, a gente tava falando disso,

**Aurelio Saraiva:** perder.

**Evandro Chimatti de Camargo:** cara. E eu assim, eu entendo, eu concordo, mas eu acho que pelos próximos 20 ou 30 dias a ideia é ser esse caos de

**Aurelio Saraiva:** Угу.

**Evandro Chimatti de Camargo:** propósito e a gente vai perder um tempo para assim, eu tava vendo jeitos aqui de mitigar um pouco, invés de ser os quatro mesmo tempo, é dois para um lado, dois pro outro e pegar um galera, depois juntar Tá. Eh, porque assim, eu acho que barra eu entendo que pelo que eu ouvi eh acham um code rapid caro

**Aurelio Saraiva:** Угу.

**Evandro Chimatti de Camargo:** demais, só que das três soluções, ele tá ou na maior faixa de preço ou ele é mais barato. O copil vai cobrar por token, então também assim é city mais token. O DCA tem 9 de diferença pro Code Rabbit e o Code Rabbit é o que acharam que é caro. Então, dos quatro, eu acho que a preferência talvez seja o feito em casa,

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** que só vai custar os tokens que a gente usar e não vai ter curso de licenciamento.

  
  

### **00:24:33**

  

**Evandro Chimatti de Camargo:** Dito isso, se a gente conseguir ter um resultado com esse cara, pelo menos próximo aos outros três comerciais ou o melhorzinho deles, a gente pode confortavelmente negociar barra desligar qualquer um deles a qualquer momento e não vai ser uma grande perda pra gente.

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** Então, o que que eu tava dando de sugestão? a gente pegar o resultado dos dos três comerciais, Copilot, GCA e o e o Gold Rabbit, e e ver qual deles tem um output melhor, assim, qual que é o que causa menos barulho, qual que é o que acerta mais ou que erra menos, que não é a mesma coisa, mas tá próximo. E se a gente tivesse que eleger um dos três, qual seria? E aí pegar esse cara e fazer um ben market com o X até a gente conseguir um nível de paridade, entendeu? Essa era a minha ideia.

**Aurelio Saraiva:** Tá. Qual que é a Como é, como é que a gente tá pensando em medir a qualidade de cada um deles aí, sabe? Eh, assertividade, porque é esse que é o ponto que eu comentei, né?

  
  

### **00:25:33**

  

**Aurelio Saraiva:** OK. Eles vão abrir 300 trad no no pé. Cara, no final do dia o dev vai ignorar, sabe? E aí,

**Manoel Jose De Freitas Neto:** Eu acho que já tá ignorando,

**Evandro Chimatti de Camargo:** Ага.

**Aurelio Saraiva:** eh,

**Manoel Jose De Freitas Neto:** inclusive.

**Aurelio Saraiva:** o que é o o o qual que é o critério sucesso? Eh, trades não resolvidas ignoradas ou trades resolvidas marcad lá como OK, eu concordo com eu concordo com o comentário que o revisor fez, né? Ou a gente vai pelo tipo pervis aprovado, per request changes, o que que a gente vai fazer, né? Acho que lado uva deve ser dessas médicas,

**Evandro Chimatti de Camargo:** Hum. Eu acho que seca não vai ter como,

**Daniel Gonçalves:** É, tô ouvindo.

**Evandro Chimatti de Camargo:** cara, porque tem gente fazendo tudo quanto é jeito. Eu conversei,

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** eu troquei ideia com uma galera semana passada e a galera assim: "Ah, não, gostei da review do chi". A pessoa responde, mas não resolve a trad, entendeu?

  
  

### **00:26:24**

  

**Evandro Chimatti de Camargo:** Então assim, pô, ela gostou, ela foi lá, não, isso aqui eu entendi, mas não vou, ou resolvido no comit, mas a tradicou aberta. Então,

**Aurelio Saraiva:** Mhm.

**Evandro Chimatti de Camargo:** se você for me basear em trade resolvida, eu já vou ter um caso que era para contar como positivo, não foi. Então,

**Aurelio Saraiva:** Eh,

**Evandro Chimatti de Camargo:** primeiro a gente vai ter que pegar uma galerinha mínima ali, sei lá, umas quatro, cinco pessoas,

**Aurelio Saraiva:** Угу.

**Evandro Chimatti de Camargo:** falar com essas quatro, cinco pessoas e falar: "Ó, a gente precisa que você trabalhe na PR com os comentários desse jeito.

**Daniel Gonçalves:** ter

**Evandro Chimatti de Camargo:** Resolveu, resolveu, foi bom, não foi? faz um comentário e aí pegar o resultado dessa galera para gerar essas metas, porque senão vai ser um bagulho foi completamente eh

**Aurelio Saraiva:** É,

**Evandro Chimatti de Camargo:** heterogênico.

**Aurelio Saraiva:** então ou talvez usar os próprios emoj, né, assim, a galera marcar ali se OK ou não OK,

**Evandro Chimatti de Camargo:** Pode ser

**Aurelio Saraiva:** né?

  
  

### **00:27:09**

  

**Daniel Gonçalves:** E a gente consegue por independente de qual dessas ferramentas,

**Evandro Chimatti de Camargo:** sim.

**Daniel Gonçalves:** eh, a gente dosar quantos comentários, quantas eh sugestões de revisão a gente consegue aplicar, porque eh tipo, vamos pensar no dev ali, né? Tipo, ele vai e abre um PR. Aí 40 comentários do GCA, 40 comentários do Code Rabbit. Aí, tipo, meu Deus, né? Tipo,

**Evandro Chimatti de Camargo:** É, eu entendo assim, eu consigo eh artificialmente limitar o número de comentários do XI.

**Daniel Gonçalves:** é

**Evandro Chimatti de Camargo:** Beleza? Mas daí se você pegar um caso em que ele faz 10 comentários, que é o limite, mas ele tiver 45 para postar, você vai perder essa visibilidade, entendeu? você não vai entender se ele tá só gerando barulho ou se tinha 45 pontos relativamente válidos ou se especialmente atualização de memória que eu tô que eu tô lançando agora, se seria o caso de pegar aquele tipo de de finding que ele fez ali e falar: "Não, isso aqui é o tipo de coisa que reincidentemente vai aparecer, mas eu não quero que você faça, entendeu? E começar a alimentar esse backend de memória.

  
  

### **00:28:17**

  

**Evandro Chimatti de Camargo:** Parecido com o que foi o code. Code WP tem mais de 200 lears lá nos 14 dias que a gente usou.

**Aurelio Saraiva:** É f que a ele também, como é que ele vai classificar, né? Tipo, dentro de 20 que ele deveria apstar, né? Qual que é os cinco mais importantes ali, né? Aí um que ele deixou de postar é o que poderia causar mais eh falha de segurança às vezes numa uma

**Evandro Chimatti de Camargo:** É,

**Aurelio Saraiva:** brecha.

**Evandro Chimatti de Camargo:** e ele vai ter que gastar a rodada inteira, os mesmos tokens, o mesmo número de arquivo revisado para gerar os 40, 50 comentários para dar selecionar cinco. Aí você fala: "Não, resolvi cinco, aí eu mando na review". Aí eu vou gastar o equivalente a 50 comentários para postar só cinco. Então tô jogando fora 90%.

**Daniel Gonçalves:** Aí fica fica circulando ali, né?

**Manoel Jose De Freitas Neto:** Então, mas aí eu, mas aí eu acho que é por isso que a gente vai ter que colocar eleger grupo de dois pelo menos dois grupos de trabalho,

  
  

### **00:28:57**

  

**Evandro Chimatti de Camargo:** É.

**Manoel Jose De Freitas Neto:** cara. Não vai ter, não vai ter como fugir ali do que eu tava falando, já que a gente tá em período de testes e querendo só.

**Evandro Chimatti de Camargo:** Avaliar.

**Manoel Jose De Freitas Neto:** Obrigado. Eu só sei essa palavra em inglês, velho. Que m\*\*\*\*. Mas, mas enfim, que era a gente podia pegar ali grupos de trabalho, repos, especificamente de pessoas que a gente já conhece, já sabe que tem um domínio muito bom ali e realmente fazer o fazer essas comparações, cara. Como eu falei, tem que ser um grupo de trabalho síncrono pra gente entender muito parecido com o que tava com que tá sendo feito ali no no caso de Pinops, velho. Então, é o que eu tava falando aqui mais cedo, né? A gente pega ali o pessoal de Collections com Collections Platform eles já tinham o Code Rapit habilitado lá

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** e eles usam bastante o copilot no em todas em todos berres a gente e

**Aurelio Saraiva:** Boa noite,

**Manoel Jose De Freitas Neto:** aí o Evandro deu a ideia de separar ali do dois e dois, a gente pegar dois caras para fazer.

  
  

### **00:30:08**

  

**Manoel Jose De Freitas Neto:** Eu acho que vai ter, eu acho que a gente vai ter que fazer desse jeito. Agora a gente vai ter que achar uma métrica para avaliar o para realmente avaliar ali a qualidade, sabe?

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** É porque eu acho que aí também a métrica qualidade é um ponto, Mas talvez experiência do usuário também é outra. Eu acho que a gente tem que definir quais que são os caminhos que a gente quer avaliaris ali.

**Aurelio Saraiva:** Eh, que eu assim o o ponto que mais me chama atenção com o COD review aqui, tá? Eh, eu acho que não é para mim assim, não é o comentário, tá? eh o comentário que o PR faz, que o que o agente faz, ou as sugestões que ele tá fazendo no código, tá? Eh, OK, né? A gente pode ter esse processo aí, né? Eu porque assim, eu no final do dia, eu poderia ter um agente que eu tenho ali,

**Evandro Chimatti de Camargo:** อ

**Aurelio Saraiva:** eh, que tá escutando os próprios comentários de de ferramenta de COD review e aplicando sozinho, tá? Ou seja, eu não preciso do dev e dizendo que o comentário faz sentido, não faz sentido, tá?

  
  

### **00:31:20**

  

**Aurelio Saraiva:** Posso ter uma gente fazendo isso aí. No final do dia, o que eu quero com code review é, cara, eu preciso que fazer merge desse PR, sabe quão confiante eu tô, né? Ou seja, eh, o, por exemplo, o deve tá avaliando, fazendo code de review daquele PR, né? O agente falou que tá OK, ele deu um approf. Eh, qual que é o nível de de confiança do desenvolvedor humano sobre o approve que ele deu para liberar o Merge? Cara, aprovecho foi foi OK, beleza. Só mand paraa frente. Ah, não. Eh, eu acho que ele se perdeu aqui. Tem tinha erros daqui no processo que ele não deveria ter liberado Merge, né? OK. Eh, esse é um ponto para mim que eu deveria tá tá avaliando aqui, tá? E não os comentários em si, porque no final do dia eu quero liberar merge. Eu não quero ficar fazendo túnel no código ali de code review, né? Eu quero liberar porque a partir do momento que a minha taxa de assertividade que o agente tá dando de aprovar um PR para liberar para MERGE tá em 70% por exemplo, né, significa que em vários projetos eu não preciso do ano já mais revisando, cara.

  
  

### **00:32:35**

  

**Aurelio Saraiva:** Eu consigo tirar e fazer o merge automático, cara. Uma vez que passa todos os chequ, passa o code review, cara, merg manda pra frente. Então é isso que a gente quer com o CV, não é tunar comentário.

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** Ja.

**Evandro Chimatti de Camargo:** Tá, mas aí uma pergunta. E quando a gente começar a chegar num ponto que em teoria nada bloqueia o merge, tá? do resolvido encontrado e foi feito esse, você chegou porque eu vi que você colocou, tá,

**Aurelio Saraiva:** Угу.

**Evandro Chimatti de Camargo:** até fez aquele teste lá entre o o EA agent lá e o e o chi que o Xi tava sendo respondido para a que tava implementando as coisas e o bagulho entrou em loop e aí chegou um ponto que você desligou lá e você resolveu na mão. Eh, e quando a gente tiver um caso ou vários casos em que foram resolvidos comentários, foram feitos apontamentos e as correções erradas foram feitas, mas entre aspas nada quebrou, como é que tu vai pegar isso? Nesse fluxo desse

**Aurelio Saraiva:** Tá. Eh, não sei, a gente tem que criar algum guardios para isso,

  
  

### **00:33:29**

  

**Evandro Chimatti de Camargo:** jeito.

**Aurelio Saraiva:** tá? Mas eh, meu, o ponto é que eu acho que a gente deveria focar no fluxo automatizado, né, pra gente liberar o merge liberar o merge sozinho, né?

**Evandro Chimatti de Camargo:** Concordo, mas daí que tá, eu acho que antes da gente ser entrar no fazer esse loop em escala, a gente tinha que ter um mínimo de confiança de que os comentários não tão absurdos, entendeu? Reduzir um pouco a superfície de de contato do erro ali para falar: "Não, beleza,

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** a gente sabe que vai passar alguma coisa, mas de 10 PR não vão ter seis que a gente vai ter que voltar depois do merge e corrigir cagada porque o agente começou a alucinar.

**Aurelio Saraiva:** Então, eh, é que aí, eh, dá, dá pra gente talvez colocar um outro agente que analisa o estado final do do PR, sabe? Ele não tá analisando comentários, ele tá analisando a consistência do PR com o que tá na descrição, né? Eh, ele verifica se tudo aquilo tá tá é tá compatível, né? poderia ter uns agentes fazendo esse essa análise,

**Evandro Chimatti de Camargo:** Так.

  
  

### **00:34:36**

  

**Aurelio Saraiva:** essa triagem aí paraa gente conseguir avaliar, sabe?

**Daniel Gonçalves:** Definition of down ali,

**Aurelio Saraiva:** É, sabe? Ele não tá ali para revisar PR, digamos assim, encontrar falha, tava, ele tá ali para revisar se o que tá no PR é condizente com o que foi pedido na ISU e o que foi pedido no tá na descrição do PR, né? justamente para não entrar nesse ponto aí, talvez, né, do agente entrar em loop e ficar colocando coisas aleatórias no código, né, porque ele quer fazer um fone lá e e achou que o método é inútil. Não sei, eu não sei como resolver, tá,

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** Evandro? Eu tô trazendo uns pontos aqui, né, que é que para mim os comentários são os menores de problema,

**Daniel Gonçalves:** อ

**Aurelio Saraiva:** né? Para mim, eu poderia colocar um agente para responder o comentário sozinho.

**Evandro Chimatti de Camargo:** É partindo do pressuposto que não vai ter comentário absurdo. Sim, concordo contigo.

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** Eu só jogaria no morador de carne também.

  
  

### **00:35:33**

  

**Evandro Chimatti de Camargo:** Mas eu já vi casos, por exemplo, do às vezes nem o nem o chi foi o Code Rabbit ou foi o o ICA que ele insistiu em pegar um ponto que era uma contravenção da da DR. Tipo assim, Dr. DR fala faça desse jeito e o comentário falava não, mas é isso aqui tá errado. Você que aquilo tava contravendo a a ADR. nesse fluxo, sem ter o mínimo de a gente olhar para isso. A gente basicamente tá dando merge a um negócio que tá fazendo o contrário da ADR. E quando a gente vai pegar isso? Não

**Aurelio Saraiva:** Então, mas é eh, mas aí que tá.

**Evandro Chimatti de Camargo:** sei.

**Aurelio Saraiva:** Então, eh, o ponto é que assim, o agente, né, eh o Code Rapt, ele vai aprovar o PR, tá? Ele vai aprovar o PR.

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** Eh, e eu vou ter um mano fazendo a revisão do PR, cara. O o critério que o que o humano usou para dizer que aquele PR é aprovado é o mesmo que o code R foi aprovado.

  
  

### **00:36:30**

  

**Aurelio Saraiva:** Cura, p\*\*\*, bateu, ele acertou. Agora vai chegar o momento que o Code Rapt vai dar aprovado, mas o humano vai dizer: "Olha, cara, eu não concordo com o code review que esse com o Code Rapt fez, né? Eu não aprovaria esse PR porque tem essa mudança aqui, sabe? No final do dia, eu não tô eu não tô compando se o comentário que o Code Rap tá fazendo é relevante ou não. Eu tô, eu tô compando o resultado final só,

**Evandro Chimatti de Camargo:** Entendi. É, acho que resolve metade do

**Aurelio Saraiva:** não, isso rosa metade, sabe? Mas é,

**Evandro Chimatti de Camargo:** problema.

**Aurelio Saraiva:** eu acho que a gente tem que ter essa América também, né? O quanto que é eh o quanto é que o approve bateu com code review do Code Rabbit também, né?

**Evandro Chimatti de Camargo:** Sim, sim.

**Manoel Jose De Freitas Neto:** errou. Eu ia falar um negócio, mas eu esqueci. E aí eu já vou falar outro negócio aqui. Então, pô, a gente, eu acho que a gente devia setar, setar eh, baselines ali do que a gente acha que deve ser um code review, OK?

  
  

### **00:37:34**

  

**Manoel Jose De Freitas Neto:** Como que ele deve fazer o code, como que o ajeito deve fazer o code review, sabe? Por exemplo,

**Daniel Gonçalves:** Да.

**Manoel Jose De Freitas Neto:** quando eu tava quando eu tava ali na nas outras equipes, eu criei o e eu criei o meu o meu próprio minha própria skill de PR, eu tava avaliando, eu não tava eu não tava vendo só o contexto do PR, eu tava fazendo com que o PR fizesse o clone do projeto, entrasse na print, mergiasse com a mim, fizesse uma análise de fizesse uma análise vertical ali. Mas isso eram coisas minhas que eu estava querendo fazer, que eu tava querendo que ele faz, que ele tava, eu tava querendo que ele fizesse, porque eu faço, eu faço o review desse jeito, tá? E é isso, isso pegou coisas legais para mim. Então, acho que acho que a gente pode entender como é que é um review, OK? um review legal que todo mundo acha que vai que faz sentido. E aí a gente começa a ter as baselins de dessa validação, porque aí a gente consegue entender se a gente se o agente vai fazer o que a gente tá esperando ou não, sabe?

  
  

### **00:38:38**

  

**Manoel Jose De Freitas Neto:** Porque de fato eu não até hoje eu não sei como é que o code o code rapit trabalha, como que o que trabalha como o copilot, o copilot eu sei porque a gente consegue personalizar, mas os outros trabalham, sabe? Então, tipo, se a gente a gente tem a gente tem um que agora e a gente tem a oportunidade de mexer nele conforme a gente queira. Eu acho que a gente devia se reunir ou abrir um fórum maior e entender o que é um review, como é que a gente tem que fazer esse review. E aí a gente começa a entender como que os agentes estão fazendo.

**Aurelio Saraiva:** M.

**Evandro Chimatti de Camargo:** С.

**Daniel Gonçalves:** É, tipo, é porque eu tenho pensado assim, igual vocês foram falando, né, tipo, o objetivo nosso ali, né, nosso creditas, né, quando a gente fala do Harness aqui, é bem olhar para essa métrica aqui do lead time, né? Isso aqui é uma média, né? Mas eh, inclusive alguns PRs Foundation puxaram essa métrica para cima semana passada, que é uma média, né? Tipo, eu deveria pegar a mediana aqui, acho que o histórico não tá legal, mas qual que é o cenário, né? Tipo, existe o gargalo hoje em code review.

  
  

### **00:39:49**

  

**Daniel Gonçalves:** E se a gente coloca x milhares de comentários ali pro pro Dev revisar, mesmo que a gente quer ir mirar o fluxo autônomo, mas a gente provavelmente os as aplicações tier 0 1 e 2 dois talvez não sei ainda vai precisar de um humano aprovando ali, né? Tipo, não sei o quão confiante a gente vai est, sei lá, até o fim do ano em qualquer aplicação que seja para revisar automaticamente ali. Eh, então a gente precisa ter os dois caminhos, né? Olhar para um revisor autônomo para tier 3, tier 2 e afins. Eh, mas a gente instrumentar o revisor pro dev, que vai de fato precisar revisar de qualquer forma, né? tipo, vai ter passar por ele o crio ali. E eu fico muito pensando no fazendo analogia assim que ele vai apontar coisas igual, sei lá, uma ideia uns build warnings que ignora, sabe, tipo, ah, isso aqui eu devo resolver ou eu posso passar. Então, eu acho que não sei, tipo, será que a gente conseguiria classificar a criticidade do dos apontamentos? ou ah, esse apontamento aqui foi por conta da, tipo, a gente tem que levar ele em consideração. Esse apontamento foi por conta de eh vulnerabilidade e segurança. Isso aqui tem que ser feito.

  
  

### **00:41:14**

  

**Daniel Gonçalves:** Eh, tipo, coisas que a gente poderia deixar passar, coisas que poderia ser soft feio. Faz sentido isso ou não? ou é ruim a gente pensar preventivamente sobre isso e a gente deixar rodar, aprender e aí sim a gente coloca eh esse tipo de coisa,

**Manoel Jose De Freitas Neto:** Mas isso daí que você tá falando, Dan só vai, a gente só vai conseguir fazer depois do que eu,

**Daniel Gonçalves:** sabe?

**Manoel Jose De Freitas Neto:** depois do que eu falei, porque se a gente hoje não sabe como fazer o review, a gente não consegue metrificar ele dessa forma.

**Daniel Gonçalves:** Mhm. E como que vocês sugerem? Porque eu acho que um fórum muito grande para discutir isso vira bagunça.

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** Eh, eu acho que talvez a gente pode trazer algumas pessoas chaves do de Bus ou não sei, lideranças ali pra gente trazer esse ponto, porque eu acho que trazer pro fórum de tecnologia, por exemplo, acho que poderia ser problemático para caramba.

**Aurelio Saraiva:** Tá, quanto menos pessoa, melhor. Gente, é assim, assim, botar 10 pessoas na sala, cara. A maioria delas não querem, não querem participar dessas discussões. maioria delas querem receber as instruções.

**Manoel Jose De Freitas Neto:** Ele vai abrir a câmera.

  
  

### **00:42:29**

  

**Evandro Chimatti de Camargo:** Alexa,

**Manoel Jose De Freitas Neto:** Mas cara, na moral, eu acho,

**Evandro Chimatti de Camargo:** para.

**Manoel Jose De Freitas Neto:** eu concordo e eu acho que tem que ser o nosso grupo aqui. E e aí o Evandro já tá aqui como distinguish líder um líder de engenharia e coloca e coloca um um principal e um e outros steps. Tem que ser mais a liderança, porque aí a gente vai tá aí todo mundo vai estar mais engajado. Se a gente colocar um cara que é séor, que tá ali fazendo produto,

**Aurelio Saraiva:** Так.

**Manoel Jose De Freitas Neto:** não vai não vai fazer não.

**Daniel Gonçalves:** Sim. É, eu acho que seria legal talvez ou Evandro ou a gente aqui trazer já uma proposta, um template, né, para sair, ter alguma coisa para discutir já, né, acho que ou a gente já traz um um quadro aberto que aí é um brainstorming para todo mundo assim.

**Manoel Jose De Freitas Neto:** A ideia do template eu gosto também. A ideia do tá aí, ó, Aurélio, o que é que você assume como o que como é que para você como é que você faz um

**Aurelio Saraiva:** É o quê?

**Manoel Jose De Freitas Neto:** review?

**Aurelio Saraiva:** Rev, cara,

  
  

### **00:43:34**

  

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** é totalmente é totalmente randômico,

**Manoel Jose De Freitas Neto:** quais áreas você pega e tal.

**Aurelio Saraiva:** tá,

**Manoel Jose De Freitas Neto:** Fodeu.

**Evandro Chimatti de Camargo:** Ja. dos votes numa garrinha. Quem sai vivo.

**Aurelio Saraiva:** cara? Cara, eu eu olho eh cara de um PR pro outro na mesma aplicação com coisa diferente. Eu verifico muito mais consistência e funcionalidade, eu não fico buscando, por exemplo, falha de segurança no no código, né?

**Manoel Jose De Freitas Neto:** Mas isso daí tu já pegou um padrão, tu verifica a consistência da funcionalidade. Isso já é uma questão de

**Aurelio Saraiva:** Deixa eu ver isso. Consciência da funcionalidade.

**Manoel Jose De Freitas Neto:** vida.

**Aurelio Saraiva:** Só que a a Só que isso eh eh acaba sendo um pouco mais difícil da gente pegar de via automatizado. E na minha opinião, né? Por exemplo, vou pegar uma uma feature que eu preciso criar uma um recurso ali, só que essa feature tá dividida em cinco PR diferente, cara. Eu tenho fragmento dela ali.

  
  

### **00:44:32**

  

**Aurelio Saraiva:** Então, para você conseguir fazer o code review daquele PR, você precisa do contexto de de 10 PR diferente e repositório diferente às vezes, tá? Então, assim, isso isso é o code review que eu faço, tá? Eh, claro, no final ali eu vou analisando, por exemplo, se tem coisas muito gritantes, né? eh, de coisas fora do padrão de código ou segurança. Mas é claro, no final do dia eu vou analisar, mas não é a minha prioridade, né? Por isso que assim, eu queria que a a IA fizesse esse code de review para mim,

**Daniel Gonçalves:** Amen.

**Aurelio Saraiva:** né? Eh, review de estilo, review de nomenclatura, review de segurança, né? Eh, e outras coisas do gênero. Para quê? Porque se ela aprovou aquele PR com relação a isso, cara, eu só vou verificar se o a consistência do PR tá tá OK, né? Eh, em termos de funcionalidade. Aí eu somente só mergeio. Isso me reduz o tempo que eu vou fazer para revisar.

**Manoel Jose De Freitas Neto:** Pera aí, mas tu mesmo já falou também aí outras coisas de padrão, pô.

  
  

### **00:45:40**

  

**Manoel Jose De Freitas Neto:** Porque todo mundo já falou, tipo, por ex, a gente já falou aqui algumas coisas disso.

**Aurelio Saraiva:** Hã.

**Manoel Jose De Freitas Neto:** Eh, por exemplo, a gente tem as adrs. Se um se um PR não tá seguindo a DR ou style guide, significa que eu que ele tá errado.

**Aurelio Saraiva:** Aí que tá. Não, não significa que não tá errado. Por quê? Porque talvez aquele projeto não está 100% aderindo a a Star Guide.

**Manoel Jose De Freitas Neto:** No.

**Aurelio Saraiva:** E eu dizer que eu sou obrigado a adotar o Star Guide ali naquele ponto do código, significa que eu às vezes eu ter que fazer o refector e e tô extrapolando o contexto de aplicação. Só que a IA não vai saber isso. Seria o contexto que a gente não quer mexer no Starg naquela aplicação naquele momento, né? Ou, por exemplo, a gente tem a DR de padronização de eh de arquitetura interna da aplicação, né, nomenclaturas, outras coisas. Só que aquela aplicação ela tá muito fora, ela não foi refatorada, não foi nada. Dizer que ela precisa alterar a o padrão dela para para aderir a DR, eh, eu aumento muito escopo daquele daquele pers, né?

  
  

### **00:46:50**

  

**Aurelio Saraiva:** Talvez não faz não faz sentido eu ir por esse caminho. Então, nem sempre a ADR é uma uma verdade para todos os projetos.

**Daniel Gonçalves:** Mas valeria o reviewer apontar isso?

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** Tipo, essa aplicação não tá, sugiro abrir algum épico spike para eventualmente melhorar ou tipo ele ignoraria totalmente.

**Aurelio Saraiva:** Ele poderia, ele poderia ignorar totalmente, sabe por quê?

**Daniel Gonçalves:** Ah.

**Aurelio Saraiva:** Porque senão a todo PR ele vai, ele vai apontar isso. Todo PR ele vai apontar isso no final do dia. Aí e chega um ponto que todo mundo ignora também. ou acaba tendo dado um trabalho muito grande de pro dev sempre ir lá marcar naquela naquele comentário, ó, isso é irrelevante nesse momento. Ou seja, eu trouxe um trabalho adicional aí assim,

**Daniel Gonçalves:** Ка.

**Aurelio Saraiva:** as EDRs elas têm que ser usadas no harness, sabe? Yeah. momento do desenvolvimento, momento que eu tô trabalhando ali para eh tentar usar ela o máximo possível, mas se eu trouxer ela pro code review, talvez é eh a gente pode entrar no loop, minha minha minha visão, tá? E tem várias coisas de EDR que talvez não faça sentido, tá no no code review, tá?

  
  

### **00:48:23**

  

**Evandro Chimatti de Camargo:** Tipo qu por ter uma ideia

**Aurelio Saraiva:** Cara, st guide talvez não precise. Eh, arquitetura também não, né? Eh,

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** eu esperaria que o Harl fizesse isso já.

**Evandro Chimatti de Camargo:** Tá,

**Aurelio Saraiva:** E assim, a gente tem só esses dois casos, tá?

**Evandro Chimatti de Camargo:** entendi.

**Aurelio Saraiva:** os as outras ADR que eu tenho lá, eu tenho padronização de stack,

**Daniel Gonçalves:** Ч.

**Aurelio Saraiva:** eh padronização de gitub, padronalização de de algumas outras coisas de decisões, sabe? Que nem todas as ADR são relevantes para um contexto de uma aplicação.

**Evandro Chimatti de Camargo:** Mhm.

**Aurelio Saraiva:** Eu diria, eu diria que 99% das ADR lá não são, não são relevantes para uma aplicação interna. Chutaria sim.

**Daniel Gonçalves:** Так.

**Evandro Chimatti de Camargo:** Ah. Forte.

**Daniel Gonçalves:** É, tô pensando aqui como que a gente pode seguir

**Aurelio Saraiva:** Ah.

**Manoel Jose De Freitas Neto:** É, eu acho que a gente tem que montar uma determinada matriz dela,

**Daniel Gonçalves:** Eh

**Manoel Jose De Freitas Neto:** mas aí é assim, como a gente monta isso, eu sei que é bem difícil.

  
  

### **00:49:47**

  

**Aurelio Saraiva:** Se a gente fizer uma pesquisinha novamente aí, que que você valoriza no code review?

**Daniel Gonçalves:** dá para sair também. Eh,

**Aurelio Saraiva:** Olha,

**Daniel Gonçalves:** não sei a adesão, né, da

**Aurelio Saraiva:** eu sou a favor de,

**Daniel Gonçalves:** galera.

**Aurelio Saraiva:** tipo, aí dá dá um pouquinho mais de trabalho, tá? Mas assim, sempre que eu quero pegar a opinião de várias pessoas, cara, eu mando uma mensagem no privado, eu falo: "Ô,

**Manoel Jose De Freitas Neto:** Alex

**Aurelio Saraiva:** Edu, Edô, cara, o que que você valoriza no Code Review?" Aí eu mando outra mensagem pro Manu ali, "Manou, o que que você tá valorizando no Code review ali?" Assim, eu pego comentário todo mundo junto do que mandar uma pesquisa, porque eh às vezes é mais rico,

**Daniel Gonçalves:** É porque a gente vai querer algo qualitativo mesmo, né? Não vai ser

**Aurelio Saraiva:** porque você só precisa de algumas pessoas,

**Daniel Gonçalves:** tão

**Aurelio Saraiva:** sabe? Se você pegar umas 10 pessoas chaves dentro da empresa, né, que em si, cara, elas que você vai tomar como referência e mandar 10

**Manoel Jose De Freitas Neto:** Eu conto.

  
  

### **00:50:45**

  

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** DM,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** mandar 10 DM com uma mensagem paraas pessoas e pergun e pedir para ela responder ali. Cara, o custo disso aí deveria ser baixo.

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** Sim, com algumas perguntas para guiar, né? Tipo coisa.

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** É isso aí dá para fazer. Eu acho que eu posso puxar isso ou você prefere puxar, Evandro, já que você vai puxar, tá puxando essa questão do code review

**Evandro Chimatti de Camargo:** Desculpa, tava respondendo uma mensagem. Que que foi a o ponto que você fez a

**Daniel Gonçalves:** eh sobre essa pesquisa para saber o que que os 10 valorizam num code review pra

**Evandro Chimatti de Camargo:** pergunta?

**Daniel Gonçalves:** gente conseguir instrumentar essa Tipo, a ferramenta corretamente ali, seja qual for.

**Evandro Chimatti de Camargo:** Cara, até posso fazer, mas a minha dúvida vai ser a seguinte. A gente vai trabalhar com que corpo de pessoas? Que que corpo de projeto para fazer isso?

**Daniel Gonçalves:** Ah, eu acho que eh pessoas de projetos distintos seria legal, né? Pá, a gente pega, pede pro Eduardo Costa ali responder.

  
  

### **00:52:01**

  

**Evandro Chimatti de Camargo:** F.

**Daniel Gonçalves:** Eh, a gente pede para algum especialista ali da de communication para responder, alguém de de home para responder, sei lá, eh, para ter pessoas de desculpas diferentes para responderem ali, né, para não ficar envieszado quem porque pessoas de contexto próximo já trabalham de maneira meio que próximas também,

**Evandro Chimatti de Camargo:** Paredo.

**Daniel Gonçalves:** parecidas. Então, seria legal ter exemplos diferentes.

**Aurelio Saraiva:** É,

**Evandro Chimatti de Camargo:** Угу.

**Aurelio Saraiva:** mas eu selecionaria as pessoas que são as mais engajadas no processo, tá? Eh, review, coisas assim, tá? Eh, dá para pegar o América via por Recional L, inclusive, tá? Quem quiser as pessoas que mais revisam aí, né?

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** Amém.

**Daniel Gonçalves:** É, acho que é isso.

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** Então, eh, eu posso apoiar nisso, Evandro? Acho que eu você deve tá agarrado aí, arrumando coisas de agarrado é coisa ocupado em mineiro, galera.

**Evandro Chimatti de Camargo:** Sim.

**Daniel Gonçalves:** Aí, eh, acho que eu posso puxar esses dados aqui e puxar a galera para eu mando lá no canal, tipo, uma sugestão de como que eu vou abordar e vocês falam se tá OK ou não.

  
  

### **00:53:36**

  

**Daniel Gonçalves:** as os presentes de pergunta e

**Evandro Chimatti de Camargo:** Beleza.

**Daniel Gonçalves:** assim.

**Evandro Chimatti de Camargo:** Так.

**Aurelio Saraiva:** Mas gente, o que eu queria dizer que qualquer có de review é subjetivo, tá? Desde o humano até o I. Toda é toda baseada em feeling do momento que eu tô fazendo

**Daniel Gonçalves:** Então, eh,

**Aurelio Saraiva:** review.

**Daniel Gonçalves:** então eu às vezes eu fico nessa dúvida, sabe? Se a gente tá sendo muito conservador, cauteloso aqui para liberar um uma instrumentação de code review, a gente deveria aprender, tá, com code rabbit, com GCA e afins,

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** mas tipo a gente soltar a nossa ferramenta que ali de code review e a gente vai aprendendo conforme a galera vai dando os feedbacks e acho que é só assim que a gente vai de fato aprender. que vai virar um produto aqui da factory, né, essa ferramenta de cod review,

**Manoel Jose De Freitas Neto:** Так.

**Daniel Gonçalves:** então gerar backlogs

**Evandro Chimatti de Camargo:** Sim.

**Aurelio Saraiva:** Ô,

**Daniel Gonçalves:** aí.

**Aurelio Saraiva:** vocês já não pensaram em colocar eh usar o próprio Git Hebbeck para fazer code review, não do dos projetos? A presta é colocar um agente aí de revisão em cada repositório que faz com promps específicos.

  
  

### **00:55:02**

  

**Aurelio Saraiva:** Aí é um próprio workflow,

**Evandro Chimatti de Camargo:** Como assim?

**Aurelio Saraiva:** dá para criar um um workflow padronizado que faz cor de review dos peg automaticamente quando abre, quando faz sincronização,

**Evandro Chimatti de Camargo:** Então, o SH tem isso,

**Aurelio Saraiva:** tudo.

**Evandro Chimatti de Camargo:** né? Você pode tanto usar ele como workflow ou deixar ele habilitado no repositório como um todo.

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** Só que daí como o workflow é optin, eh, por enquanto eu tô habilitando a galera que a gente tá testando lá na app, aí ele pega tudo.

**Aurelio Saraiva:** Mas o o Mas ele faz clone do projeto. Ah,

**Evandro Chimatti de Camargo:** Faz flow.

**Aurelio Saraiva:** ele ele tá fazendo clone do projeto também. Eu achei que ele só tava pegando dif.

**Evandro Chimatti de Camargo:** Sim. Entendeu? Se você for na abordagem do workflow, sim, que daí você pode rodar isso na vai peline do próprio

**Aurelio Saraiva:** Ah, tá, entendi. É, então eu tava pensando do workflow por causa que eu consigo fazer cloud do projeto,

  
  

### **00:55:45**

  

**Evandro Chimatti de Camargo:** projeto.

**Aurelio Saraiva:** né, naquela branch específica, né, e fazer o análise sobre a ótica de do todo,

**Evandro Chimatti de Camargo:** Sim, é,

**Aurelio Saraiva:** né,

**Evandro Chimatti de Camargo:** dá para fazer isso. Por por enquanto, eu tô tô trabalhando mais na outro modo de operação que é o código do Gojet.

**Aurelio Saraiva:** tá?

**Evandro Chimatti de Camargo:** Tadã.

**Aurelio Saraiva:** Так.

**Evandro Chimatti de Camargo:** E o Flamengo?

**Manoel Jose De Freitas Neto:** Cara, eu ainda eu acho que eu também acho que a gente pode, sei lá, vai procurar no mercado, como é que o mercado faz isso, ideias e tudo mais. Eu, eu é muito legal que o Kij já faça o o clone do projeto, porque para mim não faz sentido um review só da só daquele di só do di, sabe? Aí eu acho que já fica bem ruim.

**Evandro Chimatti de Camargo:** Uhum. Tá. Eh, bom, no momento, atualmente, lá no modo ativo pela app, ele tá fazendo só da dos arquivos modificados na PR. M. Aí eu te faço uma pergunta.

  
  

### **00:57:00**

  

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** Hoje a maneira como ele faz é arquivo arquivo. Então ele pega todos os arquivos que tomaram DIF, vai lá, analisa o arquivo, né, consulta memória, se tiver, consulta eh os promptos adicionais que foram injetados no contexto ali pelo pela request do Hul. E aí ele faz a review. Se eu fosse clonar o projeto inteiro para fazer review,

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** eu não vou conseguir passar por todos os arquivos do projeto de uma vez só e a abordagem vai ser diferente. O que que é mais interessante? Em todo caso, eu fazer um clone do projeto, fazer um skip rápido ali do, sei lá, do RIDM, do do Agent MD, olhar a estrutura, passar um code gref, para achar as arestas do código e depois fazer um gif da da brand e fazer a review em cima da da PR ou outra coisa ou o jeito que tá agora ou como que vocês vem

**Daniel Gonçalves:** Ja.

**Evandro Chimatti de Camargo:** isso?

**Manoel Jose De Freitas Neto:** Cara, eu vejo que tem que ser tem que ser clonado e eu acho que tem que ser feito, tem a primeira coisa que tem que ser garantida é que o vertical daquela que aquela que aquele que aquele períel tá funcionando, sabe?

  
  

### **00:58:10**

  

**Manoel Jose De Freitas Neto:** Então,

**Aurelio Saraiva:** О.

**Manoel Jose De Freitas Neto:** por exemplo, eu tenho todo todo toda funcionalidade tem uma tem uma verticalidade ponto de entrada,

**Evandro Chimatti de Camargo:** Ah.

**Manoel Jose De Freitas Neto:** us case e ponto de saída, principalmente, principalmente que a gente trabalha no no com o o porte adapta muito muito muito muito a maioria aqui é isso.

**Aurelio Saraiva:** Оп.

**Manoel Jose De Freitas Neto:** Então, minimamente a verticalidade tem que tem que ser garantida, saca? Daquele PR. aquele pé não pode quebrar por não pode quebrar essa verticalidade. E aí baseado nisso, a gente tem a gente pode entrar no gráfico que você tá falando, porque toda essa verticalidade ela vai ter certas dependências, né? Ela vai de qualquer forma ser acoplada em em algum lugar. Então isso daí pode ser usado também, porque se eu tô criando, se eu criei um controller ou um consumidor casca, por exemplo, ele vai chamar um use case ou de seja de seja da forma como for. E esse case, ele vai ter que ter um output de talvez de provavelmente num banco ou fazer uma chamada chamar chamar fazer uma chamada síncron e ele vai ou e ele vai ter um output de retornar o output dele pro controlador, que seja, né, se for um, se for um controller,

  
  

### **00:59:23**

  

**Daniel Gonçalves:** Eu

**Manoel Jose De Freitas Neto:** ou fazer uma ou emitir um emitir um evento. E isso daí a gente pode colocar como grafo também, além das suas além das dependências claras.

**Evandro Chimatti de Camargo:** Ah.

**Daniel Gonçalves:** não sei se a gente tá passando mais mais e responsabilidade pro code review, assim. Eh, porque, sei lá, a revisão do código, beleza? Eh, mas se a gente vai funcionando no code review que a gente não pensa em verificar se aquela feature tá funcionando, tipo, eu penso que seria um um step depois, né, o num ambiente de stage ou de preview, que aí a gente consegue validar a aplicação se ela tá se ela não quebrou, coisa do tipo, né?

**Manoel Jose De Freitas Neto:** Mas no pé, mas nessa verticalidade que eu tô falando, você não valida se ela tá funcionando, saca? valida se ela quebrou alguma coisa que já tava funcionando. E dá para fazer isso no próprio E dá para fazer isso via com análise estática, diferente, né? Porque também a gente fala.

**Daniel Gonçalves:** Se

**Aleff Alves Porto:** É, eu tenho uns centavos aqui, tipo assim, de quão complexo a gente quer implementar esse review agora, porque assim, pensando no fluxo ali do dev,

**Aurelio Saraiva:** Что?

  
  

### **01:01:01**

  

**Aleff Alves Porto:** eu acho que o que o que poderia fazer bem é ter o autofix e habilitar pro merge. E aí o próprio dev, ele tem que ver ali se foi válido, mas e se o tá conseguindo fazer isso, tipo de 100 PR,

**Daniel Gonçalves:** อ

**Aleff Alves Porto:** quantos que o KI conseguiu resolver? Talvez hoje, talvez nenhum, mas daqui, por exemplo, 10 dias ele conseguiu resolver 50 e dos 50% o dev ele aprovaria. Eu acho que essa essa esteira é válida. E aí, após isso, talvez a gente ter uma mecânica de de inteligência para melhorar esse processo, porque senão a gente vai pensar no produto final e tem pouco poucos case ali pra gente começar a a a pegar o gap ali.

**Aurelio Saraiva:** Então, mas é que para mim é que para mim quanto quanto existe o que resolveu para mim é

**Daniel Gonçalves:** No.

**Aurelio Saraiva:** relevante, sabe? mesma coisa codit e outras ferramentas quanto a gente resolveu para mim relevante. No final do dia eu quero mergar o PR, eu quero saber o quanto eh qual que é o percentual, né, que o revisor agente eh liberou PR para ser para para mergear e não quanto que ele quanto que ele corrigiu de código de autofix e outras e outras coisas, né?

  
  

### **01:02:26**

  

**Aleff Alves Porto:** Não. Então, eh,

**Aurelio Saraiva:** Quão seguro eu tenho para poder liberar o PR,

**Aleff Alves Porto:** no caso seria,

**Aurelio Saraiva:** para reduzir o lead time, né?

**Aleff Alves Porto:** é, no ponto seria isso mesmo, tipo, eu falo isso e era o PR mesmo, tipo, ele passou pelo PR todo,

**Aurelio Saraiva:** Угуm.

**Aleff Alves Porto:** eh, fez os comentários, o Autofix e tá lá habilitado para MERG. Quant quantos pers ele conseguiu fazer isso? E quantos o Dev aprovou sem sem recusá-lo? Porque hoje eu vejo que ele tá ab ele abre muito comentário e sem todos tá Cal também e ele mexe em DIF. a gente resolve até aquele DIF e ele passa de novo e aponta outra coisa. Então eu não vejo ele se resolvendo, sabe?

**Aurelio Saraiva:** Sì.

**Aleff Alves Porto:** Então acho que esse eu acho que esse é o primeiro gap nosso,

**Aurelio Saraiva:** Eh,

**Aleff Alves Porto:** tipo ele ele conseguir se resolver, ele conseguir gerar um PR todo que ele fala: "Tá, tá provado".

**Aurelio Saraiva:** sim. A gente tem os casos de loops aí, né? que é assim, ele vai lá e resolve tudo, aí ele vai lá e acha mais um monte de coisa,

  
  

### **01:03:26**

  

**Aleff Alves Porto:** Eh, não,

**Aurelio Saraiva:** né?

**Aleff Alves Porto:** o copilot também teve uma vez que a gente habilitou o copilot para fazer o próprio review, ele era desse jeito, ficava infinito ali. E a gente tá, tipo, eu acho que a gente tá pensando em fazer uma reunião para entender o como o PR seria legal, só que eu acho que o fluxo ainda não tá legal. Talvez o fluxo ficar bom. Ah, o fluxo tá funcional. Ah, beleza. Agora a gente tem que saber melhorar a qualidade, assim, é o que eu penso.

**Manoel Jose De Freitas Neto:** Mas aí, será que o fluxo não tá legal? Porque a gente tá testando uma porrada de de de revila. Porque velho, tá, a gente tá entrando em loop porque eu já entrei em loop aqui porque um reviewer disse disparou, o outro review disparou e o meu agente aqui disparou comentando não faz sentido. Faz sentido? Não faz sentido.

**Aurelio Saraiva:** É, como eu disse, eu tô eu já tô eu tô num ponto de que eu tô ignorando já, porque é tanto comentário

**Aleff Alves Porto:** Eh É assim, eu penso que eu acho que isso é pra gente calibrar aí já é no ponto de calibrar para falar assim: "Ó, K, você não precisa eh pegar esse padrão de comentário que é irrelevante? Vamos aprovar o PR e o deve fica o deve olhar o PR e falar:

  
  

### **01:04:45**

  

**Aleff Alves Porto:** "Ó, esse aqui ele aprovou, mas ficou ruim, né?"

**Aurelio Saraiva:** É, mas o até esse ponto é importante, tá? Talvez uns testes que a gente for fazer aí para instrumentação, tá? A gente tenha que desligar os COD review de outra de outros agentes, né? Assim, se a gente se a gente tá com com que aí eh habilitado aí em vários com várias outras junto, eh Code Rabit ao mesmo tempo, sei lá, ou no máximo dois, cara, porque senão eu vou vou vou pirar aí,

**Aleff Alves Porto:** É verdade.

**Aurelio Saraiva:** tá? Porque e aí eu e aí entra outros negócios, por exemplo, às vezes eu vejo um comentário do bot, certo? Aí a aquele caso que entrou no loop lá, ô Evandro, foi porque eu falei o seguinte, copality, aplicar esse essa sugestão do do K, sabe? Eu pedi para ele, em vez de pedir pro Autofix lá, né? Eu pedi pro Copal aplicar para mim. Aí nessa aí ele entrou em loop lá e ficou eternamente lá mandando 50 mensagem.

**Evandro Chimatti de Camargo:** Certo?

**Aurelio Saraiva:** Tipo, eu pedi para outra gente resolver, né?

  
  

### **01:05:53**

  

**Evandro Chimatti de Camargo:** Entendi. Daí eles ficaram falam: "Não, isso aqui é meu". Não, isso aqui é meu.

**Aurelio Saraiva:** Porque assim, no final do dia,

**Daniel Gonçalves:** Yeah.

**Aurelio Saraiva:** eh, que assim, o copilot ele acaba sendo bastante útil no dia a dia pra gente, tá? Eh, mesmo que se não seja só no code de review, né?

**Evandro Chimatti de Camargo:** Mhm.

**Aurelio Saraiva:** Mas é do tipo, cara, eu vou ali, pego uma linha, eu comento, cara, eh, copilot, troca o nome disso aqui porque eu não gostei, sabe? Eh, ou eu vou lá e mando pro Cop, resolve o fixo, resolve os conflitos desse PR para mim, né? E eu e eu o competitivo acabou sendo uma ferramenta do dia a dia, né, durante os PRS para resolver as coisas de forma enquanto eu vou lá e faço outras coisas sem eu precisar pegar aquela branch e abrir na minha máquina e pedir pro cloud resolver para mim.

**Evandro Chimatti de Camargo:** Entendi. Угу.

**Daniel Gonçalves:** Pensando nisso, Evandro, isso a gente, tipo, a galera que tem as licenças do GCA, né?

  
  

### **01:07:08**

  

**Daniel Gonçalves:** São 20 pessoas ali, né? Se a gente desativasse essas licenças dessas pessoas e ativasse do Code Rabbit, falasse assim: "Ó, agora aprende o Code Rabbit". Se bem que aí vai ter o atrito ali também, né? Tipo, a pessoa já acostumou com fluxo e automaticamente vai achar o Codraft pior

**Evandro Chimatti de Camargo:** É.

**Daniel Gonçalves:** porque já acostumou com o

**Evandro Chimatti de Camargo:** Ah, eu não sei, viu,

**Daniel Gonçalves:** GCA.

**Evandro Chimatti de Camargo:** cara. Assim, teria que testar para ver o viés, mas assim, acho que não. Acho que não vai ser problema isso de tudo que vai ser problema. Esse aí não vai ser um deles não.

**Aleff Alves Porto:** o

**Daniel Gonçalves:** É porque eu acho que a gente já tá chegando num ponto que não vale a gente ficar testando muita ferramenta, mas não é mais a gente evoluir mesmo, tipo definir, né, qual que é a estratégia, vai ser uma solução própria interna e fazer as evoluções a partir dali, né, com essa decisão de se é uma ferramenta interna. ou não, acho que cabe a gente aqui, sabe? factory propor para as lideranças e afins.

**Evandro Chimatti de Camargo:** Угу.

  
  

### **01:08:27**

  

**Aurelio Saraiva:** É, entre as melhores integrações que eu tenho até agora aqui é para mim é

**Evandro Chimatti de Camargo:** Olha,

**Aurelio Saraiva:** GitHub Copilot e e o Code Rapt

**Daniel Gonçalves:** Ja.

**Aurelio Saraiva:** assim até agora um nível de e em experiência com eles é fantástica.

**Evandro Chimatti de Camargo:** rapaz, achei alguém que gosta de CO Raptor normalmente. O pessoal, teve uns hater aí que falavam: "Ah, mais atrapalhou que ajudou". Eu falei: "Cara,

**Aurelio Saraiva:** Não, eu gosto dele assim. O quem me atrapalha aqui é aquele o Gemini lá do Google.

**Evandro Chimatti de Camargo:** Ponto.

**Aurelio Saraiva:** Esse sim, esse sim.

**Manoel Jose De Freitas Neto:** Да.

**Aurelio Saraiva:** Esse aí inventa os negócios, cara, que assim que eu caramba, cara. Ele inventou um modelo na WS que nem existia.

**Evandro Chimatti de Camargo:** I quando ele brigou comigo falando que o o Zi tava errado e que se tinha que ser de putra Cai e porque não sei o que lá porque o porque o GPT 5.6 Seis. Foi um nome inventado. Falei: "Cara, que bosta. Dada de corte que fala,

  
  

### **01:09:38**

  

**Evandro Chimatti de Camargo:** né?

**Manoel Jose De Freitas Neto:** O problema é o é o modo flash. Modo flash é um problema.

**Aleff Alves Porto:** É, agora acho que a ferramenta rabit disparado. Fit.

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** Beleza? Então, pessoal, acho que a gente tem que estruturar essa essa poca aí

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** mesmo.

**Manoel Jose De Freitas Neto:** Mas aqui a gente a a gente decidiu que como é que a gente vai tocar os assuntos

**Aleff Alves Porto:** Ja.

**Manoel Jose De Freitas Neto:** aqui. A gente vai falar com o pessoal.

**Daniel Gonçalves:** Não, eu o a análise qualitativa ela vale de toda forma. Eu também vou fazer um benchmark de mercado ali para entender para que lado que tá indo, mas isso tá muito novo também, acho que muito recente. Aí cada cada empresa faz de um jeito, tá indo para um caminho que não necessariamente é o melhor. Aí a gente tem que entender isso também. Mas eh eu vou rodar essa essa análise aí aí sobre instrumentar com com as pessoas. Acho que a gente tem que ver como é que a gente vai distribuir essas licenças, né, Evandro? Acho que talvez depois

**Evandro Chimatti de Camargo:** A princípio,

  
  

### **01:11:07**

  

**Daniel Gonçalves:** dessa.

**Evandro Chimatti de Camargo:** Eu distribuí para todo mundo que tinha no Google, eh, no GCA, eu coloquei no Code Rabit,

**Daniel Gonçalves:** Ah, tá. São

**Evandro Chimatti de Camargo:** mas é,

**Daniel Gonçalves:** 20

**Evandro Chimatti de Camargo:** mas podemos rever isso aí também.

**Daniel Gonçalves:** aí. Distribuiu aí todo o PR que essas pessoas estão abrindo. Tá rodando tanto DSA quanto Code Rabbit.

**Evandro Chimatti de Camargo:** Isso. Só

**Daniel Gonçalves:** Mas baseado no que a gente conversou aqui, talvez é melhor deixar um ou outro, né? ou vai deixar os dois?

**Evandro Chimatti de Camargo:** eh, a minha ideia era fazer uma salada mista aí,

**Manoel Jose De Freitas Neto:** M.

**Evandro Chimatti de Camargo:** ver o que Okay. na de fruto no final, mas eu estou aberto

**Aurelio Saraiva:** Ah, mas pelo menos pelo menos de liga o a o ali,

**Evandro Chimatti de Camargo:** sugestões.

**Aurelio Saraiva:** né? E a e o Giminai não deixa tudo eh não deixa tudo habilitado no mesmo

**Evandro Chimatti de Camargo:** Tá, então você tá não,

**Aurelio Saraiva:** repositório.

**Evandro Chimatti de Camargo:** então você tá falando para deixar o copilot e o code rapt.

  
  

### **01:12:21**

  

**Evandro Chimatti de Camargo:** É

**Aurelio Saraiva:** Isso não, não é isso que a gente vai fazer, fazer o teste. E aí outro a gente testa a solução interna nossa com mais ocupality,

**Evandro Chimatti de Camargo:** isso.

**Aurelio Saraiva:** outra ferramenta. Acho que a gente tem que separar talvez em repositório, sabe? Esse repositório tá trabalhando com Cabit e esse tá, como é que fala o nome de K?

**Evandro Chimatti de Camargo:** Eh, ou chi? Tanto faz. Chia,

**Aurelio Saraiva:** É o X.

**Evandro Chimatti de Camargo:** é Chia em chinês e que em

**Aurelio Saraiva:** Beleza, vai ser o X, então. Eh,

**Evandro Chimatti de Camargo:** português.

**Aurelio Saraiva:** então, e aí outro repositório usar o X aí para poder para poder separar e analisar métrica. Eu acho que tem os dois juntos para mim, eu acho que é complicado. Aí

**Daniel Gonçalves:** Sim, acho que grupos diferentes,

**Evandro Chimatti de Camargo:** Entendi.

**Daniel Gonçalves:** repositórios diferentes, né? que ve

**Aurelio Saraiva:** sim.

**Evandro Chimatti de Camargo:** Вот.

  
  

### **01:13:11**

  

**Daniel Gonçalves:** beleza. A gente conversa disso assim que então é bom para para definir que eu acho que eh tipo 20 licenças de GitHub, 20 licenças de GCA, acho que se a gente distribuir para 40 pessoas acho que pode ser interessante, independendo.

**Aurelio Saraiva:** Lu, no caso do Code Rabbit, uma dúvida. Eh, e ele é distribuído por pro usuário, por sit.

**Evandro Chimatti de Camargo:** Isso.

**Aurelio Saraiva:** Como é que fica pro usuário do tipo bot?

**Evandro Chimatti de Camargo:** Usuário do Ah, então ele tem ele tem licença para bote também. Ele consome o

**Aurelio Saraiva:** Consegue colocar lá pro então pro bote de ciewente automaticamente

**Evandro Chimatti de Camargo:** sítio.

**Aurelio Saraiva:** os pelo menos os PR só do agente autônomo ali.

**Evandro Chimatti de Camargo:** Deixa eu ver aqui se eu consigo achar isso. Só um minuto. Rabbit. Rabbit. Rabbit. Talvez acabe pegando cinco licenças a mais do que as 20, porque já tá faltando

**Aurelio Saraiva:** Ah,

**Evandro Chimatti de Camargo:** já.

  
  

### **01:14:16**

  

**Aurelio Saraiva:** se quiser pode ignorar minha. Se você me incluiu nela pode mear,

**Evandro Chimatti de Camargo:** Aham. Eh,

**Aurelio Saraiva:** libera a minha pro B. Eu libero a minha aí. Ela acredita.

**Evandro Chimatti de Camargo:** o nome do bote era qual mesmo?

**Aurelio Saraiva:** E aí,

**Evandro Chimatti de Camargo:** E aí?

**Aurelio Saraiva:** gente,

**Evandro Chimatti de Camargo:** Tá, está licenciada.

**Aurelio Saraiva:** isso aí esse boto tá trabalhando.

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** Ja.

**Evandro Chimatti de Camargo:** Então, só passar para falar, eh, o quanto de review a gente pode ter. São a média de 10 reviews por city por hora. Então, com 20s, a gente tem 200 reviews por hora em média.

**Daniel Gonçalves:** Um número bom.

**Evandro Chimatti de Camargo:** É, aqui no no sítio de entrada são cinco a invés de 10, então é literalmente metade. Meu comand tá no Pro Plus, tem 10 por hora.

**Daniel Gonçalves:** Beleza. a gente distribui melhor essas licenças aí, tipo, entre as pagas, né? Aí é melhor a gente definir também quais repos que na verdade isso

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** aí aí não vai ser por repo, né? Tipo se é a licença do Code Rabbit, não é igual o GCA que vai rodar dentro daquele R, né? Vai ser dentro do PR daquela pessoa, né?

**Evandro Chimatti de Camargo:** Isso é do pé.

**Daniel Gonçalves:** Beleza, a gente eh vamos bolar um material aí,

**Evandro Chimatti de Camargo:** Угу.

**Daniel Gonçalves:** Evandro, pra gente ver como que a gente instrumenta esse poqu aí. Eu acho que o resultado disso talvez a gente vai ter que divulgar internamente e tal. Aí a gente define bem essa metodologia, beleza?

**Manoel Jose De Freitas Neto:** Beleza.

**Evandro Chimatti de Camargo:** Fechou.

**Manoel Jose De Freitas Neto:** Sim,

**Evandro Chimatti de Camargo:** Forte abços.

**Manoel Jose De Freitas Neto:** embora.

**Daniel Gonçalves:** Só

**Evandro Chimatti de Camargo:** Tchau.

**Aurelio Saraiva:** Gente,

**Aleff Alves Porto:** Valeu,

  
  

### **A transcrição foi encerrada após 01:16:44**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
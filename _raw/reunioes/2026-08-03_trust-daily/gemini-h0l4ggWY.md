# **ð Observações**  

 ago. 3, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MDNUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?usp=drive_web&tab=t.r6gkqhcnjaab) 

  
  

### **Resumo**

Reunião abordou volatilidade do mercado, atualizações técnicas de desenvolvimento e estratégias para otimização de infraestrutura.  
  
**Análise de mercado e tecnologia**  
O grupo concluiu que tendências isoladas de mercado não definem cenários sistêmicos. Profissionais debateram sobre requisitos irreais em recrutamento gerados por inteligência artificial.  
  
**Atualizações técnicas e arquitetura**  
A equipe implementou melhorias em análise de dados e travas para condições de corrida. Decidiu-se iniciar a paralelização de tarefas para aumentar a eficiência do processo.  
  
**Infraestrutura e design SDK**  
Planejou-se o monitoramento da máquina virtual Java e a padronização das interfaces do kit de desenvolvimento de software do Serasa. O foco permanece na redução de dependências manuais.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Verificar metricas: Conferir se todas as metricas estao presentes no painel. Caso estejam, prosseguir com a validacao.
  - \[Thiago Lobo da Silva\] Enviar dashboard: Compartilhar os links do painel atualizado com a equipe.
  - \[Thiago Lobo da Silva\] Iniciar tarefa: Iniciar a atividade referente ao OCR da Certa.
  - \[Luiz Morais\] Subir PR: Finalizar a analise de impacto das mudancas e subir a requisicao de pull request referente a captura.
  - \[Gustavo Akira Uekita\] Criar funis: Configurar funis de analise no Data Dog.
  - \[Gustavo Akira Uekita\] Ajustar CPU: Redimensionar a CPU do servico de documento conforme monitoramento atual.
  - \[Gustavo Akira Uekita\] Iniciar spike: Dar inicio ao estudo sobre a Unicep.
  - \[Gustavo Akira Uekita\] Compartilhar telas: Enviar para Erika as informacoes sobre as telas atuais do SDK da Serasa.

  
  

### **Detalhes**

  - **Análise de Volatilidade de Mercado**: Os participantes discutem a volatilidade do mercado, mencionando a perda de 18 bilhões por Zenberg como um exemplo de cenário especulativo. O grupo concorda que quedas e subidas isoladas não refletem necessariamente problemas sistêmicos, a menos que se tornem tendências prolongadas ([00:01:57](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.e42e064wdmr7)).
  - **Tendências no Mercado de Tecnologia da Informação**: Luiz Morais comenta sobre uma reportagem na Record que aborda a existência de vagas não preenchidas em Tecnologia da Informação, apesar da ocorrência de demissões em massa. O grupo debate a validade dessas informações, concluindo que relatórios isolados são insuficientes para determinar o estado real do mercado de trabalho ([00:03:05](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.qcjw2h9akq8w)).
  - **Desafios no Recrutamento de Profissionais de Tecnologia**: Gustavo Akira Uekita destaca a dificuldade em preencher vagas específicas de Tecnologia da Informação, citando exemplos de descrições de cargos que exigem 10 anos de experiência com tecnologias recentes, como "Cloud Code", que possuem menos tempo de existência. O grupo observa que descrições de vagas criadas por Inteligência Artificial frequentemente geram requisitos irreais, embora percebam uma possível diminuição na pressão do mercado ([00:04:10](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.2k33mrqvkhrs)).
  - **Status das Tarefas de Thiago Lobo da Silva**: Thiago Lobo da Silva informa que a tarefa atual foi concluída. O plano consiste em verificar os requisitos e métricas definidos por Luiz Morais no painel e, em seguida, prosseguir para a próxima atividade relacionada ao Reconhecimento Óptico de Caracteres (OCR), sem impedimentos ([00:05:14](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.lwkimiffoukj)).
  - **Atualizações de Projeto e Mudanças Técnicas de Luiz Morais**: Luiz Morais relata que houve um atraso na revisão de um pedido de alteração devido a uma mudança crítica na versão, que passou de seis para sete. Entre as alterações destacadas estão a mudança na distribuição do ambiente "self-hosted", a implementação de um "JSON Web Token" (JWT) assinado no retorno da captura e a transformação da tela de captura em um modal. Luiz Morais está verificando se essas mudanças são obrigatórias e espera finalizar essa revisão nas próximas horas ([00:06:14](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.ciqadv272i9h)).
  - **Melhorias em Analytics e Resolução de Concorrência por Gustavo Akira Uekita**: Gustavo Akira Uekita implementou uma padronização para a parte de análise de dados para garantir a integração com o "Segment" e está criando funis no "DataDog". Em relação à experiência do desenvolvedor, estão avaliando um novo revisor de Inteligência Artificial chamado "Kai". Além disso, Gustavo Akira Uekita adicionou uma trava otimista para resolver condições de corrida ("race conditions") na criação de capturas e nos trabalhadores de análise, modificação esta que já foi testada em ambiente de homologação ([00:08:02](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.qf28k6wap4u5)).
  - **Planejamento de Fluxo de Trabalho e Paralelização**: Luiz Morais sugere a execução de tarefas em paralelo para aumentar a fluidez do processo, observando que atividades de front-end podem gerar múltiplos pedidos de alteração sequenciais. Gustavo Akira Uekita concorda com a necessidade de paralelismo e planeja iniciar um estudo técnico ("spike") sobre a "Unicep", seguindo a ordem de prioridades estabelecida ([00:09:26](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.uv7ok0hcyuqz)).
  - **Estratégias de Prevenção a Fraudes e Biometria**: O time discute um estudo técnico para utilizar o provedor "Serasa" na biometria um para um, visando reduzir custos e melhorar as taxas de aprovação. Henrique Luiz Sousa ressalta o valor da atualização da "Unicep" para a conversão de biometria em fluxos de aplicativo e sugere um estudo técnico futuro para atualizar o "Software Development Kit" (SDK) no aplicativo ([00:10:58](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.e1f25v6hqr42)).
  - **Dependências de Arquitetura e Políticas de Domínio**: Guilherme Malinski esclarece que a separação das políticas foi adiada, mas a previsão é que essa tarefa entre na fila de desenvolvimento nesta semana ([00:12:11](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.r61mrp9r4pmi)). Essa atualização é fundamental para a equipe de nova arquitetura, pois permitirá a realização de fluxos automáticos baseados em resultados de documentoscopia e biometria, reduzindo a dependência de analistas de formalização ([00:13:13](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.aoq8nhhz3rwu)).
  - **Monitoramento de Infraestrutura e Java Virtual Machine (JVM)**: Gustavo Akira Uekita propõe instrumentalizar a "Java Virtual Machine" (JVM) para coletar métricas no "DataDog" e monitorar o desempenho e a taxa de transferência ([00:14:15](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.qv827dh6zcb3)). Luiz Morais alerta para a necessidade de cautela ao aumentar a instrumentação interna, para evitar pressão excessiva na infraestrutura e consumo de memória. Gustavo Akira Uekita planeja reduzir a alocação de CPU para os serviços de documento, observando que o uso atual está abaixo de 80% da capacidade ([00:15:19](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.keh2n3wnv64v)).
  - **Consistência de Interface no SDK do Serasa**: Erika Miwa Takahama expressa preocupação com telas do "Software Development Kit" (SDK) de documentoscopia do Serasa que não estão mapeadas no Figma e apresentam inconsistências. Gustavo Akira Uekita se compromete a ajudar a reproduzir esses erros para que Erika Miwa Takahama possa atualizar o design. A equipe discute a importância de revisar as personalizações padrão do SDK para garantir que a interface esteja alinhada aos padrões de design da Credita ([00:16:36](https://docs.google.com/document/d/1B7zJwLcGTDSWsHhvwv5OgiACtQP8im0Y67Ch0l4ggWY/edit?ouid=108913238464406425154#heading=h.fe7swadvhm29)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=g5OuCFRfx_kJ-PqczxmADxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:57**

  

**Gustavo Akira Uekita:** Pá, fala. Tiago. Bom

**Luiz Morais:** Opa, bom dia, pessoal.

**Gustavo Akira Uekita:** dia.

**Thiago Lobo da Silva:** Bom dia, pessoal.

**Luiz Morais:** Bom dia. Desiro lá. O Zenberg ficou mais pobre. Coitado, perdeu 18 bilhões. Demora.

**Gustavo Akira Uekita:** Eh, bem, vocês sabem diferente. Eh, porque, tipo, quando você vai analisar quedas e subidas de mercado puramente especulativas desse dessa maneira,

**Luiz Morais:** especulativo, né?

**Gustavo Akira Uekita:** né, que é bem é bem especulativo, vamos ser sinceros.

**Luiz Morais:** Isolado não significa muita coisa. Agora, se se for muito acompanhado aí sim, né?

**Gustavo Akira Uekita:** Se continuar por um período prolongado, mais prolongado, né? Faz aí sim, aí sim é um problemaço. Mas quedas de mercado é quarta-feira, gente, vamos ser sinceros.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** da Bolsa Brasil. Pelo amor de Deus, a gente já desceu, subiu tantas vezes que

**Luiz Morais:** É, eu comecei a ver,

**Gustavo Akira Uekita:** possui

  
  

### **00:03:05**

  

**Luiz Morais:** ouvir reportagem na Record sobre, voltando a falar que as vagas de TI não estão sendo preenchidas. da tá mudando de novo,

**Gustavo Akira Uekita:** falta de profissional.

**Luiz Morais:** tá passando a

**Henrique Luiz Sousa:** Eita\!

**Gustavo Akira Uekita:** M.

**Luiz Morais:** febre

**Henrique Luiz Sousa:** Tem. Bom dia, Érica.

**Luiz Morais:** aqui.

**Henrique Luiz Sousa:** De vez em quando a gente ouve v notícias de layoff, né? E mesmo assim as vagas não estão sendo

**Luiz Morais:** É,

**Henrique Luiz Sousa:** preenchidas.

**Luiz Morais:** é,

**Gustavo Akira Uekita:** É

**Luiz Morais:** foi uma reportagem na Record. Agora, a reportagem, como a gente tava falando aqui, não é o jeito da questão da bolsa. essa essas reportagens aí isoladas,

**Gustavo Akira Uekita:** Yes.

**Luiz Morais:** não dá pra gente medir, né, a efetividade disso.

**Henrique Luiz Sousa:** Não,

**Luiz Morais:** Acho que é bom a gente acompanhar se continuar eh tanto uma onda de layoff ou essa questão da vaga não preenchida aí vai confirmar essa uma tendência,

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Ja.

**Gustavo Akira Uekita:** mas insolatamente não significa muita coisa. Eh, na verdade era sempre foi uma verdade, né?

  
  

### **00:04:10**

  

**Gustavo Akira Uekita:** Tipo, vagastei aqui no Brasil é bem difícil de você preencher de forma mais qualitativa, né? Você tem um, você tem um pessoal se formando, etc. já tem os layoffs de tem os layoffs, mas tem muita gente que não consegue se colocar no mercado de novo. E também tem muita tem muita vaga que é muito específica às vezes. Eu tava vendo uma vaga, por exemplo, esses dias que pedia 10 anos de experiência com cloud code. Eu vou dizer assim: "Ué, ué, daí nasceu ontem

**Henrique Luiz Sousa:** Essa é boa, hein?

**Gustavo Akira Uekita:** praticamente.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** feito por uma I alucinada

**Henrique Luiz Sousa:** nem o nem os debs do cloud tem essa experiência ainda.

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** Nem nem os caras que criou tem essa experiência. Não, pior que é é a mesma coisa. Tinha umas vagas de go que eu olhava assim, gente, estão perdendo mais anos de experiência do que que a linguagem tem de vida, mas tudo bem.

**Luiz Morais:** E e e eu já vi vaga para vibe code, cara. Aí disse, não tem mais, acabou, porque as pessoas ainda estão meio indecisas, mas eu já sinto a poeira baixando.

  
  

### **00:05:14**

  

**Luiz Morais:** Acredito que nos próximos meses vai dar uma clareada legal para onde vai esse

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** mercado.

**Gustavo Akira Uekita:** vai dar uma respirada. Beleza,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** pessoal. Bora para da bora lá.

**Luiz Morais:** tava

**Henrique Luiz Sousa:** meu

**Gustavo Akira Uekita:** Eu começar pelo Thaago.

**Henrique Luiz Sousa:** Deus,

**Luiz Morais:** tentando

**Henrique Luiz Sousa:** tudo isso,

**Thiago Lobo da Silva:** Esse aí eu acredito que eu terminei.

**Henrique Luiz Sousa:** né?

**Thiago Lobo da Silva:** Eu vou só verificar os esquisitos ali que o Luiz colocou lá na tarefa. Eh, verificar se todas as métricas estão lá no dash. Aí se tiver eu já passo para poder viw, mando para vocês os link do dash atualizado e pego a próxima ali que é da da certa. Sem impedimentos. Yeah.

**Gustavo Akira Uekita:** Boa, eh Luiz

**Luiz Morais:** Pronto.

**Henrique Luiz Sousa:** Oi,

**Luiz Morais:** Eu só não coloquei essa daí para review assim, como eu falei em sexta, porque na última review eu achei uma mudança break change. Olha as notas de release lá mudou de seis para sete,

  
  

### **00:06:14**

  

**Henrique Luiz Sousa:** Tipo,

**Luiz Morais:** além de uma um bump e outro pet também.

**Henrique Luiz Sousa:** Isso.

**Luiz Morais:** Eh, entre os principais impactos dessa daí, teve que a distribuição agora do do band e self host do direitinho. Eh, também teve um break de eu ainda tô constatando isso, que a captura agora retorna um JWT assinado. Eh, e também a tela da captura roda como modal. checando se isso aqui é obrigatório ou se a gente pode seguir como a gente tinha previsto no spy anterior e tinha baseado esse PR. Eh, que não deve demorar esse último refile aí dessas mudanças, desse impacto. as próximas horas eu já subo uma tradí a fora isso, eu fiquei de olho lá de alguns apoios, algumas análises do da nova esteira exevós deles nem impedimentos. Isso.

**Gustavo Akira Uekita:** Boa. Da minha parte eu tenho, eu coloquei para produção uma modificação que a gente teve que fazer de padronização, né? Como eu falei, a gente tinha colocado em outro padrão a parte de analytics, mas aí não foi pro mixpel, infelizmente. Aparentemente tem um ã meio que um filtro lá perto do segment para consumir eventos em uma em formatos específicos.

  
  

### **00:08:02**

  

**Gustavo Akira Uekita:** Aí eu coloquei no padrão pra gente ter não ter esse impedimento pra gente verificar as métricas, né? Mas no data do Dog Run tá funcionando tudo certinho, já deu para tirar algumas algumas coisas e eu vou montar uns funis lá também no Data Dog. Eh, seguindo o Deb Experience, eu tô verificando com o pessoal lá de I Factory, eu acho que é isso, que tá tendo um novo revisor lá, eles estão testando um novo revisor de A lá no repositório de Dev Experience chamado Kai. E ele meio que tá sismando com algumas coisas que eu já falei que não é para que não ia fazer e não fazer sentido pro projeto. E também eu coloquei em code review adicionar uma version em biometric análisis pra gente ter parar de ter o race condition que antes a a gente tinha uma race condition em relação a criar capturas novas. Aí eu percebi que a gente também tem uma race condition em relação a os workers de análise. São duas race conditions em locais diferentes, mas só que aí produziam resultados parecidos, que é o cliente ficava em pending, etc. Aí eu já adicionei uma version para a gente resolver isso a partir de um optimistic look, né, lock.

  
  

### **00:09:26**

  

**Gustavo Akira Uekita:** E isso já resolve. Eu já coloquei em stage, já testei. Eu só tô esperando o pessoal dar uma analisada no code de review. Aí eu já ia perguntar qual ou qual a próxima atividade que eu poderia puxar. É o se vai ser o spike da já da unicep ou se tem algo antes, já que o Luiz já tá com a parte da certa da certa e o Thiago tá já vendo vai já vai ver a parte do

**Luiz Morais:** Ó,

**Gustavo Akira Uekita:** CR.

**Luiz Morais:** um um um comentário já para eu dar eh essas telas de front eh se ficar muita gente vai ter muito bloqueio, principalmente que front é bem rápido de da IA ficar fazendo uma após a outra e mandando PR.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** E aí se pudesse rodar mais coisas em paralelo, mais de uma coisa em paralelo, fica mais fluido.

**Gustavo Akira Uekita:** Ah, não. Justamente por isso que eu tô esperando o é é ver outra outra frente pra gente já fazer o spike também, senão eu já vou fazer o spike de algumas coisas que eu tenho anotado aqui. Por exemplo, eu conversando com o time de fraude, uma das conversas que a gente teve, eu, Henrique, com o time de fraude, eles falaram sobre criar questão de saber por onde o lead passou, por exemplo, se ele já tem uma biometria no Sera, por exemplo, a gente coloca o provider Serasa para ele ir para docum eh pra biometria um para um.

  
  

### **00:10:58**

  

**Gustavo Akira Uekita:** Então a gente economizaria dinheiro nesse sentido,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** deixando o sistema mais inteligente,

**Luiz Morais:** legal.

**Gustavo Akira Uekita:** em vez de ser só por questões de ah, lead,

**Luiz Morais:** Aprovação deve melhorar também, né?

**Gustavo Akira Uekita:** sim,

**Luiz Morais:** É

**Gustavo Akira Uekita:** por causa que o para um para um é bem mais fácil de aprovar também. Essa questão aqui. Eu já adicionei esse spike aqui.

**Luiz Morais:** melhor.

**Henrique Luiz Sousa:** Eu acho que esse esse esse spike também pode entregar valor, mas ã acredito que a Único no app vai ajudar a gente também bastante ali com relação à conversão de biometria no fluxo, tanto no fluxo de top quanto em recuperação de conta. E aí até nesse spike eu ia, talvez a gente crie um, crie um spike separado depois para pensar em atualizar esse DK também no aplicativo que a gente

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** tá na tem a Laum e a Serasa já fez o release da unificada. Yeah. É, já fez não, né? Já tem, né, pro aplicativo. Mas a gente, é, mas vamos seguir a dar o único primeiro e a essa atualização de STK a gente olha mais paraa

  
  

### **00:12:11**

  

**Gustavo Akira Uekita:** assim, então já pega da unicep,

**Henrique Luiz Sousa:** frente.

**Gustavo Akira Uekita:** então e prosseguind tinha mais alguma que tá certo, né? Era essa ordem, né? que teria OCR da certa,

**Henrique Luiz Sousa:** Да.

**Gustavo Akira Uekita:** a parte do que o Thiago vai pegar aí Luiz vai pegar a parte das telas e eu vou pegar a parte da Unicep.

**Guilherme Malinski:** Boa. É isso mesmo. Eh, era até a separação das políticas ali primeiro, mas como o pessoal não priorizou, eu tive que passar lá pra frente, tá? Porque ainda não ficou pronto lá. Acho que vai entrar essa semana para começar a puxar e aí quando eles terminarem aí a gente puxa aqui do nosso lado.

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** É isso

**Luiz Morais:** E a política tá funcionando agora mais para manutenibilidade, o app vai entregar mais valor.

**Guilherme Malinski:** mesmo.

**Henrique Luiz Sousa:** É, a política entrega valor para pra biometria e documentoscopia também, que a gente passa a ter o resultado da da política na no

**Gustavo Akira Uekita:** da política.

**Henrique Luiz Sousa:** nosso nosso domínio, né?

**Gustavo Akira Uekita:** Você é fonte da verdade.

**Henrique Luiz Sousa:** Então a gente consegue eh exatamente

  
  

### **00:13:13**

  

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Agora a gente vira o centro Único de verdade.

**Henrique Luiz Sousa:** Mente.

**Gustavo Akira Uekita:** Graças a

**Luiz Morais:** desbloqueia

**Gustavo Akira Uekita:** Deus.

**Guilherme Malinski:** Além de que é além de que é uma baita dependência lá pro time de nova arquitetura para fazer refluxo

**Luiz Morais:** também.

**Guilherme Malinski:** automático, né? Então a partir de um zone lá que tá dando de documentoscopia e biometria,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** a gente já pode pedir pro cliente fazer uma nova sem esperar um analista lá de formalização tomar essa decisão, né? Porque isso acontece lá em alto hoje e já daria para fazer também alguns cenários lá, né? E os que não dá, aí cairia pro analista, ele tomaria uma decisão e aí viraria uma tarefa lá. Mas eh é mais para isso também que o pessoal tem cobrado a gente, tá? Mas eu já pedi lá pro time de risco tentar encaixar as duas lá essa semana para pra gente conseguir seguir aqui, senão vai dar um bloqueio lá pro time de nova arquitetura. Belê?

**Gustavo Akira Uekita:** Per da minha parte. É isso, pessoal. Mais algum ponto boa?

  
  

### **00:14:15**

  

**Gustavo Akira Uekita:** Eu tô eu tô pensando em adicionar mais algumas métricas também lá na parte de trust pra gente ter métricas da JVM, tá pessoal? Que a gente tá sem métricas no datadog da JVM. Então a gente tem isso em document, isso já ajuda, né? a gente consegue fazer um dashboard e monitores de truput,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** mas de trust em si eu teria que ver como instrumentalizar isso. Mas é

**Erika Miwa Takahama:** o meu outro ponto, tá?

**Gustavo Akira Uekita:** isso.

**Erika Miwa Takahama:** Não sei se vocês querem comentar sobre o ponto da Kira,

**Gustavo Akira Uekita:** Meor mais

**Luiz Morais:** Não,

**Erika Miwa Takahama:** tá?

**Gustavo Akira Uekita:** aviso.

**Luiz Morais:** não tem o Eh, depois a gente vai escolher um papo mais Yeah. sobre isso daí pra gente ver como a questão de performance.

**Gustavo Akira Uekita:** Ah, não. Sim,

**Luiz Morais:** Já tem um dashboard de performance,

**Gustavo Akira Uekita:** sim. Já tem o dashboard performance.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eu tô criando dashboard performance do Aí já fica aí já a gente já tem uma visão mais geral do como de como tá o que a gente para gente monitorar toda a questão do JVM garage collector que é uma parte que a gente deixa um pouco de lado por questões

  
  

### **00:15:19**

  

**Luiz Morais:** É,

**Gustavo Akira Uekita:** de melhor ter as feature funcionando primeiro e depois a gente verifica performance no geral.

**Luiz Morais:** tem que ter um cuidado quando vai falar mexer com essas coisas de profile aí mais mais da interno

**Erika Miwa Takahama:** Угу.

**Luiz Morais:** instrumentalizar JVM porque pode aumentar a pressão na pode aumentar O pressão na infra mesmo,

**Gustavo Akira Uekita:** assim,

**Luiz Morais:** processamento, subir memória, memória menos esse processamento.

**Gustavo Akira Uekita:** eh, processamento provavelmente vai aumentar um pouco. Eh, mas, por exemplo, eu deu para verificar que a CPU de document tá muito saudável, na verdade até tá pouquinho demais. Eu acho que eu vou diminuir um pouquinho a parte CPU, porque a gente deixou uma CPU muito grande, imaginando um volume e não necessariamente a gente chega perto de usar pelo menos 80%. Então, eh, já vou verificar aí já dá pra gente conversar, conversar sobre escalonamento, etc., com mais números.

**Erika Miwa Takahama:** Boa. Só um ponto que eu lembrei agora,

**Gustavo Akira Uekita:** Вот.

**Erika Miwa Takahama:** o Você mandou um Akira, você mandou uma mensagem lá no canal sobre as telas da SDK da Serasa de Documentoscopia com algumas mensagens de erros, né? Eu tava dando uma olhada isso na sexta, eu esqueci de comentar lá.

  
  

### **00:16:36**

  

**Erika Miwa Takahama:** Eh, eu tava dando uma olhada naquele documento e tem algumas telas ali que eu nem sabia que existia, não tava sendo mapeadas no Figma. Eh, você conseguiria me ajudar me mandando como que tá hoje elas? Porque tipo, tem um negócio de sair da tela, nem sei como que tá

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** assim.

**Gustavo Akira Uekita:** depende muito de se eu vou conseguir realmente reproduzir todos erros.

**Erika Miwa Takahama:** Ah,

**Gustavo Akira Uekita:** Mas assim,

**Erika Miwa Takahama:** tem isso.

**Gustavo Akira Uekita:** mas assim, o que eu conseguir eu te ajudo,

**Erika Miwa Takahama:** Boa. Obrigada.

**Gustavo Akira Uekita:** sem problema.

**Erika Miwa Takahama:** Porque aí eu atualizo no Figma também para deixar tudo certinho de como tá em produção e aí a gente consegue decidir se eh faz sentido adaptar algumas coisas assim do tokens,

**Gustavo Akira Uekita:** Assim,

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** eu só falei em questão porque a gente tem muitas muitas configurações que a gente deixa como padrão.

**Erika Miwa Takahama:** Угуm.

**Gustavo Akira Uekita:** No será a gente tem a gente tem detalhamento de tela, a gente tem a gente pode mudar título, botão, alguns alguns botões, etc, que eles deixam pra gente fazer as customizações.

  
  

### **00:17:31**

  

**Gustavo Akira Uekita:** Normalmente a gente tá deixando tudo no nu. E é isso. Mas era só para verificar se valeria a pena ou não, porque se não valer aí a gente deixa assim e tá ótimo, vai

**Erika Miwa Takahama:** Eh, eh, eu acho que vendo como que tá hoje,

**Gustavo Akira Uekita:** funcionar.

**Erika Miwa Takahama:** eu vou ter uma noção para tomar essa decisão, porque eu não sei o o nu é tipo, tá tudo esse azul, porque aí sim eu acho preocupante, porque tá tudo fora do padrão da Credita, né? Mas eh vendo realmente as telas, a gente consegue vai decidir.

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Mais algum ponto, pessoal? Só tudo isso, né, pessoal?

**Luiz Morais:** não.

**Gustavo Akira Uekita:** Aquela. Então, bom dia, bom trabalho para vocês, pessoal, e um bom começo de semana.

**Thiago Lobo da Silva:** Bom dia,

**Luiz Morais:** Valeu,

**Thiago Lobo da Silva:** pessoal.

**Luiz Morais:** pessoal.

**Erika Miwa Takahama:** pessoal. M.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** gente. Boa semana.

**Guilherme Malinski:** Semana.

  
  

### **A transcrição foi encerrada após 00:18:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
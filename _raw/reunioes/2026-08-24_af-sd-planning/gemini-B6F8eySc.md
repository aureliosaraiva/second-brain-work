# **ð Observações**  

 ago. 24, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA4MjRUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?usp=drive_web&tab=t.neyyx825yjd0) 

  
  

### **Resumo**

A reunião avaliou fluxos autônomos, alinhou métricas entre ferramentas e oficializou a integração do agente Zelador.  
  
**Otimização de fluxos autônomos**  
O objetivo de atingir um fluxo autônomo foi alcançado com redução de Pull Requests. Ajustes na configuração das ferramentas são necessários para melhorar métricas e a validação funcional.  
  
**Padronização de ferramentas internas**  
A estratégia envolve exportar aprendizados de soluções externas para aprimorar a inteligência da ferramenta interna. Repositórios de alta criticidade utilizarão soluções especializadas enquanto outros manterão o sistema atual.  
  
**Oficialização do agente Zelador**  
O bot Zelador foi oficialmente incorporado ao roteiro da fábrica para detecção de débitos técnicos. A migração das tarefas do sistema de design aumentou a visibilidade do gerenciamento.

  
  

### **Decisões**

## **Alinhada**

  - **Prioridade em métricas de qualidade** A estratégia de medição do Code Rabbit prioriza métricas de qualidade antes das métricas de velocidade.
  - **Segmentação de ferramentas por tier** A utilização das ferramentas de revisão (Code Rabbit vs. SHI) é segmentada de acordo com o nível de criticidade (Tier) dos repositórios.
  - **Automação da configuração do Code Rabbit** A configuração do Code Rabbit é realizada de forma automatizada nos repositórios, eliminando a dependência de instalação manual pelos desenvolvedores.
  - **Ajuste no fluxo de revisão humana** O processo de revisão humano é ajustado para que ocorra apenas após o aceite ou validação inicial do Code Rabbit.
  - **Exportação de aprendizados para treinamento** Os aprendizados do Code Rabbit são exportados para treinar o modelo do sistema (Zelador/AI).
  - **Integração do Design System à Factory** As iniciativas de Design System são integradas ao board e à estratégia da Factory.
  - **Inclusão do Zelador no roadmap** O roadmap do bot Zelador é incorporado ao planejamento e à estratégia da Factory.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=401DfKqi1_r5SQ1YcYWKDxIPOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=401DfKqi1_r5SQ1YcYWKDxIPOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Analisar métricas: Realizar o levantamento dos dados de aceite e qualidade da ferramenta de revisão para fundamentar a tomada de decisão.
  - \[Aurelio Saraiva\] Configurar repositórios: Implementar as configurações do Code Rabbit e do TI em cada repositório de forma individualizada.
  - \[Aleff Alves Porto\] Implementar comando: Desenvolver o comando de ativação rápida para o fluxo agente para reduzir a carga cognitiva no uso da ferramenta.
  - \[Evandro Chimatti de Camargo\] Exportar aprendizados: Converter os dados de aprendizado acumulados da ferramenta de revisão em arquivo CSV e realizar a ingestão no modelo.
  - \[Evandro Chimatti de Camargo\] Corrigir integração Jira: Finalizar a correção do problema na ferramenta MCP para viabilizar os testes com conteúdo do Jira.
  - \[Aurelio Saraiva\] Apresentar Zelador: Expor funcionalidades do agente durante a reunião da tarde para evitar duplicidade de projetos.
  - \[Karoline Benatti\] Organizar tarefas: Utilizar o quadro da Factory para gerenciar e priorizar as demandas do design system.
  - \[Daniel Gonçalves, Karoline Benatti\] Alinhar estratégias: Discutir como a iniciativa de design system se integra ao fluxo e estratégia da factory.
  - \[Daniel Gonçalves\] Convidar Manoel: Incluir Manoel nas conversas futuras sobre os agentes de triagem.
  - \[Aurelio Saraiva\] Atualizar roadmap: Incorporar o agente Zelador no planejamento da factory.
  - \[Manoel Jose De Freitas Neto\] Criar card: Abrir uma tarefa ou spike referente à instrumentação do Code Rabbit no épico indicado.

  
  

### **Detalhes**

  - **Recapitulação do fluxo autônomo**: Daniel Gonçalves recapitulou que o objetivo de atingir um fluxo autônomo agêntico até o final da semana passada foi alcançado, destacando a redução de Pull Requests (PRs) com o uso do Babyse. O time aguarda notícias da equipe "Alto" sobre a implementação dos conjuntos de funcionalidades acordados na reunião de sexta-feira pela manhã ([00:03:26](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.7ayjlhv8dyld)).
  - **Ajuste no fluxo de revisão e validação funcional**: Daniel Gonçalves propôs refinar o fluxo de revisão e a funcionalidade de correção automática (autofix) para avançar em direção à validação funcional, onde o desenvolvedor revisa a implementação feita pela ferramenta, em vez de revisar apenas o código. Daniel Gonçalves observou que, desde o início da Prova de Conceito (POC) em 10 de agosto, a liberação do Code Rabbit não reduziu significativamente o \*lead time\*, sugerindo que a configuração atual ainda mantém barreiras humanas que precisam ser removidas para focar na validação funcional em ambiente de \*preview\* ([00:04:57](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.cahjkxkbpui3)).
  - **Configuração da POC do Code Rabbit**: Manoel Jose De Freitas Neto argumentou que a POC está sendo prejudicada porque o Code Rabbit está configurado com um arquivo único para toda a organização, sendo necessário ajustar a configuração especificamente para cada repositório utilizado ([00:06:40](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.6mfwnfvqpo1w)). Manoel Jose De Freitas Neto também destacou que a ferramenta de análise interna, o TI, precisa de configurações mais adequadas nos repositórios para obter métricas mais precisas ([00:08:00](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.bo5ec3gydynn)).
  - **Análise de gargalos e métricas de processo**: Aurelio Saraiva levantou que o tempo entre o primeiro \*review\* humano e o \*merge\* é um problema de implantação e disponibilidade do dono do PR, não necessariamente de revisão. Aurelio Saraiva sugeriu que, para projetos menores, o uso do "Merge Killer" pode automatizar o \*merge\* após a aprovação das validações, e Daniel Gonçalves reiterou a importância de observar o \*lead time\* após essas etapas ([00:09:17](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.ury6rof2ms9b)).
  - **Dados quantitativos do Code Rabbit**: Manoel Jose De Freitas Neto apresentou métricas dos últimos 30 dias, indicando que a mediana para o primeiro \*review\* humano é de 2 horas, para o último \*review\* humano é de 4 horas, e o tempo médio para \*merge\* é de 1,30 dias ([00:11:55](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.ajh6by5r0hai)). Manoel Jose De Freitas Neto sugeriu que o foco inicial deve ser entender as métricas de aceite do Code Rabbit para garantir a qualidade antes de focar exclusivamente na velocidade ([00:13:10](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.wotl9mvnzp97)).
  - **Estratégia de instrumentação e qualidade**: Daniel Gonçalves e Aurelio Saraiva concordaram que a presença de múltiplas ferramentas de revisão em paralelo está poluindo o processo e confundindo a equipe, sugerindo a necessidade de isolar o uso do Code Rabbit em repositórios ou pessoas específicas para obter dados de comparação mais claros ([00:14:23](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.1zbsron76084)).
  - **Definição de critérios de teste**: Evandro Chimatti de Camargo sugeriu eleger repositórios ou times específicos para comparar o Code Rabbit com a ferramenta interna (SHI), rodando por um curto período para analisar a qualidade da saída de ambos os agentes ([00:17:06](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.5jk2np26z7i7)). Daniel Gonçalves reforçou a necessidade de utilizar as mesmas métricas de qualidade e velocidade para garantir uma base de comparação justa, mesmo que os repositórios sejam diferentes ([00:18:17](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.7o63c8pc23z4)).
  - **Diferenciação por criticidade de aplicação**: Aurelio Saraiva defendeu que o Code Rabbit possui qualidade superior ao SHI e sugeriu que aplicações críticas (Tier 0 e Tier 1) utilizem o Code Rabbit, enquanto aplicações de menor criticidade (Tier 2 e 3) possam utilizar o SHI, dada a especialização da empresa por trás do Code Rabbit em comparação ao esforço de desenvolvimento do SHI ([00:21:25](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.mesjsyn0miop)).
  - **Papel do humano na revisão**: Daniel Gonçalves e Aurelio Saraiva esclareceram que, mesmo em aplicações críticas, o Code Rabbit atua como copiloto e não elimina a necessidade de \*review\* humano ou regras de \*automerge\* do repositório, garantindo que o processo de revisão humana seja apenas um aceite final ou validação após a ferramenta ter aprovado o código ([00:25:08](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.irzteyl7u8z4)).
  - **Automação da configuração de repositórios**: Aurelio Saraiva afirmou que é possível automatizar a configuração do Code Rabbit e do agente nos repositórios utilizando processos internos, o que eliminaria a necessidade de instruir manualmente cada desenvolvedor e aceleraria a POC ([00:27:47](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.njewxc7kvrww)).
  - **Limitações de uso e taxas de requisição**: Houve uma discussão sobre limites de requisições, com incertezas sobre se os limites são baseados em usuários individuais ou no total da organização, com o grupo concordando que vale a pena confirmar essa informação no canal do Code Rabbit ([00:30:25](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.spc6botlafsc)).
  - **Acordo de processo para revisões**: Daniel Gonçalves reconheceu que não existe configuração para forçar um humano a revisar apenas após o agente, portanto, a equipe precisa acordar esse processo com os desenvolvedores envolvidos na POC ([00:33:49](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.2h6q67wtgojr)).
  - **Melhoria da ferramenta interna (SHI)**: Manoel Jose De Freitas Neto sugeriu exportar os 512 aprendizados acumulados do Code Rabbit para tornar o SHI mais inteligente, uma ideia apoiada por Evandro Chimatti de Camargo, que se comprometeu a realizar a ingestão desses dados ([00:35:11](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.opagl29n7acy)).
  - **Atualizações técnicas e planejamento**: Evandro Chimatti de Camargo informou que está finalizando correções na MCP e integração com o Jira para o SHI. Aleff Alves Porto confirmou que já criou os \*cards\* para a implementação dos comandos do AI Loop, que deverão ser priorizados ([00:36:08](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.vd16c2axkt4i)).
  - **Divisão de tarefas**: Manoel Jose De Freitas Neto assumiu a responsabilidade pela análise das métricas do Code Rabbit, enquanto Aurelio Saraiva cuidará da aplicação da configuração nos repositórios, e Aleff Alves Porto seguirá com a implementação dos comandos do AI Loop ([00:37:33](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.9zv77go0lsju)).
  - **Observabilidade e monitoramento**: Daniel Gonçalves trouxe à tona a necessidade de discutir observabilidade e critérios de \*rollback\* durante a fase de implementação, sugerindo que, futuramente, a equipe busque \*inputs\* da guilda de observabilidade ([00:38:59](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.4rzvlmel8kic)). Aurelio Saraiva pontuou que \*rollbacks\* baseados em métricas de negócio (como taxa de conversão) são complexos de automatizar via agente, sendo mais viável focar em métricas técnicas de erro em uma fase inicial ([00:42:00](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.sv5fjlxqtr8)).
  - **Integração do Design System**: Karoline Benatti concordou em migrar as tarefas do Design System para o quadro da Factory para melhorar a visibilidade e o gerenciamento, com Daniel Gonçalves sugerindo que a equipe discuta como o Design System se complementa à estratégia da Factory ao longo da semana ([00:45:48](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.q6uct1aoukpg)).
  - **Agente "Zelador"**: Aurelio Saraiva apresentou o bot, agora batizado de "Zelador", que atua na detecção de débitos técnicos e melhorias de código, propondo sua incorporação oficial ao \*roadmap\* da Factory ([00:49:19](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.xhnqvr0fxas)).
  - **Alinhamento com outras frentes**: Daniel Gonçalves e Aurelio Saraiva discutiram a importância de alinhar essas iniciativas com outros grupos da organização (como o grupo de "Collections") para evitar o desenvolvimento de soluções paralelas, com Aurelio Saraiva planejando apresentar o agente "Zelador" em um fórum de discussão recorrente na tarde do dia do encontro ([00:50:50](https://docs.google.com/document/d/1TZ3lYmIZhWMpm5ay53BSFntIXAP9Iqk40vgB6F8eySc/edit?ouid=108913238464406425154#heading=h.cirk65mjzc2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=401DfKqi1_r5SQ1YcYWKDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:06**

  

**Aurelio Saraiva:** E aí, Manuel?

**Manoel Jose De Freitas Neto:** Beleza.

**Aurelio Saraiva:** Beleza. Ne.

**Daniel Gonçalves:** Opa, bom dia. E aí, como é que de fim de semana?

**Manoel Jose De Freitas Neto:** Bom demais, velho. Bom demais.

**Aurelio Saraiva:** O meu foi tranquilo também. Muito

**Manoel Jose De Freitas Neto:** Pô, só hoje de madrugada,

**Aurelio Saraiva:** rasco.

**Manoel Jose De Freitas Neto:** velho, que a bomba do meu da minha caixa d'água papocou. E aí 2 horas da manhã eu tô eu acordando com água vazando da caixa d'água. O ladrão pelo ladrão, velho. p\*\*\*\*, lá vai ter que fechar geral, subir na caixa d'água agora pela manhã, consertar, né?

**Aurelio Saraiva:** Ah, cara, deleg pro

**Daniel Gonçalves:** Putz,

**Manoel Jose De Freitas Neto:** Boa. Queria, velho.

**Aurelio Saraiva:** cor.

**Manoel Jose De Freitas Neto:** Queria.

**Karoline Benatti:** Bom dia,

**Manoel Jose De Freitas Neto:** Bom

**Daniel Gonçalves:** bom dia.

**Karoline Benatti:** galera.

**Manoel Jose De Freitas Neto:** dia,

**Daniel Gonçalves:** É, eu vi uma notícia esse fim de semana que galera inventou um robô que corre mais do que o Bolt.

  
  

### **00:01:53**

  

**Manoel Jose De Freitas Neto:** foi eu vi isso aí também, cara, que ele ganhou, ele ganhou do bolt, né?

**Daniel Gonçalves:** É. Daqui a pouco é um robô que conserta a caixa d'água aí,

**Manoel Jose De Freitas Neto:** Pô,

**Daniel Gonçalves:** ó.

**Manoel Jose De Freitas Neto:** cara, eu e quem mora no mato, eu eu decidi morar quase no mato. Não estou morando no mato ainda, mas tô assim a um passo de Mas é isso aí, cara. Que velho, se eu perguntar ali pro pro seuzinho que trabalha ali na no onde eu fui comprar a boia, ô, como é que você usa o Cloud aí? Ele vai perguntar quem é quem é Cláudio, velho? O Cláudio não mora aqui não.

**Aleff Alves Porto:** Hello. Hello. Bom dia,

**Daniel Gonçalves:** Bom dia.

**Evandro Chimatti de Camargo:** Opa, tão me ouvindo agora?

**Aurelio Saraiva:** B

**Daniel Gonçalves:** Sim.

**Evandro Chimatti de Camargo:** Ah, bom, beleza. Pera aí.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Deixa eu compartilhar aqui cara. Não esqueci de te responder, viu?

  
  

### **00:03:26**

  

**Daniel Gonçalves:** A gente troca ideia aqui sobre aquelas ajudas

**Manoel Jose De Freitas Neto:** Ah,

**Daniel Gonçalves:** ali.

**Manoel Jose De Freitas Neto:** eu vou pegar uns negócios ali para fazer também, Carol, hoje no tudo que o que você me pediu para fazer também ali.

**Karoline Benatti:** Ai, obrigada, gente.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Eh, só recapitulando, né? Acho que se a gente for olhar de semana passada, a gente queria sair, né, até o fim da semana com um fluxo autônomo agêntico ali. E entendo que a gente conseguiu, né, tanto com redução lá do número de PRs também com o Babyse. Eh, ainda não tive muita notícia do pessoal lá de alto se eles estão rodando, já rodaram aquela aquele conjunto lá de feitios lá que eles iam implementar, mas eh,

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** tipo, eles provavelmente vão dar notícia pra gente essa semana, né, que a gente teve reunião com eles na sexta cedo, então provavelmente eles não subiram nada na sexta de tarde. Eh, aí eu queria ver com vocês se em que caminho que a gente

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** pode eh andar nessa semana, olhando para esse fluxo aqui que a gente tem como meta, né, do do downstream. Eh, eu entendo que a gente ainda tem algumas evoluções para serem feitas aqui.

  
  

### **00:04:57**

  

**Daniel Gonçalves:** Não sei se tá muito pequeno, tá de boa de novo. Eh, que é o fluxo aqui do revisor, né, tipo e ter ali um autofix e tal, até a gente ir para esse aceite técnico, né, tipo a nível de código para ter uma validação funcional ali, né? Aí pode ser um humano ou agente ou e afins. Eh, aí eu queria é mais trocar ideia, tipo, o que que a gente ainda talvez precisa aitar mais, né, pra gente ter esse fluxo de revisão e autofix mais certo, né, pra gente conseguir talvez atacar essa validação funcional aqui, né, que é o aí o dev ele para de ficar

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** somente eh revisando código de a ele vai revisar na verdade a o que que ela implementou, né? Porque eu até tava pegando um comparativo ali das pessoas que a gente liberou o Code Rabit, por exemplo, desde o início da POC, que foi dia 10 de agosto, eh para essas pessoas simplesmente liberar essa ferramenta, não reduzir o lead time. Eh, aí eu acho que dá pra gente entender, né, tipo, ah, talvez a gente não implantou ela corretamente. Eu acho que aí talvez a gente explorou pouco ainda o Code Rabbit. Eh, mas aí eh, do jeito que tá configuração até agora, né, tipo, o Code Rabbit revisava, mas ainda dependia do humano já dar um aceite ou não, fazer o que ele quisesse ali, conforme a resposta do Code Rabbit, que eu acho que a gente precisa é remover essa barreira, né?

  
  

### **00:06:40**

  

**Daniel Gonçalves:** Tipo, em vez de ficar o no loop ali para revisar código, a gente passa lá pra frente para essa validação funcional aqui, né? seja no ambiente preview. Eh, aí eu penso se essa semana a gente poderia ter um pouco desse foco, né, tipo, talvez instrumentar melhor esse fornecedor e afins. Podem me falar aí.

**Manoel Jose De Freitas Neto:** Boa, velho. Eu concordo. Eh, acho que a gente tem que terminar ali a Pok code Rabbit. E na verdade eu acho que a gente tem que ajustar, porque eu acho que assim, na verdade, tanto a gente precisa ajustar o o TI nos repositórios, quanto dentro quanto o Code Rabbit, no nesses principalmente que a gente tá fazendo a Pocket, né, porque o ambos, tanto o TI quanto o Code Rabbit, eles precisam ser configurados em cada repositório. Não dá para ser um uma só configuração pra organização inteira. E eu acho que é assim que tá acontecendo. O Code Rabbit, ele só tem um arquivo configurado para para todos os para todos o o os repos da ORG. E eu acho que isso prejudica, tá prejudicando muito a POC.

  
  

### **00:08:00**

  

**Manoel Jose De Freitas Neto:** poderíamos pelo menos configurar o code raptano pro em cada em cada repli que tá sendo utilizado. E eu acho que também apresentar pras pessoas o code rabbit o que que pode ser feito e o que que pode ser solicitado ali. Se a gente até eh eu até eu fui parar para olhar as métricas do Code Rabbit e eu tô eu tô fazendo um levantamento dela aqui. O Cláudio não vai me deixar olhar. Você, Cláudia é um banana. É um bana não, desculpa o palavreado, gente. Mas se a gente olhar as métricas, o accept race ele tá bem baixo do que ele poderia tá e eu acho que é muito por conta disso. O até o Ti ele tá levando, ele tá levando vantagem, mas o TI ele não tá também muito bem configurado dos retos, sabe? E é isso, essa é a minha visão.

**Aurelio Saraiva:** eh Yeah. A gente tem métrica, por exemplo, de quantas vezes o Code Rabbit aprovou um PR, né, e o humano aprovou em seguida, sem nenhum tipo de modificação, sabe? Tem, Manoel,

**Manoel Jose De Freitas Neto:** Eu acho que tem, mano.

  
  

### **00:09:17**

  

**Manoel Jose De Freitas Neto:** Deixa eu pegar para ver aqui.

**Aurelio Saraiva:** porque é porque esse é o não precisa pegar agora não, sabe? Mas eu acho que é um bom número pra gente analisar aí, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Tipo, quantas interações a gente tá tendo pós code, né? Porque no final é, eu deveria ter eh o humano deveria só ver, ah, code R já aprovou, reviso ali aí e mando, mando bala, né? Só que aí tem um outro problema que talvez não reduza o lead time, Daniel, que Emanu a pessoa que revisa não é a pessoa que faz o merge, tá? Quem faz o merge é o dono do PR que tá precisando do do review,

**Manoel Jose De Freitas Neto:** Sim.

**Aurelio Saraiva:** tá? E e às vezes ele só vai olhar esse perre, sei lá, no final do dia, depois do almoço, né? Depende dele ter tempo para ele fazer o me acompanhar o deploy, né? Então, eh, talvez a gente consiga reduzir, nesse caso aqui, eh, o tempo do primeiro review humano, né? se deveria tá sendo reduzido, mas o problema do review até o merge é outro problema já, já não é um problema de review, isso já é um problema de eh de implantação, ou seja, eu preciso fazer um merge desse negócio e acompanhar isso em produção ou o dono do PR ter disponibilidade, né?

  
  

### **00:10:38**

  

**Aurelio Saraiva:** Claro, em projetos menores aí, alguns projetos, a gente tem testado o Merge Killer, tá? Com merge, tá? que é assim, uma vez que a pessoa provou o PR, passou todas as validações, faz o me automático que o dono do PR nem fica sabendo, né? Essas é umas opções, mas não dá para testar em todos os esse tipo de configuração ainda, né? Mas é só pra gente separar aqui aqui, né?

**Manoel Jose De Freitas Neto:** Sì.

**Aurelio Saraiva:** Porque do review até o até o deploy, né? Eh, já é outro problema. Já não é mais um problema de review, tá?

**Daniel Gonçalves:** Sim, mas é porque ainda essa etapa do review, ela ainda só aumenta,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** sabe? A gente ainda não há redução nela.

**Manoel Jose De Freitas Neto:** Mas é que eu queria eu queria trazer um um uma ideia.

**Aurelio Saraiva:** Sì.

**Manoel Jose De Freitas Neto:** Será que agora a gente tem que olhar o lead time ou a gente tem que olhar outras métricas? tipo métrica, porque a gente tava falando muito antes semana passada de métrica de qualidade. Então se ele aceit se o Code Rapt ele realmente fez uma review boa, porque eu entendo que assim a gente não fez ainda nenhuma tratativa para, é claro, assim dentro da POC, né?

  
  

### **00:11:55**

  

**Manoel Jose De Freitas Neto:** Nenhuma trativa de ensinar as pessoas a utilizarem ambas as ferramentas.

**Daniel Gonçalves:** Acho que ele travou,

**Aleff Alves Porto:** É, acho que foi o Manu.

**Daniel Gonçalves:** né?

**Aleff Alves Porto:** Aí tá travado, Manu. E não não te escutamos também.

**Manoel Jose De Freitas Neto:** O que é que é? O que é queb? Ai, que m\*\*\*\*, velho. Eu caí, mas voltei, né? Vocês me ouviram?

**Aleff Alves Porto:** Voltou. M.

**Manoel Jose De Freitas Neto:** Voltei. Que bom. Muito obrigado. Vocês estão vendo minha tela aí?

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** Pois então, eh, pegando aqui, eh, o, o, as métricas de tempo do Code Rabbit, elas estão, eu peguei aqui dos últimos 30 dias, elas tão, essa daqui é a é o tempo para pro último mano, pro review do último mano. E tem aqui o tempo do primeiro mano review. Então, a gente consegue ver que a mediana dela tá 2 horas pro primeiro mano fazer o review e pro último mando fazer o review, tá 4 horas.

  
  

### **00:13:10**

  

**Manoel Jose De Freitas Neto:** Isso em todos os repositórios. E aí a gente tem o último comit e o tempo para m a gente tem uma mediana de mais ou menos 4.55 e um average e um average commit, um average de de merge de 1.30 dias, né? Que eu não vou colocar falar 29. Mas é um dia e meio isso daqui.

**Karoline Benatti:** Yeah.

**Manoel Jose De Freitas Neto:** O que e aí o que que eu penso nisso daqui? O a gente pode começar, eu não sei se a gente se vale a pena a gente olhar para isso daqui agora. Eu parece que valeria a pena a gente olhar para isso daqui, para esses para essas métricas aqui, que são as métricas de aceite do Code Rabbit, sabe? Então, poxa, eh, o a o aceite de o aceite por PRs, eu não sei, eu confesso que eu não faço ideia aqui ainda como eles classificam isso daqui, mas eu acho que valeria a pena a gente começar a tentar entender esse tipo de métrica,

**Daniel Gonçalves:** Tipo,

**Manoel Jose De Freitas Neto:** sabe?

**Daniel Gonçalves:** olhar primeiro paraa qualidade para depois a velocidade.

**Manoel Jose De Freitas Neto:** Cara, sim, eu acho que sim, tá?

  
  

### **00:14:23**

  

**Manoel Jose De Freitas Neto:** Porque na minha visão,

**Daniel Gonçalves:** Isso.

**Manoel Jose De Freitas Neto:** se a qualidade já, se a qualidade tá boa, as a partir do momento que a gente ensinar as pessoas a usar, e aí é como eu falei no começo ali, tanto COD Raptuti não tão não tão ainda especificados por repositório. Então a gente a partir do momento que a gente dizer que dessa forma já tá dessa forma tá bom, eu acho que quando a gente configurar o repositório certinho, a gente vai ficar melhor, vai ficar melhor do que já tá aqui. E eu acho que a tendência é o time mente.

**Daniel Gonçalves:** Uhum. Não faz sentido. Acho que eh pode ser uma boa estratégia. Eh, eu penso também, eu eu ainda não conferi ali com IAM se o GCA ainda tá ativo, eh, que eu tinha pedido para eles desativar, porque eu ainda não consegui acessar aquela parada lá. Eh, porque tem isso também, né? Dependendo da pessoa que tá com a POC do Code Rabbit, um sítio do Code Rabbit, ela às vezes um PR tem quatro ferramentas de review, né? Aí em cada PR, eh, eu entendo que a gente instrumentou sim paraa gente tentar fazer uma comparação igual, né, o mesmo PR ferramentas diferentes, mas eu acho que isso tá tá bagunçando, sabe?

  
  

### **00:15:50**

  

**Daniel Gonçalves:** Eu acho que a gente poderia isolar um pouco mais assim, tipo, se a gente vai pra gente experimentar o C Rabbit, a gente fazer em alguns pessoas e repositórios, fluxos específicos ali, que aí eu acho que a gente essas métricas de qualidade, de velocidade, aí elas eh explicam melhor o que que tá acontecendo, sabe? Porque se a tiver outras ferramentas rodando em paralelo para as mesmas coisas, eh, eu acho que vai poluir um pouco a que que a gente quer de fato estudar ali, sabe? Não sei o que que vocês acham. Tipo, a impressão que eu tenho é que isso tá bagunçando a galera ali.

**Aurelio Saraiva:** Eu concordo com você, tá? É assim, cara, quando eu vejo um monte de comentários de vários botes diferente, é minha primeira reação é ignorar tudo, não vê nada. Essa é minha primeira reação, tá? E eu tenho certeza que várias pessoas também, sabe, ninguém tem tempo para ficar olhando ali, né? Eh, 30 comentários diferente e 10 de cada de cada bote, né? Eh, e aí no final é, p\*\*\*, eu vou eu vou fazer o COD review aqui porque e gasta menos tempo, é menos linha para eu revisar.

  
  

### **00:17:06**

  

**Daniel Gonçalves:** Como é que vocês acham que seria melhor assim? Ah, pode falar. Acho que

**Evandro Chimatti de Camargo:** Não, não.

**Daniel Gonçalves:** sei.

**Evandro Chimatti de Camargo:** Só abrir para por questão começo a falar depois a votar mutado. Mas não tem nada para falar agora, agora,

**Daniel Gonçalves:** Ah, boa.

**Evandro Chimatti de Camargo:** agora.

**Daniel Gonçalves:** Eh, vocês acham eh algum critério específico pra gente escolher o Code Rabbit para determinadas pessoas ou repositórios, o SHI para determinadas pessoas repositórios? Como que vocês acham que seria melhor essa distribuição?

**Evandro Chimatti de Camargo:** a gente tem a possibilidade, vocês acham, de eleger, sei lá, 1 2 3 eh, para fazer a análise dos dois botes um contra o outro em algum lugar, em algum serviço, em alguma que assim, né, já percebemos habilitar isso para todo mundo vai ser péssimo. Então a gente pode escolher um uma galera para fazer amragem no Shi, uma galera para fazer amragem no Code Rabbit, deixa só esse uma um agente habilitado naqueles caras. E para um grupo muito menor, tipo um ou dois repositórios ali,

**Daniel Gonçalves:** Eu

**Evandro Chimatti de Camargo:** um ou dois times,

  
  

### **00:18:17**

  

**Manoel Jose De Freitas Neto:** Yeah.

**Evandro Chimatti de Camargo:** a gente conversa pro pessoal ajudar a gente a comparar a qualidade de saída dos dois, um contra o outro. Aí nesse caso vai acontecer que na hora falou, vai ter dois botes lá postando 10, 15 comentários cada um. Mas aí é um negócio muito mais controlado e assim rodar por um ou dois dias nada muito mais que isso. Só pra gente ter uma uma noção mesmo,

**Daniel Gonçalves:** acho Se a gente é porque assim, eu acho que a galera não vai querer eh tipo,

**Evandro Chimatti de Camargo:** tá? Então a gente vai ter que fazer isso,

**Daniel Gonçalves:** ah, é,

**Evandro Chimatti de Camargo:** né?

**Daniel Gonçalves:** eu acho que o o talvez o ideal pra gente é a gente ter a mesma base de comparação. Tipo, ó, se a gente vai analisar o code rabbit, tem, sei lá, essas x métricas de qualidade e velocidade. Se a gente for comparar o X, tem que ser as mesmas métricas, o percentual de aprovação, percentual de eh que ignorou e afins, que aí a gente não vai ser o mesmo PR, mas eu acho que vai ser a forma que a gente vai conseguir comparar melhor.

**Manoel Jose De Freitas Neto:** Mas eu acho que valeria a pena a gente pegar alguma algum repositório ali e e comparar alguma liba, como o Microsoft to kit, o Person, não que ver não seja uma lib, mas alguma coisa interna, sabe?

  
  

### **00:19:48**

  

**Manoel Jose De Freitas Neto:** E alguma coisa de produto, que aí eu acho que vai ser uma uma parada legal. Se a gente colocar o que num num report é sei

**Daniel Gonçalves:** O sea,

**Manoel Jose De Freitas Neto:** lá 3 2 e colocar o code rapt num rapp tier tier um aí acho que vai ter uma uma boa separação dessas responsabilidades. E eu acho que não não necessariamente vale a pena a gente precisa, por isso que eu falei da da da métricas de qualidade ali, sabe? Eu acho que não necessariamente a gente precisa pedir pros devão deles. Acho que a gente vê ali se o Code Rabbit aprovou, se a quantidade de trades que foram postadas, a gente consegue ou o TI provou a quantidade de trades que foram que foram postadas ali e foram resolvidas ou não ou foram comentadas, o tipo de comentário que tá naquele que tá naquela trade. Eu acho que a gente já consegue ter uma visão bem legal do que pedir pedir pros outros desenvolvedores,

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** Sabe, e por eu comentei da do

**Daniel Gonçalves:** É, tipo, é o ideal e nada impede também qualitativamente a gente entrevistar alguém, pessoas ali para pegar esses inputs, né? Mas concordo que a gente deve eh puxar essas métricas por nossa conta mesmo.

  
  

### **00:21:25**

  

**Daniel Gonçalves:** Só fico na dúvida se ah, se a gente escolhe o code rabit para tier um e o para tier 2 ou três, por exemplo, aí vão ser naturezas de aplicações muito diferentes, dependendo, né?

**Aurelio Saraiva:** Eh, então, eh, a gente tava discutindo um outro fórum sobre review, tá? Eh, automatizados, né? E um dos pontos, assim, um dos pontos que a gente tava discutindo ali é que assim, em termos de qualidade, né, por exemplo, eh, versus code rabbit, em termos de qualidade de review, cara, o code rabit, na minha opinião, até agora, ainda é muito superior ao ao SH, né, em termos de interação, tudo mais, né? E aí, eh, aí em alguns casos, assim, aí a gente tem aplicações que são mais críticas, né? Ou seja, se essas aplicações são mais críticas, eh, tipo tia z0, tia1, né? Eh, na minha opinião, elas deveriam estar por já com uma ferramenta mais melhor, sabe? Mesmo que o mesmo que a o curso às vezes seja mais elevado, porque eu tô lidando com uma aplicação que pode derrubar a empresa, né? Eh, comparado ao SH, né?

  
  

### **00:22:40**

  

**Aurelio Saraiva:** Aplicações que poderiam estar trabalhando no tier no tier 2, tier 3 ali tranquilamente, que que é uma grande massa também de de pet, né? Então assim, eu não vejo problema da gente deparar, né, eh, o tier ferramenta. Claro, se eu rodar o o Capt para 100% do da das aplicações, eh, é bastante eh o volume muito grande, talvez, né, e talvez aumentaria muito o custo, mas eu poderia delegar o CIT para aplicações mais críticas, né, para fazer o processo de revivo delas, né? Então, assim, não vejo o problema da gente da gente separado, tá?

**Daniel Gonçalves:** Hum. Ah, beleza. É um argumento bom. Eh, tudo bem de separar, mas talvez os critérios de qualidade devam ser os mesmos, né? Independente, tipo, essas métricas de qualidade, métricas de de velocidade, eh, porque senão a gente vai comparar coisas muito distintas, né? Acho

**Aurelio Saraiva:** É, não é que é que assim naturalmente, independente do do dos dois ali, tá? A qualidade sempre vai ser diferente,

**Daniel Gonçalves:** que

**Aurelio Saraiva:** tá? Só tô falando que o code R ele tem uma uma qualidade eh superior em termos de code review, né?

  
  

### **00:23:50**

  

**Aurelio Saraiva:** Eh, tipo, eu acho difícil a gente chegar na mesmo nível no no chip, sabe? Eh, a gente tá comparando um,

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** a gente tá tentando Quero fazer uma solução de code rabbit interna, né, contra uma empresa que é especializada nisso, que tem um monte de gente trabalhando nesse processo diariamente, revisando e melhorando todos os dias versus a gente que a gente tá nesse momento trabalhando nisso, mas depois de um tempo a gente não vai trabalhar mais nisso, ou seja, a gente não tá eh eh inteirando o tempo inteiro em cima desse negócio para deixar ele melhor. Então assim, eh, tentar comparar os dois para manter a mesma qualidade, eh, eu acho que é é inviável pelo pelo tipo da do trabalho que a gente faz aqui, não é cordão é corda acreditas, né? Ser especializado em con review.

**Daniel Gonçalves:** Uhum. Concordo. É, acho que dado esse ponto, eh, é mais a gente pensar nessa forma de instrumentar melhor o Code Rabbit, olhando para essas aplicações mais críticas. Eu concordo com o Manu também que eu acho que eh a gente precisa ter dar um banho de loja pra galera, né? Tipo, ó, como é que usa, pelo menos para essas as pessoas que a gente liberar, né?

  
  

### **00:25:08**

  

**Daniel Gonçalves:** Porque a POC ela ainda tá vigente, né? Eh, acho que vale a gente estressar um pouco mais esse essas licenças que estão liberadas antes da gente pensar em expandir e para uma solução Enterprise e afins. Eh, então acho que temos um plano sobre este ponto aí, só pensando, né, tipo, eh, a gente melhorar essas métricas de qualidade do Code Rabbit. Eh, só que mesmo R tier 0, eh, tipo, Code Rabbit, ele vai ser um um copiloto neste ponto, né? Tipo, ele vai ser não piloto, né? Ele vai revisar, ajudar a revisar, mas eh vai ter o humanop nesse ponto, né, para essas aplicações críticas, né, tipo, não vai ter um um autoaprove eh do lado do Code Rabbit, né, penso eu.

**Aurelio Saraiva:** Eh, tá prof. Como assim? Para mim ele deveria aprovar, né?

**Daniel Gonçalves:** mesmo nessas aplicações mais

**Aurelio Saraiva:** Não, ele vai ele vai aprovar,

**Daniel Gonçalves:** críticas.

**Aurelio Saraiva:** né? Só que dep eh tipo não vai emergir

**Manoel Jose De Freitas Neto:** Não vai mexer, né?

**Aurelio Saraiva:** automaticamente, né? Ainda tipo, ele dá uma prove,

  
  

### **00:26:25**

  

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** né? Eh, e ainda precisa de um review humano, de um code ali, né? no processo. Só que o ponto é que a partir do momento que eu abro o per, a deveria reduzir drasticamente, a partir do momento não que o code rabbit aprova per, né? Eh, o tempo que um humano para levaria para revisar deveria ser reduzido ao máximo possível. Poderia ainda ter automerge, tá? Isso é uma estratégia do repositório. Autom poderia ainda ter.

**Evandro Chimatti de Camargo:** Yeah.

**Aurelio Saraiva:** Tá, mas não é que o Codraft tá fazendo merge sozinho. Isso é uma regra do repositório de emergir automaticamente quando todas as a os critérios

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** foram aceitos. Isso já acontece hoje. Por exemplo, Parons é um é um TE1, sabe? E ele tem automerge com mer kill. Quando eu aceito todos os itens, ele emergia automaticamente, mesmo que o approve que o approve venha de um de um bote.

**Daniel Gonçalves:** Entendi. Então, tipo, acho que tá faltando uma caixinha aqui, talvez, né, antes da validação funcional, porque, tipo, a gente colocar o humano para validar alguma coisa só depois que a ferramenta de review deu OK, né?

  
  

### **00:27:47**

  

**Daniel Gonçalves:** A gente tinha até falado disso na Brainstorm semana passada. Aí é é uma é uma boa forma a gente instrumentar assim na real.

**Manoel Jose De Freitas Neto:** Vocês acham que daria pra gente configurar o o code rabbit direto nos repositório sem a gente pedir pro pessoal fazer isso?

**Aurelio Saraiva:** Sim, eu tenho processo para fazer isso já lá no repositório do Ialup, né? Eu eu instalo o workflow do agente, né? Eh, diretamente no repositório, sem abrir perra, né? Ele abre um comit na mar e aplica as configurações, tá? E aí ele também eh adiciona as configurações do do para habilitar ele também nos repositórios, né? Eh, dá para dá para replicar isso automaticamente em vários repositórios, tá? Se a gente

**Manoel Jose De Freitas Neto:** Isso aí vai ser bom, cara, porque eu acho que se a gente for, se a gente for depender de instruir o pessoal,

**Aurelio Saraiva:** quiser

**Manoel Jose De Freitas Neto:** acho que vamos vai demorar bem mais fazer paraa gente fazer essa po que a gente precisa ir lá e

**Daniel Gonçalves:** Sim,

**Manoel Jose De Freitas Neto:** fazer. M.

  
  

### **00:29:14**

  

**Daniel Gonçalves:** sim, concordo. Aí eu acho que como é por se o a licença do Code Rabbit, eu não acho que há problema em configurar o repositório para aceitar, né, o review do Code Rabbit, mas aí ele só vai trigar se a pessoa que abre o PR tem um sit, né,

**Evandro Chimatti de Camargo:** Sinceramente, eu não sei se dessa limitação vai se aplicar dessa maneira. Vale a pena testar.

**Daniel Gonçalves:** Porque tipo, se a pessoa não tem um city, mas aquele reputar com banc rap, eu imagino que ele não trigaria, né? Mas

**Evandro Chimatti de Camargo:** Pode ser.

**Manoel Jose De Freitas Neto:** Опа.

**Evandro Chimatti de Camargo:** É,

**Manoel Jose De Freitas Neto:** P.

**Evandro Chimatti de Camargo:** não sei.

**Manoel Jose De Freitas Neto:** Posso falar uma ideia que eu acho que não faz sentido, mas para mim tá fazendo sentido. Por que que a gente não coloca o uma um fit pro ti e fala pro tia pro pro tia naquele peri aberto ele solicitar o review do ou a gente ou a gente loop?

**Aurelio Saraiva:** Eh, porque isso vai cair tudo com o único usuário, tá? E aí vai acontecer o que aconteceu com o Ialop,

**Manoel Jose De Freitas Neto:** Ah, o limit, né?

  
  

### **00:30:25**

  

**Aurelio Saraiva:** que eu tive que eh eu estouri o limite em uma tarde e eu

**Manoel Jose De Freitas Neto:** Ai, que m\*\*\*\*.

**Aurelio Saraiva:** tô e eu tô até agora, tá? Eh, até hoje ainda, eh, com rate limite de um PR/ por/h,

**Manoel Jose De Freitas Neto:** p\*\*\* m\*\*\*\*. M.

**Aurelio Saraiva:** porque assim, ele tá lá ainda, ele tá lá ainda rodando ainda,

**Evandro Chimatti de Camargo:** Mas

**Aurelio Saraiva:** então enquanto tá abrindo PR, ele tá, ele não tá zerando a contagem.

**Evandro Chimatti de Camargo:** tem uma coisa, ele, pelo que eu entendi quando eu falei com a Bávia e o e o rapaz lá, o gringo hã você não tá limitado às 10 do teu usuário. Em teoria, em teoria, o seu limite é basicamente o count da organização inteira de sits. Então você recebe por pessoa 10 reviews por hora. Você tem 10 licenças, você tem 100 review por horas, 1000, 10.000 e assim por diante. Deveria ser isso pelo que eles me falaram, tá?

  
  

### **00:31:24**

  

**Evandro Chimatti de Camargo:** Mas não posso afirmar categoricamente. Talvez isso aí vha a pena jogar no canalzinho code rapt lá e e confirmar com eles.

**Aurelio Saraiva:** É, eu não vi isso aí não, tá? Realmente eu tô com tô com uma alimentação ali, tá? Eh, eu não sei se você já desativou, não cheguei a olhar hoje, né, o Code Rapt, mas a gente pode fazer um teste novamente, tá? Eh, coloco e a ILOP para fazer o processo e a gente vê ele abrindo várias perg e solicitando

**Evandro Chimatti de Camargo:** Tá com licença aí.

**Manoel Jose De Freitas Neto:** Mas é é que isso daí eles falaram que é configurado por

**Aurelio Saraiva:** revisão.

**Manoel Jose De Freitas Neto:** usuário, né, pro site, né? O defult, eu acho que é isso que o Aurelio falou e eles falaram que você que a gente pode configurar o site daquele usuário para isso daqui que o Evandro falou. Вот.

**Aurelio Saraiva:** Ah, tá. Ah, beleza. Pode ser. Eh, eu que eu li isso na documentação, né?

  
  

### **00:32:19**

  

**Aurelio Saraiva:** E eu tô tô vendo pelo que tá rolando nesse momento, né? Pode ser que tá na configuração padrão.

**Daniel Gonçalves:** Tá aí, só pra gente ver como é que a gente estrutura esse ponto paraa semana. Eh, a gente precisa conhecer um pouco mais como que a que o Code Rabit a gente configura ali, ou a gente já pode entender, ah, vamos colocar o Code Rabbit para revisar tier 0 e um ou

**Evandro Chimatti de Camargo:** О.

**Daniel Gonçalves:** até dois, dependendo, não sei. Só que ainda vai ser limitado a essa,

**Aurelio Saraiva:** P.

**Daniel Gonçalves:** as pessoas que abrirem os PRs, né? Yeah. Não, eh, e não PRs para aquele R, né, no caso, e a gente colocar esse mecanismo, né, tipo o autoaprove, autoaprove, não, né, tipo a gente só liberar pro mano revisar depois que o code rapt de fato ele der o aceite ali da eh do PR ou alguma coisa acontecer, né? Imagino que deve ter algum circuit breaker, alguma coisa ali que a o autofix do Code Rapt, ele não consegue revisar, não consegue corrigir aquilo ali que ele apontou. Aí vai precisar de um humano ali para para intervir.

**Aurelio Saraiva:** esse ponto aí que você comentou, tá, de o humano só revisar depois que o aí aprovou, tá?

  
  

### **00:33:49**

  

**Aurelio Saraiva:** Esse é um é processo manual, tá? Entendeu? assim, tipo, é acordos, você tem que entrar em contato com, por exemplo, com os devs chamar eles, gente, olha só, o processo é esse, você só vai revisar depois que o cont de um OK, ou se talvez te uma lei igual lá de, tipo, esgotou todas as tentativas, né, possíveis, né, eh, a gente não tem hoje um mecanismo de bloqueio automático por deve fazer isso, tá? Então assim, se se a gente quer fazer eh validar esse processo,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** né, a gente tem que chamar os devs e acordar com eles e o o processo.

**Daniel Gonçalves:** Tipo, isso não é, não dá para configurar isso, né?

**Aurelio Saraiva:** Não, não dá, não dá para configurar.

**Daniel Gonçalves:** É, mas como são poucas licenças, eu acho que dá para eh a gente fazer esse acordo com o pessoal ali. O ideal seria, acho que já tá assim na real, né? Eh, existem times completos com Cats do Code Rabbit. Então se tivesse uma pessoa com City, outros três do mesmo time sem aí acho que seria problemático. Mas se a gente coloca a galera da mesma do mesmo time ali para revisar para essa poque, né, eu imagino que não vai ter muito problema.

  
  

### **00:35:11**

  

**Manoel Jose De Freitas Neto:** Ô, Evandro, eu acho que eu até peguei um negócio legal pra gente tentar fazer no ti, velho. Não sei se tu já,

**Evandro Chimatti de Camargo:** Manda aí que

**Manoel Jose De Freitas Neto:** não sei se tu já fez, que é colocar todos os review,

**Evandro Chimatti de Camargo:** Então,

**Manoel Jose De Freitas Neto:** todos o o os learnings do Code Rapt até agora já no velho.

**Evandro Chimatti de Camargo:** ah, boa ideia. Não, não tinha pensado

**Manoel Jose De Freitas Neto:** É, ele consegue,

**Evandro Chimatti de Camargo:** nisso.

**Manoel Jose De Freitas Neto:** a gente consegue exportar o CSV, ó. De repente o fica mais inteligente

**Evandro Chimatti de Camargo:** Interessante. Até porque, cara,

**Manoel Jose De Freitas Neto:** agora.

**Evandro Chimatti de Camargo:** na primeira leva de que foi em julho, a gente tinha acumulado quase 300 learnings, só em 15 dias.

**Manoel Jose De Freitas Neto:** É. E aqui agora a gente Tem 400 e 512

**Evandro Chimatti de Camargo:** 512.

**Manoel Jose De Freitas Neto:** paus

**Evandro Chimatti de Camargo:** Eu vou vou fazer inestão lá, vou pedir vou converter aqui.

  
  

### **00:36:08**

  

**Evandro Chimatti de Camargo:** Obrigado, Manu. E falando nisso, eu tô terminando de corrigir um um probleminha na MCP aqui para subir lá no chique. Depois que subir, eu devo ter arrumado aquele bug da BR do Aurélio e a gente vai poder testar o a integração com com o conteúdo do Gira.

**Daniel Gonçalves:** Boa.

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** É tipo, a gente tem falado aqui, mas eu tô na dúvida de como que a gente cria acionáveis aqui para pra gente andar com essa questão do Code Rabbit ou como que a gente pode se dividir. Até falando também de outros pontos, né? Eu não sei se se já criou cards ali, Alef, mas eh na semana passada a gente tinha falado do trigger do Ei loop aqui, né? Tipo, para ter aquele barra go barra vai lá e faz o o nome do comando. A gente pode ver, mas eh que horas que ele começa aqui, né, que eu acho que já vai ser um grande ganho ali para quem tá implementando no dia a dia, né, para reduzir cargo cognitivo ali, ter que pensar qual comando que precisa invocar e afins. É, eu acho que não sei se é algo que você gastaria a semana toda assim para implementar, mas eu acho que é poderia ser uma prioridade aqui.

  
  

### **00:37:33**

  

**Daniel Gonçalves:** Eh, o outro ponto da SEBA seria a gente olhar para esse instrumentação melhor do Code Rabbit. Aí eu queria ver com vocês quem como é que a gente pode eh se estruturar quantar isso. Eu acho que ainda tem um lado exploratório, né? Tipo, talvez spike, não sei se tem tarefas necessariamente ali para para esse ponto, eh, para ver se a gente consegue mover com esse com essa frente aqui.

**Manoel Jose De Freitas Neto:** Cara, eu tô fazendo aqui uma porrada de análise tanto no Code Raptor quanto no AI pra gente para evoluir. Eu posso pegar essa instrumentação do Code Raptí só que eu vou pedir para Aurélio fazer essa aplicação do nos

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** repositórios.

**Daniel Gonçalves:** Não.

**Aleff Alves Porto:** É, da parte do comando aí do do Gol,

**Daniel Gonçalves:** Beleza.

**Aleff Alves Porto:** eu já criei os cards, eu posso tocar isso aí essa semana, talvez não leve a semana toda,

**Manoel Jose De Freitas Neto:** M.

**Aleff Alves Porto:** mas vai casar muito ali no finalmente com essa parte de entender como os revisores estão atuando ali até nesse fluxo também.

**Daniel Gonçalves:** Boa. É, não acho que para essa semana, porque a gente já tá bem ocupado, mas na sexta-feira eu troquei uma ideia com Rafa Léo para falar desse dessa etapa Yeah.

  
  

### **00:38:59**

  

**Daniel Gonçalves:** né, tipo do aceite operacional, se a gente sobe uma coisa com erro, ter o rollback automático e afins. Eh, ele comentou que tem e alguns pontos que depende um pouco de foundation para esse mecanismo de callback automático, mas ele havia comentado, aí eu não sei se a gente já tá olhando para isso, mas dentro aqui do development loop, a gente ter,

**Evandro Chimatti de Camargo:** 4 no break

**Daniel Gonçalves:** enquanto a gente ainda tá em eh na fase de implementação ali, né, os agentes, eh se a gente já tá Eh, sei lá, uma tarefa ali é criar uma PI X ali num num serviço específico.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Aí precisa instrumentar eh essa pia ali no data Dog, né? Tipo com métricas ali, tipo com tracins e afins. Se nesse momento do desenvolvimento a gente já olha para esses pontos de observabilidade, né? Eh, porque ele comentou, né? Se a gente vai olhar taxa de erro aqui abaixo do baseline,

**Manoel Jose De Freitas Neto:** Так.

**Daniel Gonçalves:** a gente tem que saber o que que a gente precisa olhar e saber o que precisa olhar tá na fase de implementação, que aí eh talvez a gente como factory pode possibilitar isso ali de uma melhor maneira, né? Porque não que a gente vai ter que cobrir todos os cenários, mas a gente instrumentar de uma forma que o dev que tá fazendo aquela implementação, ele consiga fazer esses checks junto com ir loop ali, talvez até um bote específico aqui de observabilidade eh pós implementação, né?

  
  

### **00:40:42**

  

**Daniel Gonçalves:** Não sei. Eh, não é algo para essa semana, é mais pra gente ficar de olho nesse ponto que parece depender de algumas coisas aqui. talvez a gente se aproximar mais da guilda de observabilidade ali para pegar uns inputs deles e afins.

**Aurelio Saraiva:** É, é que eu acho que tem dois dois pontos aqui, tá? Quando a gente tá falando de erros, né, eh, claros, por exemplo, em em end points, né, logs de erros, coisas assim, a gente consegue fazer isso sem nenhum tipo de experimentação adicional, tá? Isso deveria ser o suficiente para fazer um rollback, tá? Eh, o outro ponto que a gente precisa de instrumentação é algo que é mais difícil da gente mensurar, porque isso implementa muda de aplicação para aplicação, por exemplo, tá? Eh, aplicação de person, eu não quero só analisar os erros da aplicação, mas eu quero analisar se a funcionalidade tá OK, alguma funcionalidade de crítica da aplicação. E aí essa funcionalidade ela precisa de uma instrumentação, porque se ela der erro, não necessariamente o end point vai dar erro,

**Daniel Gonçalves:** L

**Aurelio Saraiva:** ela não vai aparecer o log, simplesmente ela não vai funcionar, só que eu preciso garantir que ela tá monitorando. E aí eu configuro, né, que o rollback, né, daquela aplicação é baseado baseado em um comportamento de feature.

  
  

### **00:42:00**

  

**Aurelio Saraiva:** O seja, né? Eu fiz o negócio, eh, fiz o merge, né? E sei lá, conversão caiu 10%. Observe que isso não é erro, isso é taxa de conversão. A aplicação continua funcionando normalmente ainda. Então isso é mais difícil de de implementar com com a gente, né? Porque depende de configuração do CDITA, tá? na hora que a gente tá fazendo o processo de de escolher qual que é a regra que vai ser usada para monitorar, né? Eh,

**Evandro Chimatti de Camargo:** Угу.

**Aurelio Saraiva:** e não dá para fazer por per, né? Por exemplo, a aplicação vai ela vai escolher um conjunto de métrica fixas para fazer o hback. Tipo, eu não posso dizer, ó, esse PR aqui eu vou monitorar essa métrica, esse PR eu vou monitorar métrica, esse eu vou monitorar outra, né? Tipo, eu não tenho agente fazendo análise de RBEC,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** né? O processo de rback do núcleon, né, ele é determinístico, ele tem métricas muito claras, né, que ele tá monitorando ali, né, e eu não posso mudar ela a cada deploy, né, até poderia, mas eu acho que o esforço aqui seria altíssimo, né?

  
  

### **00:43:05**

  

**Aurelio Saraiva:** A cada PR eu tenho que mudar a configuração do clí

**Daniel Gonçalves:** Sim,

**Aurelio Saraiva:** também.

**Daniel Gonçalves:** é tipo essas consorciar as métricas core daquela aplicação, né? Porque eu acho que também muitas vezes uma eh isso é até um ponto que a galera diverge, mas eu também sempre fui a favor. Tipo, às vezes a gente vai criar uma uma PI nova, alguma feature nova e a gente nem tem um baseline certo ali de como que aquela aplicação vai se comportar, né, volumetria, tal. Às vezes a gente instrumenta alertas mais pra gente conhecer como é que aquela aplicação vai se comportar e depois a gente vai e refina, né? Tipo, ah, esse baseline tá de 10%, acho que tá muito pouco, eu vou lá e reduzo para cinco, sei lá. Aí muitas vezes aqui neste momento, né, quando uma primeira implementação, talvez não vai ter essa esse dado ali muito certo e não deveria ser esse para dar rback, tipo, para dar rback seria algo mais core ali, né, tipo igual esse ponto de cooperão de alguma outra coisa.

**Aurelio Saraiva:** É, e assim até mesmo conversão é difícil de medir, né? Então é eh são análise complexa aqui, né? Assim, o pack ele deveria estar funcionando half cheque eh cara erro 500, né?

  
  

### **00:44:29**

  

**Aurelio Saraiva:** Excesso de cara do nada começou a dar um monte de erro 404 de algum end point porque sei lá, eh removemos o end point específico, né? Logs, né? Com excesso de erros, né? Eh, pra gente chegar no nível onde a gente vai fazer o rback de uma de um pé eh por problema de negócio, né, de funcionalidade, eh, vai demorar, né?

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** Mas o que o que eu acho que daria para ter ali, tá? É assim, não social, mas coisa com a outra, tá? Mas o processo de desenvolvimento poderia ter lá no Gira já como que eh como que a gente vai querer monitorar aquela ficha para que aí talvez o agente consiga experimentar, mandar médicas pro Data Dog, né? Mas muito do muito do ponto de vista de observabilidade, né? Eh, e não sobre a ótica de de de deploy, né? De RBEC.

**Daniel Gonçalves:** Sim. É, talvez na no card aqui, né? no definition of Red T lá tipo a como é que vai é esse ponto que você trouxe, né? Talvez no na etapa de plana ali alguma coisa ter essa validação. Aí de novo, tipo, eh, eu vou fazendo, pode ir fazendo esse discovery ao longo do tempo.

  
  

### **00:45:48**

  

**Daniel Gonçalves:** É, não é algo pra gente atacar essa semana.

**Evandro Chimatti de Camargo:** Что?

**Daniel Gonçalves:** Só queria trazer pro depois essa essa conversa já tá andando e a gente vai evoluindo ela, né, quando a gente tiver mais certeza de do que fazer. Eh, então acho que temos um ponto, né, que tem a eh a entrada do EI Loop, que aí o ALF eh vai tocar mais. Tem a instrumentação do Code Rabbit, que aí tá mais com Manu, tem a evolução do Chi que tá mais com Evando. E acho que a gente pode falar também da Carol. Eh, aí Carol, eu acho que é dois pontos. A gente tava até falando na reta semana passada, eh, se a gente puder, porque tá só você como pessoa ali da do design system, né? Eh, se a gente puder usar o board da factory, porque eh é algo que o Alman trouxeram de pá, às vezes tem coisa que a gente poderia puxar, mas como tá lá em outro board, às vezes a gente não esquece de ir lá assim, sabe? Aí se a gente puder usar o board pelo menos da factory, do que a gente puder priorizar para essa semana, que a gente inclui lá, eh, pra gente conseguir puxar e afins.

**Karoline Benatti:** Boa. Eu acho que sem problemas.

  
  

### **00:47:09**

  

**Karoline Benatti:** Eh, não sei se dá para migrar a a uma tesque do bord de design pro da factory ou se eu tenho que arquivar e abre outra lá. Como que a gente

**Manoel Jose De Freitas Neto:** Dá para mover,

**Karoline Benatti:** faz?

**Manoel Jose De Freitas Neto:** mas eu acho que se a gente quiser mover, depende do que a gente quer fazer aqui agora. Se a gente quer mover em massa,

**Karoline Benatti:** Tá.

**Manoel Jose De Freitas Neto:** seria melhor pedir pro time de do PMA lá da É isso mesmo, PPMA.

**Karoline Benatti:** Uhum.

**Manoel Jose De Freitas Neto:** E não, a gente a gente vai ter um problema que vai ter que fazer um por um.

**Karoline Benatti:** Tá, eu acho que por enquanto a gente pode ir um por um para até a gente entender como que vai ficar esses marcos de maturidade, como que a gente coloca no board da factory, todas essas coisas, porque por enquanto só tem essa V1 ali, né, com as tesques abertas. Eh, mas aí a gente pode dar uma olhada nessas tarefas que tão para eh que eu pedir a ajuda de vocês e aí a A gente pode linkar às vezes, sabe? Abre uma outra ali no board, a gente linca e dá

**Manoel Jose De Freitas Neto:** Uma coisa que dá para fazer,

  
  

### **00:48:05**

  

**Daniel Gonçalves:** É boa.

**Karoline Benatti:** ali.

**Manoel Jose De Freitas Neto:** ô, desculpa, Dan só rapidão. Uma coisa que dá para fazer é pegar aquele documento, aquele confluente que você fez, Carol.

**Karoline Benatti:** Uhum.

**Manoel Jose De Freitas Neto:** Não sei se você já abriu todas as tescas ali, mas daria. Ah, tá.

**Karoline Benatti:** Já

**Manoel Jose De Freitas Neto:** Eu ia falar que daria para criar as tes que tá aqui no bote, mas aí se você já abriu, não vale a pena criar do zero, não.

**Karoline Benatti:** tá, mas de repente a gente pode linkar uma com a outra ou eu arquivo a daqui, a gente abre lá, a gente pode ver como fica mais fácil.

**Daniel Gonçalves:** Sim. Aí depois eu queria pegar contigo também, Carol. A gente pode prender ao longo da semana, porque como agora design system é parte da factory, aí eu acho que vale a gente também colocar aqui também no fluxo, não desse aqui stream, mas em como que o design system vai se complementando aqui na nossa estratégia, sabe? Para dar visibilidade também do que que tá rolando, né? A gente reportar bem ali e tal.

**Karoline Benatti:** Boa. Perfeito. Acho que a gente pode trocar uma ideia essa semana, então, para entender direitinho como que ficaria, né, esses esses épicos de design system, essa iniciativa de design system dentro da factory, como que a gente organiza e aí eu posso ajudar com esse com esse fluxo,

  
  

### **00:49:19**

  

**Daniel Gonçalves:** Uhum.

**Karoline Benatti:** sim.

**Daniel Gonçalves:** Boa. Bom, galera, acho que de planing seria isso. Eh, não impede também da gente ir trocando uma ideia ao longo da semana, ao longo do dia de hoje também, se for o caso ali pra gente mais algunsos. Acho que temos um ano aí. Auréli uma dúvida. O aquele creditas ai bot. Ei, gente,

**Aurelio Saraiva:** Agora tem nome, tá? É,

**Daniel Gonçalves:** qual que é

**Aurelio Saraiva:** não vai ser eh vai ser zelador aí. Zelador é o zeladorzinho.

**Daniel Gonçalves:** zelador?

**Aurelio Saraiva:** O o Sérgio que botou o nome desse negócio de zelador.

**Daniel Gonçalves:** Ah, tá. Então tá.

**Aurelio Saraiva:** Fica aí tipo porque ele fica lá no repositório,

**Daniel Gonçalves:** Tá.

**Aurelio Saraiva:** né, achando débito técnico, problemas de dat. Eh, e melhorias no código sozinho, né? Ou seja, trabalho zelador, né? Trabalho manter o negócio

**Daniel Gonçalves:** Boa. Eh,

**Aurelio Saraiva:** funcionando.

**Daniel Gonçalves:** aí você acha que você prefere continuar evoluindo ele aí, tipo, mais solo ou a gente começa a incorporar ele aqui também no roadmap da factory?

  
  

### **00:50:50**

  

**Daniel Gonçalves:** Como é que você acha melhor?

**Aurelio Saraiva:** Cara, eu acho que dá para começar a incorporar no roadmaps da da Factory já. Tá.

**Daniel Gonçalves:** Mhm.

**Aurelio Saraiva:** That's Tipo, eu avancei bastante nele já, né? Fiz vários testes ali, né? E eu acho que a gente precisa abrir um pouco mais agora com aqui com o time, né? E ver alguns workflow de de melhoria, né? Principalmente paraa expansão de desse desse processo também,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** né?

**Daniel Gonçalves:** Boa. Eh, eu comecei a trocar uma ideia com o pessoal ali sobre essas várias frentes de eh Catelió, né, de agentes de Catelió. Aí eu vi que a na Lua até puxou um papo hoje à tarde eh com uma galera ali que eles vão falar sobre o que que eles fizeram, tão fazendo ali no

**Aurelio Saraiva:** Tá rolando a cada 15 dias.

**Daniel Gonçalves:** Collections.

**Aurelio Saraiva:** Isso tá algum tempo já.

**Daniel Gonçalves:** É a primeira vez que me

**Aurelio Saraiva:** É, é, é recorrente,

**Daniel Gonçalves:** cham.

**Manoel Jose De Freitas Neto:** Yeah.

**Aurelio Saraiva:** tá ali assim, tipo, a galera vai ali e fala alguma coisa que tá fazendo.

  
  

### **00:51:57**

  

**Daniel Gonçalves:** Ué.

**Aurelio Saraiva:** Show, é show

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** room.

**Daniel Gonçalves:** Ah, mas então é a agenda, ela é boa ou fica

**Aurelio Saraiva:** É, depende assim,

**Daniel Gonçalves:** depende?

**Aurelio Saraiva:** tá? Assim, eh, às vezes eu entro, fico ali escutando, né? Mas é, eh, fico escutando que o pessoal tá tá resolvendo, mas é meio que freestyle, né?

**Daniel Gonçalves:** Uhum. É porque é, então não é o ponto,

**Aurelio Saraiva:** He.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** mas é porque eu tava tenho conversado com o pessoal ali eh com Igor, com outras pessoas pra gente ver se eventualmente a gente consegue afunilar pelo menos a entrada, né? naquele ponto que vocês comentaram de talvez monorp de triagem, aí vai pros especialistas ali dessas frentes, mas também tá só no discovery ali.

**Aurelio Saraiva:** É, eu fiquei de eu fiquei de nesse próximo papo aqui de hoje à tarde, tá? Falar um pouco sobre o agente, né, para para tá fazendo reflex, correção de bug, outras coisas assim na ali, né, até para sinalizar isso pro pessoal e evitar que alguém comece a construir alguma coisa paralela também.

**Daniel Gonçalves:** M.

  
  

### **00:53:18**

  

**Aurelio Saraiva:** Po, até o momento ninguém começou, né, p até porque é um é um pouco mais complexo de vi as permissões para conseguir fazer,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** né? Então, mas eu sei que a galera tá pensando nisso já, então já vou levar ali já para como opção pro pessoal começar olhar isso como eh alternativa já, né?

**Manoel Jose De Freitas Neto:** Ah, não começou a integrar o bote do KLO com a com com a gente,

**Aurelio Saraiva:** É,

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** não, assim, eles não começaram ainda, assim, eles estão fazendo um monte de bote, né? E no nos botes de eletricor, né, a ideia é que eles abram, querem abrir, fazer algumas coisas assim também, né? Só que ele não. chegaram nesse nível ainda,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** Ah, tá.

**Aurelio Saraiva:** Eles não chegaram nesse ponto ainda porque eh, cara, eh, difícil todo mundo ter um do cloud, eh, do padrock ou alguma coisa assim para fazer para para codificar, né? Então, é mais complexo, né? Então não começou ainda, eles estão na primeira fase ainda.

  
  

### **00:54:20**

  

**Aurelio Saraiva:** Só que aí é eu já pretendo levar essa parte do do bote, né, ali, já que para eles usarem a mesma solução já em si, né,

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** para ninguém criar uma solução paralela,

**Manoel Jose De Freitas Neto:** eu concordo.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** V me põe, me põe nessas conversas aí, Dani. Não necessariamente para eu para eu interferir ou fazer alguma coisa, mas só para eu prestar atenção que tá acontecendo, que eu fui um do dos percussores disso aí. Eu que plantei essa sementinha na cabeça deles.

**Daniel Gonçalves:** Ah, beleza. Vou

**Manoel Jose De Freitas Neto:** Um dos culpados iniciais de toda essa bagunça.

**Daniel Gonçalves:** lá. Beleza. Acho que é isso então, né, galera? Temos um plano aí.

**Manoel Jose De Freitas Neto:** Simbor. Você quer eh pro só uma coisa, pro Code Rapt ali eu abro card, eu abro spike, eu abro

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** onde?

**Daniel Gonçalves:** então eu acho que a gente tinha um épico da poc. Deixa eu ver aqui. É, eu acho que pode ser dentro do Deixa eu mandar no Slack aqui. Acho que pode ser dentro desse cara aí.

**Manoel Jose De Freitas Neto:** Tá, fechou.

**Daniel Gonçalves:** Beleza? Então galera, a gente vai falando aí e tendo updates ou outros pontos, a gente vai trocando ideia assim, a gente invoca aí uma uma agenda de

**Manoel Jose De Freitas Neto:** Fechou.

**Daniel Gonçalves:** Valeu,

**Manoel Jose De Freitas Neto:** Qual gente também

**Evandro Chimatti de Camargo:** Valeu,

**Aleff Alves Porto:** Valeu,

  
  

### **A transcrição foi encerrada após 00:56:30**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
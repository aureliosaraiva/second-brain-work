# **ð Observações**  

 set. 21, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA5MjFUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?usp=drive_web&tab=t.slj5mdccsq2l) 

  
  

### **Resumo**

Reunião abordou plugins e automação via Harness.  
  
**Discussão sobre o plugin Semgrep**  
Debate sobre embutir o Semgrep no Harness ou mantê-lo agnóstico gerou preocupações operacionais.  
  
**Automação e Agentes de IA**  
Avaliação do uso de agentes de Inteligência Artificial para validação e Autofix nos fluxos de implementação.  
  
**Otimização e Cronograma de Melhorias**  
Definição de prazos para as ondas de otimização e criação de padrões de benchmark isolados.

  
  

### **Decisões**

## **Alinhada**

  - **Separação do plugin de segurança do Harness** O grupo alinhou manter o plugin de segurança separado do Harness, estabelecendo que o Harness deve invocar o plugin como uma dependência.
  - **Priorização do recurso Autofix no Xi** Os participantes alinharam priorizar o uso e evolução do recurso Autofix da ferramenta Xi para otimizar o fluxo de revisão e correção de código.
  - **Configuração do modo rápido de avaliação no Xi** O grupo alinhou alterar o modo padrão de avaliação da ferramenta Xi para o nível rápido, publicando apenas apontamentos altamente relevantes para reduzir o ruído nas PRs.
  - **Criação de repositório de demonstração para benchmarks** Os participantes alinharam extrair os testes de benchmark atuais do repositório do Harness para um repositório de demonstração dedicado dentro da organização.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves, Willian Dos Reis\] Definir distribuição plugin: Estabelecer o acordo e o processo para a distribuição do plugin Harness via equipe de segurança da informação.
  - \[Evandro Chimatti de Camargo\] Ajustar verbosidade X: Configurar a ferramenta X para o nível de execução rápido com o objetivo de minimizar comentários excessivos em pull requests.
  - \[Evandro Chimatti de Camargo\] Criar epicos X: Elaborar os epicos de desenvolvimento para a ferramenta X com base nas pautas discutidas nesta reunião.
  - \[Aleff Alves Porto\] Finalizar ondas otimizacao: Concluir a implementação das 8 ondas de melhoria no fluxo de implementação ate o dia 30.
  - \[Aleff Alves Porto\] Pesquisar orquestracao LLM: Investigar tendencias de mercado sobre o impacto do excesso de orquestracao em fluxos de trabalho de modelos de linguagem versus a eficiência dos modelos.
  - \[Evandro Chimatti de Camargo\] Criar benchmark Harness: Estabelecer testes comparativos de desempenho utilizando o Harness contra fluxos sem orquestracao para analisar consumo de tokens e resultados.
  - \[Aleff Alves Porto\] Criar repositório demo: Extrair a estrutura de código atual do Harness para um novo repositório de demonstração na organização. Essa medida visa isolar o ambiente de testes de alterações constantes no projeto principal.
  - \[Evandro Chimatti de Camargo, Daniel Gonçalves\] Pesquisar benchmarks de mercado: Analisar referências de mercado, como SuperBench e SpecKit, para comparar com as soluções internas. Definir padrões de comparação para avaliar a eficiência dos modelos.

  
  

### **Detalhes**

  - **Participação nas Reuniões e Discussão sobre o Plugin Semgrep**: Willian Dos Reis informou que passará a participar apenas das reuniões semanais às segundas-feiras para evitar sobrecarga nas sessões, solicitando avisos imediatos caso ocorram demandas de segurança. Willian Dos Reis também iniciou a discussão sobre se o plugin de segurança Semgrep deve ser embutido no Harness ou mantido de forma agnóstica e separada ([00:04:08](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.3pzrw7iebp4f)).
  - **Organização dos Plugins de Implementação e Segurança**: Daniel Gonçalves relatou que Manu entrou em férias compulsórias após iniciar um projeto para organizar os plugins de implementação em um repositório único (monorepo) ([00:05:21](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.jfble5uv4366)). Willian Dos Reis argumentou que embutir módulos de segurança diretamente no Harness pode criar travas operacionais, citando como exemplo a prevenção de dependências maliciosas. Aurélio Saraiva ponderou que o plugin deve ser mantido separado, mas invocado pelo Harness como dependência dentro do processo unificado no monorepo ([00:06:57](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.8z9v7l1s0mlg)).
  - **Distribuição e Governança do Harness via InfoSec**: Aurélio Saraiva questionou os motivos pelos quais a ferramenta Keygen consegue instalar plugins em todas as máquinas enquanto o Harness enfrenta barreiras. Willian Dos Reis respondeu que a equipe de InfoSec possui capacidade técnica para gerenciar a distribuição automatizada da instalação em cerca de oitenta porcento dos endpoints mediante alinhamento gerencial ([00:09:23](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.ltxunuxzn5o7)). Evandro Chimatti de Camargo ponderou que a instalação correta via gerenciamento de configurações corporativas na nuvem exigia uma lista exclusiva de plugins, o que poderia remover outras ferramentas e causar conflitos operacionais. Daniel Gonçalves e Aurélio Saraiva destacaram a necessidade de uma abordagem permissiva para evitar atritos e o bloqueio acidental de inovações ([00:12:05](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.9vl91wjy3oiq)) ([00:15:55](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.sszkq6tym75)).
  - **Automação do Fluxo de Implementação e Uso de Agentes de Inteligência Artificial**: Daniel Gonçalves apresentou as oportunidades mapeadas no fluxo de implementação do Harness, estruturadas em oito ondas de melhorias ([00:18:23](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.rha6qw6mgpjf)). Para viabilizar a validação em ambiente de preview, discutiu-se a adoção de um agente de Autofix ([00:21:31](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.invyosljsl20)). Aurélio Saraiva esclareceu que o agente Zelador está restrito ao próprio usuário e exige a configuração prévia de Docker Compose nos repositórios, impedindo um rollout em massa imediato ([00:22:54](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.kqq9pd5xq9h1)). Evandro Chimatti de Camargo mencionou que a ferramenta Chi possui uma função de Autofix, embora seja tratada como secundária. Aurélio Saraiva alertou que a execução do Autofix transforma a inteligência artificial em uma contribuitora, fazendo com que perca a autoridade para aprovar formalmente o pull request ([00:24:07](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.96c0nom4mrpb)) ([00:28:00](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.bh7m2isld5a6)). Evandro Chimatti de Camargo argumentou que a ferramenta continuará revisando e postando comentários, considerando a aprovação válida caso nenhum problema seja encontrado, o que reduz a carga cognitiva da equipe ([00:25:05](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.a4x8luxhc4p2)).
  - **Priorização do Autofix e Ajustes na Ferramenta Chi**: Daniel Gonçalves e Aleff Alves Porto defenderam que priorizar o desenvolvimento do Autofix no Chi é um requisito essencial ("must have") para destravar a validação em ambiente de preview ([00:33:39](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.1fkhbpypu79t)). Evandro Chimatti de Camargo estimou um prazo de duas a quatro semanas para realizar o handoff das atividades da fábrica, direcionando esforços para a governança a pedido de Sérgio ([00:30:16](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.psjzavh5n32l)). Sobre a verbosidade do Chi, que opera em três níveis, Aleff Alves Porto e Aurélio Saraiva sugeriram reduzir o nível de detalhamento para evitar o excesso de comentários irrelevantes nos primeiros testes. Evandro Chimatti de Camargo concordou em alterar o padrão para o modo rápido, facilitando as iterações do Autofix e diminuindo o volume de discussões nas pull requests ([00:35:12](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.7i3z0wtf8ppw)) ([00:37:39](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.r7m6id85dijt)).
  - **Cronograma e Acompanhamento das Ondas de Melhoria**: Daniel Gonçalves confirmou que Evandro Chimatti de Camargo participará das reuniões diárias para apoiar os acompanhamentos técnicos durante as férias de Manu ([00:38:49](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.1hv2613ku3dn)). Aleff Alves Porto relatou que a execução está na onda dois e estimou a conclusão de todas as ondas de otimização do Harness até o dia trinta (metade da semana seguinte) ([00:41:23](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.fn5w9hygr5ox)).
  - **Análise Crítica de Orquestração e Proposta de Benchmarks**: Aurélio Saraiva alertou, com base em discussões da comunidade, que o excesso de orquestração e fluxos no Harness pode gerar ruído para os modelos de linguagem de fronteira, entregando menos valor do que os workflows nativos dos modelos ([00:41:23](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.fn5w9hygr5ox)). Evandro Chimatti de Camargo propôs a criação de um padrão de benchmark isolado para comparar o consumo de tokens e a eficácia entre o Harness da empresa e ferramentas de mercado (como superpers e spec kit) utilizando as validações do TypeSafe ([00:42:41](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.d83sjs7aee63)). Aurélio Saraiva e Aleff Alves Porto concordaram em extrair os testes para um repositório demo dedicado, aproveitando a estrutura de testes já implementada no repositório do Harness ([00:44:45](https://docs.google.com/document/d/1Rp_HU5ImqOedXX8HJmqTqa0ZE8oEQiEFkBCTnCAREVM/edit?ouid=108913238464406425154#heading=h.7o4z2fopuust)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=I5Kj7eRDK57vRnOvWGkMDxIOOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 21, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:31**

  

**Aleff Alves Porto:** Ó o cara aí, pô.

**Evandro Chimatti de Camargo:** Ó o homem

**Aleff Alves Porto:** Fala, Evandrinho, como é que você tá, meu filho?

**Evandro Chimatti de Camargo:** banheir

**Aleff Alves Porto:** Tô bom também. Saudade do seu tá sumido.

**Evandro Chimatti de Camargo:** nada. Tô aqui, ó. E aí?

**Aleff Alves Porto:** Vocês sabem,

**Evandro Chimatti de Camargo:** Boa.

**Aleff Alves Porto:** ah, segunda-feira, né? Então não tem muita boa ainda, né? J curtiu?

**Evandro Chimatti de Camargo:** Oi.

**Aleff Alves Porto:** Curtiu muito em pé.

**Evandro Chimatti de Camargo:** Oh. Curti sim. Hora que eu joguei em casa.

**Aleff Alves Porto:** Dani falou que você tá com as demandas de Infosc.

**Evandro Chimatti de Camargo:** Mhm.

**Aleff Alves Porto:** M.

**Evandro Chimatti de Camargo:** Ah.

**Aleff Alves Porto:** Evando, você consegue aprovar um PR para mim?

**Evandro Chimatti de Camargo:** Consegu. M.

**Aleff Alves Porto:** Coisa boba. Te mandei no slack.

**Willian Dos Reis:** Bom dia.

  
  

### **00:03:00**

  

**Willian Dos Reis:** Bom dia.

**Aleff Alves Porto:** Bom dia, Ja.

**Willian Dos Reis:** Bom dia.

**Daniel Gonçalves:** Ah, bom dia. Так.

**Willian Dos Reis:** Bom dia.

**Evandro Chimatti de Camargo:** Que isso? A hora mais cara dessa empresa tá aqui hoje.

**Willian Dos Reis:** Vale por vocês.

**Evandro Chimatti de Camargo:** Nada. Vou falar que esse cara aí ele ele pode gastar até 10.000 na antrópica por dia.

**Daniel Gonçalves:** O eu.

**Evandro Chimatti de Camargo:** É.

**Daniel Gonçalves:** Ah, então é ele mesmo que nós estamos precisando. M.

**Evandro Chimatti de Camargo:** Eu

**Willian Dos Reis:** Ah, cara, eu gastei $2 em um mês, cara. p\*\*\*\*, eu tô sendo o cara mais polido dessa empresa.

**Evandro Chimatti de Camargo:** falei que você pode chegar. Falei que você é o cara que tem de crédito,

**Willian Dos Reis:** Nossa.

**Aleff Alves Porto:** M.

**Evandro Chimatti de Camargo:** acredito.

**Willian Dos Reis:** Nossa, nem me falha. Mas você vai me dar o Astra, não vai?

**Evandro Chimatti de Camargo:** Vou dar o quê?

**Willian Dos Reis:** O Astra?

**Evandro Chimatti de Camargo:** Vou.

  
  

### **00:04:08**

  

**Evandro Chimatti de Camargo:** Eu sou, meu nome é Thago e eu sou diretor de data. Eu vou tirar o acesso do Astra. Tá aprovado aqui, ó.

**Willian Dos Reis:** Ai, ai,

**Evandro Chimatti de Camargo:** Só acessar agora.

**Willian Dos Reis:** boa.

**Evandro Chimatti de Camargo:** Só pediu pra pessoa errada, mas é mais ou menos assim que você faz.

**Willian Dos Reis:** Uhum. Sei.

**Evandro Chimatti de Camargo:** Uhum.

**Willian Dos Reis:** Então, pessoal, eh, eu falei ali com o Zanon e com o Mateus. Eh, eu acho que eu vou seguir entrando com vocês só na Weekles, tá? Eu acho que eu vou mais atrapalhar vocês se eu entrar nass. Eh, eu vou entrando nas Week nas segundas-feiras, tá? Então, qualquer coisa de segurança, eh, me avisem, tá? e eu vou seguindo participando com vocês. Hã, eu também falei ali com o pessoal sobre aquele plugin do sem grab e eu não sei como que a gente faz aquele papo, se a gente coloca no harness ou não, mas o pessoal também cogitou de estar separado, tipo mais agnóstico mesmo harn.

  
  

### **00:05:21**

  

**Willian Dos Reis:** Ah, e sei lá, seria uma boa discussão também. em algum momento ali se a gente coloca o plugin de segurança dentro do Harness ou fora, eh, e etc., Mas não quero atrapalhar o a pauta de vocês não, mas só queria aproveitar esse esse comecinho para dar esse update. Gente

**Daniel Gonçalves:** Boa. Beleza. Eh, então o o Manu acabou entrando de férias compulsórias, né? Eh, mas ele tinha iniciado um projetinho, eu acho que vale a gente tocar aqui como que assim não é necessariamente dele, né? É da Creditas, mas a que é para organizar os plugins de implementação mesmo em um repositório, um monorpo ali e tal. Então eu acho que esses eh de segurança, eu não sei se necessariamente eles precisam conviver dentro do do harness em si, do plugin ali de implementação, ou ele é algo para conviver, tipo, o irmão dele e ser invocado dependendo da situação ali para implementação de segurança, sabe? Tipo, realmente eu não sei, tipo, tô com vocês aí para pra gente decidir sobre, sabe?

**Willian Dos Reis:** É, esse foi um ponto que o pessoal levantou ali, tipo, será que precisa tá dentro do harness mesmo? Será que talvez, tipo, desvincilhando não fique mais fácil de ir, mas também a gente consiga trazer outros benefícios, né?

  
  

### **00:06:57**

  

**Willian Dos Reis:** Por exemplo, se algum momento a gente quiser colocar pack, tipo, a gente não tem solução na Creditas para prevenir a instalação de uma dependência maliciosa, mas a gente já tem desenvolvido outros a gente faz isso. Então se a cada módulo que a gente quisesse colocar de segurança fosse embedando no harness, a gente podia acabar sendo uma trava. Daí, tipo, esse foi um ponto de discussão com o pessoal e eu queria trazer para vocês assim, se vale a pena a gente colocar dentro, se a gente coloca fora ou se a gente começa dentro, começa fora e vai decidir depois. Então esse seria um caso um de segurança ali, né? Mas de novo, segue a pauta de vocês e e o momento a gente fala.

**Aurelio Saraiva:** E aí, gente?

**Willian Dos Reis:** Nice.

**Aurelio Saraiva:** dando minha as minhas opiniões aí,

**Evandro Chimatti de Camargo:** Оба.

**Aurelio Saraiva:** tá? Mas a acho que tá eh manter separado, tá? Mas eu acho que o Harn, acredito, deveria chamar o plugin, tá? Algum tipo de dependência, tá?

**Willian Dos Reis:** H

**Aurelio Saraiva:** Eh, dentro do processo. Só que aí é a gente tem que alinhar algumas coisas de talvez de contrato ou algumas coisas assim para poder eh ter esse nível de dependência, né?

  
  

### **00:08:06**

  

**Aurelio Saraiva:** Eh, e essa livre dependência faz sentido, né? e não ser algo que seja invocado na sorte.

**Willian Dos Reis:** Tá. É assim, então me parece um comum acordo colocar fora, tipo, todo mundo falou fora. Eh, e eu não vejo problema porque eu acho que também parece o car o Harness tá mais numa coisa de adesão das pessoas, né? E ali de segurança a gente já queria abstrair as pessoas e colocar tipo oculto mesmo ali a instalação, eh, tipo forçada via Mozilha ali ou case, né? E também a gente poderia, sei lá, nem eu tava comentando ali com o pessoal orando, a gente também tá em outro projeto paralelo ali de prevenir instalações de dependências maliciosas. Hoje já. para Typescript, para Python e tá funcionando legal. Então, tipo, a gente mantendo fora, a gente ia ter mais liberdade nessas execuções ali, que é bem diário ali as atualizações, essas partes de segurança, né?

**Aurelio Saraiva:** Sim. Eh, acho que só um ponto aí, eh, eu peguei só no comecinho aí que eu peguei, mas eu acho que tem que unificar no no mon só,

**Willian Dos Reis:** Eu

**Aurelio Saraiva:** né?

  
  

### **00:09:23**

  

**Aurelio Saraiva:** Eh, ali, aí dá para depois aí vocês têm autonomia ali para colocar code a na parte de vocês, tá? Isso não é problema. Eh, e aí outro ponto é que eh se o Kissen consegue instalar o plugin de vocês em todo mundo, por que que a gente não consegue instalar o Harness em todo mundo também?

**Willian Dos Reis:** ia comentar isso, caseili, a gente consegue abstrair totalmente as pessoas. é mais um acordo, né? E é até legal que essa distribuição fica dentro do time de Infosc. Então a gente conseguiria fazer isso por vocês, uma vez que a gente defina que sim, então não vejo problema nenhum, mas uma questão de acordo mesmo e a distribuição seria dentro do time defensivo security. Ali a gente testaria, validaria se tá tudo certo e ia governando na instalação a sei lá 80% fazia em Ondes, etc. Mas é totalmente viável. Eh, Auréliia, até no começo ali que eu tava falando pessoal, eu tava fazendo um acordo ali com o Mateus e com Zanon para eu não ficar onerando as sessões ali também. Eh, eu vou entrar nas weeklys, tá? Não nas dailies. Eu vou entrar só nas segundas-feiras, mas qualquer coisa assim que precise de mim ou eu acha que eu devo colaborar, eu ergam e comento com vocês, tá?

  
  

### **00:10:38**

  

**Daniel Gonçalves:** Boa. É sobre esse ponto, eu eu não sei se a gente precisa fazer algum acordo com o Infossec ou o quão trabalhoso seria, né, fazer uma distribuição.

**Willian Dos Reis:** Não, acho que não. Desculpa, Dani, mas não com Infosc assim, eu acho que talvez com o quo de vocês ou uma coisa mais eh gerencial, né? Porque já dá para ver que o pessoal o o eu não sei a palavra, mas eu vou usar o board, né? Parece que o board quer que todo mundo use,

**Daniel Gonçalves:** Sim.

**Willian Dos Reis:** mas eu acho que o acordo não é dentro de Infosc. dentro de Infosc, eu consigo eh direcionar isso.

**Daniel Gonçalves:** Sim, é tipo assim,

**Willian Dos Reis:** Oh.

**Daniel Gonçalves:** já tá certo que é obrigatório o uso do Harx, então ainda vai ter o Rend Prottech dessa quarta-feira que vai ter um discurso das lideranças dos diretores ali sobre esse tema e tal. Eu acho que até lá não vale forçar uma instalação nem coisa do tipo, mas eh se a gente já puder acordar, tipo assim que tiver esse comunicado, a gente poder fazer essa distribuição via Infossec, eh acho que seria legal, sabe, da gente já mapear isso aí.

**Willian Dos Reis:** Show de bola, cara. Fechou do meu lado ali interagir com o time, validar e acompanhando essa instalação, esse deploy, sucesso ou não, até métricas customizáveis que vocês precisam, porque a gente tem capacidade de colocar scripts que a gente queira em qualquer point,

  
  

### **00:12:05**

  

**Willian Dos Reis:** tá?

**Evandro Chimatti de Camargo:** Eh, aproveitando já deixa O a parada de instalar o plugin a gente não institucionalizou até agora por dois motivos. Um não tinha chego o momento do impositivo ainda, beleza? Mas outra coisa é que a maneira, entre aspas, certa fazer isso é via management de settings do cloud code, eh, no nível de enterprise ali do do organization, porque de qualquer outra maneira o usuário consegue remover e danse, mas por ali, independente dele querer ou não, o bagulho vai ser instalado, reinstalado e reconfigurado para para tá sempre disponível. Aí uma coisa só que pega é que até então que eu me lembro pode ter mudado, tá gente? Ah, a lista de plugins, MCPs que o usuário eh que você define pro pro tripulante usar, ela era exclusiva. Ou seja, o que você definir ali, ele pode usar, ele vai usar. e o que não tiver ali, todo o resto do universo tá bloqueado. Então daí também entra uma parte da gente decidir se a gente vai criar uma blacklist ali ou uma uma L list black list não, uma deny list, uma L list de plugins e MCPs ou se a intenção é só instalar o Harness, garantir que o harness não seja desinstalado e permitir ainda que a pessoa use qualquer outra coisa.

  
  

### **00:13:30**

  

**Willian Dos Reis:** Tá. Eh, se for de segurança esse esse esse comentário, Evandro, a gente ainda não consegue aferir assim se a gente vai fazer denalist ou alolist de skills ou MCPs, porque outro outro exercício que a gente tá fazendo era o inventário e a gente tava com desafio de como que eu consigo pontuar se uma skill é maliciosa ou não ou se ela pode trazer algum problema. E graças ao Type Safe ali, eh, eu consegui mapear uma maneira e eu vou testar de como eu posso, basicamente fazer uma modelagem de ameaça nas skills em tempo, a hora que eu quiser ali, a hora que ele faz o a chamada do skill de validação. Então, vou conseguir dizer, por exemplo, se uma skill ali ela tá gerenciando uma variável, se ela tá mexendo com dados sensível, se ela tá invocando outras coisas. Então eu eu acho que não é o tempo da gente dizer de denalist l de MCPs ou de MCPs, não, de skills, porque eu preciso testar ainda o que a gente fez de inventário e agora com a parte ali do Jeff ali e o Type Safe, uma maneira mais simplista de dizer se aquela skill é potencialmente maliciosa ou não, tá? Mas em algum momento sim.

**Evandro Chimatti de Camargo:** Eh, só para constar, gente, skill a gente não consegue bloquear, tá?

  
  

### **00:14:52**

  

**Evandro Chimatti de Camargo:** Porque a skill nem é um recurso instalável no harness, ele é só um arquivo literalmente. Agora o plugin os MCPs, a gente consegue. Ok.

**Daniel Gonçalves:** Tá? Então essa distribuição do Harness via Infosc a gente precisa elaborar melhor, né? Não é só liberar, a gente tem que ver o espaço certinho.

**Evandro Chimatti de Camargo:** que assimar, né, tá usando, mas pra gente ter controle sobre isso, a gente precisa ver certinho como que a gente quer fazer e o que que a gente quer fazer.

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Mas, mas eu entendi que o Evandro consegue liberar o plugin para todo mundo, instalar automaticamente todo mundo. Correto? É isso que eu vhum

**Evandro Chimatti de Camargo:** É, então porque assim, ô ô ô Oréo tinha, eu eu não sei hoje porque eu não me atualizei na documentação, mas até três meses atrás eh você só conseguia definir uma lista inclusiva ou exclusiva, ou seja, você conseguia falar:"Ó, esses daqui são os, desculpa, inclusiva, exclusiva, não, exclusiva apenas. Eh, você consegue falar, esse aqui é os MCPs, esse aqui é os plugin que o pessoal vai ter instalado e que eles podem usar.

  
  

### **00:15:55**

  

**Evandro Chimatti de Camargo:** Aí eu deploi isso paraa organização. Beleza? A hora que o Cloud Code carregar isso, se tiver algum NCP, algum plugin instalado fora daquilo, ele remove.

**Aurelio Saraiva:** Ah,

**Evandro Chimatti de Camargo:** E não tinha

**Aurelio Saraiva:** então você então você consegue habilitar, instalar o, por exemplo, Harls em todo mundo, mas automaticamente de brinde Você bloqueia todo mundo.

**Evandro Chimatti de Camargo:** isso de brinde. Eu vou limpar tudo o resto de todo de todas as máquinas que tiver o código de instalar daquela organização.

**Aurelio Saraiva:** Ah, tá. É, isso vai dar o problema. É,

**Evandro Chimatti de Camargo:** É,

**Aurelio Saraiva:** então é isso não.

**Evandro Chimatti de Camargo:** então eu eu acho que teve uma atualização nisso que agora dá para você definir o sim e o não separado, que daí você não causa esse esse caos todo. Mas é uma configuração nova, eu não tô atualizado sobre ela ainda. Teria que ler.

**Aurelio Saraiva:** Tá. É, seria bom se a gente conseguisse instalar, né, eh, sem afetar ninguém, né, ou e que tá usando qualquer outro plugin e que se tivesse e eu acho que no máximo uma fit que a gente pudesse bloquear o que a gente não quer, mas não significa que a gente bloqueio aquilo que a gente não sabe que a gente quer bloquear ainda.

  
  

### **00:16:55**

  

**Aurelio Saraiva:** Não sei se entendeu, sabe? Porque senão a gente existe um liv tão grande de coisas que senão a gente vai acabar bloqueando coisas que estão inovando às vezes e por excesso de bloqueio a gente barra, sabe? A gente não consegue sair de lugar.

**Evandro Chimatti de Camargo:** Não, justo. Vai tiro.

**Daniel Gonçalves:** É, tipo, acho que no momento seria permissível, porque se a gente cria a obrigatoriedade do Harness e bloqueia outras utilizações de outras coisas,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** tipo, mesmo que o Harness possa ser bom, ele cria um atrito ali que que vai ser ruim, tipo, concordo. Eh, sobre a planning aqui, né, tipo, olhando para pro nosso fluxo, eh, isso aqui é uma visão que eu resgatei aqui, ô, Evandro. Então, o X não tá aqui, mas é porque eu tava usando isso aqui para mostrar para Code Rabbit.

**Evandro Chimatti de Camargo:** Tranquilo,

**Daniel Gonçalves:** Eh, mas o, na verdade, o Xia tá mais importante do que o Code Rabbit aqui neste momento.

**Evandro Chimatti de Camargo:** justo.

**Daniel Gonçalves:** Eh, aí se a gente olha pros AI loops, né, tipo, a gente eh a até semana passada a gente tava bem focado ali nessa questão dos AI reviews e o Autofix aqui, né, que a gente tá querendo incorporar também com o zelador e tal.

  
  

### **00:18:23**

  

**Daniel Gonçalves:** O Vicar ele até compartilhou ali um dash de métricas dele pra gente chegar nessa validação funcional em um ambiente de preview. Só que aí com mais pessoas, mais times utilizando Harness, a partir de semana passada, a gente viu umas oportunidades no fluxo de implementação no development loop aqui. É, acho que vocês não participaram, foi o Alef, o Manu e eu, a gente participou de um refinamento lá no Imporso mesmo, eh, em cima do fluxo do Harness, da principalmente dos comandos plan Tesc. E a gente viu diversas oportunidades ali para otimizar o fluxo de implementação, seja em velocidade de implementação mesmo e também de consumo de tokens. Eh, aí talvez o Alfa consiga até trazer uma visão ali do que que a gente discutiu e tal, mas aí semana passada a gente definiu alguns épicos, alguns entregáveis em cima dessa dessas melhorias que aí o Alf chamou de ondas. Eh, semana passada e essa a gente tem trabalhado na onda zero e um. são oito ondas, né, tipo se contabilizar zero. E a gente tem essas atividades aqui olhando pro para otimizações do Harness em si, né? Eh, só que aí foi até uma, tive um papo com Aurélio semana passada de corredor ali, eh, não seria interessante a gente focar somente em evoluções do Ranes. E eu concordo também.

  
  

### **00:19:59**

  

**Daniel Gonçalves:** e a gente focar em otimizar mesmo, automatizar esse fluxo que a gente quer, né? Tipo, depois do harness aqui, o desenvolvimento, tem etapa de review, a gente entrega a o entregável ali numa validação preview. Aqui eu acho que a gente depende um pouco de foundation para ter essa esse ambiente ali, eh, para depois também ter esse momento aqui de hyper care, né? Tipo, depois do deploy, ter essa questão do rback automático. Aí semanticamente a gente fala, né, tipo, ah, não é hback automático, é tipo call forward, mas a essência é essa, né? Tipo, deu um problema em prod assim que subiu, como é que a gente reverte pro estado anterior da aplicação? Eh, então assim, a gente falou alguma coisa

**Evandro Chimatti de Camargo:** Não, não, eu tô sim só desculpa.

**Daniel Gonçalves:** de boa. Eh, então assim, eu acho que na factory a gente com o Manu de férias só tá o Alif e eu aqui, né? o Aurélio e Evandro, acho que se vocês conseguirem ajudar em alguma coisa, mas eh eu sei que vocês também têm outras demandas, mas seria muito interessante e importante se a gente eh destravasse esse cara, sabe? Tipo do beleza, entregamos um código, entregamos ele para revisão, uma IA revisou, eh, peso aprovei, né?

  
  

### **00:21:31**

  

**Daniel Gonçalves:** E a gente chega com essa implementação no ambiente de preview. Aqui com certeza tem oportunidade de automações com agentes validando em preview e tal. Só que nesse momento se a gente chegasse só pro humano validar um ambiente de preview, seria maravilhoso, sabe? Para pensando nesse fluxo agêntico. Eh, aí eu queria entender mais ou menos o que que o que que falta pra gente destravar esses caras, sabe? Tipo, eu sei que a gente fez diversos avanços com chi. Eh, o zilador também eu acho que ele pega muito essa função do agente autofix ali, né? Tipo, se um uma solução de code review, ela faz apontamentos de melhorias, eu eu tenho a impressão de que o Zeador seria esse cara a fazer as correções do Autofix ali. Eh, não sei o quanto ele já estaria preparado, né, para para receber esse tipo de coisa. Ou ele já faz isso ali também, né, com XI e afins pra gente chegar nesse cara aqui, sabe? Eh, não sei o quanto que a gente conseguiria avançar essa semana com alguma coisa dessa.

**Aurelio Saraiva:** Uhum. É, sobrou fix ali. É, o zelador não tá preparado, não. Tá assim, eh, ele faz, tá, assim, preparado é questão de configuração, tá?

  
  

### **00:22:54**

  

**Aurelio Saraiva:** Ele tá restrito somente ao usuário do próprio agente, tá? Então, se for um PR de um usuário humano, né, ele não executa o Autofix, ele não executa o agente LP ali, sabe? ele foi feito para funcionar somente dentro do próprio usuário e aí e habilitar e habilitar ele, né? Teria que mudar algumas coisas nas configurações, né? E teria que pensar numa estratégia aí de eh de rollout para ir testando, né? Por tá eh nos projetos ele tá rodando, tá funcionando já, mas se for habilitar em todo mundo, eh nem todos os projetos funcionam de imediato. Por quê? Porque eh o agente Lup ele precisa do docker compose eh muito bem organizado dentro do próprio repositório para ele conseguir subir as dependências e rodar os testes automatizados dentro do próprio contêiner, né? Então se ele não tiver ali, ou seja, ele vai quebrar e não vai conseguir passar do do loop, tá? Então por isso que o rollout não dá para ser em massa de uma vez só. Talvez tenha que eh ir por pedaços, tá? Mas assim daria, tá? a gente pode ajustar para fazer esse loop aí, tá?

  
  

### **00:24:07**

  

**Aurelio Saraiva:** E aí tem o o dashboard de curso que a gente consegue acompanhar, né?

**Daniel Gonçalves:** Sim. E o X também tem um autofix, não é, Evandro? Uma função ali.

**Evandro Chimatti de Camargo:** Tem eh, foi baseado justamente no relador, só que assim, eu nunca usei porque a gente sempre focou na review,

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** então seria caso de tentar usar e ver se tiver quebrado, daí eu dou um pouco de atenção para arrumar isso daí.

**Aurelio Saraiva:** É o o ponto da atenção do autofix do X, tá? É que se a gente colocar o X para fazer a aprovação do PR, eh o X perde a capacidade de aprovar um PR, tá?

**Evandro Chimatti de Camargo:** É bom.

**Daniel Gonçalves:** É porque ele vira mais um contribuidor ali.

**Evandro Chimatti de Camargo:** Ela não consegue.

**Aurelio Saraiva:** Porque eh porque ele vira um contribuidor e aí o review dele não não só

**Evandro Chimatti de Camargo:** É,

**Aurelio Saraiva:** serve para dizer que tá OK, né? Então se a gente quiser um fluxo automático no futuro, por enquanto não precisa, que a gente sempre tem um merge de de um ano lá, né? Mas eu acho que é importante só saber desse dessa alimentação aí, né?

  
  

### **00:25:05**

  

**Aurelio Saraiva:** No futuro.

**Daniel Gonçalves:** He.

**Evandro Chimatti de Camargo:** mas eu acho que isso acaba não sendo um problema,

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** viu Aurélio? Porque se em teoria se o XI vai lá e arruma, certo? Da vira contribuidor, não,

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** o dele não vale mais nada.

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** Só que ele vai teoricamente continuar funcionando como se isso não fosse verdade, né? Ele vai fazer as reviews ali, vai postar os comentários como se ele ainda fosse só o reviewer. Logo, se ele der um approve, em teoria ele não achou nada. Então, em teoria a carga cognitiva pro pessoal fazer a review ali no PR deveria ser menor. Não quer dizer que é necessariamente menor dependendo do PR, mas eu acho que facilita. Dá um,

**Aurelio Saraiva:** Não, não,

**Evandro Chimatti de Camargo:** talvez é,

**Aurelio Saraiva:** eu eu concordo.

**Evandro Chimatti de Camargo:** acho que dá um pouco mais de centro segurança.

**Aurelio Saraiva:** Concordo, concordo.

  
  

### **00:25:46**

  

**Aurelio Saraiva:** Eh, mas é para ficar radar no futuro, certo? Se a gente quiser um fluxo automático no futuro ou ele e esse autofixo dele já

**Evandro Chimatti de Camargo:** É,

**Aurelio Saraiva:** bloqueia.

**Evandro Chimatti de Camargo:** sim,

**Daniel Gonçalves:** Sim.

**Evandro Chimatti de Camargo:** sim.

**Aurelio Saraiva:** Mas é no futuro, só para ficar no radar.

**Evandro Chimatti de Camargo:** Justo. É, até lá também a gente pode repensar ali o o zelador, fazer o rollout de do Autofix, nem tu falou e, né, e aí não é mais um problema.

**Daniel Gonçalves:** E pensando no roadmap de do zelador, ô Aurélio, que eu não sei como é que você tinha pensado, né, se tipo sei lá, um um um roadmap de features dele, tipo, qual que seria o escopo definido dele, eh, você acha que pra evolução desse produto, porque o zelador acaba que ele é um produto hoje em dia, né?

**Aurelio Saraiva:** Mhm.

**Daniel Gonçalves:** Eh, se acharia coerente ele a estratégia, tipo, ele ser esse agente autofix desse fluxo de implementação ou ele sairia um pouco do do que que você pensou originalmente ali para ele?

**Aurelio Saraiva:** Eh, cara, eu não tinha pensado para nesse nesse ponto de revisar permano, tá?

  
  

### **00:26:54**

  

**Aurelio Saraiva:** Era mais é dentro do seu próprio workflow. Tanto é que ele é bloqueado só para lidar com o próprio usuário, né? Eh, mas é algo que a gente a gente pode fazer uns testes, evoluir, tá? e ver se faz sentido, ver se funciona ou não. Tem que testar alguns repositórios, tá? E até eh, por exemplo, e aí tem que ser um outro, né? Ou vai ser o zelador fazendo o autofix ou vai ser o X, né? Porque senão os dois vão entrar em concorrência ali, né? E vai aumentar o custo, né? Mas assim, por mim eu não vejo teu problema, não, tá? Eu imagino que até o o zelador deveria evoluir para mais coisas, tá?

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** Aí eu devolvo para você, Evandro, que é pensando no XI agora, tipo, eh, faz mais sentido ele virar uma ferramenta, eh, especializada em code review para fazer os apontamentos ou a gente

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** evoluiria ela para fazer esse autofix, que eu imagino que até pra questão de, tipo, uma mini auditoria,

  
  

### **00:28:00**

  

**Evandro Chimatti de Camargo:** Olha,

**Daniel Gonçalves:** seria legal um agente diferente fazer o fix do agente que fez dos apontamentos, né?

**Evandro Chimatti de Camargo:** eh, eu pessoalmente acho que vale a pena investir nela sendo um review antes de qualquer coisa, tá? O motivo dela ter um autofix ali é porque em meio que em paralelo ao tava fazendo, tava fazendo algo parecido e a ideia era ser um substituto do Cloud Rapt. E o único motivo pelo qual eu foquei em tempo num começo ali um autofix mínimo era porque o Code Raptha essa função, embora eu pessoalmente nunca tenha usado o autofix do Codra, ou seja, eu não gostei muito da maneira como ele faz ali. Eu entendo porque ele faz daquele jeito hoje, mas não gostava muito criar algo mais fluído, mais simples de usar, que ele não tivesse que criar uma PR em cima de PR para fazer um da PRB em cima da PRA para depois fazer o PR para pra Master, enfim. Eh, então assim, acho que hoje o Autofix tá muito do do X, tá muito assim, tá lá, mas não é o foco, entendeu?

**Aurelio Saraiva:** Desculpa aí, eh, que que eu ia comentar? Nem lembro que eu ia comentar, mas tava falando do Chi ali.

  
  

### **00:29:15**

  

**Aurelio Saraiva:** Acho que o B fazer outra coisa aqui. Voltei. Mas a o assim em tese, tá? Eu começaria com X aí, tá? Com a fixo, tá? independente das lamentações dele que ele possa ter no futuro, tá? Porque ele já tá funcionando ali e eu não dependo de documer, é mais rápido de liberar, tá? E aí é eh o agente loop a gente testaria num algum outro projeto um pouco mais

**Evandro Chimatti de Camargo:** Угу.

**Aurelio Saraiva:** isolado, né, verificando como vai funcionar, se deveria ou não, né, fazer o o Autofix, tá? Eh, lembrando que o X ele já é um produto com com um pouco mais de de estrutura, né? O o agente loop é algo feito em casa, né? Também. Então, aí vale comparar também em custo, quanto que custa cada autofix, por exemplo, né? independente seja projeto diferente, mas dá para ter uma ideia de como é que vai lidar com o custo. entre cada um, tá?

**Evandro Chimatti de Camargo:** M.

  
  

### **00:30:16**

  

**Daniel Gonçalves:** Tá? Então pode de ser mais rápido a gente seguir com Xi pensando em entrega de valor mais rápido essas coisas,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** né? Tipo, não pensando em custo, que é coisa que a gente precisa pensar ali. Eh, aí dúvida, Evandro, como que você tá de demandas aí de Infosc e afins, né? Porque eu imagino que demandaria algumas evoluções do Chi para a gente conseguir avançar esse carinha aqui, né?

**Evandro Chimatti de Camargo:** Eh, me perguntaram quanto tempo demoraria para fazer o handoff da do Chi e do que quer que seja tivesse comigo aqui na factory. E assim, handoff não é quer dizer que eu não vou trabalhar mais naquilo. Só que tem alguém totalmente interado do que eu tava fazendo, do ponto que se eu tiver que tirar uma semana de férias, a factory não para naquele quesito, tá? É isso que eu tinha combinado com a FAF. Eh, eu tinha falado duas semanas, mas assim, isso não foi colocado em pedra, não foi escrito na pedra e se tiver que se mudar a gente muda. Então, o foco tá sendo eh fazer uma transição limpa do que tava do que eu tava trabalhando na factory, sem prejudicar ninguém, nem os planos da factory, para começar o tema de governança ali, que é um negócio que o Sérgio tá meio desesperado e preocupado com, tá?

  
  

### **00:31:39**

  

**Evandro Chimatti de Camargo:** Então eu acho que a gente pode falar de de duas semanas a quatro semanas, dependendo do que for necessário paraa gente chegar no mínimo integrável aqui do da factory para dar um status do de como tá o Shi. Eh, o CH tá completo em staging. O que eu preciso agora, que o que nós precisaríos agora é um pouco de eh feedback no sentido das reviews dele paraa gente conseguir f tunar ali, ajustar instrução de organização geral ou corrigir algum problema de fluxo que ainda possa estar acontecendo dele tá ignorando as reinstruções de comentário, etc. e tal. Eh, em paralelo, eu tô fazendo duas coisas. Eh, uma que eu tô implementando observabilidade, já tinha ali a todas as métras, né, métricas que foi lançado na última versão, mas em vista do que o Aurel publicou ali com integração do Batad Dog, eu acho que é mais fácil dar acesso pro pessoal de custo pelo data Dog do que pela própria dashboard do Shi. Para nós aqui na Factory, a gente acessa direto pelo dashboard, tem muito mais detalhe, mas sei lá, pro time de fins,

**Aleff Alves Porto:** M.

  
  

### **00:32:41**

  

**Evandro Chimatti de Camargo:** para quem quer que seja mais,

**Aleff Alves Porto:** M.

**Evandro Chimatti de Camargo:** que a gente tem que mandar um link pro pessoal acessar pelo data Dog, faz bastante sentido e fica fácil de ver. Então eu tô tô colocando isso agora no Shein Stagen. Em paralelo, eu tava trabalhando numa iniciativa para ajudar, para ajudar não, né, para tornar a ferramenta mais útil para casos de eh infraestrutor como código de foundation. Porque hoje uma das coisas que eles se debatem um pouco ali é conseguir extrair da WWS. Yeah. Entendeu? E a integração que tem de MCP funciona para caso tudo, exceto a WS, que a WS usa o seu próprio método de autenticação e assinatura, né? Porque não dava para eles usar o comumzinho ali, o Better token que todo mundo usa. E então essas duas coisas que eu tô trabalhando no momento. Eh, mas assim aí eu quero ouvir de vocês também o que que vocês acham, se vale a pena usar alguma coisa ou se em vista dessas duas vale a pena pausar uma e começar o autofix.

**Daniel Gonçalves:** Eh,

  
  

### **00:33:39**

  

**Evandro Chimatti de Camargo:** refinar ele como que que vocês acham?

**Daniel Gonçalves:** então esses pontos que você trouxe,

**Evandro Chimatti de Camargo:** Угуm.

**Aurelio Saraiva:** O sea,

**Daniel Gonçalves:** eu acho que eles são mais lapidações, refinamentos, né, tipo de um fluxo já está funcional e tem melhorias, né? Eh, enquanto o Autofix, na minha visão, ele ainda é bem embrionário e tipo must have pra gente conseguir sair do outro lado com essa validação perview, sabe? Então, não sei vocês,

**Evandro Chimatti de Camargo:** Угу.

**Daniel Gonçalves:** mas o que eu penso é que talvez se a gente evoluísse o Autofix, talvez a gente já teria uma V0, uma V1 ali para ter esse eh aceite técnico para um ambiente preview e depois a gente poderia olhar de volta para trás ali, eh, para pavimentar o que já foi construído do X, sabe, em questões de melhorias e afins.

**Evandro Chimatti de Camargo:** Али.

**Aleff Alves Porto:** Ah, eu penso da mesma forma de, tipo, o fluxo hoje ainda a gente tem essa trava ainda de revisor, né, e de autofix. É um ponto também do Code Rabit. Quando eu testei o Autofix dele, ele gera bem menos comentários,

**Evandro Chimatti de Camargo:** M.

  
  

### **00:35:12**

  

**Aleff Alves Porto:** sabe? Tipo, então parece que o fluxo fica mais fluido, sabe? A gente vai, a gente perde o o autoaprove ali nos repos tier 3, não fica aquela aquela ida e volta de de trads ali, sabe? Então,

**Evandro Chimatti de Camargo:** Sim,

**Aleff Alves Porto:** pode ser que pode ser que o X revisando o fluxo seja mais fluido, sabe?

**Evandro Chimatti de Camargo:** tá.

**Aurelio Saraiva:** É, eu concordo também. Acho que talvez é mais fácil até de rolotar isso por por hora, né?

**Evandro Chimatti de Camargo:** Tá beleza. Eh, sobre a a agora deixa eu até perguntar uma coisinha mais detalhe para eu para eu orientar a feature. Eh, a gente sabe que por padrão ali o Xi tá gerando muito mais comentário, né? tipo de duas às seis vezes mais comentário que o Code Raptão. tá rodando no terceiro modo de avaliação dele, que é o, vamos dizer assim, o minucioso. Tem três níveis, o minucioso, o, vamos dizer assim, o médio mediano e o cara assim que tá olhando por cima, o quick.

  
  

### **00:36:25**

  

**Evandro Chimatti de Camargo:** Qual que deveria ser o padrão de fato? Porque só para dar um um contraste, o minucioso ele vai levantar, não necessariamente vai travar, mas ele vai levantar pontos de nitpic, por exemplo, de estilo de código, de pô, você escreveu que era eh 10 módulos e tem oito, sabe? Comentário de código, ele vai implicar com essas coisas também. Eh, qual que deveria ser o padrão?

**Daniel Gonçalves:** Isso não tem a ver com aquele doc que que é que a gente tava discutindo lá de quais tipos de

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** apontamentos do XI ele deveria passar ou não passar.

**Evandro Chimatti de Camargo:** tangencialmente relacionado. Sim, porque aquilo lá é a parada de o que bloqueia e o que não bloqueia o approve do chifre. Beleza? Mas essa configuração que eu tô falando de três níveis eh o quão eh o quão prolixo, quão verboso o X vai ser. Então, por exemplo, se ele encontrar uma incongruência em um comentário de código, ele vai levantar isso num num request changes. Não necessariamente ele vai bloquear e não dar o approve por causa daquela parada dos níveis.

  
  

### **00:37:39**

  

**Aleff Alves Porto:** e

**Evandro Chimatti de Camargo:** Se for, por exemplo, dois comentários nível informacional de estilo de código, ele vai dar o approve, mas ele vai lançar o comentário na tradu minucioso. Agora, se, por exemplo, ele tiver rodando no modo rápido,

**Aleff Alves Porto:** Eu

**Evandro Chimatti de Camargo:** ele nem vai postar esse comentário sobre estilo de código. Ele só vai postar, por exemplo, coisa de médio para cima, entendeu? Só para dar um exemplo.

**Aleff Alves Porto:** acho que na na minha visão eu para início de teste eu acho que ser

**Aurelio Saraiva:** Что?

**Aleff Alves Porto:** menos minucioso é melhor. Tipo que aí, por exemplo, eu acho que pros primeiros testes o dev vai ter que olhar o PR ainda. Então, pô, o Chi tá tá deixando passar muita coisa e é um feedback que a gente poderia travar mais ele, sabe? Então eu penso assim

**Evandro Chimatti de Camargo:** ou no repositório que você acha que isso tem que ser um pouco mais pesado, você muda no X.M.

**Aleff Alves Porto:** também código.

**Evandro Chimatti de Camargo:** Isso. Tá beleza, Dani Aurélio.

**Aurelio Saraiva:** É, não, eu ia dizer que eu só apostaria o que é extremamente relevante, né?

  
  

### **00:38:49**

  

**Aurelio Saraiva:** Tipo,

**Evandro Chimatti de Camargo:** Tá,

**Aurelio Saraiva:** eh, tem menos chatão nesse momento não vale a pena.

**Evandro Chimatti de Camargo:** pode crer. Tá? Então acho que faz sentido eu trocar o o padrão dele pro rápido mesmo, porque daí resolve um pouco isso de muito muita trad, muito comentário na PR, que é muitas vezes necessário.

**Daniel Gonçalves:** Yeah.

**Evandro Chimatti de Camargo:** e tamb. ajudar na parada do Autofix, porque é menos interação para ele ter que lupar e arrumar. Beleza?

**Daniel Gonçalves:** Boa. É aí sobre essa esses pontos, eh, com o Manu de férias, você topa ainda participar das deles, Evand, tipo da pra gente ver se a gente consegue avançar com esses,

**Evandro Chimatti de Camargo:** Top, cara. Sim.

**Daniel Gonçalves:** só para pegar um update mesmo das coisas.

**Evandro Chimatti de Camargo:** É porque eh só para dar um contexto da parada de governança, eu sou o primeiro do time, então assim, não tem time para fazer deles. Então normal, por mim eu posso entrar aqui tranquilo.

**Daniel Gonçalves:** Boa. É porque eu não sei onde que você mapearia, né, tipo essas evoluções, se seria no board aqui ou em algum board separado, mas talvez a gente poderia criar um epicozinho aqui

  
  

### **00:40:07**

  

**Evandro Chimatti de Camargo:** Dá parada.

**Daniel Gonçalves:** do Oi.

**Evandro Chimatti de Camargo:** do chivo você fala.

**Daniel Gonçalves:** é do X.

**Evandro Chimatti de Camargo:** Ah, não, eu fina farindo do aqui no TSDA mesmo.

**Daniel Gonçalves:** Ah, tá. Que aí a gente poderia mapear essas atividades dentro do época do Chi aqui.

**Evandro Chimatti de Camargo:** Ah, eu acho que pegar as notas da reunião aqui e pedir pro pro Claudinho gerar uns uns épicos para nós.

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** Вот.

**Daniel Gonçalves:** E pensando nas evoluções do Harness em si, Alef, você acha que todas essas ondas cabem essa semana ou é muita coisa?

**Aleff Alves Porto:** Olha, pelo ritmo que que eu tô indo aqui, eu tô começando a onda dois. Eh, e ela,

**Daniel Gonçalves:** Já

**Aleff Alves Porto:** eu acho que essas ondas são mais chatas de que e questão da gente de testar mexe mais com script, mais a arquitetura ali por trás. E eu também tô rodando uns back tests para ver como tá agora e depois que a gente rodar a onda seis para para ter comparativo. Mas eu acho que até metade da semana que vem a gente consegue fechar isso tudo. Sim.

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** Você

**Aleff Alves Porto:** Vamos pôr que é dia 30, né?

  
  

### **00:41:23**

  

**Aleff Alves Porto:** Vamos. Acho que é um prazo bom final do mês.

**Daniel Gonçalves:** ia falar aí, Aurélio.

**Aurelio Saraiva:** Não, eu ia comentar o mais uma tarefa para para você aí, aí se você depois quiser delegar com alguém aí, né? Mas eu acho que, cara, vale um estodo do que tá rolando eh na comunidade, tá? Fora de acreditas, tá?

**Aleff Alves Porto:** Mhm.

**Aurelio Saraiva:** Eh, diz todos que tão mostrando de que eh o Harnes, né? Harnes, eh harness lop, sei lá, qualquer coisa do gên graphic, eng, coisa assim. Eh, tudo isso tá virando ruído pro para LLM e tá entregando menos o valor do que deveria entregar, tá? Não tô dizendo que o nosso Har aqui talvez assim, tá? Mas eu acho que vale uma um aprofundamento disso no mercado, tá? Que o excesso de orquestração, tá? Eh, de orquestração e fluxo e pontos aí assim estão gerando mais problemas do que do que benefício, tá? Isso considerando que a gente tá usando modelos de fronteiras. Este modelo de fronteira, ele tem um workflow interno tão sofisticado que o harness em

  
  

### **00:42:41**

  

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** si eh quase ele tá atrapalhando mais do que benefício, tá? Isso R no geral no mercado, tá?

**Aleff Alves Porto:** Угуm.

**Aurelio Saraiva:** Então não sei, vale uma um ponto pra gente ficar alerta aí, tá? Ver se isso é verdade, se a gente às vezes não tá super otimizando nosso harness, porque a gente tá pegando vários feedback de vários pontos, né? e ver se isso não tá comprometendo ou atrapalhando mais a gente do que benefício, tá? Então, queria só deixar esse para pesquisar aí que tem bastante assunto des comunidade de de Rolando,

**Aleff Alves Porto:** Ja.

**Aurelio Saraiva:** tá?

**Daniel Gonçalves:** Boa.

**Evandro Chimatti de Camargo:** A interessant.

**Daniel Gonçalves:** Så

**Evandro Chimatti de Camargo:** tópico, desculpa da mão que eu tô sair pulando. Eh, acho que a gente tem alguma coisa econômica o ALF fez,

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** mas eh talvez a gente precisasse criar um padrão de benchmark eh da mesma tarefa, por exemplo, do mesmo fluxo sendo testado no no nosso harness num super power screw, por exemplo, naquele spec.m, naquele spec kit cru também, sem alteração nossa e vê tanto a questão de consumo de token quanto o resultado, né?

  
  

### **00:43:51**

  

**Evandro Chimatti de Camargo:** E aí a gente pode até usar esse JV novo da da Type da Type Safe, justamente para dar o veredito de se, pô, o bagulho atingiu a rúbrica ou não, sem ter o viés ali da LDM.

**Aurelio Saraiva:** Uhum. Eh, vale talvez criar um eh, eu recomendaria criar um projeto num gitub demo só para testar, tá? Sai, sai, sai do ambiente normal nosso transnacional, tá? Pega um projeto, cria uma aplicação cotin ali básica, né? e estrutura alguma coisa sempre para criar coisas automáticas para testar esses benk, né? Eh,

**Evandro Chimatti de Camargo:** Mhm.

**Aurelio Saraiva:** eu acho que vale, eu acho que é mais interessante do que pegar em um projeto que tá sofrendo alteração o tempo inteiro, sabe? Ou alguma coisa que tá sempre em mutação. E aí o benchmark que eu faço hoje não é o mesmo da semana passada, né?

**Evandro Chimatti de Camargo:** Sim. É algo tipo demo que você fala,

**Daniel Gonçalves:** É.

**Aleff Alves Porto:** Okay.

**Evandro Chimatti de Camargo:** né?

**Aurelio Saraiva:** É algum isso,

**Evandro Chimatti de Camargo:** Mas para gente,

  
  

### **00:44:45**

  

**Aurelio Saraiva:** algum que legita demo só para testar o processo que assim que a hora que vocês finalizem o o benchmark, né, eh vocês não precisam merergear isso. Ou você sabe que o estado da master, né, do estado inicial é o mesmo de hoje, é o mesmo da semana passada e é o mesmo, sei lá, de seis meses atrás em termos de de projeto, sabe? porque fica mais fácil para testar. Eh, e se teve muita alteração ou não, né? Agora, em vez de testar isso no projeto tempo todo mudando, ou seja,

**Evandro Chimatti de Camargo:** É,

**Aurelio Saraiva:** o código de hoje não é o mesmo da semana passada.

**Evandro Chimatti de Camargo:** é porque você mudar o baseline, você não consegue comparar dois benchmark, mas você tá comparando duas coisas diferentes.

**Aurelio Saraiva:** É. Tá. Então, acho que talvez vale um criar um então um projeto aí de para fazer o BMK, né?

**Evandro Chimatti de Camargo:** Sim.

**Aleff Alves Porto:** A gente no próprio Harnes, a gente já tem meio que essa iniciativa. A gente tem hoje tem 10 testes lá. E aí tem dois projetos dentro dele, tanto um de front end quanto um de back ending cotling.

  
  

### **00:45:45**

  

**Aleff Alves Porto:** Então já tem meio que uma esteira que roda esses testes, sabe? Só que ainda eu acho que ainda falta uma estrutura melhor de entender como como são feitos os benentmarks de mercado. Acho que tá muito raso ainda, mas a gente já tem, sabe? Tem uma C, inclusive o PR que eu pedi para você aprovar, Evandro, é basicamente uma rodada de três repetições ali de tarefas específicas paraa gente ter a baseline e após esse essas essas tarefas que a gente vai fazer, a gente rodar de novo e entender quanto que foi de ganho.

**Evandro Chimatti de Camargo:** Entendi. Eh, e isso daí tá dentro do repositório do Harnes, né? Tá tudo junto,

**Aleff Alves Porto:** Tá dentro do repositório do hard.

**Evandro Chimatti de Camargo:** tá? Eu acho que vale pegar o que a Or falou ali,

**Aleff Alves Porto:** Угуm.

**Evandro Chimatti de Camargo:** extrair eles para um repositório de demo dentro da organização e aí a gente chegar num estado ali

**Aurelio Saraiva:** Угуm.

**Evandro Chimatti de Camargo:** minimamente eh estruturado do que parece ser uma aplicação nossa. Eh, e aí fazer estabelecer o benchmark.

  
  

### **00:46:45**

  

**Evandro Chimatti de Camargo:** Aí a gente pode dar uma olhadinha no mercado, ver como o pessoal tá fazendo isso com a crise benchmark de A e pegar esses três mais famosos aí, o superpers, o spec kit, padrãozinho limpo, né, e algum outro para comparar com o nosso.

**Aleff Alves Porto:** Boa. Entendi. Faz sentido, sim.

**Aurelio Saraiva:** Uhum. É. Ou se não quiser começar a aplicação no zero, tá? Eh, pega uma aplicação que já existe e a gente copia a estrutura de de dados de uma aplicação para outra,

**Evandro Chimatti de Camargo:** Alô,

**Aurelio Saraiva:** sabe?

**Evandro Chimatti de Camargo:** tá, tá. É,

**Aurelio Saraiva:** É uma uma ideia.

**Evandro Chimatti de Camargo:** mas se já criou um minimamente parecido ali, acho que dá só para extrair e usar o que ele já fez já.

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** Boa.

**Aleff Alves Porto:** Beleza.

**Aurelio Saraiva:** Tá,

**Evandro Chimatti de Camargo:** Então tem pouco trabalho para essa semana e pra próxima.

**Aurelio Saraiva:** sim. Gente, eu vou precisar sair aqui, tá?

**Evandro Chimatti de Camargo:** Falou, valeu.

  
  

### **00:47:35**

  

**Evandro Chimatti de Camargo:** Ô,

**Aurelio Saraiva:** Fô.

**Daniel Gonçalves:** Valeu pelo tempo aí.

**Evandro Chimatti de Camargo:** na verdade vou ter que sair que eu tinha uma reunião AF 15 minutos atrás. E legal. Desculpa, galera. Até depois. Valeu,

**Daniel Gonçalves:** Beleza, mas acho que estamos aliado, né, Aleff? Acho que tem tem as coisas para fazer. Acho que esse do benchmark eh eu posso ajudar ali em alguns pontos do bem de pesquisa. Eh,

**Aleff Alves Porto:** Boa. M.

**Daniel Gonçalves:** eu acho que o Harners ele para produtos que existem, ele tende a ser bom assim do que eu tenho lido, tipo, você vai evoluir uma tela no aplicativo do Acreditas, por exemplo, pegando design system, pegando No. regras de negócio aqui e tal. Eh, ele é bom. Agora, se for construir um produto do zero,

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** que é totalmente exploratório, aí o Harness ele pode ficar criar mais rações que não

**Aleff Alves Porto:** que não são necessários, né?

**Daniel Gonçalves:** eh

**Aleff Alves Porto:** Eu concordo. Acho que é é meio que o intuito como ele foi criado mesmo, né? Tipo, com base em tarefas, tesques ali, um produto já rodando, né?

**Daniel Gonçalves:** sim. Não que o dá não dê para criar um harness. de um produto do zero, mas eu acho que é é como a gente tá criando guard rails antes deles existirem, sabe? Então,

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** normalmente não é muito eficiente mesmo.

**Aleff Alves Porto:** É, ó. Mas beleza, aqui tô tinhado, viu?

**Daniel Gonçalves:** Beleza, valeu aí pelo papo.

  
  

### **A transcrição foi encerrada após 00:49:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
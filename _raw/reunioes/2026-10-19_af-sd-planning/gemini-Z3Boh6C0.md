# **ð Observações**  

 out. 19, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjEwMTlUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?usp=drive_web&tab=t.uyffmvlram6t) 

  
  

### **Resumo**

Reunião abordou governança de plugins, agentes de SDLC e metas para o Q4.  
  
**Governança de Plugins e SDLC**  
Discussão sobre o Harness e agentes de revisão como Xi e Zelador.  
  
**Metas e Fábrica Software**  
Alinhamento do development loop, preview e hypercare para dezembro do Q4.  
  
**Arquitetura e Agentes**  
Proposta de hospedar agentes em Cloudflare Workers com controle humano inicial.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Hospedagem de agentes em workers da Cloudflare** Foi proposta a hospedagem de agentes e execuções em workers da Cloudflare utilizando objetos duráveis, ficando pendente detalhamento do design de arquitetura.
  - **Definição de gates humanos no fluxo autônomo** A exigência de gates humanos em fluxos automatizados, como aprovações em Pull Requests, foi debatida sem definição final sobre o nível exato de automação autônoma.

  

## **Alinhada**

  - **Definição de escopo para preview e hypercare** O time alinhou utilizar a semana para definir o escopo mínimo dos ambientes de preview e hypercare.
  - **Evolução e integração do Harness no Zelador** O grupo concordou em evoluir o Harness para reduzir comandos em favor de skills e iniciar a integração do agente Zelador com o Harness para centralizar o ciclo de vida e a execução de testes.

  
  

### **Próximas etapas**

  - \[Aleff Alves Porto\] Revisar PRs Autofix: Avaliar os pull requests abertos utilizando a ferramenta Autofix para gerar evidencias de funcionamento.
  - \[Aleff Alves Porto\] Ajustar revisão automática: Modificar a configuração de quantidade de revisões para permitir autoaprovacão de PRs pequenos de forma dinâmica.
  - \[Manoel Jose De Freitas Neto, Daniel Gonçalves, Aleff Alves Porto\] Apresentar Qi: Preparar e apresentar a ferramenta Qi e o fluxo de desenvolvimento com Harness para os embaixadores na quarta-feira.
  - \[Manoel Jose De Freitas Neto\] Desenhar fluxo factory: Criar o desenho detalhado do fluxo da fabrica de software com base nas iniciativas discutidas.
  - \[Mateus Teixeira Castro\] Definir escopo Preview: Estruturar o escopo mínimo funcional para o ambiente de preview em ambientes de desenvolvimento agêntico.
  - \[Manoel Jose De Freitas Neto\] Definir escopo Hypercare: Estruturar o escopo mínimo funcional para a etapa de Hypercare, incluindo os requisitos de observabilidade.
  - \[Mateus Teixeira Castro\] Estudar Ambiente Preview: Realizar um estudo sobre o ambiente de preview e o Hyperc para preparar a discussão de refinamento.
  - \[Aleff Alves Porto\] Compartilhar Documento Spike: Localizar o documento de validação técnica no Confluence e disponibilizar o link no canal da equipe.
  - \[Manoel Jose De Freitas Neto\] Refinar Arquitetura Factory: Elaborar e aprimorar o desenho da arquitetura para o fluxo da fábrica de software. Apresentar essa proposta atualizada para o grupo posteriormente.
  - \[Manoel Jose De Freitas Neto\] Corrigir Configurações Harness: Ajustar as configurações do Harness em cada repositório e remover os artefatos temporários gerados.

  
  

### **Detalhes**

**Problemas com Aprovação de Pull Request e Issues Fechadas**: Daniel Gonçalves relatou a dificuldade em realizar o merge de um PR aprovado, e Manoel Jose De Freitas Neto explicou que o bot do PRA bloqueou a ação porque a issue (ISO) associada estava fechada ou cancelada ([00:00:41](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.igzkmzwgqot4)). Daniel Gonçalves esclareceu que havia movido a issue para o estado "done" após trabalhos prévios, gerando confusão sobre o status de aprovação ([00:01:59](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.zacrkp5c8z30)).

-----

**Visão Geral do Produto Harness e Governança de Plugins**: Mateus Teixeira Castro buscou entender o funcionamento do agente Ki e da ferramenta Harness ([00:05:30](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.9h1suelc6tjx)). Manoel Jose De Freitas Neto explicou que o Harness é um plugin de IDEs e que a governança é feita através do repositório central "Creditas Plugin Oficial", um monorepo que exige que plugins internos ou externos nasçam ali conforme uma ADR ([00:06:22](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.8vizubq2p8q2)). A inclusão de plugins externos fora desse repositório oficial ainda é tratada como uma zona cinzenta em debate pela equipe ([00:07:51](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.6udjwzadd93)).

-----

**Agentes de SDLC: Xi e Zelador**: Manoel Jose De Freitas Neto detalhou o ciclo de vida de desenvolvimento (SDLC) e o agente de revisão de código "Xi", baseado no Open Code Review do Alibaba ([00:09:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.mskd7hkwewsw)). Para a implementação, o time utiliza o agente "Zelador", executado na plataforma Open Hands ([00:10:50](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.vcsuhy8ebsnz)). Os agentes comunicam-se através de labels do GitHub passando por etapas de triagem, planejamento e execução. O agente "Catelhou", criado por Mateus Teixeira Castro, ainda precisa ser integrado para se comunicar com o Zelador ([00:12:04](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.z0es6pycqlab)).

-----

**Fluxo da Fábrica de Software e Etapas de Upstream e Downstream**: Daniel Gonçalves apresentou a visão da fábrica de software e do ciclo agêntico baseado em sprints semanais, estruturado em upstream (fase pré-código de definição de KPI, discovery, experimentação, prototipação e construção de interface com o design system da Creditas) e downstream (fase de desenvolvimento com o development loop) ([00:14:13](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.pzut2hv5283v)).

-----

**Ambiente de Preview e Validação Funcional**: Daniel Gonçalves e Manoel Jose De Freitas Neto discutiram o ambiente de preview, que sobe um pod efêmero com o código de uma branch específica para execução ([00:20:14](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.htbgf05dyyv5)). Manoel Jose De Freitas Neto explicou que o objetivo é instrumentar o agente para realizar smoke tests e validar inputs e outputs de alterações (como em APIs via curl) antes de avançar ([00:22:15](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.4j7uhe5wy2o2)).

-----

**Ambiente Hypercare e Monitoramento em Produção**: Manoel Jose De Freitas Neto e Mateus Teixeira Castro abordaram o "Hypercare", etapa pós-deploy que utiliza sensores de plataforma como o Datadog para verificar o sucesso da implantação e permitir que o agente execute um rollback imediato em caso de problemas ([00:23:32](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.guw4qawgvkq7)). Daniel Gonçalves pontuou que o Hypercare ainda não existe e será construído durante o quarto trimestre (Q4) ([00:24:29](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.ugix332k4isq)). Aleff Alves Porto sugeriu que partes da detecção de erros podem ser determinísticas ([00:25:34](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.ooj6tl8lsgf5)).

-----

**Sinais de Produção e Progresso Atual da Fábrica**: Daniel Gonçalves explicou que os sinais de produto extraídos do Mixpanel, Datadog e Bird ainda não possuem funcionamento agêntico, mas permitirão futuramente que agentes observem métricas de produção e decidam por um rollback ou retorno ao discovery ([00:26:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.lt8pimc5skhi)). Atualmente, o development loop está funcional, enquanto preview, hypercare e experimentação encontram-se em construção ([00:28:07](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.puel4cxuwze6)).

-----

**Objetivos para o Q4 e Ajustes no Fluxo de Revisão**: Daniel Gonçalves estabeleceu a meta de ter o development loop, preview e hypercare minimamente funcionais até dezembro do Q4, considerando as limitações de dias úteis e feriados do período ([00:29:20](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.jyg9eyojarbg)). Aleff Alves Porto informou que enviou PRs sobre aprendizados para o Xi, mas destacou a necessidade de remover o limite fixo de dois reviews no autofix do Zelador para viabilizar a autoaprovação em PRs menores sem requerer intervenção humana constante ([00:30:36](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.cdsqbwnsxjio)).

-----

**Preparação para Apresentação aos Embaixadores**: Daniel Gonçalves propôs apresentar o Xi na reunião periódica com embaixadores nesta quarta-feira, focando em como a ferramenta beneficia o desenvolvedor no uso diário do Harness ([00:34:52](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.cecp6moqhmw4)). Manoel Jose De Freitas Neto ponderou que é necessário explicar em alto nível o funcionamento do processo de revisão do Xi para esclarecer dúvidas do público, sem expor detalhes excessivos da arquitetura ([00:37:49](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.ntrad8qzyhi)). Manoel Jose De Freitas Neto e Aleff Alves Porto alinharam que demonstrarão o Xi, o bar-térmico de review e o comando de configuração do Harness ([00:39:50](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.igtjj9k8dy1l)).

-----

**Planejamento de Spikes para Preview e Hypercare**: Daniel Gonçalves sugeriu iniciar spikes e definir escopos mínimos para os ambientes de preview e hypercare ([00:42:29](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.iyvkvjivmoaq)) ([00:48:08](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.mocjw7lpe5uv)). Mateus Teixeira Castro concordou em liderar um estudo inicial sobre o preview, e Aleff Alves Porto comprometeu-se a resgatar e compartilhar no canal da equipe um spike anterior armazenado no Confluence ([00:45:00](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.p5kyuamnggl4)) ([00:49:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.qv6i2wmz3xa7)).

-----

**Mapeamento Visual do Fluxo da Fábrica de Software**: Manoel Jose De Freitas Neto apresentou um diagrama esquemático cobrindo o fluxo do SDLC na fábrica de software, contemplando triagem, planejamento e refinamento de issues, execução, testes, review, deploy e monitoramento em produção ([00:51:50](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.nxrjh1tl7icc)). Ele concluiu que as ferramentas atuais (Xi, Zelador e Harness) cobrem grande parte desse ecossistema ([00:56:42](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.jq6hcj2hsuy6)).

-----

**Integração de Ferramentas e Centralização de Habilidades no Zelador**: Manoel Jose De Freitas Neto aponta o problema de que as ferramentas atuais de software, como o zelador e o kid, não se comunicam adequadamente e operam de forma isolada. Em relação aos fluxos, Manoel Jose De Freitas Neto explica que o input pode vir de diversas fontes como Slack, Jira, GitHub e Datadog, a execução pode ser feita por qualquer modelo de linguagem de grande escala ou agente usando o Harness, e os outputs variam desde Pull Requests até arquivos em PDF ([00:59:55](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.e14ok14wekri)) ([01:03:17](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.10k69dlez96z)). Para resolver isso, Manoel Jose De Freitas Neto propõe evoluir o Harness para depender mais de habilidades do que de comandos específicos, mencionando que já existe um pull request em rascunho no zelador para chamar a pipeline de testes do Harness ([01:03:17](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.10k69dlez96z)) ([01:05:47](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.jpozlyps6q3e)). Mateus Teixeira Castro criou um agente em monorepositório que lida com inputs do Slack e do Jira, mas a gestão de contêineres apresenta desafios de governança ([01:04:24](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.yvxxssr5q02e)). Como consenso, o objetivo é fazer com que o zelador utilize o Harness como um centralizador de habilidades e do ciclo de vida, permitindo que os agentes trabalhem integrados ([01:08:25](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.7i3xquf8ky5r)).

-----

**Execução de Agentes em Cloudflare Workers com Objetos Duráveis**: Manoel Jose De Freitas Neto discute a necessidade de evoluir a execução do zelador e dos agentes para além do Git, visando maior eficiência. A proposta apresentada por Manoel Jose De Freitas Neto consiste em hospedar os agentes em Cloudflare Workers utilizando objetos duráveis, o que permite gravar o estado de cada etapa em formato JSON para que um agente possa retomar do último passo em caso de falha ([01:09:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.h965zndbrfj3)). Além disso, essa abordagem possibilita que os agentes se comuniquem entre si por meio de requisições GET e APIs ([01:11:03](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.8qk5eyovdm3f)). Manoel Jose De Freitas Neto destaca a utilização do kit de desenvolvimento de software da Cloudflare e da biblioteca p-durable para facilitar a gestão de contexto entre os agentes. Ao final, a equipe valida que a infraestrutura da Cloudflare é uma excelente opção para hospedar essa comunicação ([01:19:18](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.vaqnnrfx5yjr)) ([01:22:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.dkrx8gowgwcm)).

-----

**Arquitetura de Fluxos Aninhados e Nível de Autonomia dos Agentes**: Manoel Jose De Freitas Neto detalha uma proposta de arquitetura baseada em loops aninhados, onde o output de um agente serve como input para outro, exemplificando com revisões de Pull Requests gerenciadas pelo zelador e outros agentes ([01:12:29](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.d8eze6k56th1)). Diante disso, Aleff Alves Porto levanta dúvidas sobre se esse fluxo operará de forma totalmente autônoma ou se contará com intervenção humana ([01:16:11](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.8m3xyxmf8doe)). Como consenso, Manoel Jose De Freitas Neto esclarece que serão necessários pontos de controle humano, como a proibição de fazer merge automático de Pull Requests inicialmente, embora a comunicação entre os agentes possa ocorrer sem intervenção humana ([01:18:09](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.s3edy7ikt82u)).

-----

**Próximos Passos e Planejamento Técnico**: Aleff Alves Porto questiona sobre a tecnologia utilizada no agente de Mateus Teixeira Castro, ao que Manoel Jose De Freitas Neto confirma que o agente emprega LangGraph ([01:22:31](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.dkrx8gowgwcm)). Manoel Jose De Freitas Neto expressa a preferência por construir a arquitetura internamente em vez de adquirir uma solução pronta. Daniel Gonçalves pontua que a discussão estabelece uma base sólida para a descoberta e o refinamento técnico, permitindo que Mateus Teixeira Castro dê continuidade ao trabalho ([01:23:47](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.ue6j5z5rlybi)). Por fim, Manoel Jose De Freitas Neto planeja desenhar e detalhar melhor a arquitetura, com a expectativa de rodar um piloto até o final do trimestre ([01:25:09](https://docs.google.com/document/d/1L8jaOEPgVwsJ5TZpSTitrYAbypyIG-qnMzsZ3Boh6C0/edit?ouid=108913238464406425154#heading=h.bh84ow3p3960)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-ygCElmxo3j92hGE81VIDxIOOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 19, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:41**

  

**Manoel Jose De Freitas Neto:** E aí, Dani?

**Daniel Gonçalves:** Como é que tá? Passou bem fim de semana.

**Manoel Jose De Freitas Neto:** Hum. Que foi,

**Daniel Gonçalves:** Passou bem de fim de semana.

**Manoel Jose De Freitas Neto:** pô? Passei, cara. Graças a Deus. Ô, você viu aí que o K ele ele coisou de fato o teu teu PR, mas o aí o X dele tá bem ruim

**Daniel Gonçalves:** Tipo, ele aprovou, mas é tipo,

**Manoel Jose De Freitas Neto:** que parece que ele não aprovou.

**Daniel Gonçalves:** ele aprovou, só que mesmo ele tendo aprovado, escalou para um approve humano por conta do budget, né?

**Manoel Jose De Freitas Neto:** Não, não escalou não.

**Daniel Gonçalves:** Ué,

**Manoel Jose De Freitas Neto:** Você vê, ó.

**Daniel Gonçalves:** mas que eu não consigo mergar.

**Manoel Jose De Freitas Neto:** Não, mas é por isso que é aquilo que eu te falei, a ISO que você colocou aí no PR, ela tá fechada ou cancelada. Aí o o o bote do PRA não deixa, não é o que o que aprovou.

  
  

### **00:01:59**

  

**Daniel Gonçalves:** Tipo, movi ela para dano, né?

**Manoel Jose De Freitas Neto:** Isso. Mas, ó, a mas tem tipo, é uma coisa que que eu vi mesmo, ó. Vou compartilhar minha tela contigo.

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** Você é ele realmente ele não escalou, ele fez todo o processo bonitinho. Quem disse que precisa de humano não foi nem o que foi o Credit e aí agent. Tá vendo aí,

**Daniel Gonçalves:** Ador,

**Manoel Jose De Freitas Neto:** ó? Ele falou respondendo. Só que aí eu, provavelmente você deve ter feito babysit que você fez aqui, ó. Aí ele continuou a vida. Aí você fez o baby city e o que aprovou. Só que o ele continuou, ele deu esse, ele já tinha dado esse, essa action falhada,

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** que foi uma que a action que sinceramente não sei como é que essa action funciona do Roy, mas o próprio K não colocou, não disse aqui que tava ruim, não disse que tava zoado.

  
  

### **00:03:08**

  

**Aleff Alves Porto:** Buenos dias.

**Daniel Gonçalves:** Bom dia,

**Manoel Jose De Freitas Neto:** E aí,

**Daniel Gonçalves:** Ja.

**Manoel Jose De Freitas Neto:** Alf?

**Aleff Alves Porto:** Vocês estão Não.

**Manoel Jose De Freitas Neto:** Ó, o budget excedeu aí o o que ele escalou. Só que quando você faz o babysit é meio que você tá realmente fazendo, ele escalou já para ti, tá?

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** A tu tá fazendo de fato o baby dele, então já deu, já retornou para ti aí. Beleza, deu tudo, teve todo o processo de de conserto, né? Só que aí a ISO tá fechada. Aí o que aprovou? Eleou inclusive ele aprovou há uma hora atrás, só que a ISO tá fechada.

**Daniel Gonçalves:** Pois é, isso que eu não entendi, porque isso eu tinha feito ontem, saca? Tava mexendo em algumas coisas ali, tipo, preparando pra semana, fal: "Ah, vou rodar esses caras aí". Aí tinha dado o approve, dado o aceite. Tinha até emergeado um PR lá,

  
  

### **00:04:10**

  

**Manoel Jose De Freitas Neto:** Mhm.

**Daniel Gonçalves:** tá? Então vou mover esse C para don. Aí quando eu vi hoje de manhã, tipo, aí não tava aprovado, sabe? Eu foi, acho que eu fiz confusão.

**Aleff Alves Porto:** Mas foi duas tarefas, dois PRs no mesmo, na mesma tarefa.

**Daniel Gonçalves:** Não,

**Aleff Alves Porto:** Pode ser isso não.

**Daniel Gonçalves:** são tarefas diferentes, só que tava na mesma.

**Aleff Alves Porto:** Linkou a mesma link do Gira.

**Daniel Gonçalves:** Não, eram casos diferentes mesmo, só que por algum motivo a outro mês de e essa não.

**Aleff Alves Porto:** Ah, tá, entendi.

**Daniel Gonçalves:** Mas aí para funcionar eu preciso voltar para essa atividade ou preciso

**Manoel Jose De Freitas Neto:** Pode colocar em du altera, né? altera iso. Mas deixa, deixa o Mateus falar aí. Fala aí, Mateus.

**Daniel Gonçalves:** mutado.

**Aleff Alves Porto:** sem voz.

**Manoel Jose De Freitas Neto:** Pode falar agora. Pode falar aí.

**Mateus Teixeira Castro:** Alô, tá ouvindo? Tá boa.

**Aleff Alves Porto:** Agora sim.

  
  

### **00:05:30**

  

**Mateus Teixeira Castro:** O microfone mudou aqui. Eh, é só para eu tentar tipo entender melhor como o que que é o Ki, né? Não sei se é Kai ou Qi que fala.

**Manoel Jose De Freitas Neto:** Eh, sim.

**Mateus Teixeira Castro:** Eh, tipo,

**Manoel Jose De Freitas Neto:** Fala assim.

**Mateus Teixeira Castro:** eu fiquei na sexta eu fiquei ali estudando o zelador, tentando entender como que funciona ali o todo o fluxo dele ali, bati cabeça para caramba aqui para entender como é que funcionava a parada dos crons ali, aonde que a parte de i entrava e tal. E aí hoje de mulheres falaram: "Ah, o que aprovou?" Falei: "Pô, que que a aqui então?

**Aleff Alves Porto:** É o Xi. É o Ki.

**Manoel Jose De Freitas Neto:** Deixa, deixa eu te ajudar aqui, velho. Rapidão, rapidão. Eu tô para fazer esse desenho mesmo. Eh, eu vou, eu tô, eu tô para fazer esse desenho, mas eu vou rascunhar ele aqui para nós rapidão. Ó, a gente tem o nosso um dos produtos principais da gente, que é o Harners.

  
  

### **00:06:22**

  

**Manoel Jose De Freitas Neto:** O Har você já conhece, né?

**Mateus Teixeira Castro:** Sì, eu conheço.

**Manoel Jose De Freitas Neto:** Fechou. O Har é um plugin. Ele é um plugin pro para várias ideias. Aí começou no cloud code, agora já pode ser usado em vários lugares. Só que a gente aqui não vai não vai não vai cuidar só do plugin, a gente vai cuidar de outras de outros agentes. E a gente tem outras outras atribuições, né? Uma dessas atribuições é a governância, governança de plugins de Isso daqui a gente consegue atender com o o que a gente criou e fez, que foi o Credit pro Guinho oficial. Perfeito. Você já viu isso aqui?

**Mateus Teixeira Castro:** Esse não, o Crisis Plugin Oficial não. Ok.

**Manoel Jose De Freitas Neto:** Então, o Creditos Plugin Oficial, ele é uma um repositório, ele é um monor de vários plugins, inclusive tem uma ADR, onde todos os plugins externos ou internos que que nascem nacreditas devem ser criados aqui.

  
  

### **00:07:51**

  

**Manoel Jose De Freitas Neto:** Então lá a gente por aqui a gente consegue ter uma governança, consegue distribuir todos os plugins, inclusive o Harn tá aqui,

**Mateus Teixeira Castro:** Mhm.

**Manoel Jose De Freitas Neto:** governância e distribuição.

**Mateus Teixeira Castro:** Mas isso são plugins criados somente pelo pessoal da acredita. Por exemplo, se eu criar um plugin que vai, eu sou de outro time, quero criar um plugin que vai ajudar ali o time a solucionar algum problema, esse plugin vai ficar dentro ali. Mas se for um plugin externo, por exemplo, lá eu tenho lá um plugin de uma skill lá de que faz diagramas para mim.

**Manoel Jose De Freitas Neto:** H Por

**Mateus Teixeira Castro:** E essa esses diagramas eu uso que para uso interno meu tem que tá ali dentro ali ou não?

**Manoel Jose De Freitas Neto:** enquanto não,

**Mateus Teixeira Castro:** Tá,

**Manoel Jose De Freitas Neto:** ainda é uma ainda é uma zona cinzenta. A gente não decidiu isso ainda,

**Mateus Teixeira Castro:** tá,

**Manoel Jose De Freitas Neto:** mas é algo que a gente já tá conversando para para corrigir isso daí, porque em teoria deveria se estar,

  
  

### **00:08:47**

  

**Mateus Teixeira Castro:** entendi. Então,

**Manoel Jose De Freitas Neto:** porque aí você pode falar Ah.

**Mateus Teixeira Castro:** tipo, seria tão, tipo assim, a pessoa não vai poder instalar nenhum plugin, eh, que não for, que não tiver dentro, tipo, do nosso marketplace, seria mais ou menos tipo isso. Depois assim,

**Manoel Jose De Freitas Neto:** Em teoria,

**Mateus Teixeira Castro:** a gente vai Ah, tá beleza, entendi.

**Manoel Jose De Freitas Neto:** é que é que a gente não não tem como fazer isso agora, né? Porque já tá muito globalizado,

**Mateus Teixeira Castro:** Uhum.

**Manoel Jose De Freitas Neto:** pô. Pera, o controle foi perdido totalmente.

**Mateus Teixeira Castro:** Uhum.

**Manoel Jose De Freitas Neto:** E aí é umas conversas que precisa que precisa ter, mas de forma interna aqui. Todos aqui, todos deveriam estar aqui. Beleza?

**Mateus Teixeira Castro:** й

**Manoel Jose De Freitas Neto:** Outra atribuição que a gente tem é fazer o SDLC,

**Daniel Gonçalves:** Inclusive,

**Manoel Jose De Freitas Neto:** que é o é o life cycle, né?

  
  

### **00:09:31**

  

**Manoel Jose De Freitas Neto:** Só que é life cycle. Uma das partes que a gente tem é o review do da do SDLC. Isso a gente consegue atender com uma outra ferramenta que é um agente de review que é o que?

**Daniel Gonçalves:** isso é parte de um ponto que eu acho que a gente vai falar essa semana, mas pode terminar a explicação. M.

**Manoel Jose De Freitas Neto:** Não, não, qualidade. Eh, oi, ele é uma o ele é um agente de review baseado em uma que a gente criou, é baseado, ele foi baseado onde, Ala, você lembra? Alguma coisa da testa tem gente alibabá,

**Aleff Alves Porto:** É do é do Alibabá do Open Code

**Manoel Jose De Freitas Neto:** né?

**Aleff Alves Porto:** Review.

**Manoel Jose De Freitas Neto:** Open Code Review.

**Aleff Alves Porto:** Isso.

**Manoel Jose De Freitas Neto:** Ele foi o o que por sua, o ti, por sua vez, ele é baseado no nesse cara aqui, ó, Open Code Review. Depois você pode dar uma olhada lá, pode falar.

  
  

### **00:10:50**

  

**Mateus Teixeira Castro:** Boa. Aí, então, uma dúvida que eu tenho, eu tava olhando aqui na cesta, você me passou ali para dar uma olhada sobre o zelador e tal, e eu comecei a entender ele ali e eu vi que ele consegue propor código escrever ali eh, correções deos, né?

**Manoel Jose De Freitas Neto:** Mhm.

**Mateus Teixeira Castro:** E aí, então hoje existe o fluxo que o zelador propõe a correção, é implementada essa correção, o que aprova e a gente em mergó. Existe, já existe isso.

**Manoel Jose De Freitas Neto:** Existe existe essa conversa entre os dois.

**Daniel Gonçalves:** Всё.

**Mateus Teixeira Castro:** Caramba. Yeah.

**Manoel Jose De Freitas Neto:** E aí a gente tem uma outra etapa do do SLDC, que é a implementação, o implemente. O implemente ele hoje tá sendo com o zelador, que é um agente, um agente código, enfim, ele usa um cara chamado Open Rangs. OHS ele é uma plataforma de desenvolvimento agênico, onde a gente consegue subir um contêiner e o e o zelador roda lá. Então, a gente consegue subir um contêiner e lá a gente consegue fazer tudo.

  
  

### **00:12:04**

  

**Manoel Jose De Freitas Neto:** Então essa esse é o velador. Ambos já se conversam entre si. Como é que eles se conversam? Através de labels. Então de label de labels no gitub. Então eu tenho uma Ixa, o zelador vai lá e faz tudo. O zelador, por sua vez, ele tem uns ele tem um fluxo que é o triagem plan e execute. B e eu eu salvo me engano, ele também tem um um fluxo de review, mas não é o code review, ele é o o review depois do coiso. Não sei bem se ele tem isso, tá? Não, eu não, eu tô esquecendo aqui o, eu, como eu tenho essas coisas só na minha cabeça, eu acabo esquecendo, mas ele tem essa conversa. E é isso. Esses são os agentes que a gente tem. O agente que você criou lá, o Patelo ele deveria vir pra gente, mas ele não veio.

  
  

### **00:13:10**

  

**Manoel Jose De Freitas Neto:** Ele veio, ele foi para Etiópia. Porém ele, o catelhó aí, gente, eu eu não sei como é que até que ponto você você executou ele, mas o catlo aí, gente, ele deveria ter uma comunicação pro tipo, pro zelador, pro zelador fazer essa essa parte aqui.

**Mateus Teixeira Castro:** Aí, é isso não tem nele. Eu não cheguei a implementar nele lá na época porque ficou na correria ali de entregar por conta já da mudança, né? Quando eu sai de férias uma semana e aí o pessoal falou que eu ia vir pro time. Então a gente ficou meio que naquela correria de entregar de mordar collections em todas as nossas operações de collections dentro do catelhó. Então, acabei, fiquei focado no nessa parte ali.

**Manoel Jose De Freitas Neto:** Não, tá tudo bem, tá tudo bem. É uma das evoluções que o pessoal lá de ITOP vai precisar fazer. Não tem problema. Eh, e é isso.

  
  

### **00:14:13**

  

**Manoel Jose De Freitas Neto:** Esse é o estado que a gente tá hoje. Eu vou desenhar esse fluxo aqui pra gente ter um pra gente ter uma fábrica de software de verdade, mas é muito baseado no que o Dani já mostrou e loucuras da minha cabeça, mas eu ainda preciso desenhar, preciso, tô conversando com a Aurélio ali para ter umas ideias e vai ser vai ser uns vai ser um trabalho muito divertido. Posso confirmar para vocês.

**Daniel Gonçalves:** ser divertidíssimo, inclusive. Eh, aí deixa compartilhar aqui. Aí, Mateus, essa aqui é a primeira plan que você participa, né? a gente não tem muita, como a gente trabalha com sprints semanais, então a ideia não é ser uma planiva, né, de definições de coisas, mas conforme a gente vai entendendo, se a gente precisar de um refinamento específico, de alguma eh assunto, detalhar algum assunto específico de algum card ou algum uma iniciativa, aí a gente usa alguma agenda à tarde, tipo, normalmente nas segundas-feiras também para eh detalhar sobre algum tema. Como nosso time a gente é bem, somos poucas pessoas, aí fica fácil da gente manipular esse tipo de de agenda.

  
  

### **00:15:47**

  

**Daniel Gonçalves:** Eh, não sei se eu aguardo o mano voltar, mas eu te explicando antes dele voltar, acho que tem um lado que eu não sei se eu já te mostrei, que é onde a gente vê uma visão de praia da do ciclo de desenvolvimento agêntico dentro da Creditas, né? Claro que tem fluxos de fluxos, né? Tipo, vai ter times mais automatizados, times menos automatizados ou até dependendo do cenário, né? Se é correção de bug, se é cató, se é pequena melhoria ou se é evolução disruptiva, o fluxo ele vai variar um pouco ali em alguns pontos. Mas basicamente o que a gente tá perseguindo como factory, que é o que a gente quer propor para as outras unidades de negócio ali de acreditas é esse fluxo aqui, né, que é dado uma definição de KPI, né, acho que talvez aqui vou mostrar uma definição melhor, vai ficar melhor de ler. É, tipo, a etapa de upstream, downstream, você tem familiaridade, tipo, no ciclo de desenvolvimento de produto.

**Mateus Teixeira Castro:** Não, essa parte não.

**Daniel Gonçalves:** Upstream épstream é tipo, é o fluxo pré código, né, tradicionalmente falando, que é quando o produto, design, negócio ali estão trabalhando num fluxo mais de eh definição do problema, né, tipo estudos ali de mercado ou validações, prototipações ali antes de de fato um carro de estar pronto para ser desenvolvido para um desenvolvedor, né, Quando a gente vai pro fluxo agêntico usando IA, eh, alguns elementos do upstream,

  
  

### **00:17:51**

  

**Daniel Gonçalves:** downstream, eles mudam, mas eles continuam existindo, né? Acabei explicando, né? Tipo out stream. É quando o produto e um pouco de engenharia tá trabalhando ali na concepção do do que que precisa ser feito. E o downstream é o quando o desenvolvedor de fato já começa a trabalhar ali com código, com PR, integrações e afins. Então, na etapa de upstream, ela tem algumas alguns steps, né, que é a definição do KPI, que é tipo, ah, que indicador, que ponteiro que a gente quer mover, né, ali na dado um épico, dado uma uma iniciativa ali para trabalhar em cima do de algum produto, alguma aplicação, tem uma fase de discovery que aí entra negócio em engenharia também, né, tipo, beleza, a gente precisa mover esse KPI, precisa aumentar a conversão, precisa reduzir budget, alguma coisa, alguma coisa do estilo. Aí entra negócio engenharia para entender o como, né? Tipo, beleza, como é que a gente vai conseguir mover esse ponteiro, né? Tipo, ter que criar uma aplicação, vai ter que contratar o fornecedor, vai ter que mexer em alguma coisa ali.

  
  

### **00:18:59**

  

**Daniel Gonçalves:** Eh, aqui tem uma etapa de experimentação. Essa etapa ela é ela tá em laranja porque ela é um fluxo eh não é opcional, mas ele é tipo uma side quest. né, que é quando eh o time tá querendo fazer experimento, saber isso aqui, na Creditas ainda não é um algo tão eh usado atualmente, mas com fluxo agêntico isso vai ficar bem evidente. É, depois se o time decide usar, fazer experimentos ou não, vai para uma fase de prototipação que é tipo, beleza, dado como que a gente quer fazer no discovery, aí começa a desenhar, né, tipo se é uma tela, se é um fluxo de API, se é tópico de cáfica que a gente vai expor em alguma coisa. Aí a prototipação é para entender, né, tipo onde estão os contratos, quem que vai integrar e tal. E em produtos que possuem tela gráfica mesmo, né, um aplicativo, uma tela de web, alguma coisa do tipo, aí tem a construção da interface mesmo, né? Aí o time aqui na Credit a gente tem um design system que a gente cria eh os componentes de frontend basicamente em cima dele ali.

  
  

### **00:20:14**

  

**Daniel Gonçalves:** Essa aqui é um cada step aqui tem seu universo de possibilidades de detalhamento ali, mas o definition frady é quando o card do gira tá pronto para ser desenvolvido mesmo com os critérios de aceite, os cenários e tipo, beleza, priorizado. Aí depois quando entra no downstream, aí é o fluxo que imagino que vocês já conhecem, né, que é o development loop, que é quando a gente usa o mesmo, né, tipo os comandos ali, quality code e afins. Eh, tem uma outra etapa que aí é é o que a gente vai trabalhar aqui também nesse quarto aqui é no preview. Tipo, o ambiente preview ele já existe de alguma forma, mas a gente vai instrumentar ele para funcionar na era agêntica também, né? Tipo, dado o PR aprovado. Porque que vou só precisar atender o interfone rapidinho e Manu e Alex, se quiserem explicar esse ponto rapidinho. M.

**Manoel Jose De Freitas Neto:** Bom, a questão do preview é ele tava onde mesmo? Desculpa.

**Mateus Teixeira Castro:** Ele tava explicando a parte do preview ali, como é que ia ficar agora.

  
  

### **00:21:29**

  

**Manoel Jose De Freitas Neto:** é do preview mesmo. Eu pensei que ele tava,

**Mateus Teixeira Castro:** Isso.

**Manoel Jose De Freitas Neto:** ele tá já tinha ido para outro canto, mas a questão do preview ali é que hoje a gente tá com umas umas meio, você não sei se você já viu, umas actions que criam um ambiente de preview mesmo, parecido que é um ambiente daquela feature específica. Eh,

**Mateus Teixeira Castro:** Então seria tipo assim,

**Manoel Jose De Freitas Neto:** oi.

**Mateus Teixeira Castro:** esse ambiente preview seria tipo, ele vai rodar como se fosse um, tipo um ter o worker tree dele ali e aí ele vai rodar, tipo,

**Manoel Jose De Freitas Neto:** Ele vai rodar aquela.

**Mateus Teixeira Castro:** subir aquele ambiente para testar aquela feature ali,

**Manoel Jose De Freitas Neto:** Isso, isso, exato.

**Mateus Teixeira Castro:** como se fosse um staging de cada de cada feature.

**Manoel Jose De Freitas Neto:** Isso, exato. A gente já tem essa,

**Mateus Teixeira Castro:** Não entendi.

**Manoel Jose De Freitas Neto:** a gente já tem foundation, já criou isso da essa, essa, esse workflow.

  
  

### **00:22:15**

  

**Manoel Jose De Freitas Neto:** Você, basicamente, o que que acontece? Ela cria uma, ele cria, ele sobe um pod específico com a, com o código daquela branch e aí você consegue executar aquela branch, o código daquela branch, sabe? E aí esse pode efêmero, depois ele depois ele vai morrer e vida que sai. A ideia aqui é que a gente depois que a gente faça o code review, a gente também faça o o ambiente, a gente também faça releasing preview para que a gente execute não só o código, mas sim as funcionalidades. Aí a gente faz também uma um um review das funcionalidades mesmo, né? Então, tipo, ah, eu subi uma mudança na API, biscoitinho, pô, vou sa eu vou subir o preview, eu vou fazer e o agente vai lá e faz um curo na PI biscoitinho para ver se tá certo entre E aí ele valida input, output. É um é um smoke test. Se tiver errado, ele fala, ele ajuda, ele volta, né, corrige alguma coisa e se tiver certo, ele vai pra frente.

  
  

### **00:23:32**

  

**Manoel Jose De Freitas Neto:** E aí a partir da Esse é um preview, a gente tem. E aí o hyperc ali ele é uma etapa depois que vai depois que vai pra produção. Então depois que eu vou pra produção, eu tenho vários sensores ali que eu posso verificar se uma funcionalidade ela ela deu deu ela foi ela foi depolada com sucesso ou não. Então posso validar sensores ali de plata do d, eu posso validar outros outros tipos de sensores, minimamente sensores de plata dog. E aí o agente, a ideia é que o agente observe esses sensores que a gente ainda pode vai definir na verdade, né? Minimamente o datog vai precisar existir aqui, mas ele vai, mas aí e aí ele vai voltar imediatamente para para ele vai fazer o reverse imediatamente. Tá errado. Continua aí, Dani.

**Daniel Gonçalves:** Aí você já tava explicando o car já.

**Manoel Jose De Freitas Neto:** É, não, eu passei o eu expliquei o preview, continuei o preview e aí eu fui pro hyper fala aí,

  
  

### **00:24:29**

  

**Daniel Gonçalves:** Tá na bom.

**Manoel Jose De Freitas Neto:** Mus.

**Mateus Teixeira Castro:** Bom, então o HyperC meio que seria eh uma obser uma observabilidade que o agente teria eh dentro do datadog ali para verificar caso assim, ah, a feature que a gente subiu ali deu algum problema e aí a gente conseguiria identificar se aquilo, se for o problema, foi da feature que a gente implementou e fazer o o revert ali na hora ali tirar de produção. Seria basicamente isso. Então,

**Manoel Jose De Freitas Neto:** Basicamente isso.

**Mateus Teixeira Castro:** mas aí uma dúvida, eh, quem que dispara o chamado pro agente? Eh, é o próprio datadog ou a gente que fica fica olhando ali o datadog por um tempo?

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Vai lá, Dani. Так.

**Daniel Gonçalves:** isso é parte de um desenho que a gente vai precisar fazer, sabe?

**Mateus Teixeira Castro:** Ah,

**Daniel Gonçalves:** Porque o Hypercare ele ainda não existe aí,

**Mateus Teixeira Castro:** tá entendido.

**Daniel Gonçalves:** eh, mas provavelmente, né? Tipo, eu não sei como é que o Mano tá pensando, mas acho que é parte do que de que quatro agora a gente construir esse momento de hyper capital.

  
  

### **00:25:34**

  

**Aleff Alves Porto:** É, eu não sei nem se vai ser a gente,

**Mateus Teixeira Castro:** Boa.

**Aleff Alves Porto:** né? Acho que isso aí pode ser até determinístico, dependendo do que a gente fizer.

**Daniel Gonçalves:** Sim. É, mas assim,

**Mateus Teixeira Castro:** É quando eu falo do Googleum

**Daniel Gonçalves:** eu acho que talvez a iniciativa pode ser nossa, sabe? Eh,

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** provavelmente

**Mateus Teixeira Castro:** é quando eu falo do disparo nem não é nem questão só de a, né? a como que a gente consegue parametrizar ali o que que vai ser considerado um erro da fit ou não?

**Daniel Gonçalves:** sim.

**Mateus Teixeira Castro:** Não.

**Daniel Gonçalves:** E aí isso também é escopo da BU, né, ou de quem mantém aquele produto ali para entender p isso aqui é uma méica relevante para dar um backck ou não, né? Tipo,

**Mateus Teixeira Castro:** Uhum.

**Daniel Gonçalves:** eu acho que tem um lado de governança mesmo, né? De até de gestão de mudança, essas coisas que talvez não competem a factory aqui, mas talvez a gente consiga instrumentar para possibilitar essa esse mecanismo de rback, assim, sabe?

  
  

### **00:26:31**

  

**Mateus Teixeira Castro:** Entendi. M.

**Daniel Gonçalves:** Aí, né, tipo, passando do hyper care, tem eh tem uma bifurcação aqui que é o delivery, que quando, tipo, de fato, é um trabalho ali de uma iniciativa eh perene, né, e tem o lado da experimentação, que é algo que tá vai ser construído também, que isso não existe atualmente, que é um fluxo de experimentação mesmo, né? Tipo, tem um Line seja uma métrica melhor para cima ou melhor para baixo. E se eh provou que o experimento funcionou ou não, aí tipo ele começa a funcionar para um público maior, né, e tal, que é o curso de experimentação mesmo. Aí uma coisa que se perguntou da etapa do hyper care que é desse lado aqui, né, que é os product signals, que existem umas instrumentações no mixpanel, data, dog, bird e algumas outras coisas, só que ainda não estão agênticas, né? E é beleza. Dado, tão ouvindo barulho? Serra.

**Manoel Jose De Freitas Neto:** No.

**Daniel Gonçalves:** Eh, dado barulho, dado barulho, dado sinal de produto aqui, eh, aí sim, a gente precisa, né, tipo, ter uma forma agêntica de ficar observando o dat do Dog, mix pênal e se der alertas, se der erros ali em produção e a gente ter um caminho, seja pro pra etapa do hyperc aqui de da Hback, ou seja, para voltar pro fluxo aqui de discovery ou de KPR definition.

  
  

### **00:28:07**

  

**Daniel Gonçalves:** para correção de bugs, pequenas melhorias e tal. E aí que é essas setas aqui é um fluxo agente com mesmo contínuo, né? Tipo, toda hora vai ficar rodando isso aqui. Eh, aí o dev ele passa a ter mais reduz o tempo dele de correções, de investigações e tal e o dev consegue trabalhar mais na em evoluções disruptivas mesmo, né? Que é onde de fato gera valor ali para companhia. Eh, e aqui tem uma visão tipo de onde a gente tá hoje, né? Tipo, aquele é o sinal de onde a gente quer chegar. O development dupla e a gente tá em desenvolvimento contínuo do HES e Afins, mas tipo, ele já tá funcional, né? Produtos inteiros são construídos com ele já. Etapa de preview a gente ainda tá em construção. Hypercare a gente ainda não começou. Eh, etapa de experimentação, ela também tá em construção que não é só da factory, eh, pessoal de produto e design também tá fazendo essa iniciativa. E a etapa de discovery, prototipação, interface building, eh, aí tem apoio nosso, mas pessoal de design produto que tá construindo isso do lado deles também.

  
  

### **00:29:20**

  

**Daniel Gonçalves:** Então, dando panorama de como as coisas estão por aqui. Dado isso, a gente tem os objetivos da semana e do quarter, né? Tipo, a gente tem um objetivo até que 4, tipo até dezembro da gente ter um fluxo minimamente funcional do development loop preview e hyper care, né? Isso aqui rodando de alguma forma. Eh, e eu sei que Q4, né, sabemos, na verdade, que Q4 é um quarter bem pequeno, né, que tipo, a gente já tá na metade de, passou da metade de outubro, eh, No. novembro tem alguns feriados, por exemplo, e dezembro é um é um mês que meio que acabou, né, o ano, tipo, é, as coisas historicamente são mais devagar. Eh, aí eu queria ver com vocês, eu até tinha criado umas uns cards aqui, eh, baseados no que a gente vai conversando e tal, para ver se cabe alguma coisa disso nessa semana, ou tá muito ousado ou não tá, pra gente poder eh fazer um um comparativo aqui. Que que eu fiz? Eu peguei alguns cards que a gente já tinha planejado semana passada.

  
  

### **00:30:36**

  

**Daniel Gonçalves:** Aí olhando o nosso board, eu não sei se a gente chegou a fazer eles, eu acho que não. Eh, alguns casin pro Harness, que era aquele ponto que até o Aurel tinha levantado, que é corrigir configuração do Harness nos repositórios. Eu não sei se a gente a gente mapeou isso semana passada, mas eu não sei se a gente fez. eh que era um outro ponto também que eles trouxeram que é remover artefatos temporários gerados pelo na abertura do PR. Eh, não sei se fizemos também. Eh, eu acho que ainda falta essa questão de adicionar os learnings ao Shi, né? Acho que ainda é um ponto que você tá trabalhando, não é? Sem.

**Aleff Alves Porto:** Ô, eu já subi um PR sobre isso nas tanto no zelador quanto no Xi,

**Daniel Gonçalves:** Ah,

**Aleff Alves Porto:** só que subir.

**Daniel Gonçalves:** já subiu.

**Aleff Alves Porto:** Mas eu sinceramente os PRs que eu tô abrindo aqui usando o Autofix, eu ainda não vi nenhum comentário. Eu eu não consegui testar e gerar uma evidência. Então eu posso voltar nisso e tentar avaliar melhor, tá?

  
  

### **00:31:43**

  

**Daniel Gonçalves:** Uhum. Beleza? E aí entra nas questões pra gente começar a trabalhar. Eu acho que pensando no Development Club, que é essa etapa do o Chi fez apontamentos, o zelador fez correções dos apontamentos pelo chip. Eh, pra gente romper essa barreira, vocês ainda vem qu pontos que a gente precisa evoluir no X, pontos que a gente precisa evoluir noelador para isso funcionar ou a gente já tá dados aqueles eh esses casão mapeados aqui, a gente já tá com um mínimo funcional desse ponto.

**Aleff Alves Porto:** Olha, eu acho que tem que que a gente pode ajustar um ponto que a gente conversou semana passada de entender as quantidades de review ali por PR, porque hoje a gente tá fixo lá de de dois, né, e não é por custo isso. Sinceramente, eu não consegui gerar nenhum PR ainda, que em dois reviews ali ele aprovou. Então acho que o que o ponto seria esse, tipo ajustar essa parte aí pra gente conseguir pers pelo menos pequenos ali, ele conseguir fazer o autoaprove mesmo.

**Daniel Gonçalves:** Mas aí seria é cardopeada ou card

  
  

### **00:33:17**

  

**Aleff Alves Porto:** Acho que acho que

**Daniel Gonçalves:** que a gente vai escrever ainda lá no nosso board.

**Aleff Alves Porto:** a gente tem que escrever. Eu acho que não tem nada sobre isso não.

**Daniel Gonçalves:** Eh, se puder falar de novo, só para eu colocar num postit aqui.

**Aleff Alves Porto:** Eh, sei lá, é deixar eh, não determinístico, né? tipo não deixar fixo as quantidades de review do autofix do zelador. A ideia é entender uma maneira ali dele conseguir ah se é PR pequeno, se é PR maior e ajustar isso, sabe?

**Daniel Gonçalves:** Uhum. Isso não é um necessariamente um quickin, né? A gente tem que fazer um estudo e tal, né?

**Aleff Alves Porto:** É na minha visão. Sim.

**Daniel Gonçalves:** Boa. Pô, já o fluxo já funciona, mas é mais questão de melhorar, né? Imagino.

**Aleff Alves Porto:** Isso assim para mim tá funcional, mas falta só isso mesmo, tipo, pô, gerar um o PR conseguir se autoaprovar, pelo menos alguns, né?

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** E ainda tá tendo muito muito needs human, né?

  
  

### **00:34:52**

  

**Aleff Alves Porto:** todos os PRs. Ele ainda precisa de um mano,

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** porque gera o limite ali de review.

**Daniel Gonçalves:** Sim. Aí entra. Pô, mano, saiu de novo. Eh, aí aproveitar Alex que você tá tem olhado bastante pro chielador ali, igual essa dúvida do Mateus, por exemplo, a maioria das pessoas ainda não conhecem o Chine e a gente

**Aleff Alves Porto:** Mhm. Угуm.

**Daniel Gonçalves:** tá indo para um caminho dele ser o a ferramenta de revisão oficial que a gente vai usar. Eh, a gente tem uma agenda nessa quarta-feira, que é aquela periódica lá com os embaixadores, eh, que a gente sempre apresenta algum tema do Harners, alguma coisa desse tipo. Você acha que já caberia? que a gente apresentar sobre o Xi, tipo,

**Aleff Alves Porto:** falar sobre a ideia dele e tal.

**Daniel Gonçalves:** é, ou talvez o uso do XI no fluxo de desenvolvimento com Harne, sabe? tipo, eh, não sei exatamente como que a gente poderia, acho que assim, falar do Xi, detalhes do Xi, essas coisas, eu não sei se vale a pena, porque eh não é interesse da pessoa saber como funciona uma ferramenta de revisão tanto no detalhe assim.

  
  

### **00:36:33**

  

**Daniel Gonçalves:** Eu acho que a gente poderia,

**Aleff Alves Porto:** Mhm.

**Daniel Gonçalves:** aproveitando que você voltou, mano, eh tô falando desse card aqui que a gente tem a agenda do aquela agenda periódica com os embaixadores, eh, nessa quarta-feira. E eu acho que igual essa dúvida que o Mateus teve sobre o Xi, outras pessoas também nunca ouviram falarem. Eh, como ele tá disponível já pros repositórios e a gente tá indo para esse caminho do X, é a ferramenta oficial nossa para revisão de código, eh, se a gente poderia apresentar sobre ele nessa quarta-feira paraos embaixadores, mas o escopo, acho que não seria tanto o XI em si. Eh, eu acho que quando a pessoa tiver interessada de saber mais como que funciona, ela pode ir lá no repositório ver como é que tá a arquitetura. essas coisas e conhecer mais da ferramenta. Eh, o que gera valor mesmo, na minha visão, é tipo eu desenvolvendo com Heiners em que que o SH vai me beneficiar, né? Tipo, como é que eu como é que eu incido essa ferramenta no meu fluxo e como é que eu eh manipulo ela de uma forma eficiente ali para mim, sabe?

  
  

### **00:37:49**

  

**Daniel Gonçalves:** Eu acho que a gente poderia trazer um escopo desse tipo. Eu desenvolvendo com Harness e tem essa ferramenta e como é que ela me auxilia no meu dia a dia, sabe?

**Manoel Jose De Freitas Neto:** Então, eu acho que isso daí seria de fato para pessoas eh eh pros engenheiros normais comum,

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** sabe? pro público ali dos embaixadores. Eu acho que a gente vai ter que falar, vai ter que entrar um pouco no detalhe, sabe? Eles vão ter, eles vão perguntar como é que o que faz, como é que o que funciona, o que ele vai fazer, ele vai fazer, como é, não necessariamente mostrar a arquitetura do tipo, mas minimamente mostrar como que funciona num alto nível, sabe? Ah,

**Daniel Gonçalves:** Kom.

**Manoel Jose De Freitas Neto:** ele vai, porque eles vão perguntar como é que o faz o review, por exemplo. Se a gente falar só como é que é o como é que o é executado, eu acho que não vai ser tão interessante.

  
  

### **00:38:47**

  

**Manoel Jose De Freitas Neto:** Mas eu concordo contigo, Dani. Não precisa ser tão assim deep, sabe?

**Daniel Gonçalves:** Mhm.

**Manoel Jose De Freitas Neto:** Minimamente precisa dizer como que ele, como é que ele faz esse o processo de review dele, sabe? M.

**Daniel Gonçalves:** Eh, Um detalhe sim, né? Tipo, não vai ser tão caixa preta assim. Eh, só que o que eu acho que não valeria a pena é a gente tanto no detalhe de arquitetura do X, tipo que que ele tá ali por trás, abriu o capô dele inteiro, sabe? Eu acho que eh com certeza a gente vai ter que dar explicações de como ele funciona, eh quando que ele aprova, quando que não aprova, essas coisas. Eh,

**Aleff Alves Porto:** О.

**Daniel Gonçalves:** mas boa. Acho que aí esse ponto queria ver como é que a gente poderia se organizar para essa apresentação. Tipo, eh, aí, tipo, Manu, Alex, vocês querem eh fazer vocês dois ou tipo, eh, a gente, eu não sei como é que seria o melhor caminho pra gente apresentar, certo?

  
  

### **00:39:50**

  

**Manoel Jose De Freitas Neto:** Pô, queria muito se apresentasse. Se você não se você não quiser apresentar, eu apresento.

**Aleff Alves Porto:** Yeah. É porque eu tenho meias dúvidas ainda do do tipo storytelling ali, sabe? Tipo, beleza, a gente vai mostrar o chi e tipo o barra que review,

**Manoel Jose De Freitas Neto:** Sim, eu acho que tem que ser, tem que ser o tem que mostrar o TI, tem que mostrar o bar T review, tem que mostrar um exemplo dele. funcionando com um zelador. Eh, claro que assim não tem problema mostrar o os problemas que acontecem, né, e tal, ou problema lead. Eh, eu acho que valeria a pena mostrar aquele comando novo também do hardness, do review config, ele gera o ti. Ele gera o o ti, né, o o ti yamo, na verdade, e mostrar tipo que o o as métricas do ti. O o o Evandro tava me mostrando que o só no repositório de plugins o Ti teve mais de 1000 revisou não,

  
  

### **00:41:07**

  

**Aleff Alves Porto:** Uhum. É, tem a teste ali, né?

**Manoel Jose De Freitas Neto:** mas é, mas tem um outro que que é o Fendini que p\*\*\*\* tem 600 e pouco.

**Aleff Alves Porto:** Entendi. É, não sei. Acho que a gente pode se dividir aí.

**Manoel Jose De Freitas Neto:** Não, vamos vamos trocar uma ideia depois sobre isso. Vamos trocar uma ideia depois. A gente, eu puxo, eu puxo C, eu puxo C para falar mais tarde.

**Aleff Alves Porto:** Tá. Beleza.

**Daniel Gonçalves:** É, e também eh a gente pode, você não vai ficar sozinho nessa, né? A gente pode, a gente tiver conversa, vamos puxar uma agenda tática, talvez pra gente definir, escopar mesmo a que que a gente vai falar e tal.

**Aleff Alves Porto:** Não, show de bola.

**Daniel Gonçalves:** Eh, aí nisso entra, é porque assim, tem esse lado do X, do zelador que ele tá no development loop, né, que é aquele fluxo ali da implementação em si. Aí eu queria ver se a gente já conseguia começar a destravar alguns pontos do ambiente preview e do hypercare, né?

  
  

### **00:42:29**

  

**Daniel Gonçalves:** Que que eu pensei do preview? É a gente definir um escopo mínimo para ele entender o que que a gente quer desse caso do perview, né? Tipo, eh que que a gente entende como um perview saudável, em que cenários que a gente deve inserir o human del ou não? Eh, que que de fato o ambiente preview vai validar, porque já não é código mais, vai validar tela, vai validar uma um funcional. Eh, eu tenho dúvidas de o que que seria esse cara, sabe? Eu acho que a gente poderia usar essa semana para definir um escopo mínimo mesmo. Acho que para ver onde que a gente começa a trabalhar nele. A mesma coisa eh seria pro hyper care, que é a gente entender, tipo, beleza, que que a gente vai fazer com esse cara, como é que a gente vai fazer. a gente tem uma agenda quinzenal com foundation, inclusive ela tem hoje prevista eh com as lideranças de lá. Eu acho que aqui pro hyper care provavelmente a gente vai ter que alinhar com eles alguns pontos ou criar ver alguma dependência ou não de algum ponto de que a gente tenha com eles.

  
  

### **00:43:44**

  

**Daniel Gonçalves:** Eh, beleza. Aí eu acho que a gente poderia também já startar o hyper care, né? Aproveitar que aí eu não sei como Mateus vai voltar daqui a pouco, né? Mas eh que que você acha, Manu Alon? O Manu, você puxar um e nessa linha do Hyper Care de explorar

**Manoel Jose De Freitas Neto:** Угуm.

**Daniel Gonçalves:** ali e talvez o Mateus explorar essa questão do perview ali, sabe? Eu acho que a gente tinha conversado semana passada, Manu, eu não sei se essa linha se mantém, né? Mas a ideia é que o zelador ele atribua pontos ali da de validação desse ambiente preview ou a gente vai usar alguma outra solução. Eu lembro que o ALF eh em algum tempo passado fez até um spike de ferramentas externas ali, fornecedores, né, eh, que auxiliariam nessa ambiente de preview ali. Tipo, eu não sei se a gente vai usar também ou não. Foi assim. A gente vai ter um estudo grande aqui paraa gente fazer, né?

**Aleff Alves Porto:** É, realmente, tipo, não tinha nada consolidado ainda pelo Yeah.

  
  

### **00:45:00**

  

**Aleff Alves Porto:** O que eu achei

**Manoel Jose De Freitas Neto:** É fechado, mano. Vamos trabalhar nisso daí mesmo. E vamos trabalhar no Por mim tá tranquilo, tá? Por mim tá tranquilo. E a gente precisa definir esses dois escopos.

**Daniel Gonçalves:** Como é que é?

**Manoel Jose De Freitas Neto:** Por mim tá tranquilo, porque a gente precisa definir de fato esses dois escopos aí.

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** Só preciso que o Mateus volte aqui pra gente falar o que que a gente como é que a gente vai definir esse escopo, né? Acho que a gente precisa de uma forma de começar, né? Porque para trabalhar em cima do CAD, a gente ter de fato na sexta-feira uma definição mínima mesmo desse tema, sabe?

**Manoel Jose De Freitas Neto:** Sim, eu eu conto.

**Aleff Alves Porto:** Eu acho que tem alguns repositórios que já tem preview, né?

**Manoel Jose De Freitas Neto:** Eu acho que todas, na verdade, é é fazer de fato esse estudo, sabe?

**Aleff Alves Porto:** É como o preview é gerado ali na hora que a que a brand é criada, né?

  
  

### **00:46:46**

  

**Aleff Alves Porto:** Eu acredito seja isso, né? Tipo um CI gera o preview

**Manoel Jose De Freitas Neto:** Não, não é, não é bem que na hora, mas é você pode selecionar, sabe?

**Aleff Alves Porto:** PR, né?

**Manoel Jose De Freitas Neto:** Você pode selecionar aí, ó. Voltou.

**Aleff Alves Porto:** Porque eu tô pensando aqui, porque o zelador quando o X chama o zelador, né? f\*\*\* que é, eu acho que dá para ter mais um step no selador, né, que passe o preview também para ele avaliar, tipo, o próprio PR, né? E aí ter esse fluxo de que o PR fez, porque LLM tem essa capacidade, né, de tipo, ah, o PR tá bem descrito e o link do preview e aí, tipo, ali mesmo já subiu o open hands e o open hands conseguir fazer esse teste. Se for o front end, tipo, eu uso playght, né? Se for a PI, ele vai gerar as evidências. Faz sentido.

**Manoel Jose De Freitas Neto:** É um estudo que parece ser feito mesmo.

  
  

### **00:48:08**

  

**Manoel Jose De Freitas Neto:** Mas, Mateus, você voltou aí. Eh, fala de novo aí, ô Dani.

**Mateus Teixeira Castro:** Eu tava de fone, eu consegui ouvir.

**Manoel Jose De Freitas Neto:** Ah, não, não.

**Daniel Gonçalves:** Ah, ah, então aí acho que é isso, a gente meio que se organizar de como que a gente pode começar a estudar sobre esse ambiente de preview, que que a gente quer dele e do hyperc, né? Eu acho que seriam dois spikes, eu imagino, né? Tipo duas validações ali para eh, na verdade, dois discoveries, né? Pra gente começar a ter de fato cards depois. Aí, Mateus, um queria ver eh, assim, eh, acho que a gente tem alguma ideia, mas ainda não sabemos exatamente o que que a gente quer desse ambiente de preview. Aí você como é que você gostaria de tocar? Tipo, você dá uma estudada inicialmente para entender esse fluxo aí depois a gente marca uma, talvez uma agenda de refinamento ou alguma coisa desse tipo?

**Mateus Teixeira Castro:** Acho que pode ser eu puxar um estudo aqui hoje aqui para para ver isso e a gente pode marcar isso, tá?

  
  

### **00:49:31**

  

**Mateus Teixeira Castro:** Talvez na manhã, na parte da tarde, ou então também dá para falar assim que também pelo canal ali também. Eu acho que funciona bem também.

**Daniel Gonçalves:** Não, beleza. É, o canal ali sempre funciona e a gente vai se anando sobre isso aí. Eh, se ajudar de alguma forma, Alf aquele, isso tá lá no giro, né? Tipo aquela spike que você fez, acho que tá no confluence na verdade, né?

**Mateus Teixeira Castro:** Tá mutado.

**Daniel Gonçalves:** Tá, tá mutado.

**Aleff Alves Porto:** Vou caçar lá e e jogo no canal pra gente.

**Daniel Gonçalves:** É. E aí pode ser interessante para você ter uma base, Mat do ponto que a gente olhou isso. Talvez alguns pontos lá podem ter envelhecido, né? que tem algum tempo já que foi feito esse spike, mas é bom para pelo menos ter uma ter um cheiro ali do de alguma coisa saber.

**Manoel Jose De Freitas Neto:** Eu tava conversando com Aurélio hoje e aí eu vou é é muito sobre isso daí. Vocês querem ver a minha a minha visão disso daí?

  
  

### **00:50:50**

  

**Manoel Jose De Freitas Neto:** Eu acho que já vai partir de um ponto já é legal ter um ponto de partida,

**Daniel Gonçalves:** Pode ser.

**Manoel Jose De Freitas Neto:** tá? M.

**Daniel Gonçalves:** Ô Manu, só antes de você mostrar,

**Manoel Jose De Freitas Neto:** Termina aí, termina aí.

**Daniel Gonçalves:** acho,

**Manoel Jose De Freitas Neto:** Claro.

**Daniel Gonçalves:** acho que você tava tava eh a gente chegou a andar com esses caras, isso aqui é de semana passada, que é corrigir configuração do Harness em cada repositório e remover atfática temporários gerados pelo

**Manoel Jose De Freitas Neto:** Não, a gente fez isso daí na quinta-feira, né?

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Acho que na sexta a gente não pegou para ver.

**Daniel Gonçalves:** é tipo, a plena, foi terça, né? Mas eh acho acho que a eu não criei esses cards lá no vídeo aí acho que a gente não ou aí talvez seja,

**Manoel Jose De Freitas Neto:** Não, as não foram do brainstorm.

**Daniel Gonçalves:** não foi da play.

**Manoel Jose De Freitas Neto:** Ah, p\*\*\*. Então, a gente não pegou não.

  
  

### **00:51:50**

  

**Daniel Gonçalves:** Aí, talvez a gente olha isso, uma site quest para ser

**Manoel Jose De Freitas Neto:** Não, mas eu pego isso daí, cara. Só de boa.

**Daniel Gonçalves:** boa. se quiser compartilhar aí, por exemplo.

**Manoel Jose De Freitas Neto:** Tá. Eu vou voltar para esse meu desenho que eu tava tendo. Deixa eu só botar uma uma segunda tela para ficar vendo vocês aqui. Muito bem, muito bem, muito bemudo bem. Vocês estão vendo minha? Vocês não estão? Vocês estão vendo o escal, né? O telw, né?

**Daniel Gonçalves:** Sim. M.

**Manoel Jose De Freitas Neto:** Bom demais. Então, vamos falar um pouco sobre software factors. a gente e Software Factories e sobre o SD SDLC, geralmente a gente tem um a gente às vez a gente tem um um certo um um certo um certo fluxo, né? A gente tem uma criação de uma isso, isso aqui, seja no Gira, seja no Pit Hub, seja onde for.

  
  

### **00:53:51**

  

**Manoel Jose De Freitas Neto:** Geralmente a gente vai fazer uma triagem disso daqui. Então, a gente vai entender se qual é a isso do gira que a gente vai que a gente vai pegar, como é que vai ser as coisas e tudo mais, o que é que a gente vai fazer e assim por diante. A partir da triagem, a gente vai fazer um planejamento, fazer um planejamento dessa ISO, né? a gente vai entender se ela é, se ela funciona, como é, que que a gente vai mudar, vai entender ela. Se a gente aí às vezes a gente tem um problema que é um problema de a ISO não tá muito bem feita, que aqui eu vou colocar um quadradinho aqui, vou mudar o o shape dele, é um losângulo, que é a ISO. tá construída. Legal. Ou seja, o que é que significa isso aqui? Eu tenho todas a eu tenho tudo necessário para começar essa isso.

  
  

### **00:55:07**

  

**Manoel Jose De Freitas Neto:** Tenho. Se eu não tiver, se eu tiver, eu começo com a d executar ela. Se eu não tiver, eu volto ela paraa triagem. Vocês concordam comigo? Geralmente é isso aqui que acontece, certo?

**Aleff Alves Porto:** Mas triagem não deveria ir para algum refinamento coisa do tipo?

**Manoel Jose De Freitas Neto:** Calma, porque aqui, ó, eh, acho não tá bem feito. Então, aqui eu vou refiná-la. Mas de fato ela voltou paraa triagem, né? Tá. Tá. Desculpa, ela não voltou bem pra triagem, mas ela ela tá ainda pro a gente meio que fez isso daqui mesmo. Ela precisa ser refinada, né? Depois de refinado, a gente vai e executa ela. Entendemos, fizemos, mudamos o que precisa modificar e aí vamos executar ela. Depois de executar ela, a gente vai fazer um certo review.

  
  

### **00:56:42**

  

**Manoel Jose De Freitas Neto:** Tá certinho? Tá. Na verdade, a gente vai fazer o teste, né? testar ela. E em paralelo a gente pode fazer um review. É isso daqui que acaba acontecendo no nosso nosso fluxo mesmo, sabe? Não, não tô falando nem fluxo outros fluxos. Beleza? Fizemos o review, fizemos o teste, ela tá ela tá ela tá ela funciona. A gente vai deploiar ela e depois a gente vai acompanhar ela em PRO. Tudo bem? Isso daqui tá certo. Esse vocês concordam que é é exatamente isso aqui que a gente faz mais ou menos morales. Então, beleza. Eh, hoje a gente pode hoje meio que a gente já tá meio que a gente já tá fazendo isso daqui em produção em com os nossos agentes no cloud Cod.

  
  

### **00:58:12**

  

**Manoel Jose De Freitas Neto:** Só que esse fluxo aqui tem um problema que ele ainda tá sendo ele ele não tá sendo tão autônomo assim, né? Só que a gente já tem um cara que cobre isso daqui, que é o ti e o zelador. A gente já tem um cara que cobre isso daqui que é o zelador. Falta esses caras aqui, ó, que hoje a gente ainda não tem. Só que aí o que que acontece? E também e esse daqui tá fora, né? Não é a gente com uma criação de uma isso, mas digamos que aqui a gente tem o a a issue creator, o harness mesmo. Beleza. E aqui o Harnas, ele até tá cobrindo tudo, né? Não vou, eu vou deixar implícito aqui o rá, tá bom? Eh, vocês entendem que a gente já tem uma uma uma fábrica de software aqui? Já, não tá?

  
  

### **00:59:55**

  

**Daniel Gonçalves:** É, vários produtos já, né? M.

**Manoel Jose De Freitas Neto:** É, só que a gente tem um problema que é eles não se conversam, quer dizer, que os zeladores conversam, mas o zelador ele não ele não pega outros outputs, ele só pega o output do GitHub. E aí quando a gente fala de uma de softwares autônomos, né, por exemplo, o que importa na verdade é o input, a execução e o output. É isso daqui que a gente tem, é isso daqui que importa mais ou menos. O input ele pode ser qualquer coisa. Isso aqui pode ser um abrook, isso daqui pode ser um uma chrom. Isso daqui pode ser um command. Isso daqui pode ser um slack. Isso daqui pode ser um gira. Isso aqui pode ser um GitHub. Esse daqui pode ser datadog. Aqui pode ser biscoitinho e esse aqui pode ser outra gente.

  
  

### **01:01:27**

  

**Manoel Jose De Freitas Neto:** Então o que que acontece? Eh, careta essa p\*\*\*\*. A execução ela pode ser qualquer agente, você não concordem? Qualquer LLM com haras que tenha skills e cloud e execute na cloud. A gente nisso daqui a gente tem o zelador e o kid. E o output, ele pode ser um PR, ele pode ser um gira, ele também pode ser qualquer coisa. Então isso daqui pode ser um PR, pode ser um comit, pode ser uma análise, pode ser um PDF, pode ser um HTML, pode ser uma resposta no SLX. A seri qualquer coisa. E aí, tendo isso em mente, a a ideia que eu tenho, que eu tava até que eu tava comentando com o eu tava comentando com o Aurélio aqui, M. Eu vou até fazer o vou falar as a mesma coisa que eu respondi, que eu falei para ele, ó. Eh, o Zelador Possi tem literalmente o fluxo de uma fábrica de soft.

  
  

### **01:03:17**

  

**Manoel Jose De Freitas Neto:** Mas e se a gente fizesse outros zeladores ou fazer o zelador acionar outros agentes como ele tá fazendo com o K? Porque hoje o zelador ele não tem um trigger do GitHub, ele já tem o trigger do GitHub, mas podemos fazer outros triggers, datgra. Só que eu não queria repetir código para isso. Então talvez usar MCP Gate, fazer todo mundo usar o Harnas, inclusive fazer todo mundo usar o Harness é uma ótima coisa. Por quê? Porque o Harnas ele é um conjunto de skills. Eh, o Harnas e para e pros e pro zelador o e pro zelador e outras pessoarem o harness, a gente tem um certo problema que apesar da gente ter o usar o que apesar da gente já ter modificado o harness para caramba, o harness ainda tem alguns comandos e outras coisas que não são escritos. Então, a gente poderia modificar mais ainda o Harness para que ele não dependesse tanto de comandos e dependesse quase que exclusivamente de skills.

  
  

### **01:04:24**

  

**Manoel Jose De Freitas Neto:** Mas a minha a o que eu tô querendo dizer aqui é que a gente já tem uma software factory, só que elas não se elas duas não se conversam direito. E aí, o que é que eu quero fazer? O que é que eu tô pensando pra gente fazer? Eh, eu tô pensando que a gente tem que ter uma uma software factory que consegue utilizar outros agentes, que ela consiga de fato chamar todo mundo através de um determinado input. Então, pô, se a gente pega o agente que o Mateus criou, agente que o Mateus criou, ele é um monorrep, onde ele tem alguns inputs, seja slack, seja o Gira, e ele vai chamar outros agentes específicos para eles. A questão é que ele vai chamar e eles vão rodar tá na cloud, mas ali tem um ali mora um problema. que é se todos os agentes tiverem só na no monorpor, a gente consegue até ter uma governância disso, mas é um saco para fazer o para fazer que com que todo mundo tenha um um próprio contêiner e é a própria coisa.

  
  

### **01:05:47**

  

**Manoel Jose De Freitas Neto:** Então, o que que eu tô querendo fazer? O que que eu tô pensando? Primeiro aí a gente volta para cá. Primeiro a gente evolui um pouco Mas o hardness para que ele saia de ter tantos plugins assim e a gente para na verdade comandos, não, plugins, para que ele tenha de fato ali um mais skills com que os agentes possam utilizar. Já existe inclusive um PR no zelador. Eh, deixa eu pegar aqui o PR aqui. Não sei se você viu, ô, ô Ale, quando foi lá olhar o zelador que já viste esse PR lá. Deixa eu entrar no Creditas agente. Agente. Eu tô aqui olhando. Acreditas aí. Aí, tá aqui, ó. Eu vou compartilhar essa tela com vocês. Já existe esse esse PR aqui que ele tá no que ele tá em draft.

  
  

### **01:07:00**

  

**Manoel Jose De Freitas Neto:** Eh, e aí, beleza, eu preciso eu preciso analisar ele. Mas a ideia dele é que ele execute o, é que ele faz, faça com que o o zelador chame o Rahá Nestesk. a pipeline do harness test. E aí, beleza, preciso, né, colocar aqui as coisas do modificar aqui as coisas que o Aurélio falou. Fez, ele fez o o babysit, fazer literalmente fazer o babysit per, né? Foi só um amp de teste. Mas aqui a ideia é que é fazer com que o zelador utilize o harness fazendo o quê? O o zelador, eu vou colocar atrás da documentação, o zelador ele vai fazer o download do vai fazer como se fosse um Bitcoin dentro do do cr dentro do plugin, dentro do creditas, o o dentro do nosso plugin, né, para que ele consiga utilizar, fazer fazer a utilização dele. Eu testei. Eu eu quero testar só com o TESC, porque como a gente fez aquele lane lá que aquele lane mais quest, ele não precisa tanto assim do pleno e ele e o zelador já tem o modo pleno.

  
  

### **01:08:25**

  

**Manoel Jose De Freitas Neto:** Então eu queria primeiro entender como é que eles vão funcionar para que eles consigam trabalhar entre si, saca? Então aqui, ó, o agente do do zelador, ele vai carregar o prompt para começar o teste, tá? Aqui, ó, ele vai instalar e tal. Claro que agora que eu agora que eu mudei, ele precisa de ele precisa até fazer mais coisas, né? preciso até fazer mais mais mudanças aqui, mas a ideia é que a gente já comece a ter o zelador conversando, fazendo uso do hard. Por que isso? Porque com que porque a minha ideia é que o hardness seja esse centralizador de skills, centralizador do do life cycle, que é o que a gente já faz com ele, mas a gente precisa fazer com que o zelador e outros agentes eles funcionem igual ao igual a gente, igual ao nosso dia a dia aqui, contando que eles têm um input. E aí que vem.

  
  

### **01:09:31**

  

**Manoel Jose De Freitas Neto:** E aí, beleza? Esta é a nossa, essa foi a primeira coisa que eu pensei. Segunda coisa, foi com que foi com que a gente eh começasse a dar eh foi com que a gente parasse de rodar o zelador via Git e os agentes, né, via Git. e rodar agora eles na Cloud Fant em workers da Cloud Fant. Por quê? Porque a cloud firework porque a cloud a cloud, meu pai do céu, a cloud f agora tem um sdable objects, que é isso daqui. Que que isso daqui faz? Isso daqui faz com que o a gente crie um worker e esse worker vai ser um agente, vai ser como se fosse uma lâmbida, ele vai tá lá, vai ser efêmero, vai ser bonitinho, mas ele vai ter um um objeto durável com que ele tenha com que ele carregue o estado dele.

  
  

### **01:11:03**

  

**Manoel Jose De Freitas Neto:** Isso daqui vai fazer, isso daqui faz o seguinte, imagina que antes que cada passo que o que o nosso agente de fez, chamada de TU, chamada de LLM, eh execução de uma de uma de uma tarefa, qualquer coisa seja gravada num Jzon dentro de um F3 da vida, exemplo, tá? Não é bem assim, mas é mais ou menos assim. Quando o worker lançar novamente, se eu se aquele agente falhar, eu consigo fazer com que ele volte dar o último passo que ele fez, porque todo o estado dele eu tô guardando. E aí eu posso guardar isso daqui por tantos e tantos tempos. E mais, eu posso além disso fazer com que esse, isso aqui é o código, tá? Eu posso? fazer com que agentes se conversem entre si para entender qual o estado de um com o outro através de requisições get. Ou seja, eu posso transformar isso daqui dentro de um, posso transformar isso daqui um agente como se fosse como se ele tivesse um, eu posso dar um API para ele e eu posso dar um estado para ele e ele vai conseguir conversar com outros agentes.

  
  

### **01:12:29**

  

**Manoel Jose De Freitas Neto:** Além disso, ele também vai eh ele também vai poder conversar com outro, ele também vai colocar outra, vai poder fazer outras atividades, né? seja receber um evook do datadog dizendo que que é basicamente um alerta, seja observar o datadog e aí ele vai criar um a dentro do GitHub e aí outro agente vai utilizar. Porque a minha ideia, se eu a minha ideia que eu que eu tô pensando para esse pro preview é a gente ter um loop dentro, é a gente ter vários loops. Imagina que eu tenho um loop aqui e aí eu tenho dentro desse loop um outro loop. E dentro desse loop eu tenho um outro loop também. E eles e esse loop aqui, ele tá dentro de um loop maior. Por quê? Eu vou sempre ter um input. Esse input ele vai disparar, ele vai tá sendo observado por um agente. Isso.

  
  

### **01:14:25**

  

**Manoel Jose De Freitas Neto:** Se a gente pode ser qualquer agente configurado para esse input, tá? E aí depois eu vou desenhar melhor isso daqui. Mas se a gente vai fazer o plan, test, execute e tudo mais, vai gerar um output, que esse output pode ser um input para um outro agente. Então, pô, vou dar um exemplo concreto disso daqui. A gente tem o e o review execut. Vamos falar do preview. A gente tem o PR. E aí aqui dentro para cuidar do PR a gente tem o Q mais o zelador. O zelador, o que é o zelador? Não sei ainda. Vai executar o preview. Quando o preview for, quando a action do preview terminar, o, eu não sei se isso daqui funciona, tá? Mas eu vou ter, eu vou fazer com que o zelador escute a action daquele PR, daquele PRG.

  
  

### **01:16:11**

  

**Manoel Jose De Freitas Neto:** Vai lá, vai lá, vai lá, Mateus.

**Mateus Teixeira Castro:** Valeu pessoal aqui nessa aqui.

**Manoel Jose De Freitas Neto:** E aí eu vou fazer com que o zelador, por enquanto é o zelador, tá? Não sei se de repente a gente até abre um outro, a gente até precisa criar um outro, um outro gente para isso. Ou talvez a gente evolua o que para isso, mas vai fazer o teste, algum gente vai fazer o teste de preg. E esse agente basicamente vai fazer o teste e vai novamente produzir um output. E esse output dele vai ser passou, não passou. Se por sua vez, muito provavelmente vai ser dentro desse PR aqui, vai seguir esse fluxo até isso daqui. Ele, esse aqui ele é executado, né, até de fato eu ter o o pergunt

**Aleff Alves Porto:** Eh, eu fiquei tipo com a dúvida de esse fluxo seria autônomo ou teria humano no meio aí comando. Yeah. Travou, né, Manu?

  
  

### **01:18:09**

  

**Aleff Alves Porto:** Tá, você tá mutado, Duda.

**Daniel Gonçalves:** e travou numa posição boa.

**Aleff Alves Porto:** Pô, eu achei que tava observando. Que isso?

**Daniel Gonçalves:** Mas da sua dúvida, esperar voltar, mas eu acho que vai ser aquele cenário, né? Tipo, acho que o humano entra por exceção, né? vai ser autônomo ou norte acho, vai depender

**Aleff Alves Porto:** voltou para nós.

**Manoel Jose De Freitas Neto:** Caiu do caiu. Caiu do nada, velho. Vejam aí, me falem aí. Tá, faz sentido isso que eu falei.

**Aleff Alves Porto:** Então eu perguntei aqui, eu tava, a dúvida que eu perguntei, não sei se você escutou, é se esse fluxo seria full autônomo ou teria humano no meio aí.

**Manoel Jose De Freitas Neto:** Então, é algo que a gente ainda precisa decidir.

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** Eh, mas assim, em teoria, na para mim eu acredito que tem que ter alguns,

**Aleff Alves Porto:** Угу.

**Manoel Jose De Freitas Neto:** que tem que ter alguns gates gates humanos. Por exemplo, o PR ele nunca vai ser mejeado automaticamente por enquanto.

  
  

### **01:19:18**

  

**Manoel Jose De Freitas Neto:** De repente alguns outros algum outro algum outro tipo de PR quando ele tiver mais maduro nesse fluxo, a gente consiga e assim por diante. Mas esse talvez essa comunicação entre um agente recebe um input, faz uma faz uma execução, produzitude que um outro agente escuta, não talvez não seja não precise de um humano de um humano intervin.

**Aleff Alves Porto:** Eh, até mostrar um negócio da Cloud Flir ali. A ideia seria hospedar os agentes ali, tipo, alguma coisa desse tipo.

**Manoel Jose De Freitas Neto:** É, a ideia seria hospedar os agentes em em workers da cloud mesmo. Eh, a gente pode até utilizar uma uma alternativa de de objetos duráveis, que é o C ID, que ele é um self hosted, mas talvez a a gente já tem muita integração com a cloud flare e a cloudf já tem esse dec para que facilitam muito a nossa vida. E existe também uma nova uma nova um novo framework, a nova Lib, né, que é o P durable.

  
  

### **01:20:40**

  

**Manoel Jose De Freitas Neto:** Deixa eu pegar aqui para vocês. Compartilhar aqui. Quem é esse cara aqui, ó? Yeah. Ele é um ele é um um alíb que ajuda a gente a exatamente fazer esse processo de de contexto entre a gente, sabe? Ele vai criar um hardness pra gente. Funciona com Open Code junto, com o open o open hand junto e e tá tudo certo. Eh, e a gente poderia utilizar esse esse tipo de coisa. O próprio FDK do da Cloud Clar, ele já usa esse aqui por baixo distância. Então, cloud durable aqui ele já usa utiliza isso daqui como por baixo dos panos. Então a gente consegue criar uns rangers para utilizar para criar agentes como isso daqui que recebem esse tipo de contexto.

**Aleff Alves Porto:** Boa. Hum. Tô pensando aqui se uma forma de criar esse ambiente preview é porque a a gente a gente fica hospedado na WS, correto?

  
  

### **01:22:31**

  

**Manoel Jose De Freitas Neto:** Não, os ambientes de preview já já existem, já funcionam, não precisa nem ser criado.

**Aleff Alves Porto:** É porque eu acho que eu não tenho certeza se são para todos ainda, sabe? Eu acho vão ser,

**Manoel Jose De Freitas Neto:** Mas vamos ser,

**Aleff Alves Porto:** né? Não entendi.

**Manoel Jose De Freitas Neto:** vai ser para tudo.

**Aleff Alves Porto:** É, então se a gente tiver o RL de preview, acho que é mais entender onde a gente vai deixar essa comunicação visível aí para todos os agentes, né? Então acho que essa parada Cloud Freir aí é uma boa opção mesmo.

**Manoel Jose De Freitas Neto:** É o mesmo. Isso daqui vai ser o começo, porque depois a gente vai, eu vou querer criar uns agents pra gente entender o que cada agente tá, o que que cada agente tá fazendo.

**Aleff Alves Porto:** Entendi. No caso, por exemplo, o o Mateus saiu que o o agente catelor ele é tipo um lang graf.

**Manoel Jose De Freitas Neto:** Ele usa em grab.

**Aleff Alves Porto:** Nossa, ideia é usar isso também ou não?

  
  

### **01:23:47**

  

**Manoel Jose De Freitas Neto:** Não sei, velho. Não sei. Eu só pensei na arquitetura. Ainda não pensei no design. Eu vou pensar no design aí.

**Aleff Alves Porto:** Entendi.

**Manoel Jose De Freitas Neto:** Mas aqui só vocês entenderem, a gente pode se basear eh nessa ferramenta aqui, inclusive, se a gente quisesse até, ah, não queremos fazer nada disso que nada disso que o Mandal tá propondo. De repente vai criar isso daqui, vai comprar isso daqui, que isso daqui é uma soft effect. Eh, eu particularmente não quero, tá? Eu queria criar, eu queria criar mesmo. Eh, mas é, mas é isso. Basicamente a ideia não muda, tá? A ideia é a gente ter, agentes que recebem outputs, produzem algo e fazem e fazem esse output.

**Aleff Alves Porto:** Bacana, pô. A gente já tem uma base.

**Daniel Gonçalves:** Eu acho que para um início de de discover, refinamento técnico ali, acho que a gente já tem uma uma base legal assim que aí dá para ter uma aí o Mateus acho que ele tem uma base, né, para ele poder trabalhar em cima.

  
  

### **01:25:09**

  

**Daniel Gonçalves:** Eu vi que ele ele me falou que que era um papo com a Pri lá de Pip. Aí não dava para dar um denai, é porque também já tinha estourado o tempo aqui.

**Manoel Jose De Freitas Neto:** Não,

**Aleff Alves Porto:** Tá assim.

**Manoel Jose De Freitas Neto:** já tinha também tinha.

**Aleff Alves Porto:** Legal, pô. Entendeu? Assim, eu não sei, tipo, se a gente vai para esses fluxo mais factory. Eu digo da a pergunta do humano é por, eu acho que o harness ali dentro do cloud é mais tá mais nesse, nesse segmento ali de humano revisando spec, coisas do tipo. E talvez se a gente não for usar muito isso, talvez não tenha necessidade de entregar com ele, sabe? Nesse fluxo,

**Manoel Jose De Freitas Neto:** Hum. Pior que não,

**Aleff Alves Porto:** você acha que Não.

**Manoel Jose De Freitas Neto:** mas a gente vai usar muito desse. Não, não sei exatamente se a gente vai usar esse fluxo específico, mas a gente vai usar algo muito similar,

**Aleff Alves Porto:** Угу.

**Manoel Jose De Freitas Neto:** não só o não só necessariamente fluxos do dentro do terminal aqui para os humanos, mas até o fim do quarter aí muito provavelmente a gente vai ter que ter algo pilotando nesse nessa arquitetura aqui.

**Aleff Alves Porto:** Show.

**Manoel Jose De Freitas Neto:** Mas é isso. E e eu vou passar, eu vou desenhar mais isso daqui, eu vou melhorar, né? E aí eu vou eu vou mostrar lá para nós, pra gente entender.

**Daniel Gonçalves:** Boa. Beleza. Temos um um plano aí pra semana, então, né?

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** Vários deles, na verdade.

**Manoel Jose De Freitas Neto:** Vai ser um tranco louco.

**Aleff Alves Porto:** Beleza.

**Manoel Jose De Freitas Neto:** Simbora, então.

**Daniel Gonçalves:** Bora mais.

**Aleff Alves Porto:** Ho.

  
  

### **A transcrição foi encerrada após 01:27:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
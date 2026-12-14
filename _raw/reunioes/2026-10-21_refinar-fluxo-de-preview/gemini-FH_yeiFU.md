# **ð Observações**  

 out. 21, 2026

## **Refinar fluxo de Preview**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [Refinar fluxo de Preview](https://calendar.google.com/calendar/event?eid=N2pyN3NwZ2lrNXV2Ymk0YjhkZHRka3BlNWcgZGFuaWVsLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?usp=drive_web&tab=t.uw36d8lv473a) 

  
  

### **Resumo**

Debate sobre preview e foco em stage e automações via Harness  
  
**Avaliação do ambiente preview**  
Aurelio Saraiva explicou que o ambiente de preview possui limitações severas. A equipe concluiu que o preview serve apenas como teste de fumaça.  
  
**Inviabilidade do sandbox**  
Mateus Teixeira Castro propôs um ambiente de sandbox. Aurelio Saraiva descartou a proposta por causa da interdependência entre aplicações.  
  
**Consenso sobre o stage**  
O grupo decidiu abandonar o preview no trimestre. A equipe focará em automatizar o processo de takeover de stage e testes de fumaça.

  
  

### **Decisões**

## **Alinhada**

  - **Suspensão do foco em ambientes de preview** A equipe alinhou o consenso de não focar no ambiente de preview neste momento do projeto.
  - **Adoção de estratégia baseada em stage** A equipe concordou em adotar a estratégia de automação de takeover e validações em ambiente de stage.
  - **Abandono do Foco no Ambiente Preview para o Q4** O grupo concordou em não focar no ambiente de preview no quarto trimestre, optando por priorizar a facilitação de testes e validações em staging.
  - **Automatização de Takeover e Testes em Staging** Ficou decidido implementar automações via agente para simplificar o processo de takeover e testes no ambiente de staging para os desenvolvedores.
  - **Elaboração de Design Document com Métricas e Cenários** Mateus ficou responsável por elaborar um design document detalhando os cenários de automação e as métricas de sucesso da nova proposta.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Remover pontos cloud: Remover as configurações de pontos cloud identificadas como problemáticas. Isso evitará problemas de replicação e reporte de dados duplicados.
  - \[Aurelio Saraiva\] Criar script: Desenvolver e executar um script no wrapper para corrigir problemas de replicação de dados. Esta ação visa resolver instabilidades reportadas anteriormente.
  - \[O grupo\] Automatizar takeover: Implementar um comando automatizado para realizar o takeover do ambiente de staging. O objetivo é reduzir a carga de trabalho manual e o monitoramento necessário pelos desenvolvedores.
  - \[O grupo\] Configurar testes de fumaça: Instruir os agentes do Harness para realizar testes de fumaça automatizados após a aprovação de Pull Requests. Esta configuração garante que as aplicações estejam minimamente funcionais antes de qualquer deploy.
  - \[Mateus Teixeira Castro\] {Criar Documento de Design}: Elaborar um documento detalhando os cenários de automação e as formas de métricas para a nova estratégia de qualidade.
  - \[Aurelio Saraiva\] {Remover Pontos Cloud}: Desenvolver um script para a remoção de pontos cloud e executá-lo no ambiente.
  - \[O grupo\] {Automatizar Smoke Tests}: Configurar os agentes do Harness para executar testes de fumaça automaticamente após a aprovação de Pull Requests.
  - \[Mateus Teixeira Castro\] Desenhar Cenários: Desenhar cenários de automação para o fluxo de teste e definir a estratégia de métricas para avaliar o impacto dessa implementação, incluindo a necessidade de intervenção manual.
  - \[Mateus Teixeira Castro\] Criar Documento de Design: Criar um documento de design contendo a proposta técnica detalhada para a nova estrutura de teste em staging para posterior debate pelo grupo.

  
  

### **Detalhes**

**Remoção de pontos cloud**: Aurelio Saraiva propôs a remoção dos pontos cloud do ambiente, mencionando que a estrutura está gerando problemas com dados replicados e relatórios incorretos. Manoel Jose De Freitas Neto concordou com a medida, afirmando que a equipe já havia planejado essa alteração e faltava apenas a execução, que Aurelio Saraiva se comprometeu a realizar por meio de um script rodando no Harness.

-----

**Mapeamento das limitações do ambiente de preview**: Daniel Gonçalves iniciou o debate sobre a validação de implementações e quality gates antes do deploy, questionando como definir e utilizar um ambiente de preview ([00:06:48](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.8w19zx6sy8q4)). Aurelio Saraiva explicou que o ambiente de preview possui limitações severas, funcionando de forma isolada e parcial, pois não compartilha banco de dados com o stage e falha ao testar alterações em Kafka, SQS, cron jobs ou migrações de banco de dados que causam mudanças estruturais sem suporte a reversão ([00:08:12](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.acyimz58uzio)). Adicionalmente, Aurelio Saraiva apontou que aplicações com dependências externas complexas, fluxos de múltiplos PRs em serviços distintos ou componentes de interface e widgets front-end tornam a validação no preview inviável sem instruções manuais detalhadas ([00:09:17](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.ovs79z74pwb6)).

-----

**Utilidade do ambiente de preview como smoke test**: Daniel Gonçalves ponderou sobre como aproveitar elementos do ambiente de preview para validações automatizadas de código antes da homologação ([00:12:38](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.3lcuapxapb17)). Aurelio Saraiva argumentou que nem a equipe de desenvolvimento consegue utilizar o preview integralmente devido às limitações concorrentes, concluindo que o ambiente serve estritamente como um teste de fumaça para verificar se a aplicação responde minimamente e previne a quebra de contratos com consumidores, e não como uma validação funcional completa ([00:15:21](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.79s9an3ptmp1)). Manoel Jose De Freitas Neto acrescentou que o preview tem funcionado melhor apenas para telas novas no backoffice, mas que a solução de assumir o controle (takeover) do stage continua sendo a prática mais utilizada. Aleff Alves Porto complementou que pesquisas de mercado indicam agentes focados em testes de integração em vez de usabilidade devido à complexidade multi-ambiente ([00:17:38](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.ix11rrsj82x)).

-----

**Inviabilidade do uso de um ambiente de sandbox**: Mateus Teixeira Castro sugeriu a criação de um ambiente de sandbox efêmero com Docker Compose e local stack para permitir testes de escrita sem depender de stage ([00:21:33](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.fquybar7xumg)). No entanto, Aurelio Saraiva descartou a proposta, explicando que a infraestrutura da Creditas possui alto nível de interdependência entre aplicações, tópicos Kafka e chamadas de API, e que subir uma nova instância de banco de dados, Redis, SQS e S3 para cada pull request levaria cerca de quatro horas, tornando o processo impraticável ([00:22:33](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.o2ay81rpk40q)). Aurelio Saraiva defendeu que a alternativa mais viável para testes integrados é a execução local na máquina da pessoa desenvolvedora utilizando Docker Compose, desde que evoluída para testes de caixa preta em vez de chamadas diretas ao banco ([00:24:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.jgb2qzc8jsnv)).

-----

**Automação e monitoramento de pull requests com Harness**: Mateus Teixeira Castro questionou os momentos em que o ambiente de preview ou testes deveriam ser disparados no fluxo do Harness ([00:27:53](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.8c8059lkzo5f)). Manoel Jose De Freitas Neto esclareceu que atualmente a execução depende da ação manual da pessoa usuária através de tags, mas que existem comandos automatizados baseados em webhooks do GitHub que monitoram alterações sem necessidade de polling contínuo ([00:29:01](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.g6w0ndmxqil8)). Daniel Gonçalves ponderou sobre a necessidade de estruturar validações online e automatizadas após a aprovação de pull requests ([00:31:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.usmeetj3vern)).

-----

**Estratégia de testes integrados e smoke tests em stage**: Aurelio Saraiva argumentou que, em vez de focar no ambiente de preview, a prioridade deveria ser fortalecer a camada de testes de integração no ambiente de stage, permitindo a execução de testes automatizados de ponta a ponta que validem ecossistemas inteiros, como originação e pós-originação ([00:33:09](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.w3nleomu2zor)). Manoel Jose De Freitas Neto sugeriu a criação de um agente voltado para stage que utilize testes determinísticos do tipo smoke test em vez de monitoramento contínuo no Datadog, garantindo que contratos e chamadas HTTP funcionem corretamente após as alterações ([00:36:07](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.u4bh26b616u8)).

-----

**Consenso sobre o abandono do preview no trimestre e foco no stage**: Daniel Gonçalves questionou se a equipe estava convergindo para um consenso, ao que Manoel Jose De Freitas Neto, Aleff Alves Porto e Aurelio Saraiva confirmaram que o ambiente de preview deve ser descartado no momento por exigir esforço excessivo ([00:38:18](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.5l0xfjxex0je)) ([00:42:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.7s43n6dnr7pt)). O grupo decidiu focar em automatizar o processo de takeover de stage e a execução de testes de fumaça por meio de comandos para auxiliar o trabalho diário da equipe de desenvolvimento ([00:39:41](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.b0nnhzwnex0s)). Aurelio Saraiva observou que, embora a diretriz arquitetural de longo prazo seja restringir o acesso ao stage e forçar o uso do preview quando este estiver pronto, não há data definida para essa mudança, permitindo o uso contínuo do stage no momento ([00:42:58](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.uu4njh81jhi6)). Manoel Jose De Freitas Neto reforçou que a automação do takeover de stage ajudará a evitar conflitos e falhas causadas por ramificações desatualizadas ([00:40:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.1f55akxz93yr)) ([00:45:17](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.30m8xgovj4la)).

-----

**Métricas de sucesso, gargalos e próximos passos**: Daniel Gonçalves levantou a discussão sobre as métricas de impacto dessa nova estrutura, apontando que o objetivo principal é aumentar a velocidade de entrega (lead time) para o merge ([00:46:17](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.kizkj3w8eciq)). Daniel Gonçalves apresentou dados indicando que o tempo de vida mediano de um pull request é de quatro horas e meia a cinco horas, enquanto o tempo de um cartão completo é de quatro a cinco dias, demonstrando que gargalos anteriores no code review estão sendo mitigados pela adoção de inteligência artificial, e que a validação em stage será o próximo passo otimizado. O grupo alinhou que Mateus Teixeira Castro ficará responsável por elaborar um documento de design detalhando os cenários de automação e as métricas de invocação de IA, com posterior revisão conjunta de toda a equipe ([00:47:48](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.vd4kb1vsrsen)).

-----

**Escopo e Limitações do Ambiente de Preview**: Aurelio Saraiva iniciou a discussão apontando que o ambiente de preview possui muitas variantes e limitações, devendo ser focado em aspectos específicos como testes de API e prevenção de quebras de contratos para consumidores ([00:12:18](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.g5v3wwwxi978)) ([00:16:04](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.1pipmewejibb)). Daniel Gonçalves concordou, sugerindo que o preview sirva como um "quality gate" para homologação técnica após a aprovação de um "pull request" (PR) ([00:13:33](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.o0oh8pdekdze)). Em contraponto, Aurelio Saraiva e Manoel Jose De Freitas Neto destacaram que a equipe de desenvolvimento não consegue utilizar o preview plenamente para funcionalidades completas ou "CronJobs" devido a conflitos com a estrutura de "stage", funcionando na prática mais como um teste de fumaça ("smoke test") para garantir que a aplicação não quebre em produção ([00:14:54](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.tpeafvc20sln)) ([00:17:07](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.2ac7d5dgdnjm)).

-----

**Análise de Alternativas e Inviabilidade de um Ambiente de Sandbox**: Aleff Alves Porto mencionou que pesquisas de mercado focam em agentes revisores para testes de integração e que métricas de "canal deploy" trarão mais confiança do que a etapa de preview ([00:18:12](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.acwy70krwi0q)). Mateus Teixeira Castro propôs a criação de um ambiente de "sandbox" efêmero com "PostgreSQL" e "local stack" para escrita e testes ([00:20:46](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.9o5kp29a6xnu)). No entanto, Aurelio Saraiva argumentou que um ambiente totalmente autônomo é inviável devido ao tempo necessário para subir bancos de dados, Redis, SQS e S3, que levaria de 1,5 a 4 horas por PR ([00:22:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.jqou9b3l4lu3)). Como alternativa, Aurelio Saraiva defendeu a execução local na máquina da pessoa desenvolvedora via "Docker Compose" combinada com testes integrados de caixa preta baseados em API ([00:25:00](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.6pbyq5weip2j)).

-----

**Automação e Execução de Testes com Harness**: Daniel Gonçalves e Aurelio Saraiva estimaram que cerca de 90% dos fluxos se encaixariam em testes locais bem estruturados. Manoel Jose De Freitas Neto destacou que a ferramenta "Harness" já executa todos os testes durante a abertura de PRs ([00:26:57](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.yzbpdboxw9ji)). Mateus Teixeira Castro questionou se a automação da subida do ambiente deveria ocorrer antes do "merge" e discutiu o uso da ferramenta "Baby Sitter" para monitoramento assíncrono via "webhooks" do "GitHub" ([00:29:23](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.7ggr3ek0a0x3)). Manoel Jose De Freitas Neto confirmou que o "Baby Sitter" já realiza esse monitoramento de alterações de forma automatizada ([00:30:20](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.mifeagmlvj37)).

-----

**Testes de Integração em Stage e Monitoramento Determinístico**: Aurelio Saraiva sugeriu que, antes de focar no preview, o ideal seria fortalecer a camada de testes de integração em "stage", permitindo que uma ferramenta automatizada valide jornadas completas de ponta a ponta, como originação e pós-originação ([00:34:00](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.v8g0hoq79gqb)). Manoel Jose De Freitas Neto propôs inicialmente um agente observando o "Datadog" via "Hyperc", mas Aurelio Saraiva ponderou que testes de fumaça baseados em scripts JavaScript com chamadas POST são mais determinísticos para identificar falhas pontuais antes de consultar métricas no "Datadog" ([00:35:55](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.o6zi5y786iw7)). Daniel Gonçalves questionou se o grupo estava chegando a um consenso sobre abandonar o foco no preview para o trimestre atual ([00:38:11](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.shtz4fwkzfqp)).

-----

**Consenso sobre o Q4 e Automação do Takeover de Stage**: A equipe entrou em consenso de que o ambiente de preview não deve ser priorizado no momento atual ([00:38:11](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.shtz4fwkzfqp)). Manoel Jose De Freitas Neto e Aurelio Saraiva propuseram instruir os agentes do "Harness" a rodar testes de fumaça e automatizar o processo de "takeover" do ambiente de "stage", notificando a pessoa desenvolvedora quando o ambiente estiver pronto para testes ([00:39:50](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.8x1klojvps9a)). Daniel Gonçalves levantou preocupações sobre diretrizes de engenharia que desencorajam testes em "stage", mas Manoel Jose De Freitas Neto e Aurelio Saraiva argumentaram que a automação via comando resolverá problemas de branches desatualizados e falhas manuais, servindo como uma solução rápida enquanto melhorias arquiteturais maiores não são implementadas ([00:42:58](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.uu4njh81jhi6)).

-----

**Métricas de Desempenho, Gargalos e Próximos Passos**: Daniel Gonçalves e Aleff Alves Porto discutiram que o ganho principal dessa estratégia será a velocidade de "merge" e a entrega mais rápida de funcionalidades ([00:46:17](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.kizkj3w8eciq)). Daniel Gonçalves apresentou dados atuais, indicando que o tempo de vida ("lead time") de um PR é de 4 a 5 horas na mediana, enquanto o de cartões é de 4 a 5 dias, com 30% dos PRs já utilizando revisão por inteligência artificial (XI). Para os próximos passos, Daniel Gonçalves solicitou que Mateus Teixeira Castro elabore um documento de design ("design document") detalhando os cenários de automação e as métricas de acompanhamento para a proposta, o qual será debatido coletivamente ([00:47:46](https://docs.google.com/document/d/1es2BNPO1760U6pVVcxQPBJG2ZTHl6YkdI7xFH_yeiFU/edit?ouid=108913238464406425154#heading=h.myfzrmitxz3c)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=DqnRYY-ZplK_smX69l6SDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **Refinar fluxo de Preview - Transcrição**

### **00:02:25**

  

**Manoel Jose De Freitas Neto:** E aí, Mateus? Ô, dá uma segurada aí que eu vou só no banheiro aqui rapidão. Yeah.

**Mateus Teixeira Castro:** Beleza.

**Aurelio Saraiva:** Oi, pessoal.

**Mateus Teixeira Castro:** Opa.

**Manoel Jose De Freitas Neto:** E aí, gente?

**Aurelio Saraiva:** E aí, Mateus? Bem-vindo ao time aí mais insano. Acredita?

**Mateus Teixeira Castro:** Tô vendo aqui. É, é loucura e gritaria,

**Manoel Jose De Freitas Neto:** É cheio de coisa acontecendo.

**Mateus Teixeira Castro:** mano. Eu eu tô ficando maluco aqui, tentando acompanhar tudo ali. Mas é da hora. Eu gosto, eu gosto sim. O negócio ficar muito paradão, gravado muito não.

**Daniel Gonçalves:** E aí, galera,

**Aurelio Saraiva:** E aí,

**Mateus Teixeira Castro:** E aí,

**Daniel Gonçalves:** esse aí é o bom

**Aurelio Saraiva:** ó, eu vou remover os oos pontos cloud lá do, tá?

**Manoel Jose De Freitas Neto:** Pô, velho, eu já ia pedir para você fazer isso porque a gente já tá já planejei lá a mudança. Falta só executar.

  
  

### **00:05:00**

  

**Aurelio Saraiva:** Não, beleza, eu vou fazer o script e vou rodar no rapper.

**Manoel Jose De Freitas Neto:** Beleza.

**Aurelio Saraiva:** Negócio tá me gerando problema. Um monte de coisa replicada e reportar de frente.

**Manoel Jose De Freitas Neto:** Ah, tá me gerando também.

**Aurelio Saraiva:** Daniel, eu acho que eu te cortei. Não, não sei se eu

**Daniel Gonçalves:** Não, mas eu não perguntei é besta. Eu perguntar se esse aí é o que bom da Espanha.

**Aurelio Saraiva:** OK.

**Manoel Jose De Freitas Neto:** Que bom da fora.

**Aurelio Saraiva:** Que bola.

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** É quase quase isso assim. Se bom aqui também tá.

**Daniel Gonçalves:** Ah, é.

**Aurelio Saraiva:** Tem, tem, eu acho que tem outro,

**Manoel Jose De Freitas Neto:** Bom,

**Aurelio Saraiva:** tem uma mudança no nome ali, mas é, é a marca é a mesma.

**Manoel Jose De Freitas Neto:** bom.

**Daniel Gonçalves:** Ah.

**Mateus Teixeira Castro:** Que bueno.

**Manoel Jose De Freitas Neto:** Aí, aí tem aí tem até uma uma saiteria do do Ceará que é Maria Pitanga, velho.

**Aurelio Saraiva:** Sério?

**Manoel Jose De Freitas Neto:** É, não sei se na Espanha especificamente, mas tem na Alemanha.

  
  

### **00:05:53**

  

**Aurelio Saraiva:** Aí você vai ver quem é o Aí você vai ver quem é o dono. chinês,

**Daniel Gonçalves:** Basta chance.

**Aurelio Saraiva:** porque tem um tem um lugar aqui do lado aqui que se chama Amazônias, né? Aqui perto, cara. O cara faz uma tapioca, faz pastel,

**Daniel Gonçalves:** Eu

**Aurelio Saraiva:** faz açaí, sensacional, vende pão de queijo, um monte de coisa. proprietário chinês aleatório, assim, o cara nem fala, o cara nem fala espanhol direito.

**Mateus Teixeira Castro:** O o que bom lá na Espanha é diferente lá. É que bueno.

**Aurelio Saraiva:** É que ban isso aí, isso não,

**Daniel Gonçalves:** achei que era meme, mas então é sério. Ja.

**Mateus Teixeira Castro:** Eu não sei.

**Aurelio Saraiva:** não tem.

**Mateus Teixeira Castro:** É sério. Eu falei na zoeira aqui.

**Aurelio Saraiva:** É, e que bom aqui é pelo menos daqui vai ter sorvete, né? Que bom no Brasil é par de sopar sorvete, né? Go.

**Manoel Jose De Freitas Neto:** É ele mesmo mais gelado, né? Nem sorvete é ainda.

  
  

### **00:06:48**

  

**Manoel Jose De Freitas Neto:** Sobremesa gelada. Sobremesa gelada.

**Daniel Gonçalves:** Bom, pessoal, eu acho que eu marquei esse papo foi no início daquela trad, né? Eu acho que desde que marcou o papo e desde que eu marquei, na verdade, eu rolou alguns debates ali sobre eh esse ponto do ambiente de preview, mas eu acho que seria legal a gente pelo menos barelo, tipo, o que que a gente entende ali do seja um ambiente preview ou uma forma do deve conseguir validar a implementação de alguma maneira para ter esse quality gate pro pré-deploy ali, sabe? Eh, aí eu não sei se você preparou algo, Mateus, ou eh ou a gente pode fazer algum desenho aqui de alguma coisa. Queria entender o que que vocês pensam.

**Mateus Teixeira Castro:** É, eu até fiz aqui um um f um documento

**Aurelio Saraiva:** Bom, só queria tocar um ponto rapidinho antes de começar,

**Mateus Teixeira Castro:** aqui.

**Aurelio Saraiva:** enquanto abre aí,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né, que assim, eh, tá, tá claro para todo mundo como é que funciona no ambiente de preview, as limitações assim, é que tipo, eh, que a gente tem stage, a gente tem o preview, né, assim, eh, ou seja, stage é o que funciona integrado, né, e preview funciona isolado, mas o isolado é parcial, né?

  
  

### **00:08:12**

  

**Aurelio Saraiva:** Eh, porque tá falando que banco de dados, outras coisas é que eles têm, eles não eh usam compartilhar do do de stage, né? Eh, e não só isso, né? Mas eu eh eu tenho coisas que eu não consigo testar em stage mesmo no B de preview, tá? Eu tô fazendo alteração de cáfica. Cara, vou testar no preview? Não, não vou testar não, não vai funcionar. Por quê? Tá? A várias aplicações só configuram o PD de web para preview, não sobre nem work, tá? Isso não é uma regra também, tá? Então isso é importante ficar no radar. Por exemplo, se tiver uma alteração de SQS, um CFC da vida, eh, um Chrome Job, cara,

**Daniel Gonçalves:** S.

**Aurelio Saraiva:** a probabilidade disso rolar num Привет. viu? Eh,

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** baixa, tá? Eh, outras limitações aqui, eh, migration, cara, migration é um problema e drástico, porque assim, se a migration causa uma break change num banco de dado do tipo, ah, criou uma coluna not, né?

  
  

### **00:09:17**

  

**Aurelio Saraiva:** Eh, essa coluna não tem reverte, não tem haback, sabe? Oback é a única forma de fazer haback é eu abro per fazer uma migration, para revolver a colônia, sabe? Então é importante ter essa essas limitações aqui no no radar na hora que a gente tá fazendo a ficha, nós tem que mapear todos os cenários, né, eh, em volta do que que significa preview, tá? Aí eu tenho uns cenários que que eu preciso fazer teste, ou seja, pô, se eu mexer só na na IPI da aplicação, OK, eu consigo fazer um um teste de preview ali para bater no point, né, e simular se tá rolando alguma coisa ou não, tá? Só que várias aplicações também t dependências, ou seja, significa que para eu acionar um edpint, talvez eu tenha que pegar um edit de outra plataforma, por exemplo, né? Eh, eu tenho que pegar às vezes o ID,

**Manoel Jose De Freitas Neto:** Pass F.

**Aurelio Saraiva:** o ID document lá, por exemplo, opa, eu tenho que fazer o uploading docum para fazer o a chamada da IPI no serviço X PTO, ou seja, aumenta a complexidade, como é que vocês vão vão analisar esse esses pontos aqui, tá?

  
  

### **00:10:24**

  

**Aurelio Saraiva:** Eh, tem outros cenários, como por exemplo, eh, per depende de três PR diferente em serviços diferente, ou seja, como que coordenam, né, o obvi não se comunica. Esse é o ponto importante. O obet preview ele eh vai rodando na máquina da pessoa ou no caso do Bate preview, né, em si, né, só que as rotas internas que a aplicação bate paraas dependências dela é tudo B stage, tá? Ou seja, eh, se eu tiver dois PR que alteram, eh, duas aplicações e eu preciso testar, por exemplo, o side effect, eu não consigo testar hoje no modelo que a gente existe, tá? Eh, aplicações é eh front end, tá? Tem mais limitações ainda no processo, né? Só tô falando de customer journey web, customer journey widget ali, que é os que a gente mais tá usando agora ultimamente ali, né? Eh, os widgets são difíceis de ser testados, né? Eh, em AB preview, ele sobe. Abity preview, sobe, sobe tranquilamente. O Har sozinho consegue fazer isso? Não, R não consegue fazer isso sozinho.

  
  

### **00:11:33**

  

**Aurelio Saraiva:** Provavelmente o dev vai ter que deixar algum tipo de instrução para cada componente de preview, para cada componente de W, de como é que eu deveria testar aquela aplicação, sabe? Assim como, por exemplo, custom web. Como que eu testo o o custom web? Se eu tiver uma etapa lá que eu tô editando lá, por exemplo, um PR em docum na etapa de document, né, como que o Harner vai saber como que ele chega até a etapa de document? do tipo, como é que ele navega, por exemplo, do leit form, escolhe a proposta, escolhe biometria até ele chegar em docum. Só tô trazendo só os cenários aqui, né, o qu complexo essa questão de preview, tá? Eh, que é importante mapear todos esses cenários pra gente ver qual que seria a melhor estratégia pra gente a a atacar. Assim, tudo tem solução, sabe? Mas é importante olhar o panorama do saqu é e escolher dentro desses pedacinhos, olha qual desses pedacinho pequeninho agora do preview eu vou atacar nesse momento e não atacar o preview como todo. Olha, eu vou atacar o preview relacionado a teste de API, eu vou atacar o o preview relacionados a willage, né?

  
  

### **00:12:38**

  

**Aurelio Saraiva:** E e isso vai definir um pouco o escopo aqui do como trabalhar, porque cada coisa vai ter solução diferente, tá? Então eu só só queria trazer um panorama aqui que são coisas difíceis de explicar na tradu muitas variantes, né? E e não tá claro para todo mundo no dia a dia, porque cada um das vezes trabalha com o seu contexto e no seu contexto funciona, mas quando a gente olha para um contexto como um todo, cara, a possibilidade aqui aumenta drasticamente, né?

**Daniel Gonçalves:** Sim. É, eu acho que com as os pontos que você trouxe, acho que a gente dá o frame do que que é o preview aqui pra gente no momento. Acho que é o ideal. Eh, eu entendo que o ambiente de preview ele nunca vai, tipo, mesmo que a gente resolva todos esses pontos que você comentou, acho que ele, o ambiente preview, ele nunca vai servir para testar a solução como um todo, né? Acho que eh acho que não sei, acho que até a natureza do domésto perdido talvez não seja essa. Eh, aí eu penso, dado esse cenário, né, tipo, em que que a gente poderia considerar elementos desse ambiente de preview que poderia facilitar eh validações do dev ou de alguma automação de a, alguma coisa desse tipo que seja de fato um quality gate ali pra gente ter um pouco mais de certeza do que que a gente tá subindo para, sabe?

  
  

### **00:14:10**

  

**Daniel Gonçalves:** Eh, eu acho que o principal valor a ser gerado nessa etapa seria essa, tipo, ah, beleza. da IA codou. Eh, uma IA revisou o código ou escalou para um humano ali um fluxo de exceção. Passou dessa validação técnica, né, um aceite técnico ali que é do código, se um código tá coerente e tal. E aí depois do código é se aquela eh aquela evolução de código ela precisa ser homologada, né, de alguma forma. Aí eu acho que o preview que poderia ser esse cara. O que que a gente conseguiria homologar depois que um PR foi aprovado, sabe?

**Manoel Jose De Freitas Neto:** Fala primeiro aí. Fala primeiro aí.

**Aurelio Saraiva:** Eu você tava na frente, C'est Vamos lá. Eh, não, assim de de fato, tá? Eh, assim, eu não eu não acho, tá? Hoje é uma limitação inclusive da do do pro próprio time deve, tá? O time de desenvolvedores não consegue usar o de preview, tá? Mesmo que a gente resolva todos os problemas lá de que tem de autenticação, tá?

  
  

### **00:15:21**

  

**Aurelio Saraiva:** O ambiente preview ele não funciona completamente pra gente conseguir validar uma funcionalidade como como por exemplo eu trouxe ah CAF que eu não consigo testar Chrome Job tem algumas coisas aqui porque exenta concorrência com com estrutura de stage tá então assim eh quando que o o dev tá acaba tendo que usar oit preview ou vai ter que começar a usar o preview é muito mais eh testar se a aplicação ela ainda tá respondendo, basicamente. Tá? O que os de point eles estão fazendo o mínimo de de ações necessárias. Por exemplo, fiz uma alteração XPTO lá, cara, às vezes numa configuração do Open II, cara, mudou o do Open, não, né? Mudou do do do dos controlers ali do do Spring, né, cara? Trocou o formato de response, cara. Eh, a aplicação sobe, eh, todos os testes passam, mas assim, quando vai ver o contrato de saída quebrou e vai quebrar os consumidores. Então, assim, eh, o teste de preview, ele tá muito mais relacionado à quebra dos consumidores, ou seja, garantir que a aplicação ela tá funcionando, porque às vezes ela ela vai passar o teste corretamente, tá?

  
  

### **00:16:36**

  

**Aurelio Saraiva:** Só que quando eu colocar ela em ambiente de produção, ela vai quebrar. Por quê? Porque o mais importante é o teste do consumidor. Por exemplo, eu consigo eu consigo subir um pé, passar todos os testes e não pedir autenticação ou eu passar pedir autenticação e nada vai quebrar. Mas quando eu colocar ambiente de produção, cara, lá que vai quebrar. Por quê? Porque lá passa pela camada do Cong, passa pela camada de IPI, ou seja, não é um teste rodando internamente de aplicação. Então isso eh acaba acaba funcionando. Então assim, o obvio, tá? Eh, pelo menos porque as limitações que a gente tem atualmente, ele tá muito mais relacionado como um smoke test, né, como o próprio Mateus trouxe ali no nos desenhos dele, né, do que uma validação completa que a ficha tá funcionando. Assim, eu só eu só eu só garanti que a aplicação não quebrou de certa forma, sabe? Então é é importante ter essas limitações porque até na hora depois que a gente comunicar que ah, fizemos uma nova fat nova ou tudo mais, cara, deve pode confiar completamente, não, né, cara?

  
  

### **00:17:38**

  

**Aurelio Saraiva:** Não dá para confiar completamente, tá? Até porque tem regras que são complexas até de do próprio R testar, né? Uma chamada de point,

**Manoel Jose De Freitas Neto:** Baixar porque eu só ia falar que você falou, velho. Então, de até o smoke.

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** ia falar, pô.

**Aurelio Saraiva:** delegou para mim. Valeu,

**Manoel Jose De Freitas Neto:** Mas é uma uma coisa que eu tenho visto que tem que o presidente do preso tem dado muito certo é no backoffice ali quando você precisa subir realmente uma uma tela nova, né? Então ali eu acho que casa bem ali, mas tem mas tem muito muita questão ali do ser vista ainda, sabe? Eu acho que o o a solução ali que a gente pegou de fazer o takeover ali de stage ainda continua sendo a melhor coisa que é como que é como todo mundo tá fazendo hoje aí.

**Aleff Alves Porto:** É, tipo, até dando um pitaco aqui, a gente fez uma spike sobre essas questões de olhar no mercado, como é que tá questão de de fornecedores, de de agentes de revisores, né, de que e é muito voltado para isso, mas para teste de integração, criar testes de integrações do que esse teste de usabilidade mesmo que a gente quer, né, por conta dessa complexidade que que tem vários ambientes.

  
  

### **00:19:10**

  

**Aleff Alves Porto:** Então, tipo assim, eu penso que, beleza, a gente tem um um agente e aí a gente conseguir pelo menos plotar no PR ali caminho caminho mais fácil pro devage. E eu ainda vejo que a parte ali do canal deploy vai trazer vai trazer mais confiança pra gente do do do da feature. Acho que isso é mais importante do que essa etapa ali de preview, sabe? Se a gente instrumentar boas métricas e elas quebrarem antes de eh serem publicadas para todos, eu acho que é mais importante nesse fluxo aí.

**Manoel Jose De Freitas Neto:** Isso aí que você fala, então acho acho tão interessante porque casa muito com o que eh a gente tá falando ali do plugin de Gemmud e o plugin de Gemud ele fala exatamente o que que você precisa fazer para reverter, né? E a gente falou ontem, Dan, a gente falou ontem com com o Rafa Lel sobre colocar o o Harilidade vai valer. Então acho que se a gente pegar e instrumentar o teste, como tem que ter testado aquela fit ali no PR Canta, seja pro ano mesmo, pro ano mesmo falar, ler, né?

  
  

### **00:20:33**

  

**Manoel Jose De Freitas Neto:** Eu acho que vai ser melhor, cara. a gente vai conseguir ter mais ter mais atividade ali. Mas aí eu vou deixar o o Mateus falar também porque eu acho que ele já começou a fazer uma porrada de desenho, né? Yeah.

**Mateus Teixeira Castro:** Não, eu tô aqui tentando entender ainda todo o fluxo. A me deu uma bw que eu não tinha noção da ideia do do do preview ali. Eh, então eu até cheguei a fazer ali, eh, mandei para vocês ontem dentro do canal, a gente conversou e a questão ali é o que eu eu vi aqui estudando junto com Угу. o cloud aqui, a gente fazer ali realmente aquele fazer tipo um smoke teste ali, talvez para conseguir pular algum algumas etapas que a gente tem. Eh, aí uma ideia que me surgiu durante aqui, eu posso estar totalmente devaneando. Hoje na acreditas a gente não tem um ambiente de sandbox, né, para isso. O que assim que eu conheci foi o seguinte,

  
  

### **00:21:33**

  

**Manoel Jose De Freitas Neto:** Fala melhor o que é o ambiente de sandbox.

**Mateus Teixeira Castro:** eh, deixa eu até pegar aqui para eu usar como como guia aqui para conseguir falar direito

**Manoel Jose De Freitas Neto:** Sì.

**Mateus Teixeira Castro:** que o que eu pretendo falar. Bora lá. Eh, seria tipo subir a brint do do PR ali sem o profile, com o posts e o é poderia tipo ser é tipo staging, só que com posts e o local stack próprio e roda o smoke contra o o smoke no local host. Então, tipo, a gente tem um problema de autenticação, né? token client, Alf, lookback, Cof SO no sandbox, se a gente tivesse um ambiente tipo efêmero, isso some com o modo dev.

**Manoel Jose De Freitas Neto:** Eu acho que isso já é o previo, tá?

**Mateus Teixeira Castro:** Ah,

**Manoel Jose De Freitas Neto:** Se não for,

**Mateus Teixeira Castro:** então fechou.

**Manoel Jose De Freitas Neto:** é meio que a ideia. M.

**Mateus Teixeira Castro:** Porque aí, tipo, no hoje a gente teria que fazer um smoke de leitura, né?

  
  

### **00:22:33**

  

**Mateus Teixeira Castro:** A gente faria somente a parte de leitura e aí o no sand box teria um poderia escrever porque seria uma coisa descartável, né? seria aquilo só para para aquela feature.

**Aurelio Saraiva:** É, a gente a gente não tem realmente ambiente sbox, tá? Eh, nem mesmo o ambiente que ele esteja daria para considerar como um ambiente de debox, né? Eh, hoje a gente basicamente não tem, né, capacidade de subir uma aplicação e dizer que ela é 100% autônoma para você conseguir fazer os testes, tá? Hoje em nenhuma aplicação acredita eh muito também pela natureza também, porque muitas aplicações, ou seja, existe um nível de dependência entre elas. Então, dizer que uma aplicação é totalmente dependente é quase que mentira, não acredit? Porque eu tenho aplicação, eu tenho tópico Cafcas, né? Eu tenho a as serviços faz chamadas e pia para outros serviços, né? E e quando eu subo ele eh eh o ambiente, né? Ele não funciona 100%, né? Eh, por causa dessas dessas limitações aí, né? Eh, o outro é tipo, a gente não consegue, supondo que a gente resolvesse essa essa limitação aí, né?

  
  

### **00:23:54**

  

**Aurelio Saraiva:** a gente não sobe banco de dados e e outras configurações SQS, tudo para aquele ambiente. Ou seja, aquele ambiente é sempre completo, né? O ambiente preview é o mais próximo que a gente tem aí, só que ele tem a alimentação do banco de dados, né? Que cara. Eh, subir um banco dá leva 1 hora e meia, sabe? Uma nova instância. Mesmo que a gente criasse um processo de reciclagem, né? Processo leva 1 hora e meia,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né? Aí quando eu tô falando de redis, né? Que a aplicação precisa de rediz, banco de dados mais um SQS, mais um S3, cara, v botar aí 4 horas aí para terminar de rodar o fluxo inteiro, né? Isso para uma única perí, eh, cara, nem sei como é que funcionaria isso no dia a dia. Complexo, tá? Então, eh, isso é mais difícil, só que eh aí mesmo tempo que você falou do ambiente de leitura, né? É, só que se o Sber tá testando só de leitura não serve de nada, né?

  
  

### **00:24:50**

  

**Mateus Teixeira Castro:** É,

**Aurelio Saraiva:** O mais importante é é a escrita também,

**Mateus Teixeira Castro:** então,

**Aurelio Saraiva:** né? Ou seja, eu ten que conseguir testar 100% tudo,

**Mateus Teixeira Castro:** aham.

**Aurelio Saraiva:** né?

**Mateus Teixeira Castro:** É, eu tinha pensado no Sand Box justamente porque no outro a gente não usa só a mente de leitura. No sbox a gente conseguiria fazer tipo escrito, mas aí já tipo já dá para descartar. Então essa essa possibilidade pelo que tu falou,

**Aurelio Saraiva:** Ah, é,

**Mateus Teixeira Castro:** pô, gastar uma hora para subir um banco.

**Aurelio Saraiva:** é hoje, hoje, hoje é mais fácil,

**Mateus Teixeira Castro:** E aí isso para cada PR vai ser impossível.

**Aurelio Saraiva:** né? É, hoje o mais fácil para você testar todo esse, esse fluxo aí de ponta a ponta da aplicação, tá? É a própria aplicação, tá? É, é rodar o local na máquina do dev, porque a gente sobe o Docker, o Docker Compose geralmente tem sobe todas as dependências, tipo eh, stack da da WS, CFCA e post e tudo mais, né? E normalmente a própria aplicação ela já tem os testes e aí basicamente eu tô fazendo um teste integrado, tá?

  
  

### **00:25:39**

  

**Aurelio Saraiva:** Eu faço um teste integrado da aplicação, só que a gente tem um problema que a gente de compreensão de teste integrado entre acreditos, tá? Tem um monte de locais que a gente tá eh fazendo, fazendo chamada postgre, por exemplo, no contêiner dentro do teste da aplicação. E acho que esse esse aí é teste integrado, né? Ou seja, eu só adicionei uma uma uma camada extra de complexidade no teste, né? Eh, o teste integrado que as aplicações que fazem bem feito, né, cara, é chamado de IPI, é teste de caixa preta. Ou seja, eu faço a chamada de API e testa o resultado, né? Eh, uma aplicação que tem feito, faz isso muito bem é aplicação de person, sabe? Onde que eu que deveria também, se a gente for querer ter uma de preview é de trad box, seria talvez evoluir essa camada de testes, né? Teste caixa preta, né? Do do coiso. E aí sim, esse o RNES tem autonomia para fazer, sabe? E esse o Rest tem autonomia para rodar na máquina do do usuário, né?

  
  

### **00:26:42**

  

**Aurelio Saraiva:** e fazer todos os processos necessários, né? Valido 100% não,

**Manoel Jose De Freitas Neto:** Yeah.

**Aurelio Saraiva:** porque entra aquele ponto que eu comentei lá antes, né? Eu posso ainda fazer uma mudança na configuração no PR, né? E ela só ser só descobrir isso em produção, tá? Mas eu diria que a chance disso acontecer é baixa ainda. Eu diria que 90% daria encaixaria no no nesse processo, né? Esse paradis Ja.

**Manoel Jose De Freitas Neto:** É, então ia ia tentar a gente falar de evento sand box ou acho que a gente eu não sei até que ponto o ambiente sandbox é interessante da forma como você falou, Mateus, que pocelo. Só so um stack ali junto no contêiner ou alguma coisa do tipo, eu até que ponto aquilo ali é é confiável, sabe? Para ir pra produção mesmo, porque uma coisa é eu fazer um tarefo de integração e mocar chamadas internas, tipo eu pegar uma aplicação aqui e mocar data pré por exemplo, mas já não sei se necessariamente mocar person é interessante, sabe?

  
  

### **00:27:53**

  

**Manoel Jose De Freitas Neto:** São aplicações internas, né? Mas agora assim, eh eh uma das coisas que o Harness faz, ele e ele parece até legal, é que na hora que ele vai abrir o PR, na hora que ele faz os reviews ali, ele roda todos os testes, né? Pelo menos na vez na na nos lugares que eu usei, ele tá rodando teste. Então isso já é uma configurância que tem. E essa se é aquilo que falou.

**Mateus Teixeira Castro:** Sim. Então, tipo, o ambiente, a questão do preview, então ficaria assim, pensando na primeira versão, ele ficaria eh deixa eu pensar aqui para formular pergunta, a gente ia disparar esse esse a subida desse ambiente eh após o merge ser aprovado, aprovou ali. Isso seria antes de fazer o merge ou seria após o merge ser feito? Porque é isso que tô tentando entender,

**Manoel Jose De Freitas Neto:** Não tem

**Mateus Teixeira Castro:** tipo, tem que ser antes, né? Então vai ser antes do deploy.

  
  

### **00:29:01**

  

**Mateus Teixeira Castro:** E aí é onde que entra a minha dúvida agora. A gente conversou lá e tal, de testar primeiro no harness. Hoje o harness ele é ele roda local na máquina do do usuário ali. Então eh ficaria por conta do usuário depois que o o M depois que o PR foi aprovado, ficaria por conta do usuário dele rodar o comando para subir o preview para fazer os testes. Seria isso? Угуm.

**Manoel Jose De Freitas Neto:** Hoje já é, né? Hoje já é por conta do usuário, porque como é uma tag, ele sabe a, ele sabe o pé, ele sabe o ambiente por uma tag, então o usuário já tem que fazer isso, sabe? A o o a questão de Valhar seria automatizar esse truco, sabe? A gente a gente inclusive tem um outro tem alguns comandos que poderiam utilizar esse aí como o próprio baby s\*\*\*, que é o que a gente tava falando ali mais cedo, sabe? Что?

  
  

### **00:29:51**

  

**Mateus Teixeira Castro:** É porque o que eu pensei que talvez daria para fazer para não depender do usuário ali e até mesmo pra gente ter uma um levantamento ali de teste ali, quando o Harness abrisse o PR, ele ficasse olhando ali, talvez de tempo em tempo olhando ali a atualização,

**Manoel Jose De Freitas Neto:** M.

**Mateus Teixeira Castro:** porque hoje acho Yeah. Não existe ainda a o já já.

**Manoel Jose De Freitas Neto:** Existe. Esse é o baby fit.

**Mateus Teixeira Castro:** Então não, mas o que eu não, o que eu falo é o seguinte, não existe hoje hoje o pensando no cloud code, tá? Hoje o Cláudio chama ferramenta,

**Aurelio Saraiva:** Sì.

**Mateus Teixeira Castro:** não ainda não tem ainda, eu ainda não sei se existe isso. Eu vi que o acho que era o a Uber tava implementando isso, que era fazer o caminho contrário, fazer como se fosse um web hook chamando o esse ambiente, os MCPs chamando o o Cloud novamente. Então assim, o que eu pensei foi talvez ter o Harness ali quando ele subisse ali o o o PR e aquele baby sit que você explicou ali, talvez utilizar isso para que ele ficasse olhando com o tempo ali o o fluxo, como que tá o PR no kit dele.

  
  

### **00:30:55**

  

**Mateus Teixeira Castro:** Ah,

**Manoel Jose De Freitas Neto:** É que o Baby City já faz exatamente isso aí,

**Mateus Teixeira Castro:** quando forado já faz isso.

**Manoel Jose De Freitas Neto:** velho.

**Mateus Teixeira Castro:** Ah, puxou.

**Manoel Jose De Freitas Neto:** Ele ele sobe um monitor e esse monitor ele tá atrelado a web roup do Wit Hub e quando tiver qualquer alteração ele não faz pulling,

**Aurelio Saraiva:** Ча.

**Manoel Jose De Freitas Neto:** sabe?

**Mateus Teixeira Castro:** Entendi. Então, quando tem uma alteração, eh, o web hook do Git dispara para esse website. E aí sim ele começa uma nova novo fluxo ali. É tipo isso,

**Manoel Jose De Freitas Neto:** Isso.

**Mateus Teixeira Castro:** tá?

**Manoel Jose De Freitas Neto:** Mas assim, honestamente, velho, eu acho que a gente não Eu acho que olhar pro previo da forma como tá agora, é bater cabeça demais, cara. Acho que aquilo que a gente conversou ali assim que ali do stage e tal já é um já é uma saída muito massa, cara.

**Daniel Gonçalves:** Tipo, que seria se falar daqueles comandos pro para rodar um local.

  
  

### **00:31:50**

  

**Manoel Jose De Freitas Neto:** Mas o peitor aviado porque de qualquer forma o o deb tem que fazer o stage vai não dar direto Só

**Daniel Gonçalves:** Eh, o ponto de rodar local, não acho que é uma preocupação de agora outubro, é que em algum momento a gente precisa colocar essa estrutura online, digamos assim, né? Eh,

**Aurelio Saraiva:** Mas online não necessariamente preciso eh eh não necessariamente significa que eu tenho que testar no núcleo, tá? por exemplo, em questão de deploy, eh, por exemplo, o o zelador tem uma uma limitação em alguns repositórios que ele não consegue concluir os testes, não consegue concluir os ambientes porque o próprio repositório não a própria aplicação do repositório não tá preparada para conseguir testar, certo? Só que uma vez que que a gente resolve isso, ou seja,

**Manoel Jose De Freitas Neto:** Ч.

**Aurelio Saraiva:** se o próprio zelador consegue executar o teste de ponto a ponto na aplicação, seja ele unitário, seja ela integrado, tá? E ali, significa que aquele processo inteiro ou aquela aplicação eu consigo rodar online para de forma automatizada fora da máquina do dev.

  
  

### **00:33:09**

  

**Aurelio Saraiva:** M. assim. Então, assim, só para fazer um paralelo aqui, né, do do o quão longe a gente estaria, por exemplo, de eh deixar de executar alguma coisa local, né, versus executar no servidor. Assim, se o zelador consegue executar de ponto a ponto os testes, tá? Independente do ambiente de preview ou do ambiente esteja, tá? Eh, significa que todo aquele processo de desenvolvimento eu consigo delegar para uma máquina na em cloud, eh, na cloud novinho, né? Não, ô Cludinho. Eh,

**Manoel Jose De Freitas Neto:** Vamos.

**Aurelio Saraiva:** e aí que tá, eh, isso eu já conseguiria, eh, resolver uma boa parte do do problema, tá? E na maioria do do problema isso tá na aplicação, é uma deficiência da aplicação. A aplicação tá mal configurada para para rodar e não necessariamente o os ambientees, tá? Então, que eh e aí acho que depois a gente tem um outro cenário que é fazer um teste mais integrado. Aí esse teste mais integrado, né? Eh, até compartilhei até tá até arquivado agora que eu arquivei faz um tempo, né?

  
  

### **00:34:16**

  

**Aurelio Saraiva:** Eu tinha, quando eu tô trabalhando alguns projetos mais complexos, né? Eu acabo desarquivando esse projeto novamente, né? E atualizando ele, né? que é o projeto de smoke test, porque às vezes eu preciso fazer, cara, eu tô eu tô enviando um PRatrás do outro de vários serviços, certo? E às vezes eu mando um monte de per assim que eh eu não passo não passo por revisão humana. Eu muitas vezes eu dou bypass nos serviços porque eu tô trabalhando fora do outro horário da daquele dia e daqui, né? E eu preciso aumentar o meu nível de confiança para garantir que nada quebrou, certo? Porque eu não tenho review. E aí, eh, eu tenho um processo aqui que é esse smoke test. Cara, ele faz um teste numa bateria, um monte de serviços ao mesmo tempo. Eh, vamos supor, eu tô testando uma única aplicação, mas eu rodo o smoke teste, por exemplo, de cinco, seis aplicações aqui que uma uma se relaciona com a outra no ambiente que esteja e garanto que ela tá se comunicando, né?

  
  

### **00:35:13**

  

**Aurelio Saraiva:** Então assim, eh, eu vejo que uma um segundo nível, talvez aqui, né, antes da gente chegar no ambiente preview, seja a gente conseguir ter uma camada de teste de integração eh a nível do de ambiente de stage mais forte, né, que aí sim, né, aí eh eu subo um PR ambiente de stage, tá? eh disparo algum outro processo que tá fora do da da aplicação, né? E ele basicamente ele vai testar a jornada inteira, ou seja, ele vai ele vai fazer o lead, vai fazer o processo, vai criar o contrato, vai fazer o negócio, vai aprovar, vai parar lá em service, né? Ou seja, como é que eu testo o fluxo inteiro de ponta a ponta, né? E aí isso sim pode ser poderia ser delegado pelo agente, né? Em vez de se preocupar com a aplicação, né? Não, ele vai testar o ecossistema. Aí dá para delimitar, né? O que que eu quero testar? quero testar originação, quero testar pós- originação, né? Depende do contexto da de onde a aplicação tá tá inserida, né?

  
  

### **00:36:07**

  

**Aurelio Saraiva:** Eh, esse tipo de coisa. Eh, eh, em termos de de ambiente de preview, né, e ele dá muito mais confiança, né, do que uma testar uma aplicação isolada, né? Falei um monte aqui, mas tá aí,

**Manoel Jose De Freitas Neto:** Mas, pô,

**Aurelio Saraiva:** tá o tá gravando.

**Manoel Jose De Freitas Neto:** eu eu acho que eu eu acho que achar achar, Aurélio, não, eu eu entendo que seria interessante a gente fazer talvez um outro um outro um outro agente do do Zelador ali parecido, mas que seja, mas que fique observando o dat dog mesmo, sabe? Eu tava falando com com o Rafa e o Dani ali pra gente até implementar isso daí com hyperc, só que aí a gente faria pro pro stage, velho. Realmente fica prestando tudo a todo momento ou de tanto em tanto tempo ou dependendo do teto de gasto, né?

**Aurelio Saraiva:** É que não sei, eu tenho dúvida se não bit eh se a gente PC data dog para isso, tá? Porque assim, só eh a gente consegue ser bem determinístico com isso, sabe?

  
  

### **00:37:25**

  

**Aurelio Saraiva:** Eu consigo eh cara, o smoke test aqui nada mais é do que, cara, eh, arquivo JavaScript fazendo,

**Manoel Jose De Freitas Neto:** Já tá ali,

**Aurelio Saraiva:** fazendo testes.

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** Ele tá fazendo uma chamada post, tem um resultado, tem um contrato. É um quase um teste de contrato, sabe? Então, eh, eu consigo ex saber exatamente onde quebrou o problema. E aí sim, talvez a partir do momento que eu sei onde quebrou, aí eu posso eh coletar o erro de que a aplicação devolveu, né? Eh, no data do Dog, né? Mas, ou seja, mas eu vou no Datadog de forma pontual, dado o resultado do teste integrado, né?

**Manoel Jose De Freitas Neto:** Ah, não. Eu eu eu entendo, eu tava pensando em algo do sentido de dessa a gente escutar os hooks que a gente recebe do datadog. botar os alertas e tudo, mas isso é para hyper car é outra parada. Nesse sentido do smooth test, eu eu concordo contigo, cara.

  
  

### **00:38:18**

  

**Manoel Jose De Freitas Neto:** Eu acho que seria algo mais determinístico mesmo, mas acho que não precisa nem de uma partagem gênica para isso. Aí p de agente que eu falo, tipo triagem, implementação, review, tudo mais, sabe?

**Aurelio Saraiva:** Sì.

**Manoel Jose De Freitas Neto:** Yeah.

**Daniel Gonçalves:** É, a minha dúvida aqui é se a gente tá chegando num consenso ou a gente ainda tá divagando.

**Manoel Jose De Freitas Neto:** Eu acho que no consenso a gente tá chegando, que não eu eu entendi que o consenso é não olhar pro preview agora. Não vai adiantar a gente olhar pro preview agora. Todo mundo concorda? M. Yeah.

**Aleff Alves Porto:** É, eu concordo.

**Daniel Gonçalves:** Tá. Yeah. Aí a gente não olha pro preview, mas valeria a pena a gente trabalhar em uma frente agora para beleza, o PR tá aprovado pelo chip, por o que quer que seja, eh, a gente incluir mais um teste, mais um, tipo essa validação mínima que a gente falou no início, tipo, ah, vamos garantir que a tela não tá quebrada, que tipo, alguma, sei lá, dá um start na aplicação de alguma forma ali para garantir, beleza.

  
  

### **00:39:41**

  

**Daniel Gonçalves:** Isso aqui não eh tá minimamente funcional esse cara, sabe?

**Manoel Jose De Freitas Neto:** É que eu acho que aí são duas coisas, tá? Eu acho que aí a gente pode instruir o o Harso a rodar todos os testes e fazer um smoke teste. A, o Harders não faz smoke teste hoje, é só se pedir. Então a gente pode instruir os agentes ali a fazer smoke test e aí ele vai subir a aplicação, vai fazer pelo menos ali a aplicação localmente, que nem o Mateus tava falando disso de L e o que foi o que tiver que subir antes do PR. E aí a gente faz o aquela ideia do takeover ali pro pro stage, velho. E é isso agora localmente pra gente colocar e vamos trabalhar numa arquitetura pra gente fazer esse volte test mais acreditas inteiras, sabe? dos.

**Aurelio Saraiva:** É, eu seguiria com o ST também, tá? O ST já vai trazer uma boa, assim, é um comando que vai trazer uma boa produtividade pro Deb, tá?

  
  

### **00:40:50**

  

**Aurelio Saraiva:** Porque ele vai, que olha, olha só como é que funciona o stage, tá? Se eh ele tem que fazer takeover de de stage, tá? Eh, só que a branch dele, se a brinch dele tiver desatualizada, ele vai ter que ele vai ter que atualizar a brinch, tá? Aí ele vai atualizar a brint, vai fazer outra coisa. Aí depois ele volta lá e e verifica. Ah, beleza, terminou de de rodar o build, agora posso fazer takeover, né? Porque não é instantâneo, né? Aí tem que fazer o takeover, ele tem que ficar esperando o processo, né? Até que a hora que o obete de de stage tá disponível, ó, agora tá pronto, né? Então tem que ficar monitorando. Então, ou às vezes quebra, dependendo do que ele fez na aplicação, pode quebrar, tá? Então, o próprio agente fazer. Então, se eu tenho um comando já que faz o processo automatizado eh em si, ó, eh, faz o TCOV stage e me avise quando tiver pronto para eu testar. Isso aí já resolve um problema.

  
  

### **00:41:44**

  

**Aurelio Saraiva:** E não só isso, né? O o próprio agente sabe que se se quebrar, né, o processo de TV, ele já sabe que ele tem que eh investigar a causa do da falha do problema, né? E e aqui eu não tô nem falando de da gente usar o o processo para do agente para o Harner, né, para testar o ambiente de esteja. Eu tô só garantindo que a aplicação ela foi foi até o final, né? M. É, no stage, né? E isso aí já toma um bom tempo desenvolvedor, né?

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** Porque você imagina que o que o o ambiente de stage que tá falando, ele é como se fosse um conflito de médico, conflito de PR. É um sapo fazer isso, cara. Eu detesto subir coisa stage dessas.

**Daniel Gonçalves:** É, aí eu fico mais na dúvida, é porque eu em alguns fóruns, eu lembro de foundation, acho que também lideranças de engenharia comentando, a gente comentando, não, né, desincentivando a gente testar as coisas em staging.

  
  

### **00:42:50**

  

**Daniel Gonçalves:** que a gente vai por esse caminho, não que o Harness vai facilit, quer dizer, o Harners vai facilitar o teste em stage, né? Tipo, a gente estaria indo contra uma estratégia da pipeline Creditas ou é isso mesmo?

**Manoel Jose De Freitas Neto:** Cara, eu tenho duas visões sobre isso daí, tá? Primeira visão é hoje é o que a gente faz hoje e o para fazer porque hoje, velho, nunca hoje assim não vejo ninguém usando stage e preview para testar. Eu vejo ali no back algumas aplicações frontiênicas, mas testar mesmo as aplicações é bem que stage, então acho que tem o o que tá acontecendo hoje com e o que tá acontecendo pro futuro. O futuro a gente já conversou lá com o Rafa, tipo, sem chance de de sair esse ano, entendeu? Então, a a o da gente fazer esse comando pra gente entender e fazer esse plugin também que a gente tava falando já é uma forma da gente botar uma já já começar a testar rápido, sabe? Testar o fluxo disso daí rápido, porque a gente vai ter que fazer vai ter que fazer alguma coisa de no ambiente de Brasil também.

  
  

### **00:44:09**

  

**Manoel Jose De Freitas Neto:** Então,

**Aurelio Saraiva:** É isso aí para mim é que não é uma tarefa tão grande também. É tipo, vou botar um comando lá que vai ajudar o dev no dia a dia. Pode ser que daqui a 4 meses inútil, talvez a gente não precise remover porque como sou lenta, mas só o tempo que tá lá já resolve pra gente, né? Eh, mas assim, o stage, né, ele ele ele tende, a gente tende a restringir o acesso ao Takeover, tá, no futuro. Isso tá na DR lá, tá? a gente não quer que as pessoas eh esteja deveria ser uma cópia do ambiente de produção, tá? Eh, de forma estável, ou seja, exatamente com o mesmo código. E aí por isso que tem o aprove uma necessidade muito específica, a gente precisa fazer um teste integrado eh no sistema. Só que assim, a gente não aplicou essa regra ainda por causa que a gente não resolveu o problema do preview ainda, mas quando a gente resolver eh, ou seja, O obe de este vai tá reescrito e os devs vão ser obrigatoriamente eh forçados ao da preview, sabe?

  
  

### **00:45:17**

  

**Aurelio Saraiva:** Mas assim, isso por enquanto eh não tá não tem data ainda, né? Então, daria para seguir esteja tranquilamente.

**Manoel Jose De Freitas Neto:** Ah, não. E o e o e a questão do do stage muito é que, p\*\*\*\*, quebrava para c\*\*\*\*\*\*. Uma das coisas que eu fiz ali em servicing era que velho, você só vai subir em stage na sua frente se ela tiver em casa com a mim e tiver tudo certo para mim.

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** Senão você não sobe para stay porque pô tem ST tinha o pessoal fazia um um samba louco lá em subir prente que não tava sentado para mim fazia dias muita coisa se a gente fizer isso automatizado pelo já evita muito

**Daniel Gonçalves:** Não, beleza. Por mim a gente pode ir nessa estratégia. Eu acho que eu acho que talvez a gente vai ser mais rápido para geração de valor. Eh,

**Manoel Jose De Freitas Neto:** E vai falhar rápido também.

**Daniel Gonçalves:** oi.

**Manoel Jose De Freitas Neto:** E vai falhar rápido também.

  
  

### **00:46:17**

  

**Manoel Jose De Freitas Neto:** vai ver o as falhas acontecendo, o que deve acontecendo.

**Daniel Gonçalves:** E se fosse pra gente falar alguma métrica eh de sucesso para tipo esse comando, essa estrutura, tipo, vocês acham que a gente ganharia o quê? Tipo, eh, qualidade de código, velocidade?

**Aleff Alves Porto:** Eu acho que é velocidade, né? Velocidade pro médio.

**Daniel Gonçalves:** Hum.

**Aleff Alves Porto:** É que aí vai facilitar a pessoa testar em stage, né? Que hoje features assim mais complexas a pessoa faz isso, né?

**Daniel Gonçalves:** Boa. Acho que é isso. Então, eh,

**Mateus Teixeira Castro:** A métrica geral,

**Daniel Gonçalves:** pensando aqui como que a gente pode falar,

**Mateus Teixeira Castro:** só uma dúvida, a métrica geral, então, tipo, a gente teria para essa, para entrega disso seria realmente entregar, conseguir fazer que com que entregasse features mais rápido no final das contas,

**Daniel Gonçalves:** é, me parece que sim, tipo lead time ali, né? Eh,

**Mateus Teixeira Castro:** tá? Existe alguma? A gente já tem algum número disso, tipo o tempo que gasta hoje, tá?

  
  

### **00:47:48**

  

**Daniel Gonçalves:** sim, tem o lead time do PR e tem o lead time da dos cards também. Eh, eles acabam tendo tempos bem diferentes,

**Mateus Teixeira Castro:** Угуm.

**Daniel Gonçalves:** tipo, enquanto o PR vive 4 horas e mé a medianas, 5 horas, card mesmo, ele vive 4 dias, 5 dias. Então, a mediana, né? Eh,

**Mateus Teixeira Castro:** Yeah.

**Daniel Gonçalves:** a gente sabe que o gargalo atual tá no code review ou a parte dele. Aí, tipo, a gente tá resolvendo agora com o X, sendo o primeiro revisor e tal. 30% dos PR já estão com XI até ontem. Eh, e o próximo gargalo pode ser essa validação em stagion, então a gente já resolveria outra outro step ali da validação com com essa frente, sabe? Que eu acho que que a gente tem que pensar. Eh, aí eu acho que faz parte do desenho que talvez você pode ajudar a fazer, Mateus, que é em que cenários que a gente vai automatizar, em que cenários a gente vai invocar o Roma em Delupe para decidir, sabe que e a gente vai ter que ter uma forma de metrificar isso também, sabe?

  
  

### **00:49:15**

  

**Daniel Gonçalves:** quando que eh dado o percentual de eh de PR de código que andaram naquele fluxo, eh se algum teve invocação de um ano para resolver, aí tipo a gente tem que conseguir metrificar isso, sabe?

**Aleff Alves Porto:** Угу.

**Mateus Teixeira Castro:** Tá beleza. Vamos. Eu anotei isso aqui já.

**Daniel Gonçalves:** Mas boa. Acho que temos um plano. Acho que eh a ideia do nome preview ali no fluxo é é mais por acho que foi mais uma conversão mesmo, sabe? Não, não necessariamente que a gente tem que atacar preview agora no Q4, mas a gente colocando mais esse quality gate aí e essa facilitação, acho que já é uma geração de valor bem interessante.

**Mateus Teixeira Castro:** Beleza. M.

**Manoel Jose De Freitas Neto:** B demais.

**Daniel Gonçalves:** Beleza, pessoal? Então, eh, aí só para ver próximos passos aqui. Aí, Mateus, você topa de fazer um, talvez um design document, alguma coisa em cima disso. Aí a gente pode debater todo mundo em cima da

**Mateus Teixeira Castro:** Sì,

**Daniel Gonçalves:** proposta.

**Mateus Teixeira Castro:** sì.

**Daniel Gonçalves:** Boa. Beleza. Temos um plano aí.

**Manoel Jose De Freitas Neto:** Ó, tá b certinho aí, ó.

**Daniel Gonçalves:** Pois é, speed run de refinamento. Valeu, pessoal.

**Aleff Alves Porto:** Valeu,

**Manoel Jose De Freitas Neto:** Vai Yes.

**Aurelio Saraiva:** А

**Mateus Teixeira Castro:** Valeu, pessoal. M.

  
  

### **00:02:25**

  

**Manoel Jose De Freitas Neto:** E aí, Mateus? Ô, dá uma segurada aí que eu vou só no banheiro aqui rapidão. M.

**Mateus Teixeira Castro:** Beleza.

**Aurelio Saraiva:** Oi, pessoal.

**Mateus Teixeira Castro:** Opa.

**Manoel Jose De Freitas Neto:** E aí, gente?

**Aurelio Saraiva:** E aí, Mateus? Bem-vindo ao time aí mais insano. Acredita?

**Mateus Teixeira Castro:** Tô vendo aqui. É, é loucura e gritaria,

**Manoel Jose De Freitas Neto:** É cheio de coisa acontecendo. Ладо.

**Mateus Teixeira Castro:** mano. Eu eu tô ficando maluco aqui, tentando acompanhar tudo ali. Mas é da hora. Eu gosto, eu gosto sim. O negócio ficar muito paradão, não gravado muito não.

**Daniel Gonçalves:** E aí, galera,

**Aurelio Saraiva:** E aí,

**Mateus Teixeira Castro:** E aí,

**Aurelio Saraiva:** ó,

**Daniel Gonçalves:** isso aí é o Que bom.

**Aurelio Saraiva:** eu vou remover os oos pontos cloud lá do, tá?

**Manoel Jose De Freitas Neto:** Pô, Veli, eu já ia pedir para você fazer isso porque a gente já tá já planejei lá a mudança.

  
  

### **00:04:57**

  

**Manoel Jose De Freitas Neto:** Falta só executar.

**Aurelio Saraiva:** Não, beleza, eu vou fazer o script e vou rodar no R.

**Manoel Jose De Freitas Neto:** Beleza.

**Aurelio Saraiva:** Negócio tá me gerando problema. Um monte de coisa replicada e reportar de frente.

**Manoel Jose De Freitas Neto:** Ah, tá gerando também.

**Aurelio Saraiva:** Daniel, eu acho que eu te cortei. Não, não sei se eu

**Daniel Gonçalves:** Não, mas eu perguntei É besta. Perguntar se esse aí é o que bom da Espanha.

**Aurelio Saraiva:** OK.

**Manoel Jose De Freitas Neto:** Que bom da Espanha fora.

**Aurelio Saraiva:** Que bola.

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** É quase quase isso assim, né? Se bom aqui também tá.

**Daniel Gonçalves:** Ah, é.

**Aurelio Saraiva:** Tem tem.

**Daniel Gonçalves:** OK.

**Aurelio Saraiva:** Eu acho que tem outro eh tem uma mudança no nome ali,

**Manoel Jose De Freitas Neto:** Bom,

**Aurelio Saraiva:** mas é a marca é a mesma.

**Manoel Jose De Freitas Neto:** pô,

**Mateus Teixeira Castro:** Aqui Bueno.

**Manoel Jose De Freitas Neto:** aí aí tem aí tem até uma uma saiteria do do Ceará que é Maria Pitanga, velho.

**Aurelio Saraiva:** Sério?

  
  

### **00:05:51**

  

**Manoel Jose De Freitas Neto:** Sim. Não sei se na Espanha especificamente, mas tem na Alemanha,

**Aurelio Saraiva:** Aí você vai ver quem é o Aí você vai ver quem é o dono.

**Manoel Jose De Freitas Neto:** Não pode.

**Aurelio Saraiva:** chinês,

**Daniel Gonçalves:** Basta chance.

**Aurelio Saraiva:** porque tem um tem um lugar aqui do lado aqui que se chama Amazônias, né? Aqui perto, cara. O cara faz uma tapioca, faz pastel,

**Daniel Gonçalves:** Eu

**Aurelio Saraiva:** faz açaí, sensacional, vende pão de queijo, um monte de coisa. proprietário chinês aleatório, assim, o cara nem fala, o cara nem fala espanhol direito.

**Mateus Teixeira Castro:** O o que bom lá na Espanha é diferente lá. É que bueno.

**Aurelio Saraiva:** É que ban isso aí, isso não,

**Daniel Gonçalves:** achei que era meme, mas então é sério. Ja.

**Mateus Teixeira Castro:** Eu não sei.

**Aurelio Saraiva:** não tem.

**Mateus Teixeira Castro:** É sério. Eu falei na zoeira aqui.

**Aurelio Saraiva:** É, e que bom aqui é pelo menos daqui vai ter sorvete, né? Bom no Brasil é par de sopar sorvete, né?

  
  

### **00:06:43**

  

**Aurelio Saraiva:** Go.

**Manoel Jose De Freitas Neto:** É ele mesmo. Mais gelado, pelo menos nem sorvete é ainda. Sobremesa gelada. Sobremesa gelada.

**Daniel Gonçalves:** Bom, pessoal, eu acho que eu marquei esse papo foi no início daquela trad, né? Eu acho que desde que marcou o papo e desde que eu marquei, na verdade, eu rolou alguns debates ali sobre eh esse ponto do ambiente de preview, mas eu acho que seria legal a gente pelo menos barelo, tipo o que que a gente entende ali do seja um ambiente preview ou uma forma do deve conseguir validar a implementação de alguma maneira para ter esse quality

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** gate pro pré deploy ali, sabe? Eh, aí eu não sei se você preparou algo, Mateus, ou eh ou a gente pode fazer algum desenho aqui de alguma coisa. Queria entender o que que vocês pensam.

**Mateus Teixeira Castro:** É, eu até fiz aqui um um fal um documento

**Aurelio Saraiva:** Bom, só queria tocar um ponto rapidinho antes de começar,

  
  

### **00:07:48**

  

**Mateus Teixeira Castro:** aqui.

**Aurelio Saraiva:** enquanto ma abre aí,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né, que assim, eh, tá tá claro para todo mundo como é que funciona no ambiente de preview, as limitações assim, é que tipo,

**Daniel Gonçalves:** Ora

**Aurelio Saraiva:** eh, que a gente tem stage, a gente tem o preview, né, assim, eh, ou seja, stage é o que funciona integrado, né, e preview funciona isolado, mas o isolado é parcial, né? Eh, porque tá falando que banco de dados, outras coisas é que eles têm, eles não eh usam compartilhar do do de stage, né? Eh, não só isso, né? Mas eu eh eu tenho coisas que eu não consigo testar em stage mesmo no B de preview, tá? Eu tô fazendo alteração de cáfica. Cara, vou testar no preview? Não, não vou testar não, não vai funcionar. Por quê? Tá? A várias aplicações só configuram o POD de web para preview, não sobre nem work, tá? Isso não é uma regra também, tá? Então isso é importante ficar no radar.

  
  

### **00:08:49**

  

**Aurelio Saraiva:** Por exemplo, se tiver uma alteração de SQS, um CFC da vida, eh, um Chrome Job, cara, a probabilidade disso rolar BR. viu? Eh, baixa, tá? Eh, outras limitações aqui, eh, migration, cara, migration é um problema eh drástico, porque assim, se a migration causa uma break change num banco de dado do tipo, ah, criou uma coluna not, né? Eh, essa coluna não tem reverte, não temback, sabe? Oback é a única forma de fazerback é eu abro per fazer uma migration, para revolver a colônia, sabe? Então é importante ter essa essas limitações aqui no no radar na hora que a gente tá fazendo a ficha, nós tem que mapear todos os cenários, né, eh, em volta do que que significa preview, tá?

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** Aí eu tenho uns cenários que que eu preciso fazer teste, ou seja, pô, se eu mexer só na na IPI da aplicação, OK, eu consigo fazer um um teste de preview ali para bater no point, né, e simular se tá rolando alguma coisa ou não, tá? Só que várias aplicações também t dependências, ou seja, significa que para eu acionar um edpint, talvez eu tenha que pegar um edit de outra plataforma, por exemplo, né?

  
  

### **00:10:04**

  

**Aurelio Saraiva:** Eh, eu tenho que pegar às vezes o ID,

**Manoel Jose De Freitas Neto:** Pass F.

**Aurelio Saraiva:** o ID document lá, por exemplo, opa, eu tenho que fazer o uploading docum para fazer o a chamada da IPI no serviço X PTO, ou seja, aumenta a complexidade, como é que vocês vão vão analisar esse esses pontos aqui, tá? Eh, tem outros cenários, como por exemplo, eh, per depende de três PR diferente em serviços diferente, ou seja, como que coordenam, né, o obvi não se comunica. Esse é o ponto importante. O obet preview ele eh vai rodando na máquina da pessoa ou no caso do Bate preview, né, em si, né, só que as rotas internas que a aplicação bate paraas dependências dela é tudo B stage, tá? Ou seja, eh, se eu tiver dois PR que alteram, eh, duas aplicações e eu preciso testar, por exemplo, o side effect, eu não consigo testar hoje no modelo que a gente existe, tá? Eh, aplicações é eh front end, tá? Tem mais limitações ainda no processo, né? Só tô falando de customer journey web, customer journey widget ali, que é os que a gente mais tá usando agora ultimamente ali, né?

  
  

### **00:11:21**

  

**Aurelio Saraiva:** Eh, os widgets são difíceis de ser testados, né? Eh, em AB preview, ele sobe. Abit preview, sobe, sobe tranquilamente. O Har sozinho consegue fazer isso? Não, R não consegue fazer isso sozinho. Provavelmente o dev vai ter que deixar algum tipo de instrução para cada componente de preview, para cada componente de W, de como é que eu deveria testar aquela aplicação, sabe? Assim como, por exemplo, custom web, como que eu testo o o custom web? Se eu tiver uma etapa lá que eu tô editando lá, por exemplo, um PR em docum na etapa de document, né? Como que o Harner vai saber, como que ele chega até a etapa de documento, como é que ele navega, por exemplo, do lead form desde o começo do ATP, escolhe a proposta, escolhe biometria até ele chegar em docum. Só tô trazendo só os cenários aqui, né? O qu complexo essa questão de preview, tá? Eh, que é importante mapear todos esses cenários pra gente ver qual que seria a melhor estratégia pra gente a a atacar.

  
  

### **00:12:18**

  

**Aurelio Saraiva:** Assim, tudo tem solução, sabe? Mas é importante olhar o panorama do saqu é e escolher dentro desses pedacinhos, olha qual desses pedacinho pequeninho agora do preview eu vou atacar nesse momento e não atacar o preview como todo. Olha, eu vou atacar o preview relacionado a teste de API, eu vou atacar o o preview relacionados a willage, né? E e isso vai definir um pouco o escopo aqui do como trabalhar, porque cada coisa vai ter solução diferente, tá? Então eu só só queria trazer um panorama aqui que são coisas difíceis de explicar na tradu muitas variantes, né? E e não tá claro para todo mundo no dia a dia, porque cada um das vezes trabalha com seu contexto e no seu contexto funciona, mas quando a gente olha para um contexto como um todo, cara, a possibilidade aqui aumenta drasticamente, né?

**Daniel Gonçalves:** Sim. É, eu acho que com as os pontos que você trouxe, acho que a gente dá o frame do que que é o preview aqui pra gente no momento. Acho que é o ideal. Eh, eu entendo que o ambiente de preview ele nunca vai, tipo, mesmo que a gente resolva todos esses pontos que você comentou, acho que ele, o ambiente preview, ele nunca vai servir para testar a solução como um todo, né?

  
  

### **00:13:33**

  

**Daniel Gonçalves:** Acho que eh acho que não sei, acho que até a natureza do domésto perdi talvez não seja essa. Eh, aí eu penso, dado esse cenário, né,

**Aurelio Saraiva:** Так.

**Daniel Gonçalves:** tipo, em que que a gente poderia considerar elementos desse ambiente de previewque poderia facilitar eh validações do dev ou de alguma automação de a, alguma coisa desse tipo que seja de fato um quality gate ali pra gente ter um pouco mais de certeza do que que a gente tá subindo para, sabe? Eh, eu acho que o principal valor a ser gerado nessa etapa seria essa, tipo, ah, beleza. da IA codou eh, uma IA revisou o código ou escalou para um humano ali um fluxo de exceção, passou dessa validação técnica, né, um aceite técnico ali que é do código, se um código tá coerente e tal, e depois do código é se aquela eh aquela evolução de código ela precisa ser homologada, né, de alguma forma. Aí eu acho que o preview poderia ser esse cara, o que que a gente conseguiria homologar depois que um PR foi aprovado, sabe?

  
  

### **00:14:54**

  

**Manoel Jose De Freitas Neto:** Fala primeiro aí. Fala primeiro. Pronto.

**Aurelio Saraiva:** Eu você tava na frente Então vamos lá. Eh, não, assim de de fato, tá? Eh, assim, eu não eu não acho, tá? Hoje é uma limitação inclusive da do do pro próprio time deve, tá? O time de desenvolvedores não consegue usar o de preview, tá? Mesmo que a gente resolva todos os problemas lá de que tem de autenticação, tá? O ambiente preview ele não funciona completamente pra gente conseguir validar uma funcionalidade como como por exemplo eu trouxe ah CAF que eu não consigo testar Chrome Job tem algumas coisas aqui porque exentem concorrência com com estrutura de stage, tá? Então assim, eh, quando que o o dev tá acaba tendo que usar oit preview ou vai ter que começar a usar o preview, é muito mais eh testar se a aplicação ela ainda tá respondendo, basicamente, tá? O que os point eles estão fazendo o mínimo de de ações necessárias. Por exemplo, fiz uma alteração XPTO lá, cara, às vezes numa configuração do Open II, cara, mudou o do Openi, não, né?

  
  

### **00:16:04**

  

**Aurelio Saraiva:** mudou do do do dos controlers ali do do Spring, né, cara? Trocou o formato de response, cara. Eh, a aplicação sobe, eh, todos os testes passam, mas assim, quando vai ver o contrato de saída quebrou e vai quebrar os consumidores. Então, assim, eh, o teste de preview, ele tá muito mais relacionado à quebra dos consumidores, ou seja, garantir que a aplicação ela tá funcionando, porque às vezes ela ela vai passar o teste corretamente, tá? Só que quando eu colocar ela em ambiente de produção, ela vai quebrar. Por quê? Porque o mais importante é o teste do consumidor. Por exemplo, eu consigo eu consigo subir um pé, passar todos os testes e não pedir autenticação ou eu passar pedir autenticação e nada vai quebrar. Mas quando eu colocar ambiente de produção, cara, lá que vai quebrar. Por quê? Porque lá passa pela camada do Cong, passa pela camada de IPI, ou seja, não é um teste voltando internamente de aplicação. Então isso eh acaba acaba funcionando. Então assim, o obvio, tá?

  
  

### **00:17:07**

  

**Aurelio Saraiva:** Eh, pelo menos porque as limitações que a gente tem atualmente, ele tá muito mais relacionado como um smoke test, né, como o próprio Mateus trouxe ali no nos desenhos dele, né, do que uma validação completa que a ficha tá funcionando. Assim, eu só eu só eu só garanti que a aplicação não quebrou de certa forma, sabe? Então é é importante ter essas limitações porque até na hora depois que a gente comunicar que ah, fizemos uma nova fat nova ou tudo mais, cara, deve pode confiar completamente, não, né, cara? Não dá para confiar completamente, tá? Até porque tem regras que são complexas até de do próprio R testar, né? Uma chamada de point,

**Manoel Jose De Freitas Neto:** Baixar porque eu só ia falar que você falou, velho. Então de até o smoke.

**Aurelio Saraiva:** tá?

**Manoel Jose De Freitas Neto:** ia falar, pô.

**Aurelio Saraiva:** delegou para mim. Valeu,

**Manoel Jose De Freitas Neto:** Mas é uma uma coisa que eu tenho visto que tem o presidente do presente tem dado muito certo é no backoffice ali, quando você precisa subir realmente uma tela nova, né?

  
  

### **00:18:12**

  

**Manoel Jose De Freitas Neto:** Então ali eu acho que casa bem ali, mas tem mas tem muito muita questão ali do ser vista ainda, sabe? Eu acho que o o a solução ali que a gente pegou de fazer o takeover ali de stage ainda continua sendo a melhor coisa até como até como todo mundo tá fazendo hoje ainda.

**Aleff Alves Porto:** É, tipo, até dando um pitaco aqui, a gente fez uma spike sobre essas questões de olhar no mercado, como é que tá questão de de fornecedores, de de agentes de revisores, né, de que e é muito voltado para isso, mas para teste de integração,

**Aurelio Saraiva:** He.

**Aleff Alves Porto:** criar testes de integrações do que esse teste de usabilidade mesmo que a gente quer, né, por conta dessa complexidade que que tem vários ambientes. Então, tipo assim, eu penso que, beleza, a gente tem um um agente e aí a gente conseguir pelo menos plotar no PR ali caminho caminho mais fácil pro devage. E eu ainda vejo que a parte ali do canal deploy vai trazer vai trazer mais confiança pra gente do do do da feature.

  
  

### **00:19:35**

  

**Aleff Alves Porto:** Acho que isso é mais importante do que essa etapa ali de preview, sabe? Se a gente instrumentar boas métricas e elas quebrarem antes de eh serem publicadas para todos, eu acho que é mais importante nesse fluxo aí.

**Manoel Jose De Freitas Neto:** Isso aí que você fala que eu acho, acho tão interessante porque casa muito com o que eh a gente tá falando ali do plugin de Gemmud e o plugin de Gemud ele fala exatamente o que que você precisa fazer para reverter, né? E a gente falou ontem, Dan, a gente falou ontem com com o Rafa Lel sobre colocar o o Har pela habilidade vai valer. Então acho que se a gente pegar e instrumentar o teste como tem que ter testado aquela fit ali no PR Canta, seja pro ano mesmo, pro ano mesmo falar, ler, né? Eu acho que vai ser melhor, cara. a gente vai conseguir ter mais ter mais atividade ali. Mas aí eu vou deixar o o Mateus falar também porque eu acho que ele já começou a fazer uma porrada de desenho, né?

  
  

### **00:20:46**

  

**Manoel Jose De Freitas Neto:** Yeah.

**Mateus Teixeira Castro:** Não, eu tô aqui tentando entender ainda todo o fluxo. A me deu uma b ali que eu não tinha noção da ideia do do do preview ali.

**Aurelio Saraiva:** M.

**Mateus Teixeira Castro:** Eh, så Então, eu até cheguei a fazer ali, eh, mandei para vocês ontem no canal, a gente conversou e a questão ali é o que eu eu vi aqui estudando junto com o Cloud aqui, a gente fazer ali realmente aquele fazer tipo um smoke teste ali, talvez para conseguir pular algum algumas etapas que a gente tem. Eh, aí uma ideia que surgiu durante aqui, eu posso estar totalmente devaneando. Hoje, acreditas, a gente não tem um ambiente de sandbox, né? para isso.

**Manoel Jose De Freitas Neto:** Fala melhor o que é o ambiente de Sand box.

**Mateus Teixeira Castro:** Tipo assim, o que eu pensei foi o seguinte, eh, deixa eu até pegar aqui para eu usar como como guia aqui para eu conseguir falar direito

**Manoel Jose De Freitas Neto:** Sì.

**Mateus Teixeira Castro:** que eu que eu pretendo falar.

  
  

### **00:21:47**

  

**Mateus Teixeira Castro:** Bora lá. Eh, seria tipo subir a frente do do PR ali sem o profile, com o post e o é poderia tipo ser é tipo staging, só que com postages e o local stack próprio e roda o smoke contra o o smoke no local host. Então, tipo, a gente tem um problema de autenticação, né? Então, token, client, Alf, Loopback, Cofo. No sandbox, se a gente tivesse um ambiente tipo efêmero, isso some o modo dev.

**Manoel Jose De Freitas Neto:** Eu acho que isso já é o preview,tá?

**Mateus Teixeira Castro:** Ah,

**Manoel Jose De Freitas Neto:** Se não for,

**Mateus Teixeira Castro:** então fechou.

**Manoel Jose De Freitas Neto:** é meio que a ideia. M.

**Mateus Teixeira Castro:** Porque aí, tipo, no hoje a gente teria que fazer um smoke de leitura, né? A gente fazia somente a parte de leitura e aí o no sandbox teria um poderia escrever porque seria uma coisa descartável, né? seria aquilo só para para aquela feature

**Aurelio Saraiva:** É, a gente a gente não tem realmente ambiente sem box, tá?

  
  

### **00:22:50**

  

**Aurelio Saraiva:** Eh, nem mesmo o ambiente que ele esteja daria para considerar como um ambiente de de cibox, né? Eh, hoje a gente basicamente não tem, né, capacidade de subir uma aplicação e dizer que ela é 100% autônoma para você conseguir fazer os testes, tá? Hoje em nenhuma aplicação acredita eh muito também pela natureza também, porque muitas aplicações, ou seja, existe um nível de dependência entre elas. Então, dizer que uma aplicação é totalmente dependente é quase que mentira, não acredit? Porque eu tenho aplicação, eu tenho tópico Cafcas, né? Eu tenho a as serviços f chamadas e pia para outros serviços, né? E e quando eu subo ele eh eh o ambiente, né? Ele não funciona 100%, né? Eh por causa dessas dessas limitações aí, né? Eh, o outro é tipo, a gente não consegue, supondo que a gente resolvesse essa essa limitação aí, né? A gente não sobe banco de dados e e outras configurõ. ações SQS e tudo para aquele ambiente. Ou seja, aquele ambiente tá sempre completo, né? O ambiente preview é o mais próximo que a gente tem aí, só que ele tem a alimentação do banco de dados, né?

  
  

### **00:24:09**

  

**Aurelio Saraiva:** Porque, cara, eh, subir um banco de dado leva 1 hora e meia, sabe? Uma nova instância. Mesmo que a gente criasse um processo de reciclagem, né? Processo leva 1 hora e meia,

**Mateus Teixeira Castro:** Uhum.

**Aurelio Saraiva:** né? Aí quando eu tô falando de redis, né? aqui aplicação precisa de redig, banco de dados, mais um SQS, mais um S3, cara, vai botar aí 4 horas aí para terminar de rodar o fluxo inteiro, né? Isso para uma única perí, eh, cara, nem sei como é que funcionaria isso no dia a dia, complexo, tá? Então, eh, isso é mais difícil, só que eh e aí mesmo tempo que você falou do ambiente de leitura, né? É, só que se o S tá testando sóbiente de leitura não serve de nada, né? O mais importante é é a escrita também,

**Mateus Teixeira Castro:** É Aham.

**Aurelio Saraiva:** né? Ou seja, eu ten que conseguir testar 100% todo, né?

**Mateus Teixeira Castro:** É, eu tinha pensado no sandbox justamente porque no outro a gente não usa só aumente de leitura.

  
  

### **00:25:00**

  

**Mateus Teixeira Castro:** No s box a gente conseguiria fazer tipo escrito, mas aí já tipo já dá para descartar. Então essa essa possibilidade para que tu falou,

**Aurelio Saraiva:** Ah, é,

**Mateus Teixeira Castro:** pô, gastar uma hora para subir um banco e aí isso para cada PR

**Aurelio Saraiva:** é hoje, hoje, hoje é mais fácil, né? É,

**Mateus Teixeira Castro:** impossível.

**Aurelio Saraiva:** hoje o mais fácil para você testar todo esse, esse fluxo aí de ponta a ponta da aplicação, tá? É a própria aplicação, tá? É, é rodar o local na máquina do dev, porque a gente sobe o Docker, o Docker Compose geralmente tem sobe todas as dependências, tipo eh, stack da da WS, CFCA e post e tudo mais, né? E normalmente a própria aplicação ela já tem os testes e aí basicamente eu tô fazendo um teste integrado, tá? Eu faço um teste integrado da aplicação, só que a gente tem um problema que a gente de compreensão de teste integrado entre acreditas, tá? Tem um monte de locais que a gente tá eh fazendo, fazendo chamada postgre, por exemplo, no contêiner dentro do teste da aplicação.

  
  

### **00:25:55**

  

**Aurelio Saraiva:** E acho que esse esse aí é teste integrado, né? Ou seja, eu só adicionei uma uma uma camada extra de complexidade no teste, né? Eh, o teste integrado que as aplicações que fazem bem feito, né, cara, é chamado de PI, é teste de caixa preta. Ou seja, eu faço a chamada de API e testa o resultado, né? Eh, uma aplicação que tem feito, faz isso muito bem é aplicação de person, sabe? Onde que eu que deveria também, se a gente for querer ter uma de preview é de trad box, seria talvez evoluir essa camada de testes, né? Teste caixa preta, né? Do do coiso. E aí sim, esse o R tem autonomia para fazer, sabe? E esse o Rest tem autonomia para rodar na máquina do do usuário, né? e fazer todos os processos necessários, né? Valido 100% não,

**Manoel Jose De Freitas Neto:** Yeah.

**Aurelio Saraiva:** porque entra aquele ponto que eu comentei lá antes, né? Eu posso ainda fazer uma mudança na configuração no PR, né? E ela só ser só descobrir isso em produção, tá?

  
  

### **00:26:57**

  

**Aurelio Saraiva:** Mas eu diria que a chance disso acontecer é baixa ainda.

**Daniel Gonçalves:** Yeah.

**Aurelio Saraiva:** Eu diria que 90% daria encaixaria no no nesse processo, né? Esse

**Manoel Jose De Freitas Neto:** É, então ia tentar a gente falar de ambiente sandbox ou acho que a gente, eu eu não sei até que ponto o ambiente sandbox é interessante pela prova como você falou, Mateus, que po subo Se eu sou um local stack ali junto no contêiner ou alguma coisa do tipo, eu até que ponta aquilo ali é confiável, sabe? Para ir pra produção mesmo, que uma coisa eu fazer um tfo de integração e mocar chamadas internas, tipo eu pegar uma aplicação aqui e mocar datapress, por exemplo, mas já não sei se necessariamente mocar person é interessante, sabe? São aplicações internas, né? Mas agora assim, eh eh uma das coisas que o Harvness faz, ele e ele parece até legal, é que na hora que ele vai abrir o PR, na hora que ele faz os reviews ali, ele roda todos os testes, né?

  
  

### **00:28:12**

  

**Manoel Jose De Freitas Neto:** Pelo menos na vez na na nos lugares que eu usei, ele tá rodando todos teste. Então isso já é uma segurança que a gente tem. Essa é aquilo que falou.

**Mateus Teixeira Castro:** Sim. Então, tipo, o ambiente, a questão do preview, então ficaria assim, pensando na primeira versão, ele ficaria eh deixa eu pensar aqui para formular pergunta, a gente ia disparar esse esse a subida desse ambiente eh após o merge ser aprovado, aprovou ali. Isso seria antes de fazer o merge ou seria após o merge ser feito? Porque é isso que tô tentando entender,

**Manoel Jose De Freitas Neto:** Não tem

**Mateus Teixeira Castro:** tipo, tem que ser antes, né? Então vai ser antes do deploy. E aí é onde que entra a minha dúvida agora. A gente conversou lá e tal, de testar primeiro no harness. Hoje o harness ele é ele roda local na máquina do do usuário ali. Então eh ficaria por conta do usuário depois que o o M depois que o PR foi aprovado, ficaria por conta do usuário dele rodar o comando para subir o preview para fazer os testes.

  
  

### **00:29:23**

  

**Mateus Teixeira Castro:** Seria isso? Угу.

**Manoel Jose De Freitas Neto:** Hoje já é, né? Hoje já é por conta do usuário, porque como é uma tag, ele sobe a, ele sobe o pé, ele sabe o ambiente por uma tags, então o usuário já tem que fazer isso, sabe? A o o a questão de Valhar seria automatizar esse truco, sabe? A gente a gente inclusive tem outro tem alguns comandos que poderiam utilizar esse aí como o próprio baby s\*\*\*, que é o que a gente tava falando ali mais cedo, sabe?

**Mateus Teixeira Castro:** É porque o que eu pensei que talvez daria para fazer para não depender do usuário ali e até mesmo pra gente ter uma um levantamento M. ali de teste ali, eh, quando o Harners abrisse o PR, ele ficasse olhando ali, eh, talvez de tempo em tempo, olhando ali a atualização, porque hoje acho que ainda não existe ainda a o já já.

**Manoel Jose De Freitas Neto:** Existe. Esse é o baby fit.

**Mateus Teixeira Castro:** Então, não, mas o que eu não, o que eu falo é o seguinte, não existe hoje hoje o pensando no cloud, né?

  
  

### **00:30:20**

  

**Mateus Teixeira Castro:** Hoje o Cláudio chama ferramenta. Não, ainda não tem ainda. Eu ainda não sei se existe isso. Eu vi que o acho que era o a Uber tava implementando isso, que era fazer o caminho contrário, fazer como se fosse um web hook chamando o esse ambiente, os MCPs chamando o Cloud novamente. Então assim, o que eu pensei foi talvez ter o Harness ali quando ele subisse ali o o o PR e aquele baby sit que você explicou ali, talvez utilizar isso para que ele ficasse olhando com o tempo ali o o fluxo, como que tá o PR no kit dele.

**Manoel Jose De Freitas Neto:** É que o Baby City já faz exatamente isso aí,

**Mateus Teixeira Castro:** Quando forado já faz isso.

**Manoel Jose De Freitas Neto:** velho.

**Mateus Teixeira Castro:** Ah, puxou.

**Manoel Jose De Freitas Neto:** Ele ele sobe um monitor e esse monitor ele tá atrelado ao web roup do Wit Hub e quando tiver qualquer alteração ele não faz pulling, sabe?

**Mateus Teixeira Castro:** Entendi. Então, quando tem uma alteração, eh, o web hook do git dispara para esse website.

  
  

### **00:31:15**

  

**Mateus Teixeira Castro:** Aí sim ele começa uma nova novo fluxo ali. É tipo isso,

**Manoel Jose De Freitas Neto:** Isso.

**Mateus Teixeira Castro:** tá?

**Manoel Jose De Freitas Neto:** Mas assim, honestamente, velho, eu acho que a gente não, eu acho que olhar pro prevío, da forma como tá agora, é bater cabeça demais, cara. Acho que aquilo que a gente conversou ali assim que ali do stage e tal já é um já é uma saída muito massa, cara.

**Daniel Gonçalves:** Tipo, que seria se falar daqueles comandos pro para rodar um local.

**Manoel Jose De Freitas Neto:** fazer o aviado porque de qualquer forma o o de tem que fazer o stage, não vai dar direto para profissão.

**Daniel Gonçalves:** Eh, o ponto de rodar local, não acho que é uma preocupação de agora outubro, é que em algum momento a gente precisa colocar essa estrutura online, digamos assim, né? Eh,

**Aurelio Saraiva:** Mas online não necessariamente preciso eh eh necessariamente significa que eu tenho que testar no núcleo, tá? por exemplo, em questão de deploy, eh, por exemplo, o o zelador tem uma uma limitação em alguns repositórios que ele não consegue concluir os testes, não consegue concluir os ambientes porque o próprio repositório não a própria aplicação do repositório não tá preparada para conseguir testar, certo?

  
  

### **00:32:51**

  

**Aurelio Saraiva:** Só que uma vez que que a gente resolve isso, ou seja, se o próprio zelador consegue executar o teste de ponto a ponto na aplicação, seja ele unitário, seja ela integrado, tá? Eh, ali, significa que aquele processo inteiro ou aquela aplicação eu consigo rodar online para de forma automatizada fora da máquina do dev assim. Então, assim, só para fazer um paralelo aqui, né, do do o quão longe a gente estaria, por exemplo, de eh deixar de executar alguma coisa local, né, versus executar no servidor. Assim, se o zelador consegue executar de ponto a ponto os testes, tá? independente do ambiente de preview ou do ambiente de esteja, tá? Eh, significa que todo aquele processo de desenvolvimento eu consigo delegar para uma máquina em na em cloud, eh, na cloud novinho, né? Não, no cloudinho. Eh, e aí que tá, eh, isso eu já conseguiria eh resolver uma boa parte do do problema, tá? E na maioria do do problema isso tá na aplicação, é uma deficiência da aplicação. A aplicação tá mal configurada. para para rodar e não necessariamente o os ambientes, tá?

  
  

### **00:34:00**

  

**Aurelio Saraiva:** Então acho que eh e aí acho que depois a gente tem um outro cenário que é fazer um teste mais integrado. Aí esse teste mais integrado, né? Eh até compartilhei até tá até arquivado agora que eu arquivei faz um tempo, né? Eu tinha quando eu tô trabalhando alguns projetos mais complexos, né? Eu acabo desarquivando esse projeto novamente, né? E atualizando ele, né? que é o projeto de smoke test, porque às vezes eu preciso fazer, cara, eu tô eu tô enviando um per atrás do outro de vários serviços, certo? E às vezes eu mando um monte de PRassim que, eh, eu não passo, não passo por revisão humana. Eu muitas vezes eu dou bypass nos serviços porque eu tô trabalhando fora do outro horário da da CRED daqui, né? E eu preciso aumentar o meu nível de confiança para garantir que nada quebrou, certo? Porque eu não tenho review. E aí, eh, eu tenho um processo aqui que é esse smoke test. Cara, ele faz um teste numa bateria, um monte de serviços ao mesmo tempo.

  
  

### **00:35:00**

  

**Aurelio Saraiva:** Vamos supor, eu tô testando uma única aplicação, mas eu rodo o smoke teste, por exemplo, de cinco, seis aplicações aqui que uma uma se relaciona com a outra no ambiente que esteja e garanto que elas tá se comunicando, né? Então assim, eh, eu vejo que uma um segundo nível, talvez aqui, né, antes da gente chegar no ambiente preview, seja a gente conseguir ter uma camada de teste de integração eh a nível do de ambiente de stage mais forte, né, que aí sim, né, aí eh eu subo um PR ambiente de stage, tá? eh, disparo algum outro processo que tá fora do da aplicação, né? E ele, basicamente ele vai testar a jornada inteira, ou seja, ele vai ele vai fazer o lead, vai fazer o processo, vai criar o contrato, vai fazer o negócio, vai aprovar, vai parar lá em service, né? Ou seja, como é que eu testo o fluxo inteiro de ponta a ponta, né? E aí isso sim pode ser poderia ser delegado pelo agente, né? Em vez de se preocupar com a aplicação, né?

  
  

### **00:35:55**

  

**Aurelio Saraiva:** Não, ele vai testar o ecossistema. Aí dá para dele. limitar, né? O que que eu quero testar? Quero testar originação, quero testar pós originação, né? Depende do contexto da de onde a aplicação tá tá inserida, né? Eh, esse tipo de coisa eh eh em termos de de ambiente de preview, né? E ele dá muito mais confiança, né, do que uma testar uma aplicação isolada, né? Falei um monte aqui, mas tá aí,

**Manoel Jose De Freitas Neto:** Mas, pô,

**Aurelio Saraiva:** tá? граф

**Manoel Jose De Freitas Neto:** eu eu acho que eu eu acho que achar achatinha,

**Daniel Gonçalves:** Так.

**Manoel Jose De Freitas Neto:** velho. Não, eu eu entendo que seria interessante a gente fazer talvez um outro um outro um outro agente do do zelador ali parecido, mas que seja mas que fique observando o dat dog mesmo, sabe? Eu tava falando com com o Rafa e o Dani ali, pra gente até implementar isso daí com o Hyperc, só que aí a gente faria pro pro ST, velho.

  
  

### **00:36:57**

  

**Manoel Jose De Freitas Neto:** Realmente fica testando tudo a todo momento ou de tanto em tanto tempo ou dependendo do teto de gasto, né?

**Aurelio Saraiva:** É que não sei, eu tenho dúvida se não bit eh se a gente precisa dat para isso, tá? Porque assim, só eh a gente consegue ser bem determinístico com isso, sabe? Eu consigo eh cara, o smoke test aqui nada mais é do que, cara, eh, arquivo JavaScript fazendo,

**Manoel Jose De Freitas Neto:** Já tá ali,

**Aurelio Saraiva:** fazendo teste.

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** Ele tá fazendo uma chamada post, tem um resultado, tem um contrato. É um quase um teste de contrato, sabe? Então, eh, eu consigo ex saber exatamente onde quebrou o problema. E aí sim, talvez a partir do momento que eu sei onde quebrou, aí eu posso eh coletar o erro de que a aplicação devolveu, né? Eh, no data doog, né? Mas, ou seja, mas eu vou no Datadog de forma pontual, dado o resultado do teste integrado, né?

**Manoel Jose De Freitas Neto:** Ah, não. Eu eu eu entendo, eu tava pensando em algo do sentido de desse a gente escutar os hooks que a gente recebe do datadog.

  
  

### **00:38:11**

  

**Manoel Jose De Freitas Neto:** botar os alertas e tudo, mas isso é para hyper car é outra parada. Nesse sentido do smooth test, eu eu concordo contigo, cara. Eu acho que seria algo mais determinístico mesmo, mas acho que não precisa nem de uma partagem gêntica para isso. Aí p de agente que eu falo, tipo triagem, implementação, review, tudo mais, sabe?

**Aurelio Saraiva:** Sì.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** É, a minha dúvida aqui é se a gente tá chegando num consenso ou a gente ainda tá divagando.

**Manoel Jose De Freitas Neto:** Ah, eu acho que no consenso a gente tá chegando, que não é, eu eu entendi que o consenso Yeah. não olhar pro preview agora. Não vai adiantar a gente olhar pro preview agora. Todo mundo concorda?

**Aleff Alves Porto:** É, eu concordo.

**Daniel Gonçalves:** Tá aí, tipo, a gente não olha pro preview, mas valeria a pena a gente trabalhar em uma frente agora para Beleza. PR tá aprovado pelo chip, por que quer que seja, eh, a gente incluir mais um teste, mais um, tipo essa validação mínima que a gente falou no início, tipo a água vamos garantir que a tela não tá quebrada, que tipo alguma, sei lá, dá um start na aplicação de alguma forma ali para garantir, ó, beleza, esse aqui não eh tá minimamente funcional esse cara, sabe?

  
  

### **00:39:50**

  

**Manoel Jose De Freitas Neto:** É que eu acho que aí são duas coisas, tá? Eu acho que aí a gente pode instruir o o Harner a fazer isso, a a rodar todos os testes e fazer um smoke teste. O har não faz smoke teste hoje, é só se pedir. Então a gente pode instruir os agentes ali a fazer smoke test e aí ele vai subir a aplicação, vai fazer pelo menos ali a aplicação localmente que nem o Mateus tava falando disso de L e o que foi o que tiver que subir antes do PR. E aí a gente faz o aquela ideia do takeover ali pro pro stage, velho. E é isso agora localmente pra gente colocar e vamos trabalhar na arquitetura pra gente fazer esse volte mais mais acreditas inteiras, sabe? Eu não

**Aurelio Saraiva:** É, eu seguiria com o ST também, tá? O ST já vai trazer uma boa, assim, é um comando que vai trazer uma boa produtividade pro dev, tá?

  
  

### **00:40:50**

  

**Aurelio Saraiva:** Porque ele vai, que olha, olha só como é que funciona o stage, tá? Se eh ele tem que fazer takeover de de stage, tá? Eh, só que a branch dele, se a brinch dele tiver desatualizada, ele vai ter que ele vai ter que atualizar a brinch, tá? Aí ele vai atualizar a brin vai fazer outra coisa. Aí depois ele volta lá e e verifica. Ah, beleza, terminou de de rodar o build, agora posso fazer takeover, né? Porque não é instantâneo, né? Aí tem que fazer o takeover, ele tem que ficar esperando o processo, né? Até que a hora que o obete de de stage tá disponível, ó, agora tá pronto, né? Então tem que ficar monitorando. Então, ou às vezes quebra, dependendo do que ele fez na aplicação, pode quebrar, tá? Então o próprio agente fazer. Então, se eu tenho um comando já que faz esse processo automatizado e em si, ó, eh, faz o takeover stage e me avise quando tiver pronto para eu testar. Isso aí já resolve um problema.

  
  

### **00:41:44**

  

**Aurelio Saraiva:** E não só isso, né? O, o o próprio agente sabe que se se quebrar, né, o processo de TCOV, ele já sabe que ele tem que eh investigar a causa do da falha do problema, né? Ja. E, e aqui eu não tô nem falando de da gente usar o o processo para do agente para o Harner, né, para testar o ambiente de esteja. Eu tô só garantindo que a aplicação ela foi foi até o final, né, eh, no ambiente de stage, né, e isso aí já toma um bom tempo desenvolvedor, né?

**Daniel Gonçalves:** Sì.

**Manoel Jose De Freitas Neto:** Porque você imagina que o que o o ambiente de stage que tá falando, ele é como se fosse um conflito de mérito, conflito de PR. É um sapo fazer isso, cara. because

**Daniel Gonçalves:** É, aí eu fico mais na dúvida, é porque eu em alguns fóruns, eu lembro de foundation, acho que também lideranças de engenharia comentando, a gente comentando não, né? desincentivando a gente testar as coisas em staging. Se a gente vai por esse caminho, não que o Harners vai facil, quer dizer, o Harness vai facilitar o teste em stage, né?

  
  

### **00:42:58**

  

**Daniel Gonçalves:** Tipo, a gente estaria indo contra uma estratégia da pipeline Creditas ou tipo é isso mesmo?

**Manoel Jose De Freitas Neto:** Cara, eu tenho duas visões sobre isso daí, tá? Primeira visão é hoje é o que a gente faz hoje e o que vai fazer porque hoje velho nunca hoje assim não usando stage e preview para testar. Eu vejo ali no back em algumas aplicações frontênticas, mas testar mesmo as aplicações é bem que stage, então acho que tem o que tá acontecendo hoje com e o que tá acontecendo pro futuro. O futuro a gente já conversou lá com o Rafa, tipo, sem chance de de sair esse ano, entendeu? Então, a a o da gente fazer esse comando pra gente entender e fazer esse plugin também que a gente tava falando, já é uma forma da gente botar uma já já começar a testar rápido, sabe? Testar o fluxo disso daí rápido, porque a gente vai ter que fazer vai ter que fazer alguma coisa de comandante de Brasil também.

  
  

### **00:44:09**

  

**Manoel Jose De Freitas Neto:** Então,

**Aurelio Saraiva:** É isso aí para mim é que não é uma tarefa tão grande também. É tipo, vou botar um comando o lá que vai ajudar o dev no dia a dia. Pode ser que daqui a 4 meses inútil, talvez a gente não precise remover porque como soleta, mas só o tempo que tá lá já resolve pra gente, né? Eh, mas assim, o stage, né, ele ele ele tende, a gente tende a restringir o acesso ao Takeover, tá, no futuro. Isso tá na DR lá, tá? a gente não quer que as pessoas eh esteja deveria ser uma cópia do ambiente de produção, tá? Eh, de forma estável, ou seja, exatamente com o mesmo código. E aí por isso que tem o aprove uma necessidade muito específica, a gente precisa fazer um teste integrado eh no sistema. Só que assim, a gente não aplicou essa regra ainda por causa que a gente não resolveu o problema do ambiente preview ainda, mas quando a gente resolver eh, ou seja, o dividido de esteja vai tá reescrito e os devs vão ser obrigatoriamente eh forçados ao da preview, sabe?

  
  

### **00:45:17**

  

**Aurelio Saraiva:** Mas assim, isso por enquanto não tá não tem data ainda, né? Então, daria para seguir pro esteja tranquilamente.

**Manoel Jose De Freitas Neto:** Ah, não. E o e o e a questão do do stage muito é que, p\*\*\*\*, quebrava para c\*\*\*\*\*\*. Uma das coisas que eu fiz ali em servicing era que velho, você só vai subir em stage na sua frente se ela tiver em casa com tiver tudo certo para mim. Senão você não sobe para stay porque pô tem tinha o pessoal fazia um um samba louco lá em subir prente que não tava sentado para mim fazia dias muita coisa se a gente fizer isso automatizado pelo já evita muito problema.

**Daniel Gonçalves:** Não, beleza. Por mim a gente pode ir nessa estratégia. Eu acho que eu acho que talvez a gente vai ser mais rápido para geração de valor. Eh,

**Manoel Jose De Freitas Neto:** E vai falhar rápido também.

**Daniel Gonçalves:** oi.

**Manoel Jose De Freitas Neto:** E vai falhar rápido também.

  
  

### **00:46:17**

  

**Manoel Jose De Freitas Neto:** vai ver o as falhas acontecendo, o que deve tá acontecendo.

**Daniel Gonçalves:** E se fosse pra gente falar alguma métrica eh de sucesso para tipo esse comando, essa estrutura, tipo, vocês acham que a gente ganharia o quê? Tipo, eh, qualidade de código, velocidade?

**Aleff Alves Porto:** Eu acho que é velocidade, né? Velocidade pro merge.

**Daniel Gonçalves:** Hum.

**Aleff Alves Porto:** É que aí vai facilitar a pessoa testar em stage, né? Que hoje features assim mais complexas a pessoa faz isso, né?

**Daniel Gonçalves:** Boa. Acho que é isso. Então, eh, pensando aqui como que a gente pode falar,

**Mateus Teixeira Castro:** a métrica geral, só só uma dúvida,

**Daniel Gonçalves:** mas

**Mateus Teixeira Castro:** a métrica geral, então, tipo, a gente teria para essa para entrega disso seria realmente entregar, conseguir fazer que que com que entregasse features mais rápido no final das contas,

**Daniel Gonçalves:** é, me parece que sim, tipo lead time ali, né? Eh,

**Mateus Teixeira Castro:** tá? Existe alguma? A gente já tem algum número disso, tipo o tempo que gasta hoje,

  
  

### **00:47:46**

  

**Manoel Jose De Freitas Neto:** He.

**Mateus Teixeira Castro:** tá?

**Daniel Gonçalves:** sim, tem o lead time do PR e tem o lead time da dos cards também. Eh, acabam tendo tempos bem diferentes,

**Mateus Teixeira Castro:** Угу.

**Daniel Gonçalves:** tipo, enquanto o PR vive 4 horas e a medianas 5 horas, card mesmo, ele vive 4 dias, 5 dias. Então, a mediana, né? Eh, a gente sabe que o gargalo atual tá no code review ou a parte dele. Aí, tipo, a gente tá resolvendo agora com o X, sendo o primeiro revisor e tal. 30% dos PR já estão com XI até ontem. Eh, e o próximo gargalo pode ser essa validação em stagion, então a gente já resolveria outra outro step ali da validação com com essa frente, sabe? Que eu acho que que a gente tem que pensar. Eh, aí eu acho que faz parte do desenho que talvez você pode ajudar a fazer, Mateus, que é em que cenários que a gente vai automatizar, em que cenários a gente vai invocar o Roma em Delupe para decidir, sabe que e a gente vai ter que ter uma forma de metrificar isso também, sabe?

  
  

### **00:49:15**

  

**Daniel Gonçalves:** quando que eh dado o percentual de eh de PR de código que andaram naquele fluxo, eh se algum teve invocação de um ano para resolver, aí tipo a gente tem que conseguir metrificar isso, sabe?

**Mateus Teixeira Castro:** Tá beleza. Vamos. Eu anotei isso aqui já.

**Daniel Gonçalves:** Mas boa. Acho que temos um plano. Acho que eh a ideia do nome preview ali no fluxo é é mais por acho que foi mais uma conversão mesmo, sabe? Não, não necessariamente que a gente tenha que atacar preview agora no Q4, mas a gente colocando mais esse quality gate aí e essa facilitação, acho que já é uma geração de valor bem interessante.

**Mateus Teixeira Castro:** Beleza.

**Manoel Jose De Freitas Neto:** B demais.

**Daniel Gonçalves:** Beleza, pessoal? Então, eh, aí só para ver próximos passos aqui. Aí, Mateus, você topa de fazer um, talvez um design document, alguma coisa em cima disso. Aí a gente pode debater todo mundo em cima da

**Mateus Teixeira Castro:** Sì,

**Daniel Gonçalves:** proposta.

**Mateus Teixeira Castro:** sì.

**Daniel Gonçalves:** Boa. Beleza. Temos um plano aí.

**Manoel Jose De Freitas Neto:** Tá b certinho aí, ó. 1,50.

**Daniel Gonçalves:** Pois é, speed run de refinamento. Valeu,

**Manoel Jose De Freitas Neto:** Vai.

**Daniel Gonçalves:** pessoal.

**Aleff Alves Porto:** Valeu,

**Manoel Jose De Freitas Neto:** Yeah.

**Mateus Teixeira Castro:** Valeu, pessoal.

**Aurelio Saraiva:** А

**Aleff Alves Porto:** Não.

**Daniel Gonçalves:** Eu não.

  
  

### **A transcrição foi encerrada após 00:51:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
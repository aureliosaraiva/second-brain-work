# ð Observações  

 jun. 19, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MTlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?usp=drive_web&tab=t.slp9i64v0w54) 

  
  

### Resumo

Reunião de alinhamento técnico para discutir desafios de documentação, priorização de tarefas e planejamento da iniciativa Renda.  
  
**Desafios técnicos e produtividade**  
A equipe relatou dificuldades com ferramentas de design e superou falhas no sistema Flagsmith. Priorizou-se a conclusão de testes críticos para desbloquear fluxos de trabalho.  
  
**Planejamento de iniciativas Renda**  
Definiu-se um cronograma de 2 semanas para a iniciativa Renda. Identificou-se a complexidade na integração de metadados e Document Trust.  
  
**Estratégia de SDK e biometria**  
Decidiu-se pela atualização do SDK unificado com rollout gradual para otimizar prazos. Validou-se a necessidade de testes nativos robustos para Android e iOS.

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva, Luiz Morais\] Finalizar testes: Avancar nos cards 2727 e 2765 para concluir os testes pendentes do orquestrador.
  - \[Gustavo Akira Uekita, Luiz Morais, Henrique\] Reuniao com Marcelinho: Discutir pontos sobre custo e estrategia do shell de residencia durante a reuniao agendada com o Marcelinho.
  - \[Guilherme Malinski\] Alinhar Envio Fraudes: Confirmar com Vitinho se todas as fraudes confirmadas devem ser enviadas para o Bassin.
  - \[The group\] Documentar Decisão: Registrar formalmente o procedimento de envio de fraudes para evitar problemas processuais ou de auditoria.
  - \[The group\] Atualizar SDK Unificada: Realizar a implementação técnica, testes em stage e o rollout para os clientes em um prazo estimado de 2 semanas.
  - \[Guilherme Malinski\] Discovery Reaproveitamento Documentos: Analisar com Vitinho a viabilidade técnica e de negócio para reaproveitar documentos já validados via biometria.
  - \[Guilherme Malinski\] Planejar Design System: Alinhar escopo e discovery para viabilizar a migração no quarto trimestre.
  - \[Guilherme Malinski\] Verificar Esforço Garantidor: Validar com Henrique se a equipe precisará atuar na criação de persona para o fluxo do garantidor.
  - \[Guilherme Malinski\] Validar Migração Íris: Confirmar com Aurélio se a comunicação e os links de envio serão de responsabilidade da BU ou do sistema Íris.
  - \[Guilherme Malinski\] Criar Iniciativas: Formalizar todas as demandas discutidas para o planejamento da próxima PI.

  
  

### Detalhes

  - **Desafios com a documentação do Figma**: Thiago Lobo Da Silva e Gustavo Akira Uekita discutiram a dificuldade de acessar o modo de desenvolvedor (dev mode) no Figma para consultar referências de design. Atualmente, a equipe recorre a capturas de tela e ao envio manual de arquivos para o modelo de inteligência artificial utilizado para auxiliar no desenvolvimento ([00:01:54](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.c0zxdb3nyfc6)). Gustavo Akira Uekita confirmou que, devido à falta de acesso às ferramentas de dev mode, a equipe não consegue extrair especificações técnicas com precisão, o que impacta o fluxo de trabalho ([00:05:37](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.406d5x5oxi27)).
  - **Atualizações de status e correção de bug**: Gustavo Akira Uekita reportou a identificação e resolução de um erro no Flagsmith, que impedia o uso de mais de um tipo de provedor por produto. Com o apoio de Luiz Morais, o problema foi corrigido e testado com sucesso. Adicionalmente, Luiz Morais mencionou estar finalizando testes de responsividade e ajustes de back-end para front-end (BFF), com previsão de conclusão ainda hoje ([00:08:27](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.jqpdrchgs4cj)).
  - **Discussão sobre produtividade e ferramentas**: O grupo conversou informalmente sobre o conteúdo produzido por Thiago Fint, apelidado pela equipe de "Super Cérebro", que consiste em uma base de conhecimento utilizada para auxiliar no desenvolvimento de comandos para inteligência artificial ([00:10:03](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.gi1k1kvad5bk)). A equipe comentou sobre o estilo de comunicação do autor e a eficácia da ferramenta para o aprendizado de novas habilidades ([00:10:53](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.qcs1l054a0kv)).
  - **Orquestração de testes e priorização de tarefas**: Thiago Lobo Da Silva informou que dedicou parte do dia anterior a testes do orquestrador e propôs priorizar a finalização de cartões específicos (2727, 2765) para desbloquear outras demandas ([00:11:39](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.1for5airpckj)). Luiz Morais sugeriu mover as tarefas bloqueadas para que o foco possa ser total na conclusão desses testes, com a intenção de encerrar essas pendências até a segunda-feira ([00:12:47](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.1wgkafm9m9km)).
  - **Arquitetura de "Shell" e preocupações com escalabilidade**: Gustavo Akira Uekita e Luiz Morais discutiram a proposta de criar um "shell" para compras de renda de residência, discutida com Marcelinho ([00:07:27](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.sw6tdkywwssk)) ([00:13:47](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.rgymd4du0xka)). A equipe expressou preocupações de que essa abordagem não seja escalável e possa aumentar desnecessariamente os custos e o tempo de entrega para entregas futuras, como a de certidões. Eles argumentaram que as regras de negócio podem não variar tanto quanto o esperado, e decidiram alinhar esses pontos em uma reunião agendada para a tarde ([00:13:47](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.rgymd4du0xka)) ([00:15:49](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.4lpi3dwssraw)).
  - **Planejamento da iniciativa de Renda (PI Planning)**: Guilherme Malinski liderou a discussão para estimar prazos para a iniciativa de Renda ([00:17:55](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.8b9me4nq8j3m)). A equipe considerou que o desenvolvimento, excluindo a fase de análise (spike) e refinamento, levaria cerca de duas semanas. Foi ressaltado que o back-end será a parte mais complexa devido à necessidade de marcação de metadados e integração com o Document Trust ([00:18:57](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.udwzdbyowold)).
  - **Integração de OCR (Reconhecimento Óptico de Caracteres)**: A equipe debateu a integração do OCR para o Document Trust. Ficou estabelecido que, para implementar essa funcionalidade, será necessário mapear os dados retornados pela API e garantir que sejam salvos como metadados, possivelmente exigindo ajustes no Document Trust ([00:20:44](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.9d8ag7ckt9qt)). A estimativa para esta etapa é de uma a duas semanas, dependendo da necessidade de análise inicial ([00:21:35](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.ry65ggfs6qz6)).
  - **Tarefas de Backoffice e biometria**: Guilherme Malinski estimou duas semanas para as atividades de backoffice voltadas à visualização de decisões assistidas no portal de operações ([00:22:43](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.vslm0z1af5zi)). Além disso, a equipe discutiu a necessidade de atualizar o SDK para a Serasa e a Único, priorizando a contingência caso um dos provedores tenha instabilidades, com uma estimativa de três semanas para a implementação ([00:23:36](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.xud37yemwgpv)).
  - **Implementação nativa e testes de jornada**: A equipe destacou que a mudança no SDK exigirá implementação nativa em Android e iOS, utilizando Swift e Kotlin ou Java. Foi enfatizada a necessidade de testar todas as jornadas envolvidas, incluindo a recuperação de conta e outras validações, com o apoio do time de qualidade para garantir a conformidade ([00:25:36](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.4geqsn2srkr9)).
  - **Documentoscopia adicional**: Para a solução adicional de documentoscopia, que envolve integrar um novo provedor (Certa), a equipe estimou entre uma semana e uma semana e meia para o trabalho de back-end e front-end ([00:29:00](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.8ntdm4lugjxb)). A discussão confirmou que não será necessário criar um novo componente, mas sim configurar um novo provedor dentro do Document Trust ([00:28:04](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.lsez4fnz17qa)).
  - **Políticas de Biometria e Documentoscopia**: Guilherme Malinski e a equipe conversaram sobre a separação das políticas de biometria e documentoscopia ([00:30:59](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.7it05iyg805w)). O esforço técnico foi considerado baixo, consistindo principalmente em disponibilizar novos pontos de acesso (endpoints) e ajustar as chamadas para as políticas existentes, com estimativa de uma semana e meia de trabalho ([00:31:47](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.98fv0gpetpc)).
  - **Relatório de fraudes para o Banco Central**: A equipe discutiu o requisito de reportar todas as fraudes confirmadas ao Banco Central (Bacem), conforme a Resolução 6 ([00:32:48](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.a6vufz6s9rbm)). Gustavo Akira Uekita esclareceu que, atualmente, o filtro de envio é baseado no tipo de fraude, mas o processo pode ser simplificado para reportar qualquer fraude marcada como confirmada no módulo de Trust, exigindo apenas um ajuste na lógica de consulta. A equipe ressaltou a importância de realizar testes rigorosos em ambiente de homologação para evitar relatórios incorretos ([00:33:39](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.5pzt3ruchz0w)) ([00:36:30](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.czlym45i7z6y)).
  - **Rollout do SDK unificado**: Sobre a atualização do SDK unificado no aplicativo, a equipe estimou duas semanas para a implementação, testes e deploy. Foi acordado que o critério de conclusão deve considerar as liberações (releases) e o rollout gradual, em vez de depender apenas da atualização em todos os dispositivos, o que poderia levar meses ([00:39:27](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.g4vjspqqnr3z)).
  - **Biometria 1:1 para Consignado**: Guilherme Malinski abordou a possibilidade de realizar biometria 1:1 para consignado, reaproveitando resultados da Serasa e da Único quando a face já tiver sido validada anteriormente. A equipe observou que, se o entendimento jurídico permitir o reuso dessa validação, a implementação será simples, utilizando o mesmo ponto de acesso já existente ([00:41:22](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.d3wzuxwcgzt8)).
  - **Discovery para reuso de documentos**: Foi mencionada uma oportunidade de descoberta (discovery) para reaproveitar documentos de identidade (como CNH) já validados pela biometria, o que poderia reduzir a fricção na jornada do cliente ([00:44:04](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.ig1x2laqlrov)). Guilherme Malinski optou por manter esse item como um tópico de estudo, sem compromisso imediato de desenvolvimento ([00:43:13](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.56zs9tkxr1q4)) ([00:44:43](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.ttyzjmjlvc8e)).
  - **Testes de Custom Tabs e migração para CMS**: A equipe discutiu a necessidade de testar a funcionalidade de Custom Tabs em todos os fluxos e SDKs, estimando cerca de duas a três semanas de trabalho. Além disso, Gustavo Akira Uekita destacou que a migração para o CMS já está em curso pelo time, o que altera a forma como os componentes estão sendo construídos e exige atenção no planejamento ([00:45:36](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.z04c3simyk34)).
  - **Planejamento de longo prazo e fechamento**: Guilherme Malinski indicou que o trabalho com a tecnologia Iris e outras iniciativas macro serão planejadas para o quarto trimestre, evitando sobrecarga na agenda atual ([00:46:41](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.yf0myb1xhig0)). A reunião foi encerrada com a orientação de priorizar a participação na próxima reunião de planejamento de incremento (PI Planning) da semana seguinte ([00:47:52](https://docs.google.com/document/d/1bkjLtIpK8J9aqviPQM7QSWl_bjOfT86-xE0mh8KgGCE/edit?ouid=108913238464406425154#heading=h.36ku465qswm3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Et9WgdT-C6f53BdWYtylDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 19, 2026

## \[Trust\] Daily - Transcrição

### 00:01:54

  

**Thiago Lobo Da Silva:** Buenos dias.

**Gustavo Akira Uekita:** Fala tchau.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo Da Silva:** Beleza. Так. Rapaz, tá frio, hein,

**Gustavo Akira Uekita:** Ah, tá, mano.

**Thiago Lobo Da Silva:** p\*\*\*\*?

**Gustavo Akira Uekita:** Nossa Senhora.

**Thiago Lobo Da Silva:** Ой. Mano, uma pergunta, como que você como que você tá usando o a referência dos designs do da

**Gustavo Akira Uekita:** Ok.

**Thiago Lobo Da Silva:** acreditas aqui, porque eu não consigo nem pegar o MCP, né? Porque não tenho dev mode. Você tem o dev mode contigo?

**Gustavo Akira Uekita:** do do eh do Figma.

**Thiago Lobo Da Silva:** Isso do

**Gustavo Akira Uekita:** Eh, nop,

**Thiago Lobo Da Silva:** Figo.

**Gustavo Akira Uekita:** por causa que eu até usava antes que eu conseguia pelo menos conectar o MCP, né? Antes já eu conectei na mão,

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** mas depois eu tô eu tô copiando o a página específica que eu tô falando com o o cloud na hora, dando os dois exemplos, né? Tipo, eu tô tirando, tô pegando, é basicamente tirando um print, colando no colando, colando para ele ver,

  
  

### 00:05:37

  

**Thiago Lobo Da Silva:** Sì.

**Gustavo Akira Uekita:** né? Não, exatamente no prompt, né? Eu tô usando referência uma file que eu baixei.

**Thiago Lobo Da Silva:** Mum.

**Gustavo Akira Uekita:** Aí ele vai lá e verifica.

**Luiz Morais:** É para imagens.

**Gustavo Akira Uekita:** É pra imagem.

**Luiz Morais:** Bom dia. Eu tava mandando o link do arquivo, mas agora o Cláudio, ele eu tô dando um contrtrol V, ele tá vando.

**Gustavo Akira Uekita:** Ah, assim é que eh tem vezes que vai, tem vezes que não vai. Aí pela certeza de estabilidade.

**Thiago Lobo Da Silva:** falando que tipo o correto mesmo seria teu MCP pelo dev mode, né?

**Gustavo Akira Uekita:** Sim, o correto seria a gente tem um MC mú.

**Thiago Lobo Da Silva:** Mas aí tava o Lemon Pie nem dá para usar, mano. Na verdade

**Gustavo Akira Uekita:** É que eu tenho que ver se tá liberou de novo ou se tá bloqueado mesmo que as

**Thiago Lobo Da Silva:** é, eu entrei aqui ontem para ver, tipo,

**Gustavo Akira Uekita:** coisas.

**Thiago Lobo Da Silva:** tem que dar um request access lá, sabe? Então não adianta ter o teu negócio via MCP se não tem se não tem o o dev mode, né?

  
  

### 00:06:37

  

**Thiago Lobo Da Silva:** Então como é que a gente vai usar?

**Gustavo Akira Uekita:** Mhm.

**Thiago Lobo Da Silva:** print não fica tipo pensando em design system, né?

**Luiz Morais:** Ah, não, não. Eu falei o print que eu peguei aqui a informação errada de de trobochute,

**Thiago Lobo Da Silva:** O

**Luiz Morais:** de outras coisas,

**Gustavo Akira Uekita:** Ah, no, no, no, no, no,

**Luiz Morais:** mas aí é eles falaram que ia ter o MCP.

**Gustavo Akira Uekita:** eh.

**Luiz Morais:** Será que é porque eles não terminaram de de liberar ainda?

**Thiago Lobo Da Silva:** não tem, tem lá o tem o filme, tem o filme completo lá. O problema é que a gente não tem o dev mode, né? Então você não conseguear,

**Gustavo Akira Uekita:** Sì.

**Thiago Lobo Da Silva:** não consegue ver, tipo, não consegue. O ruim de um dev mode é que mesmo você não consegue nem ver, tipo, o tamanho direito, você não consegue copiar o

**Gustavo Akira Uekita:** Eh, sim. Eh, é, é basicamente a gente mandando a a quando a gente vai fazer a conexão com o MCP,

**Thiago Lobo Da Silva:** o

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** o MCP fala que já, como você fala, passou o limite de uso e etc.

  
  

### 00:07:27

  

**Luiz Morais:** sério? Pera aí.

**Guilherme Malinski:** E aí, galera, bom dia.

**Thiago Lobo Da Silva:** Ne.

**Luiz Morais:** Bom dia.

**Gustavo Akira Uekita:** Bom dia.

**Luiz Morais:** Bom

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** dia.

**Gustavo Akira Uekita:** eh,

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** o Henrique não vai poder participar que eu vi que ele tem conflito de agenda hoje. Vamos começar dele.

**Thiago Lobo Da Silva:** Vamos,

**Luiz Morais:** Bora.

**Thiago Lobo Da Silva:** vamos.

**Guilherme Malinski:** Bora.

**Gustavo Akira Uekita:** Tô compartilhando a tela aqui. Beleza,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** pessoal? Começando da esquerda pra direita hoje. Eh, da minha parte ontem eu coloquei como validação por causa o stage, nossa, ficou meio ruim de ver aqui. Stage em validação por causa que eu tava, conversei com o Marcelinho sobre aquela questão de ele querer fazer um shell, né, para fazer compra de renda de residência. Ele falou pra gente marcar uma reunião hoje à tarde. Eh, vai tá, eu marquei essa, eu marquei essa reunião hoje à tarde junto com o Marcelinho.

  
  

### 00:08:27

  

**Gustavo Akira Uekita:** Vai aí para não pegar todo mundo do time, eu coloquei eu, Henrique e o Luiz. Se quiser participar também, Thaago, só falar que eu falo pro o Gui também. Se quiser participar, eu falo pro Marcelinho colocar vocês na agenda também. Eh, dicit, nenhuma novidade. Esperando respostas. Eh, ontem eu identifiquei um bug que a gente tinha em Trush, que ele só aceitava um tipo de provedor por produto. Ou seja, se a Ecot quisesse fazer declaração de residência, eles não conseguiriam porque eh eles já faziam identidade. Isso era um bug no Flagsmith. Aí a gente ontem eu com a ajuda do Luiz mexendo no Flexmi, já testei, já consegui fazer todos os testes, tá funcionando certinho. Eh, essa da minha parte é isso, Luiz.

**Luiz Morais:** Ontem eu não fechei o o o teste. do edit ainda, mas passei perto, fez três caus, apesar de algumas curtas, o ano a ano, teste do ajustador, mas somando com refine ficou um pouco mais curta, mas eh eu fiz os ajustes de BFFs que tava impedindo de ver algumas telas, depois rodei de novo, vi algumas telas, fez teste de responsivid, eh ajuste de responsividades, demora um pouco mais porque tem que ficar colocando em stage já devido rodar Local host.

  
  

### 00:10:03

  

**Luiz Morais:** Mas eu finalizo isso tudo hoje aí, nem que se surgir algo, eu precise esticar um pouco o horário, nem que eu precise ativar a força total do Super BR, mais o copt sabe o que é isso? Já estão ligado o que é isso

**Gustavo Akira Uekita:** Nossa senhora,

**Luiz Morais:** aí?

**Gustavo Akira Uekita:** eu esqueci o nome do cara, era o Fint, né? Alguma coisa assim.

**Thiago Lobo Da Silva:** Mano, ele ficou ficou bolado com o mandin,

**Gustavo Akira Uekita:** Nossa Senhora.

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** Nossa

**Luiz Morais:** Isso ficou massa

**Guilherme Malinski:** Olha ele mandando o áudio lá pro pro bagulho dele.

**Gustavo Akira Uekita:** Senhora.

**Luiz Morais:** demais.

**Guilherme Malinski:** Ah, eu quero que você faça assim porque não sei o que ele falando.

**Thiago Lobo Da Silva:** Nossa, que patético,

**Luiz Morais:** Sabe o que é isso?

**Guilherme Malinski:** muito

**Thiago Lobo Da Silva:** cara.

**Luiz Morais:** É um monte de arquivinho que chama base de conhecimento e o pessoal apelido de segundo cérebro. Aí ele deu o nome de super cérebro, Super Brian. Só que tem um monte de arquivo lá para ajudar a a e a entender como fazer os

**Thiago Lobo Da Silva:** Vem,

  
  

### 00:10:53

  

**Luiz Morais:** cops lá. Aí ele chama, parece que ele tá falando, aí o pessoal comenta lá: "Super Brian, eu quero a hora de mofar. Ative todas as skills no power.

**Thiago Lobo Da Silva:** não ele explicando,

**Gustavo Akira Uekita:** P.

**Thiago Lobo Da Silva:** né? Não, porque eu prefiro falar por voz, porque pega a minha ênfase, cara.

**Luiz Morais:** Não pega não.

**Thiago Lobo Da Silva:** Que é que pô de ênfase,

**Luiz Morais:** É o que pega. Só só transcreve.

**Thiago Lobo Da Silva:** meu irmão? Você tá maluco? É um speed to teste, cara. Que coisa

**Luiz Morais:** Vai com essas palácias pro pessoal lá que tá desesperado,

**Thiago Lobo Da Silva:** r

**Luiz Morais:** desempregado, querendo uma renda extra, não entende muito das coisas, aí funciona. Agora quando vem pra área dos dos especialistas aí não

**Guilherme Malinski:** É isso que eu ia comentar. Ele fala super bem,

**Luiz Morais:** cola

**Guilherme Malinski:** a galera fala: "Nossa, vou comprar o curso do Thiago Fint". Nossa, o cara sabe o que ele tá fazendo aqui,

**Thiago Lobo Da Silva:** Eh,

  
  

### 00:11:39

  

**Guilherme Malinski:** mano. Bizarro. Nossa,

**Luiz Morais:** falá.

**Guilherme Malinski:** foi muito engraçado esse comentário que você fez. Foi muito bom.

**Gustavo Akira Uekita:** Nossa Senhora.

**Luiz Morais:** Mas esses são comentários que tem lá o pessoal, alguns dos comentários é super brain, é hora de bofar, ative todas as skills do Power Ranger. Aí outros coloca cada comentário ficou zoom demais de assistir. Eu me diverti bastante ontem assistindo os dois vídeos.

**Thiago Lobo Da Silva:** Mandei ver engraçado, mano.

**Gustavo Akira Uekita:** Pronto.

**Thiago Lobo Da Silva:** Bora lá.

**Gustavo Akira Uekita:** Tiago.

**Thiago Lobo Da Silva:** Ah, ah, ontem, grande parte do dia, a gente, grande parte da tarde, né, a gente fez os testes lá do orquestrador, então não acabou não uma tesque aí, mas eh hoje quando o Luiz quiser também a gente avança um pouquinho mais nas nesses cards 2727, 2765, né, pra gente poder finalizar os testes. E ali na na de baixo, tô colocando o footer aqui. Só tava olhando aqui se tinha como pegar o MCP do Figma para ficar mais fedigno ali, mas como a gente descobriu, né? É, não tem mais isso.

  
  

### 00:12:47

  

**Thiago Lobo Da Silva:** Então tô fazendo da melhor forma aqui e imagino que também consiga abrir esse PR aí hoje sem maiores

**Luiz Morais:** Boa, Thagão.

**Thiago Lobo Da Silva:** impedimentos.

**Luiz Morais:** Queria propor colocar essa tese que a gente tá em pé em blocked para aí tu focar nessa daí. Eu focar nessa nesse teste pra gente zerar logo e a gente mata essas duas.

**Thiago Lobo Da Silva:** Tá bom, tá bom.

**Luiz Morais:** Foi segunda-feira a gente no final de hoje ou segunda a gente pega esse outro, mas já concluída assim esse caso.

**Thiago Lobo Da Silva:** Fechou. Eu movo aqui. É

**Gustavo Akira Uekita:** Algum posso dele, pessoal?

**Guilherme Malinski:** Ah, eu ia tentar aproveitar,

**Thiago Lobo Da Silva:** isso.

**Guilherme Malinski:** galera. Não sei você tem algum ponto, Luiz? O meu é bem depois aí se der Não,

**Luiz Morais:** Não, você ia comentar a questão do Marcelinho, mas pode ser depois do teu para não quebrar assim,

**Guilherme Malinski:** Pode falar, pode falar. O meu é chato. Pode falar se aqui.

**Luiz Morais:** tá? Não, é só pra gente dar uma olhada lá, porque pelo que eu vi um custo bem mais alto para nós do que para eles.

  
  

### 00:13:47

  

**Luiz Morais:** Para eles, óbvio que vai vir com uma vantagem lá que vai ficar mais simples. Nem tão simples para ele, porque cada vez que tiver a gente criar algo novo ali, um tipo novo, a gente vai ter que ficar eh passando algo novo para eles também.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Eles podem não perceber isso porque nós estamos de de um aspecto diferente, mas interno aqui,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** então isso pode aumentar o custo bastante.

**Gustavo Akira Uekita:** Mas eh por causa, mas assim eu é uma coisa que a gente tem que conversar com eles para já bater o martelo, né? Porque isso impacta eh isso impacta nas entregas de componente de renda e residência, né? Diretamente porque se a gente tiver que fazer o shell é uma coisa maior pra gente, né? Até adicionar um tempo, né? E principalmente que a gente vai ter que fazer isso para todas as coisas que a gente for entregar depois, né, como eh certidão, a gente vai ter que fazer muito diferente. Eh, não vai dar muito certo

**Luiz Morais:** É,

**Gustavo Akira Uekita:** não.

**Luiz Morais:** eu acredito que a motivação dele é porque ele deve tá estimando que vai fazer regras diferentes por steps lá e e por muitas regras e um único step,

  
  

### 00:14:50

  

**Gustavo Akira Uekita:** Ah, sim. Ele falou mesmo que vai ter

**Luiz Morais:** muitas regras e um único step, um único que ele deve est querendo quebrar essa regra,

**Gustavo Akira Uekita:** pro

**Luiz Morais:** mas eu acho que ele deve est superestimando essas regras diferentes, não vamos ter muitas variações, né? Basicamente a gente vai passar quase os mesmos parâmetros ou sempre os mesmos parâmetros e a diferença vai ser mais

**Gustavo Akira Uekita:** assim, é que a diferença é pra gente, né,

**Luiz Morais:** interna.

**Gustavo Akira Uekita:** no final das contas, porque eh eles passam pra gente o tipo de documento que eles querem querem ingerir e a A gente vai se vira aqui do nosso lado.

**Luiz Morais:** Isso só é

**Gustavo Akira Uekita:** Se a gente vai fazer de modo XPTO para BU não faz difer não é para fazer

**Luiz Morais:** não faz só um contexto para quem não pegou.

**Gustavo Akira Uekita:** diferença.

**Luiz Morais:** Eh, nós separamos em estruturados e não estruturados e eles querem quebrar o não estruturados em vários

**Gustavo Akira Uekita:** Tem

**Luiz Morais:** eh várias libes diferentes. Cada tipo, por exemplo,

**Gustavo Akira Uekita:** componente

**Thiago Lobo Da Silva:** M.

**Luiz Morais:** renda vai ser uma lib, residência ser uma lib, mas isso aí fica a n infinito e a gente não é escalável porque o aumento de trabalho

  
  

### 00:15:49

  

**Gustavo Akira Uekita:** aí. fazer um componente diferente para cada

**Luiz Morais:** futuro, eh,

**Gustavo Akira Uekita:** um

**Luiz Morais:** seria no mínimo uma livre diferente para cada um. pode até reusar muita coisa do da questão da integração,

**Gustavo Akira Uekita:** do SH, né?

**Luiz Morais:** mas no final de contas vai ser um build para cada um,

**Thiago Lobo Da Silva:** อ

**Luiz Morais:** uma lip para cada um. Eh, uma C, ó, ó, a CI é reusável, mas eh impacta também se a gente futuramente tiver alguma coisa diferente, vai ter que ficar lidando com essas diferenças todas aí. Eu não acho legal.

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo Da Silva:** Não.

**Luiz Morais:** o custo é alto e o o benefício é praticamente eles ficarem

**Thiago Lobo Da Silva:** Beleza.

**Luiz Morais:** confortáveis eh com a suspeita que eles acham.

**Gustavo Akira Uekita:** na parte de orquestração é

**Luiz Morais:** É mais um benefício emocional do que real.

**Gustavo Akira Uekita:** semântico.

**Luiz Morais:** Eh, não pode falar isso, obviamente de de um jeito errado,

**Gustavo Akira Uekita:** É, obviamente, né?

**Luiz Morais:** de um jeito errado, mas a princípio parece que é só mesmo, eles estão suspeita de que vai futuralmente vai ficar muita regra num ponto só.

  
  

### 00:16:45

  

**Luiz Morais:** Eles já querem quebrar isso, separar isso, mas essa suspeita não é tão eh não é não é não procede muito e também vai trazer outros impactos ruins.

**Gustavo Akira Uekita:** A gente conversando mais à tarde com o Marcelinho.

**Thiago Lobo Da Silva:** Fechou aí. Traguem, tragam os pontos aqui.

**Gustavo Akira Uekita:** Beleza. Pode falar alguém?

**Guilherme Malinski:** Tô mutado. Vocês tm mais alguma coisa?

**Luiz Morais:** Não.

**Guilherme Malinski:** Não, tá. Eh, eu tinha falado com o Henrique ontem, eh, para eu criar as iniciativas lá para para PI Planning,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** No.

**Guilherme Malinski:** cara, eu precisava minimamente um chute para eu poder organizar aqui e colocar algumas datas de de início e de entrega lá para eles, tá? Eh, não sei se a gente consegue fazer esse exercício agora rapidinho, só para não perder muito tempo do dia.

**Luiz Morais:** posso

**Guilherme Malinski:** Eu vou vou passar aqui por cada uma um chute que quem quem ganhar ficar mais perto do chute lá, quando a gente puxar ganha um bombom.

**Gustavo Akira Uekita:** Caraca, é o chute.

**Luiz Morais:** Não impar, hein?

**Guilherme Malinski:** Você tem que ir lá, Luiz, com nós.

  
  

### 00:17:55

  

**Guilherme Malinski:** Pô, o Thagão e o e o Gustavo já foram lá um dia lá. Tem que pegar um dia para você ir também.

**Luiz Morais:** É, um dia.

**Guilherme Malinski:** O problema é que você tem que pegar um avião, né? Os cara pega duas estação de trem, tá ali já que os cara mora pertinho ali.

**Luiz Morais:** É, mas nunca mais eu peguei um avião. Tô com saudade.

**Guilherme Malinski:** Aí é da hora,

**Luiz Morais:** A última foi quando eu A última foi quando eu trabalhava no governo ainda,

**Guilherme Malinski:** ó.

**Luiz Morais:** que tive um um o Google lançou algo pro estado lá paraa educação e aí eu fui lá para pé do Google na Paria Al. Foi gostoso que falou.

**Guilherme Malinski:** Ô, aí sim, hein, manos. Eh, isso aqui tá, pô. Aqui eu tentei detalhar, tá? Eh, considerando que a tela de renda a gente não consegue puxar ela na semana que vem, porque a gente vai ter a spike para fazer, vai ter que, enfim, descobrir ali o que que a gente precisa fazer, mapear as tarefas e puxar um refinamento, a gente não vai puxar ela na semana que vem, tá? Eu tô considerando que a gente puxa ela aqui no no começo de julho mesmo para desenvolvimento, sem considerar spike, sem considerar esse tempo de refinamento, tá?

  
  

### 00:18:57

  

**Guilherme Malinski:** Você acha que leva quanto tempo aqui aqui?

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** Dado que a gente representou ali ontem, pode chutar, não tem problema.

**Gustavo Akira Uekita:** Que vocês acham, pessoal? Umas uma, duas semanas máximo, que aí a gente já tem as telas.

**Luiz Morais:** Só só o spike

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** ou

**Gustavo Akira Uekita:** desenvolvimento, né?

**Guilherme Malinski:** movimentar isso.

**Gustavo Akira Uekita:** Aqui desenvolvimento.

**Luiz Morais:** renda,

**Gustavo Akira Uekita:** Render, é render.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** A gente já tem algumas as telas mais ou menos prontas. O componente de upload também tá pronto. A gente só teria que fazer algumas regras a mais e algumas alguns updates na e no back. É, o back end é um pouquinho mais complicado.

**Luiz Morais:** Oc perguntar

**Gustavo Akira Uekita:** É, o back end é o mais complicado aqui. Tem até que é tranquilo, mas end vai ter não paraa primeira entrega

**Luiz Morais:** não tá incluso o ACR ainda, né?

**Guilherme Malinski:** Não.

**Gustavo Akira Uekita:** não.

**Luiz Morais:** Mas porque o back seria complicado,

**Gustavo Akira Uekita:** Acho que mais é,

  
  

### 00:19:44

  

**Luiz Morais:** né? Ele já aproveita muita coisa do fluxo. Pega o upload, vai lá na

**Gustavo Akira Uekita:** mas só que a gente tem que fazer as marcações, né, de que que é renda primária e renda secundária.

**Luiz Morais:** análise.

**Gustavo Akira Uekita:** Aí a gente teria que fazer a marcação, a gente teria que mandar mais coisas pro back end. Vai que a gente vai ia ter que marcar em algum lugar. Provavelmente a gente teria que mandar para document para document salvar isso como uma tag ou metadado

**Luiz Morais:** Então vai envolver aí prs em document trust pront também vai ter

**Gustavo Akira Uekita:** e document trust.

**Luiz Morais:** que passar alguma

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** coisa.

**Gustavo Akira Uekita:** É document trust. É document trust e o wid também.

**Luiz Morais:** Vamos colocar aí mais dois dias. Não, dois dias tá bem exagerado. Um dia,

**Gustavo Akira Uekita:** É, um dia mais por causa dessas dessas mudanças e mais teste.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Então seria é no mais duas duas

**Luiz Morais:** Eu chutando. Acho que vai em duas semanas.

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** semanas.

**Guilherme Malinski:** E aí teria o OCR aqui também depois para implementar que alguém lembrou aí.

  
  

### 00:20:44

  

**Guilherme Malinski:** Bem lembrado,

**Gustavo Akira Uekita:** É o CR. Aí depende se a gente vai contratar as certas,

**Luiz Morais:** Depende muito.

**Gustavo Akira Uekita:** se vai ser tudo.

**Guilherme Malinski:** não seria certo por um primeiro momento, tá? Eu vou deixar ele aqui,

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** mas daí como que funciona?

**Gustavo Akira Uekita:** tá.

**Guilherme Malinski:** A gente já tem ele o todo o ambiente de stage de OCR aqui, né, pra gente utilizar e testar lá. Mas como que funciona para poder adicionar essa introdução?

**Gustavo Akira Uekita:** Ah, aí é como assim para adicionar em produção lá, a gente teria que fazer o quê exatamente? Porque tipo, para lá para lado deles,

**Luiz Morais:** Mandar paraa política.

**Gustavo Akira Uekita:** eles teriam que habilitar o OCR pra gente,

**Guilherme Malinski:** Tá aí a gente faria a integração aqui para poder chamar

**Gustavo Akira Uekita:** para é, a gente teria que fazer a integração, a gente teria que mapear os dados de OCS que retornam da PI dentro de

**Luiz Morais:** mandar no evento da

**Guilherme Malinski:** Você

**Gustavo Akira Uekita:** Trust. A gente teria que salvar isso como metadado para mandar no evento da política.

**Luiz Morais:** política.

  
  

### 00:21:35

  

**Gustavo Akira Uekita:** Mais provavelmente a gente não ia mandar direto no evento. A gente teria que, eu salvaria esses, essas informações em document para não para não ficar separação de uma separação muito estranha que do Trust vai ter metadado de documento dentro dele.

**Luiz Morais:** Mas seríamos os mesmos metadados que já tem hoje.

**Gustavo Akira Uekita:** Então não,

**Luiz Morais:** Só adicionar

**Gustavo Akira Uekita:** mas só que isso daí são diferentes, né? Eles seriam dados do documento em si. a gente tem mais a questão de autenticidade hoje e os e os o OCR já

**Luiz Morais:** eles.

**Gustavo Akira Uekita:** tem um espaço específico lá em document para isso. Então a gente a gente tem que mandar para documentão, né? Se a gente manda para document, a gente manda se a gente varia um spike, né? Aí já estamos falando de detalhes de implementação. Eh, mas a gente teria que provavelmente mexer em document paraa gente mandar a requisição para salvar os metadados do OCR lá em document.

**Luiz Morais:** Aí é assim,

**Gustavo Akira Uekita:** Aí o a parte é uma semana e

**Luiz Morais:** chutando, chutando também, acho que é que seria aquela coisa de uma semana e meia assim média,

  
  

### 00:22:43

  

**Gustavo Akira Uekita:** meia.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, é uma semana e meiaou, duas no máximo.

**Luiz Morais:** Podendo aumentar ou diminuir,

**Guilherme Malinski:** Tá.

**Luiz Morais:** é dependar.

**Gustavo Akira Uekita:** A a a a depender a depender do que aconteça,

**Guilherme Malinski:** Beleza,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Isso.

**Guilherme Malinski:** tá bom. Eh,

**Luiz Morais:** contratar o Super Brian aí que a gente vai na

**Guilherme Malinski:** aí a gente tem o backoffice para fazer também da

**Luiz Morais:** R.

**Guilherme Malinski:** decisões assistidas lá dentro do portal de operações. Cara, é pouca coisa. É, é, não tem muita coisa de back end lá, tá? Tipo, é mais a telinha ali, visualização, salvar um dado de motivo de dependência e só sabe, a gente não vai cuidar de muita coisa porque o resto quem vai consumir e usar é o orquestrador, tá? Então, não sei. Aqui eu botei duas semanas também, considerando todo o esforço, né? Mas daí vai ter a spike também, então eu acho que mais pra frente ainda.

**Luiz Morais:** É, coisas desse tipo, estimando normalmente essa média.

  
  

### 00:23:36

  

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Aí, aí na hora as surpresas que pode variar para mais ou para

**Guilherme Malinski:** Tá, tá bom. Eu vou deixar duas semaninhas aqui, aí a gente vai trabalhando em cima disso aqui.

**Luiz Morais:** menos.

**Guilherme Malinski:** Beleza? Aí a gente tem adicionar esse de cada único em todas as jornadas. Então tudo que é de lá hoje só tem serasa para coletar biometria. E a gente teria que colocar também recuperação de conta, top,

**Luiz Morais:** Ainda falta até o SDK novo da Cerado também.

**Guilherme Malinski:** esses tem que vir primeiro atualizar essa DK

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** unificada ou não?

**Gustavo Akira Uekita:** não,

**Luiz Morais:** Não,

**Gustavo Akira Uekita:** não precisa. elas ainda fazem autualizações eh eh periódicas,

**Guilherme Malinski:** Tá?

**Luiz Morais:** sinceramente

**Gustavo Akira Uekita:** né? Então ainda tá ele ainda não deram um prazo definitivo para mudança,

**Guilherme Malinski:** Tá.

**Luiz Morais:** é, é melhor ser a ter a contingência primeiro,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** então, porque tem as duas opções,

**Gustavo Akira Uekita:** É isso.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É bem melhor ter a contingência no momento.

  
  

### 00:24:32

  

**Luiz Morais:** ter mais valor.

**Guilherme Malinski:** E aí a contingência é mais por conta da Único tá processando a Serasa, né, por tá roubando os dados lá.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** E aí pode ser que eles sejam suspensos temporariamente.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Aí

**Gustavo Akira Uekita:** aí a gente fica, se ficar sem recuperação de conta vai ser uso.

**Guilherme Malinski:** tá, vou botar três semanas, então. Tá.

**Gustavo Akira Uekita:** É, é que o que que vai acontecer? vai ter que fazer um, a gente vai ter que fazer uma mudança por provider lá dentro

**Luiz Morais:** Só de fronte,

**Gustavo Akira Uekita:** de o back já tá pronto.

**Luiz Morais:** né? Deck já tá

**Gustavo Akira Uekita:** A questão é mais do fronte que a gente teria que fazer uma uma questão

**Luiz Morais:** pronto.

**Gustavo Akira Uekita:** de análise, né, que é seria a gente fazer uma orquestração lá dentro do app quando vier um provider para o provider X ou Y e fazer a parte de implementação nativa mesmo. O resto já tá pronto. A implementação nativa que me pega.

**Luiz Morais:** seria no custom tables

**Gustavo Akira Uekita:** Ah, não, isso daí é nativo.

  
  

### 00:25:36

  

**Gustavo Akira Uekita:** Isso é nativo mesmo. Então,

**Luiz Morais:** ou

**Gustavo Akira Uekita:** seria basicamente Android e iOS. Então, a gente vai ter que programar em Swift e em COT ou Java. Depende muito do que que a gente depende muito como tiver lá. Da última vez tava a mesma cintura dos dois, tanto Java quanto SC.

**Luiz Morais:** aqueles pacotinhos que o pessoal mandou naquela

**Gustavo Akira Uekita:** vai ficar dentro de mobile core a implementação nativa e o e a gente vai se precisa de alguma alteração em authentication, mas eu acho que não. Como só usa, só vai ser uma uma mudança nativa dentro de uma biocore pra gente identificar provar que provedor feio e fazer o change,

**Guilherme Malinski:** Boa. Eu deixei três semanas aqui, tá?

**Gustavo Akira Uekita:** tá?

**Guilherme Malinski:** Considerando todo o esforço ali. Se ficar menos, sem problemas, tá? Aí a gente tem,

**Gustavo Akira Uekita:** É bom,

**Guilherme Malinski:** pode falar,

**Gustavo Akira Uekita:** é bom porque a gente tem que testar todas as jornadas, né? Então teria que testar tanto top,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** a gente vai ter que pedir ajuda lá pro mal, teria que testar a repar de conta a gente consegue testar a gente mesmo, mas pop precisa de uma ajuda mais de alta.

  
  

### 00:26:50

  

**Guilherme Malinski:** Boa. Aí a gente tem duas aqui que já estavam previstas ali, a gente já até sabe um pouquinho que é a da solução adicional de documentoscopia da certa, que daí finalizar o back endas lá.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** estimativa desse aqui.

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** da solução adicional de documentoscopia, a gente tá só, só para dar contexto, pessoal, a gente só precisa fazer o orquestrador de documentoscopia, né, o orquestrador de provedores e fazer a parte de é só orquestrador e fazer a parte de mapear os retornos da certa pra pra documentoscopia, né, que a gente só tem do verify AI atualmente também fazer a parte de template ID, né? A gente saber qual template ID é para cada tipo de provedor, verify AI e etc.

**Luiz Morais:** Esse orquestrador que você fala é o orquestrador de providers ou o a orquestração de de

**Gustavo Akira Uekita:** Não, trador de providers,

**Luiz Morais:** providers dentro?

**Gustavo Akira Uekita:** é, é o que trador de providers dentro de documentos copia, né? Então a gente teria que não

**Luiz Morais:** E o e o driver mandar alguma coisa para lá

**Gustavo Akira Uekita:** precisa.

  
  

### 00:28:04

  

**Luiz Morais:** também.

**Gustavo Akira Uekita:** Aí é só uma um update de da parte do crio mesmo. A gente não tem que fazer nada em relação a isso.

**Luiz Morais:** SK instalar o SDK lá dentro do do

**Gustavo Akira Uekita:** Ah, não. Isso daí é da criação das telas.

**Luiz Morais:** microfone só backend.

**Gustavo Akira Uekita:** Eu tô falando de backend primeiro.

**Luiz Morais:** Mais criação das telas.

**Gustavo Akira Uekita:** É, a criação das telas seria a gente criar um novo provedor dentro de do edit, né?

**Luiz Morais:** Isso tem que criar o componente lá,

**Gustavo Akira Uekita:** Ah, não. A a gente Ah,

**Luiz Morais:** fazer aquela questão do setup do

**Gustavo Akira Uekita:** não, não, não, não, não é um novo componente. Esse daí é um provedor novo dentro de documents app.

**Luiz Morais:** do

**Gustavo Akira Uekita:** Então ele seria mais um dos provedores lá dentro que seria, por exemplo, Serasa. Então tem o Serasa Web, Serasa LDF. A gente agora teria a certa agora.

**Luiz Morais:** Isso. Colocar ali onde tem os SDCs, né?

**Gustavo Akira Uekita:** Aham. Aí a gente colocaria lá onde tem os

  
  

### 00:29:00

  

**Luiz Morais:** fazer tratar toda aquela questão de setup,

**Gustavo Akira Uekita:** cas.

**Luiz Morais:** inicialização, fazer aqueles endas integrações. O back, o back ainda falta quanto? Tu atua mais nesse contexto

**Gustavo Akira Uekita:** Ah, cara, eu acho que é que depende muito como a gente for fazer.

**Luiz Morais:** aí?

**Gustavo Akira Uekita:** Eu acho que como a gente já tem a questão do provedor, a gente já tem uma ideia mais menos uma semana, uma semaninha, uma semana e meia já consegue fazer essa parte da do de back end.

**Luiz Morais:** backend. Então, a gente tá falando do front. Então, front tem um bloco de back

**Gustavo Akira Uekita:** Não necessariamente,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** porque a parte do a parte do back é importante pro front, é, mas a gente pode já testando as telas, verificando algumas coisinhas. A gente por causa que o a parte do orquestrador ela não vai não é bloqueadora pra parte das telas.

**Luiz Morais:** Então aí é só telas, né? É telas, tá? Estou em quanto telas? Acho que questão de uma uma semana e meia, duas,

**Gustavo Akira Uekita:** umas uma semana,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** uma semana e meia,

  
  

### 00:30:01

  

**Luiz Morais:** Uma semana.

**Gustavo Akira Uekita:** no máximo já dá para fazer por causa que são telas, muitas das telas são nossas telas, tá? Então, basicamente o fluxo é o fluxo inteiro quase é nosso.

**Luiz Morais:** que eu perguntar

**Gustavo Akira Uekita:** A gente só vai abrir o

**Luiz Morais:** falar

**Gustavo Akira Uekita:** STC.

**Luiz Morais:** essa documentoscopia aí é a digital, é de documentos estruturados,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** estruturados.

**Luiz Morais:** Não dá para aproveitar o outro que foi feito, que já tá na nocumentos não estruturados, então teria que fazer as telas novas. É, uma semana tá razoável, pode estourar um pouquinho porque só tem telas novas, mas se for seria muito melhor do que a gente ficar superfaturando tudo aí,

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** super estimando tudo aí.

**Gustavo Akira Uekita:** é uma semana,

**Luiz Morais:** Acho que tá ótimo.

**Gustavo Akira Uekita:** no máximo. Uma semana e meia assim, tipo,

**Luiz Morais:** Eh, qualquer sobra aí e pega nas na margem dos outros,

**Gustavo Akira Uekita:** vai ser é sim.

**Luiz Morais:** tá bom?

**Guilherme Malinski:** Então, considerando que vocês comentaram ali, será que uns umas três semanas para tudo aqui, tanto pro backend quanto pras telas ali,

  
  

### 00:30:59

  

**Gustavo Akira Uekita:** Dá, vai dar para par,

**Guilherme Malinski:** tá bom?

**Gustavo Akira Uekita:** na verdade quando é que depende muito o que a gente vai fazendo na hora, porque a gente pode paralizar os dois,

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** tanto a criação das telas quanto a solução adicional de documentos copia,

**Guilherme Malinski:** tá bom.

**Gustavo Akira Uekita:** elas não são bloqueantes, né?

**Guilherme Malinski:** Demorou. É até melhor. É que esse aqui me assusta, cara. Esse daqui do adicional SDK, porque se cair a ser a gente não tiver pronto, fodeu, né? E o processo tá agora.

**Gustavo Akira Uekita:** É, é,

**Guilherme Malinski:** Mas a gente vê, daí a gente vai se organizando,

**Gustavo Akira Uekita:** é,

**Guilherme Malinski:** sem problema.

**Gustavo Akira Uekita:** é que se adicionar cada único

**Guilherme Malinski:** Vai dar trabalho,

**Gustavo Akira Uekita:** caiu.

**Guilherme Malinski:** né? É.

**Gustavo Akira Uekita:** Aí a gente vai

**Guilherme Malinski:** E vai dar trabalho, sim. Boa. Aí vai ter separar as políticas de biometria e documentoscopia. Cara,

**Gustavo Akira Uekita:** correr.

**Guilherme Malinski:** aqui e pelo que o Vitinho comentou lá do lado dele, é pouco esforço dele fazer isso, né?

  
  

### 00:31:47

  

**Guilherme Malinski:** A gente só vai ter que mudar as chamadas, provavelmente para abster de seis pra gente, né? Quando a gente disponibilizar o end point trust paraa consulta do resultado na política, né? Ao invés da B ter que bater direto em deciso como é hoje, né?

**Gustavo Akira Uekita:** É, basicamente a gente vai ter que fazer o seguinte, a gente vai ter que disponibilizar um end point novo, né? Dois end points novos de biometria e documentoscopia. E já que a política é a mesma de biometria e documentoscopia para todo mundo, a gente sabe a gente só teria que pegar por pelo externo ID e pela

**Guilherme Malinski:** Boa. Tá bom, então é pouca coisa.

**Gustavo Akira Uekita:** persia

**Guilherme Malinski:** Eu vou deixar aqui duas semanas, tá? Considerando tudo também aqui que a gente precisa fazer.

**Gustavo Akira Uekita:** no máximo,

**Guilherme Malinski:** Tá, vou deixar aqui então uma semana e meia melhor.

**Gustavo Akira Uekita:** por causa que se for pensar, a gente só tem que disponibilizar um end point a partir

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** de os novos status, né, da política, os novos status de biometria e emitir o evento que a gente já

**Luiz Morais:** Isso eu tenho um pouco contexto que eu só trabalhei um um TR que envolvia inclusive aquele ret

  
  

### 00:32:48

  

**Gustavo Akira Uekita:** emite

**Luiz Morais:** lást,

**Gustavo Akira Uekita:** do ah do

**Luiz Morais:** mas seria para substituir esse reto,

**Guilherme Malinski:** Não, ainda não.

**Gustavo Akira Uekita:** Becof.

**Guilherme Malinski:** Ainda não, ainda não.

**Luiz Morais:** né?

**Guilherme Malinski:** Não, ainda não. Esse backofice aqui que eu coloquei, ele é o de de nova arquitetura, tá? Esse aqui, ó. Eu acho que esse ritu não vai dar para puxar agora, cara. Eu acho, acho que primeiro a gente faz esse reporte aqui de todas as fraudes confirmadas pro Banco Central da

**Gustavo Akira Uekita:** Ah.

**Guilherme Malinski:** Resolução 6 lá, que é uma coisa que a galera fala que a gente precisa fazer. Aí eu não sei se tem esforço do nosso lado, cara. Essa aqui eu confesso que eu fiquei bem perdido, tá? Não sei se vocês

**Gustavo Akira Uekita:** Isso daí reportar todas as frutas confirmadas.

**Guilherme Malinski:** sabem.

**Gustavo Akira Uekita:** É mais uma questão do time de fraude,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** eh, e da gente também um pouquinho, né, de a gente ter

**Luiz Morais:** eu tenho um pouco contexto aqua, mas ó, desculpa até já quase cortando,

  
  

### 00:33:39

  

**Gustavo Akira Uekita:** lá

**Luiz Morais:** mas fazer uma pergunta dentro do teu comentário aí. Eh, eles hoje estão puxando pelo ritu eles reportam e no caso a gente teria que fazer direto pra p do Benha. É

**Gustavo Akira Uekita:** não. O que que acontece hoje?

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** Hoje a gente tem um fornecedor para essa parte de reporte pro Basé que é a

**Luiz Morais:** A COD é a COD,

**Gustavo Akira Uekita:** corde,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** o que que acontece?

**Luiz Morais:** A gente manda para código

**Gustavo Akira Uekita:** Eles pegam que o ret manda pra gente,

**Luiz Morais:** hoje.

**Gustavo Akira Uekita:** a gente tem uma lista de fraudes que a gente reporta pro BENM. Quando é para reportar, a gente manda paraa COD e a COD reporta.

**Luiz Morais:** Pode.

**Gustavo Akira Uekita:** Quando não é para reportar,

**Luiz Morais:** Lembro da de

**Gustavo Akira Uekita:** a gente só mantém um registro interno.

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** E agora reportar todas no caso para registro

**Gustavo Akira Uekita:** se eles querem que foram confirmados, ou seja, a gente teria que a gente teria que fazer uma checagem diferente.

**Luiz Morais:** interno.

**Gustavo Akira Uekita:** A gente teria que em vez de checar se é uma uma fraude que é para ser reportada, a gente esticaria, foi uma fraude confirmada, beleza, então a gente manda.

  
  

### 00:34:39

  

**Luiz Morais:** Mas por que precisaria criar end points? Não seria só na regra que consideram que filtra o que vai mandar.

**Gustavo Akira Uekita:** Ah, não, não, não. Eu não falei de end point. Eu, o end point era do outro

**Luiz Morais:** Ah, do outro, né? Boa. Então,

**Gustavo Akira Uekita:** contexto.

**Luiz Morais:** no caso, nessa, nesse momento aí que basicamente o filtro, a gente vai mexer no filtro aí do que manda para lá,

**Gustavo Akira Uekita:** É, já vai mexer no filtro.

**Luiz Morais:** né? Então, é realmente simples. Eu lembro do end point que manda para cord. Boa. Então,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** seria aí seria louco aí qu dias,

**Gustavo Akira Uekita:** se der,

**Luiz Morais:** três dias,

**Gustavo Akira Uekita:** se der três dias,

**Luiz Morais:** dois dias.

**Gustavo Akira Uekita:** é porque alguma coisa estão explicando mal nesse,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** nesse épico.

**Luiz Morais:** se o Claudinho funcionar rápido aí é 3

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** Se der três dias é muito.

**Luiz Morais:** horas.

**Gustavo Akira Uekita:** Eh, a a a grande questão é o que que se é realmente isso que tá escrito no card,

  
  

### 00:35:20

  

**Luiz Morais:** Teste

**Gustavo Akira Uekita:** né?

**Luiz Morais:** também

**Gustavo Akira Uekita:** Porque tipo, eh, se for reportar todas as fores que forem confirmadas, tem lá o fraude confirmed lá dentro do lá dentro de fraude já tem,

**Luiz Morais:** só mexer na consulta, né?

**Gustavo Akira Uekita:** já chega e a gente já manda

**Guilherme Malinski:** Maravilha.

**Gustavo Akira Uekita:** tudo.

**Guilherme Malinski:** Se for, eu vou só fazer o alinhamento com o Vitinho. Foi um bom ponto vocês terem falado isso.

**Gustavo Akira Uekita:** Hum.

**Guilherme Malinski:** Anotar aqui como que é que você explicou que pegar de qual lugar?

**Gustavo Akira Uekita:** Porque senão, ah, é assim, o que que acontece hoje a gente prega as informações que eles mandam pra gente. Então, a gente teria que ver se realmente se todas as fraudes confirmadas são para serem mandadas pro

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** Bassin. Se for para todas as fraudes confirmadas serem mandadas pro Bassen, a gente só pega o que eles mandaram. Então é o que seguinte, toda a fraude que é confirmada, ela tem que ter dentro de trust, a gente tem o fraude atents, né? fraude atent, que é o nosso querido, que é o nosso modelo e tem um valor lá dentro que é o is confirma de fraude.

  
  

### 00:36:30

  

**Guilherme Malinski:** Ja.

**Gustavo Akira Uekita:** Se a fraude for confirmada,

**Luiz Morais:** módulo.

**Gustavo Akira Uekita:** a gente só pega se ela foi confirmada lá dentro, né? Se eles mandaram que foi confirmado pra gente, a gente só reporta e para nós tá tranquilo.

**Luiz Morais:** É bem simples pra gente.

**Gustavo Akira Uekita:** É, pra gente é bem simples.

**Luiz Morais:** Agora nós temos que ter cuidado com testes em produção.

**Gustavo Akira Uekita:** A gente só pegaria É,

**Luiz Morais:** Agora,

**Thiago Lobo Da Silva:** O que eu quero

**Luiz Morais:** pessoal, se for tudo assim,

**Gustavo Akira Uekita:** não. Sim.

**Luiz Morais:** mais coisas para cá, se a gente fizer teste,

**Gustavo Akira Uekita:** A gente vai ter que tomar cuidado.

**Luiz Morais:** teste errado lá, o nosso nome vai sujar.

**Gustavo Akira Uekita:** É, a gente tem que tomar cuidado, fazer todos os testes em stage primeiro, depois ir pra produção. Mas é uma coisa extremamente simples do nosso loto. A única questão para mim é,

**Luiz Morais:** Basicamente reduzir filtros

**Gustavo Akira Uekita:** é, a gente, a única questão para mim é,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** todas as fraudes são para confirmadas são para ser enviadas por BEN?

  
  

### 00:37:19

  

**Gustavo Akira Uekita:** Porque hoje a gente tem as fraudes que não são

**Luiz Morais:** É bom confirmar bem.

**Gustavo Akira Uekita:** reportadas, tanto confirmadas quanto não confirmadas, por uma questão de configuração do Enum lá,

**Guilherme Malinski:** Que que quer falar de novo?

**Gustavo Akira Uekita:** que tem um enum que a gente temos algumas temos algumas fraudes que

**Guilherme Malinski:** Hoje a gente não faz o quê?

**Gustavo Akira Uekita:** não que mesmo confirmadas a gente mantém elas só como registro,

**Luiz Morais:** Só guarda.

**Gustavo Akira Uekita:** a gente não reporta. que esse filtro é por tipo de fraude, ou seja, X tipo de fraude a gente reporta, Y tipo não reportamos,

**Guilherme Malinski:** Tá

**Gustavo Akira Uekita:** a gente só mantém registro.

**Guilherme Malinski:** beleza. Show. Só anotei aqui para não esquecer. Daí eu falo com o Vitinho na semana que vem ali na segunda reunião de boa. Maravilha. Tá.

**Gustavo Akira Uekita:** Boa.

**Guilherme Malinski:** Então eu colocar aqui quatro seguros

**Luiz Morais:** É bom até documentar essa decisão aí que aí para dar problema até processo se mandar para áudio

**Guilherme Malinski:** aqui, tá

**Luiz Morais:** errada pessoas.

**Guilherme Malinski:** bom?

**Luiz Morais:** Pera

  
  

### 00:38:21

  

**Gustavo Akira Uekita:** É, primeiro que eu já tive que deletar deletar com fraude do

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** Bacinho porque a gente porque tava reportando ela. É uma coisa muito legal.

**Guilherme Malinski:** Boa. Aí a gente tem atualizar a SDK unificada no app. Tá bem esforço.

**Gustavo Akira Uekita:** Eh, esse daí a gente precisa verificar, né? Mas seria só uma mudança de do nativo, né? Então, a como a gente faria depois daquele SD cada único, né? A gente já teria o orquestrador na parte do EPTA. Eu tô considerando tudo isso.

**Luiz Morais:** Oc já pronto.

**Gustavo Akira Uekita:** Back já pronto, front já pronto. Eh,

**Luiz Morais:** adicionar os componentes,

**Gustavo Akira Uekita:** técnica é fazer o a cham e fazer o

**Luiz Morais:** fazer aquela aquela questão lá do setup, tal, a

**Gustavo Akira Uekita:** change não é muita coisa não. Vai, eu chuto umas duas semanas por causa que aí a gente teria que verificar

**Luiz Morais:** chamada

**Gustavo Akira Uekita:** ã do front, a gente teria que verificar os pacotes, né? A gente teria que fazer todos os a gente teria que verificar tanto iOS quanto

  
  

### 00:39:27

  

**Luiz Morais:** a implement Im disso é uns três dias.

**Gustavo Akira Uekita:** Android.

**Luiz Morais:** Agora subir prestage, esperar deploy, aquelas demoras todas, às vezes tem que subir na loja. Aí é bom colocar esse PR de duas mesmo,

**Gustavo Akira Uekita:** Não, pera. Eh,

**Luiz Morais:** arredondado.

**Gustavo Akira Uekita:** tem que subir na eh tem que tá na mão de quantos clientes para considerar don? Aí a gente conversa porque assim,

**Luiz Morais:** É beleza. É bom

**Gustavo Akira Uekita:** é deploy,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** é rollout. Primeiro que é um rollout e ainda não é obrigatório para todos os clientes.

**Luiz Morais:** Isso é o que demora mais.

**Gustavo Akira Uekita:** Eh, demora tipo 10 versões. Então, seria basicamente para todos os clientes estariam usando obrigatoriamente o SDK unificado também seria lá pra ver versão a que a gente entregou mais 10.

**Luiz Morais:** Mas o prazo aí vai considerar o a release ou a versão

**Gustavo Akira Uekita:** Eu acho que é melhor

**Luiz Morais:** por roda no todos os aparelhos.

**Gustavo Akira Uekita:** considerar relas, porque se a gente for,

**Luiz Morais:** o prazo melhor release. É,

  
  

### 00:40:22

  

**Gustavo Akira Uekita:** porque se a gente for considerar o de todos os aparelhos obrigatoriamente,

**Luiz Morais:** é muito

**Gustavo Akira Uekita:** a gente vai ter que a gente vai ter que depender de PRs e a gente vai

**Luiz Morais:** confuso.

**Gustavo Akira Uekita:** depender de deploys manuais do time de appor para ser um a cada semana para dar 10 semana. anos que dariam mais dois

**Luiz Morais:** É, então, implementação três dias.

**Gustavo Akira Uekita:** meses.

**Luiz Morais:** testes, deploys, releases, eh homologações, fechando em duas semanas, né?

**Gustavo Akira Uekita:** Isso

**Guilherme Malinski:** Então, duas semanas e meio aqui.

**Luiz Morais:** É um pouquinho aí,

**Guilherme Malinski:** Quem

**Gustavo Akira Uekita:** a gente eu tá justificando já,

**Luiz Morais:** porque a loja pode a

**Gustavo Akira Uekita:** tipo,

**Guilherme Malinski:** mais?

**Gustavo Akira Uekita:** não dá, não dá para fazer sim.

**Luiz Morais:** loja pode implicar uma coisa, ped para voltar, espera 24 horas para poder ver uma análise.

**Gustavo Akira Uekita:** que é

**Luiz Morais:** Sì.

**Guilherme Malinski:** Então, tá bom. Beleza.

**Gustavo Akira Uekita:** verdade.

**Guilherme Malinski:** Tá. Caraca, já quase enchema aqui, galera.

  
  

### 00:41:22

  

**Guilherme Malinski:** Eu não vou pôr mais coisa, eu acho, não, mano. Tem o custom tabs, tem a biometria um para um transacional da consignado também.

**Gustavo Akira Uekita:** Opa, vai dar para fazer de um para um para cerro.

**Guilherme Malinski:** É lá, se eu não me engano,

**Gustavo Akira Uekita:** Caracle.

**Guilherme Malinski:** é assim, o Lúria me explicou, eh, uma vez que ele faz a biometria aqui no nosso na nossa experiência, a Serasa e a Único, eles têm lá um end point que vai validar se já essa face já passou por lá e aí a gente reaproveita esse resultado sem precisar fazer uma nova biometria cadastral, né? Então, economiza muito, tipo, cada cadastral acho que é R$ 2, alguma coisa assim, não lembro lá o o Vitinho que me

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** explicou

**Gustavo Akira Uekita:** e essa era uma questão jurídica pra gente, por causa que para CPRO a gente sempre achou que não tinha um para um. Eh, nosso entendimento era que um para um ele o que que acontece?

**Guilherme Malinski:** que que é um para um para você.

**Gustavo Akira Uekita:** A gente tem um para n, um para um, né? Temos a cadastral e transacional.

  
  

### 00:42:27

  

**Gustavo Akira Uekita:** A serp pra gente era uma categoria diferente porque ela ela tinha a obrigação de bater numa base pública, mas se o time de fraude tá falando que pode,

**Guilherme Malinski:** Certo.

**Gustavo Akira Uekita:** ele sabe mais que a gente de jurisprudência. Então, para mim tudo bem.

**Guilherme Malinski:** É, a gente vai ver se na base governamental já tem essa fase cadastrada. Então, é isso.

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** É alguma coisa assim.

**Luiz Morais:** Pode ser que a Serasa quando faça a primeira consulta,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** ele persista lá. E aí no no um para um ele já consulta direto

**Guilherme Malinski:** Yes.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** dele. Se eles falaram, eles confirmaram, quero saber,

**Gustavo Akira Uekita:** É, se eles falaram tudo bem,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** né, gente? Tipo,

**Luiz Morais:** Pode ter até mudado também

**Gustavo Akira Uekita:** algum alguma coisa, né, lá lá interno,

**Luiz Morais:** alguma.

**Gustavo Akira Uekita:** então não tem problema. Se for no mesmo end point de um para um que a gente já tem,

**Guilherme Malinski:** Tá.

  
  

### 00:43:13

  

**Gustavo Akira Uekita:** fica bem

**Luiz Morais:** É só liberar.

**Gustavo Akira Uekita:** fácil.

**Guilherme Malinski:** Tá,

**Luiz Morais:** Você

**Guilherme Malinski:** eu vou deixar ele aí de canto,

**Gustavo Akira Uekita:** Nossa.

**Guilherme Malinski:** mano. Tinha um outro, eu anotei, eu apaguei, eu acho o bagulho, mano.

**Luiz Morais:** tá usando muito Claudinho para puxar essas coisas, viu?

**Guilherme Malinski:** Oi,

**Luiz Morais:** Você depois que ficou amigo do Claudinho, essa lista tá aumentando aí.

**Guilherme Malinski:** p\*\*\*\*, tá muita coisa, mano. Você é louco. Coisa para c\*\*\*\*\*\* pra gente fazer. Que bom, né? Bom que tem trampo para todo mundo. É isso aqui,

**Gustavo Akira Uekita:** Verdade.

**Guilherme Malinski:** ó. Cara, esse daqui é da hora, mano. Tipo assim, a partir da biometria, a gente consegue puxar lá na base da Ceraz e da Único com algum documento daquele cara, uma CNH, um documento de identidade. Dá para reaproveitar o documento, sabe? Esse aqui é legal, mas isso aqui eu vou deixar para mim aqui que é um discovery. Eu não sei se a gente vai puxar ainda.

  
  

### 00:44:04

  

**Guilherme Malinski:** Eu sei que eu tô dando uma analisada lá.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Então depois eu valido.

**Luiz Morais:** Nossa, seria massa, hein?

**Guilherme Malinski:** Put,

**Luiz Morais:** Então,

**Guilherme Malinski:** tá muito louco,

**Luiz Morais:** na própria BB,

**Guilherme Malinski:** né?

**Luiz Morais:** nossa,

**Guilherme Malinski:** né? Pela própria biometria,

**Luiz Morais:** cara.

**Guilherme Malinski:** a gente consegue validar lá se com a face desse cliente batendo com a face de outro documento lá, tipo, aí eles validam lá no fornecedor isso, né? Para ver se faz sentido. A gente pergunta pro cliente,

**Luiz Morais:** já e já evita que já evita muitos problemas de o cliente quando

**Guilherme Malinski:** vou falar já

**Luiz Morais:** vai enviar mais qualidade, essas coisas todos tem mais que lidar com isso.

**Guilherme Malinski:** isso. A gente perguntaria para ele,

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** ó, agora que você fez sua biometria, identificamos que já temos um documento seu por aqui, quer reaproveitar e utilizar o mesmo? Aí a gente manda assim, exibe o documento para ele, se ele aprovar ele

**Gustavo Akira Uekita:** É, aí a gente só teria que mudar algumas ordens nas nas esteiras,

  
  

### 00:44:43

  

**Guilherme Malinski:** segue.

**Gustavo Akira Uekita:** que aí seria biometria e depois documentoscopia.

**Thiago Lobo Da Silva:** Eu

**Gustavo Akira Uekita:** Hoje em dia é documentoscopia, biometria, mas seria bem útil,

**Guilherme Malinski:** Não é da hora esse daqui.

**Luiz Morais:** О.

**Gustavo Akira Uekita:** principalmente que aumentoscopia é uma etapa com muita

**Guilherme Malinski:** Top.

**Gustavo Akira Uekita:** fricção.

**Guilherme Malinski:** É. E exato.

**Luiz Morais:** conversão pode melhorar bastante.

**Gustavo Akira Uekita:** Sim.

**Guilherme Malinski:** É isso que eu ia falar.

**Luiz Morais:** M.

**Guilherme Malinski:** O que a galera mais quer é pedir cada vez menos documentos. Se der para antecipar, já reaproveitar, melhor coisa. Boa. Esse aqui é muito legal, mas eu vou deixar ele paradinho aqui pra gente ver como que as coisas vão acontecendo. Dependendo se aasa não for fazer nada com a Único lá, aí a gente pode despriorizar esse e mexer nesse daqui. Então tô puxando um discovery com o Vitinho lá para ir ver nos momentos,

**Gustavo Akira Uekita:** อือ

**Guilherme Malinski:** tá? E deve dar um trabalho do c\*\*\*\*\*\* mexer em top agora. A galera tá mexendo em várias esteiras lá.

  
  

### 00:45:36

  

**Guilherme Malinski:** É bem chato.

**Gustavo Akira Uekita:** É top tá todo vapor. Top que tá ativo,

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** aditivo,

**Guilherme Malinski:** esse aí vai dar um e o custom tabs, quanto tempo vocês acham isso aqui? Só para mim deixar ele mapeado aqui uns forcinhos

**Gustavo Akira Uekita:** cara.

**Luiz Morais:** Tantes vai pegar todos os ST,

**Gustavo Akira Uekita:** Pelos testes. É,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a gente vai ter que testar o único serasa.

**Guilherme Malinski:** já.

**Gustavo Akira Uekita:** no fluxo ainda de benefícios e

**Luiz Morais:** Todos os fluxos,

**Gustavo Akira Uekita:** o até todos os fluxos não,

**Luiz Morais:** todos os SDKs.

**Gustavo Akira Uekita:** mas a gente teria que testar o fluxo de benefício.

**Luiz Morais:** É o que tá aqui.

**Gustavo Akira Uekita:** Então tá mais duas semaninas ainda,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** umas duas, três semaninhas, por causa que ainda teria que verificar primeiro com time, a gente teria que falar com time de novo para só fazer o mapeamento final, etc. Ver se eles ainda acham, se eles ainda concordam, se a gente não vai ter que fazer isso no CMS direto, que aí muda um pouquinho de fura, porque o app tá mudando bastante também, né?

  
  

### 00:46:41

  

**Gustavo Akira Uekita:** Desde que a gente mexeu no app, eles já colocaram os nossos componentes, por exemplo, no CMS,

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** que é como eles estão construindo as coisas agora.

**Guilherme Malinski:** Tá bom, deixei ele anotado aqui e aí eu deixo ele para depois. Aí esse retu aqui vai ter que ficar para Q4, cara. Depois a gente olha para ele. Ainda tem o design system novo. Ih, meu Deus.

**Gustavo Akira Uekita:** Fazer planejamento de migração pro post.

**Guilherme Malinski:** Tem, tem aqui também. Ah, boa, boa. Ainda bem que você falou, cara. Esse daqui eu tenho que puxar o alinhamento. p\*\*\*\*. Zoei tudo, meu. Esse aqui eu tenho que puxar o alinhamento e o discovery para Q3 para iniciar Q4, senão não vai ter agenda,

**Gustavo Akira Uekita:** 24

**Guilherme Malinski:** não vai dar. B, deixa eu aqui é outro tema importante, cara. Esse aqui eu não sei se tem esforço nosso, depois eu vejo com o Henrique lá, mas eu acho que não. Dado que a gente vai ter que criar lá uma person, ele vai reaproveitar tudo que a gente já coleta pro solicitante, pro garantidor, acabou, né?

  
  

### 00:47:52

  

**Guilherme Malinski:** A gente e eles que teriam o link lá para enviar pro garantidor fazer o login. Então, nossa, não tem nada aqui,

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** cara.

**Gustavo Akira Uekita:** entendo também que não tenha nada do nosso lado.

**Guilherme Malinski:** Ah, p\*\*\* m\*\*\*\*. Tem um aqui que é esse aqui, né, ó, da Iris. Eu tenho que ver lá com Aurélio. Esse aqui é meu também.

**Gustavo Akira Uekita:** Ah, é

**Guilherme Malinski:** Eu tenho esse aqui eu vou ter que ver se a gente vai ter que migrar ou não para íris ou se a

**Gustavo Akira Uekita:** verdade.

**Guilherme Malinski:** comunicação e o link para enviar vai ser

**Gustavo Akira Uekita:** É a responsabilidade da BU.

**Guilherme Malinski:** É. B fechou galera, é só tudo isso. Muito obrigado aí pela ajuda. Eu vou criar as iniciativas aqui que ainda não estão criadas aqui pra gente poder fazer em três e aí na PI

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Planing da quinta-feira da semana que vem que vai ser a agenda. priorizem essa agenda aí pra gente entrar todo mundo junto, fazer aquela mesma dinâmica. Não sei se vocês estão, na verdade tão isso.

**Gustavo Akira Uekita:** Eh, semana que vem é piana que

**Guilherme Malinski:** Então, já olhei. É,

**Gustavo Akira Uekita:** vem.

**Guilherme Malinski:** é, vocês não tão, mas tem bastante dev aqui, pelo que eu tô vendo. Ah,

**Luiz Morais:** Não apareceu.

**Guilherme Malinski:** mas é mais.

**Thiago Lobo Da Silva:** Não,

**Guilherme Malinski:** Ah, tá. Eu acho que essa daqui é mais macro mesmo, tá? Tô vendo aqui.

**Luiz Morais:** Eli,

**Guilherme Malinski:** Essa aqui tem stff, só el pelo que eu tô vendo.

**Thiago Lobo Da Silva:** beleza.

**Guilherme Malinski:** Tá, demorou, não demorou. Aí eu acho que é na outra semana que a gente vai poder fazer aquela mesma dinâmica juntos lá. Beleza?

**Thiago Lobo Da Silva:** Beleza.

**Guilherme Malinski:** Então, galera, valeu. Obrigado aí. Bom final de semana para todo mundo aí.

**Luiz Morais:** valeu, Gui.

**Gustavo Akira Uekita:** Vai aqui.

**Thiago Lobo Da Silva:** Meu Deus.

**Guilherme Malinski:** Valeu,

**Thiago Lobo Da Silva:** Yes.

**Luiz Morais:** Ja.

  
  

### A transcrição foi encerrada após 00:49:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
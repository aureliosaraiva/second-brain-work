# **ð Observações**  

 jul. 30, 2026

## **\[Monthly\] Trust x Components KTLO**

convidado [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Monthly\] Trust x Components KTLO](https://calendar.google.com/calendar/event?eid=MXBjcGY4ZHQ2dmJqdGVvbzFscTQ5cm1wamRfMjAyNjA3MzBUMTIzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?usp=drive_web&tab=t.iiem89gcdc0g) 

  
  

### **Resumo**

Discussão técnica sobre Customer Journey, arquitetura de micro frontends e implementação do orquestrador de biometria para alta disponibilidade.  
  
**Arquitetura Customer Journey**  
A implementação do repositório Customer Journey centraliza componentes e adota o identificador Lap ID como unificador principal na esteira. Essa estrutura padronizada facilita a manutenção e resolve divergências históricas.  
  
**Otimização de testes e uploads**  
Ferramentas como LapStepEditor agilizam a geração de dados de teste, enquanto novos componentes de documentos suportam diversos formatos e segmentam perfis de renda. A visibilidade de eventos no Mixpanel aprimora a análise comportamental.  
  
**Orquestração de biometria resiliente**  
O novo orquestrador automatiza a escolha de provedores com fallback baseado em saúde, garantindo a continuidade operacional via processamento assíncrono. A estratégia reduz bloqueios indevidos e melhora a resiliência do fluxo principal.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Compartilhar dashboards: Enviar os links dos dashboards do Segment e Mixpanel para a equipe.
  - \[Gustavo Akira Uekita\] Enviar links Confluence: Disponibilizar os documentos de referência sobre as soluções de verificação de renda e residência.
  - \[Gustavo Akira Uekita\] Compartilhar Mixpanel: Enviar links de acesso ao Mixpanel ou orientar sobre como solicitar permissão.
  - \[Gustavo Akira Uekita\] Enviar Postman: Disponibilizar a collection do Postman para configurações de cota e fornecedores.
  - \[Thiago Lobo da Silva\] Compartilhar spikes: Enviar documentação sobre orquestrador de fornecedores e controle de cotas.
  - \[Gabriel Da Costa Alves Junior\] Estudar documentação: Analisar com atenção os documentos da nova esteira para futuras implementações e análises.
  - \[The group\] Ajustar SQS: Otimizar o tempo de visibilidade da fila para evitar reprocessamentos ineficientes.
  - \[The group\] Refinar orquestrador: Segregar falhas por tipo de serviço para aumentar a resiliência do sistema.

  
  

### **Detalhes**

  - **Problema no envio de link de assinatura para garantidor**: Samuel Cezar Da Silva Chagas relatou um caso em que o link de assinatura foi gerado para o cliente principal, mas não para o garantidor, gerando um valor nulo. Gabriel Da Costa Alves Junior e Gustavo Akira Uekita discutiram possíveis causas, como instabilidade no serviço ou contatos incorretos, sugerindo que, nesses casos, o ideal é tentar reenviar o link ou, como última opção, reprocessar o lead ([00:00:42](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.8jrb0dyb930)) ([00:03:15](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.g36yhajg5z9g)). Foi esclarecido que, para o garantidor e o proponente, são gerados links distintos devido à natureza de duas pessoas diferentes, sendo que o documento pode ser o mesmo, mas a assinatura é individualizada ([00:01:36](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.x7e89og5w4c8)).
  - **Discussão sobre Inteligência Artificial e ferramentas de suporte**: O grupo comentou brevemente sobre notícias recentes de segurança envolvendo modelos de linguagem e a utilização de ferramentas como o Fable para tarefas específicas de resolução de problemas, destacando que a eficácia da ferramenta pode ser limitada e que, em muitos casos, o uso de modelos gerais é suficiente ([00:04:14](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.hmcyh4w0fk5h)).
  - **Introdução ao repositório Customer Journey**: Gustavo Akira Uekita e Luiz Morais apresentaram o novo repositório de micro frontends chamado "Customer Journey", que centraliza componentes de biometria, documentoscopia e comprovantes de residência e renda ([00:07:31](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.hwizaniapngp)). O fluxo, orquestrado via Temporal IO, permite que o sistema solicite passos específicos (steps), integrando diferentes partes da jornada em uma arquitetura unificada ([00:10:51](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.4m945tfxgifp)).
  - **Adoção do identificador Lap ID**: Foi enfatizado que, na nova esteira de autoatendimento, o "Lap ID" atua como o identificador unificador principal para todos os dados do lead, como ofertas, biometria e documentoscopia, substituindo abordagens antigas de identificação que causavam divergências ([00:13:57](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.x4su0gx5yqjl)).
  - **Estrutura dos widgets e Customer Journey Web**: Luiz Morais detalhou que a estrutura arquitetural é padronizada, dividindo-se entre pastas de aplicações ("apps") e pacotes ("packages"), onde as rotas e regras de negócio ficam bem delimitadas em serviços e gateways, facilitando a manutenção e a identificação de arquivos por parte da equipe ([00:17:27](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.ms3veujuhwjr)).
  - **Configuração de ambiente local e variáveis**: Para rodar o micro frontend localmente, é necessário configurar o token do JF como variável de ambiente, além de seguir as orientações de desenvolvimento disponíveis na documentação técnica para evitar erros comuns de execução ([00:20:31](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.uekgauk2y3wj)).
  - **Testes em ambiente de staging**: Foi esclarecido que não é possível subir o micro frontend isoladamente no servidor de staging, pois este é carregado através do shell principal, sendo necessário realizar testes através da esteira de autoatendimento completa ou utilizando comandos específicos para simulação local ([00:21:59](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.sl5yww663tbx)).
  - **Atualização da versão do Software Development Kit (SDK)**: Samuel Cezar Da Silva Chagas, Gustavo Akira Uekita e Luiz Morais discutiram a necessidade de manter as versões do SDK sincronizadas entre o Trust Apps e o Customer Journey Widget, garantindo que ambos utilizem a mesma versão, como a 14 ou 15, para evitar incompatibilidades ([00:26:19](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.v2bmhpd763fr)).
  - **Experiência do usuário e fluxo de exceções**: Foi notado que, em caso de erro na jornada, o usuário pode ser redirecionado para uma tela de "hub", o que é um comportamento esperado para garantir que o cliente retorne ao passo correto da esteira após falhas ([00:27:08](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.dob4stqcewdx)).
  - **Utilização do LapStepEditor para testes**: Luiz Morais e Gustavo Akira Uekita recomendaram o uso da ferramenta "LapStepEditor" para gerar dados de teste com regras específicas, evitando a necessidade de passar por todos os mocks manuais durante o desenvolvimento, além de orientar sobre como configurar o login para receber os códigos de validação ([00:29:54](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.j6gtnfz4h5wa)).
  - **Observabilidade e monitoramento de logs**: A equipe discutiu a importância de utilizar dashboards e logs de backend para realizar a resolução de problemas (troubleshooting) de forma eficiente, observando os passos de biometria e documentoscopia através das consultas de observabilidade disponíveis ([00:32:42](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.rzqag95y7flx)).
  - **Componentes de comprovante de renda e residência**: Gustavo Akira Uekita apresentou os novos componentes "structure document" para envio de comprovantes de renda e residência, integrando-os diretamente ao novo widget e oferecendo suporte a tipos como declaração de residência e extratos de renda ([00:38:58](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.dwo756ehri72)).
  - **Processo de upload e tipos de documentos aceitos**: Foi demonstrado que os novos componentes permitem o envio de arquivos nos formatos PNG, PDF e JPEG, com modais informativos que orientam o usuário sobre quais documentos são aceitos, além de integrar eventos para análise de comportamento via ferramentas como Mixpanel ([00:39:53](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.ludl8htc9gv)).
  - **Ausência de Software Development Kit (SDK) para documentos não estruturados**: Gustavo Akira Uekita explicou que, ao contrário da biometria, não foi implementado um SDK para o envio de comprovantes de renda e residência, pois estes documentos não possuem padronização visual, sendo a análise realizada diretamente no backend ([00:44:08](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.xhukyzfo55k)).
  - **Segmentação de tipos de renda**: Foi destacado que o fluxo foi segmentado em diferentes tipos de renda (variável, funcionário público, aposentado, CLT), permitindo que o sistema ofereça orientações e dicas específicas para cada perfil de cliente, baseando-se nas informações capturadas previamente no formulário do lead ([00:45:59](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.sr9yajocizjd)).
  - **Documentação de suporte e análise**: Gustavo Akira Uekita reforçou que existe documentação completa no Confluence sobre as soluções de verificação, e recomendou a consulta a esses guias caso surjam dúvidas ou problemas com leads específicos, como documentos enviados com senha ([00:49:22](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.u7fypb7fqjf9)).
  - **Operações no Backoffice**: Luiz Morais e Gustavo Akira Uekita explicaram que, quando necessário, as análises de comprovantes são encaminhadas para o backoffice, onde analistas aprovam, reprovam ou pendenciam as solicitações com base nas decisões assistidas, utilizando as tarefas criadas na nova arquitetura ([00:51:57](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.lkshgps5sy0w)).
  - **Orquestrador de fornecedores de biometria**: Thiago Lobo da Silva apresentou o orquestrador implementado nos últimos meses, que automatiza a escolha do fornecedor de biometria com base em critérios como saúde do serviço, taxa de erro em tempo real, cota mensal contratada e ordem de fallback, garantindo a continuidade da operação ([00:55:09](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.9g6s373amxkk)).
  - **Monitoramento e métricas do orquestrador**: Foi mencionado que existem painéis de monitoramento (dashboards) que permitem visualizar o desempenho dos fornecedores, a taxa de erros e a utilização de cotas, facilitando a identificação de gargalos na orquestração dos serviços ([00:58:55](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.i7si3mygqtii)).
  - **Monitoramento de Tráfego de Provedores**: O dashboard permite que a equipe verifique o estado de saúde e se o Serasa e o Único estão aceitando tráfego ([01:00:03](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.tvhv7c78rnk6)). O sistema calcula a saúde do provedor com base na taxa de erro configurada em uma coleção do Postman, realizando o fallback automático se um provedor falhar e o outro estiver saudável ([01:00:45](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.gf1a5k2dj41o)). Além do status de aceitação, os painéis permitem analisar o impacto de incidentes, relacionar métricas com logs, monitorar a latência da orquestração e verificar a pressão nas filas do Simple Queue Service (SQS) ([01:01:44](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.jruw6fdqi3rt)).
  - **Mecanismo de Fallback e Janelas de Verificação**: O sistema opera com janelas de 5 minutos para avaliação de saúde, o que permite o reset das métricas a cada período para evitar a punição indevida de fornecedores que já se recuperaram ([01:02:49](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.m3qf8lks05nd)). Quando um provedor apresenta falhas, o mecanismo de fallback direciona o tráfego para o outro fornecedor, permitindo que o time identifique o horário exato da transição nos painéis ([01:00:45](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.gf1a5k2dj41o)).
  - **Melhoria na Granularidade de Serviços**: Existe uma melhoria no backlog para refinar a análise de saúde, pois atualmente o sistema é agnóstico e, se a documentoscopia de um provedor falha, a biometria é bloqueada indevidamente ([01:02:49](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.m3qf8lks05nd)). A equipe planeja priorizar a separação da análise por tipo de serviço para evitar bloqueios desnecessários, garantindo que falhas específicas não impactem serviços não relacionados ([01:03:46](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.b5qzew3gbye1)).
  - **Documentação e Spikes de Implementação**: Thiago Lobo da Silva disponibilizou documentos de spikes que detalham a orquestração de provedores, o uso de quotas máximas e a implementação de limite de taxa. Há um plano para unificar a configuração das quotas máximas, que atualmente estão dispersas em dois locais, e manter o documento de rollout atualizado para referência do time ([01:04:34](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.n811bnx4kgzk)).
  - **Resiliência e Processamento Assíncrono**: O processo de verificação de saúde e processamento ocorre de forma assíncrona, utilizando filas SQS para não bloquear o fluxo crítico da biometria. Essa estratégia de resiliência garante que, se houver problemas em serviços como o Serasa ou o banco de dados Mongo, o fluxo principal não seja interrompido, aplicando um mecanismo de bypass para falhas ([01:06:51](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.33ytjvx1lmjb)).
  - **Rastreabilidade com Tags no Software Development Kit (SDK)**: Foi implementada a geração de tags em callbacks para cada ação do usuário no SDK, incluindo a escolha entre documento físico ou digital, cliques de upload e erros de carregamento ([01:08:59](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.2qyjrpsnfc7n)). Essa visibilidade é crucial para analisar quedas de conversão e entender o comportamento dentro da plataforma, superando limitações anteriores de análise de replay ([01:10:04](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.cl52t9wrd4yd)).
  - **Preços e Latência das Filas**: O uso do Serasa é mantido devido ao preço agressivo, com a expectativa de que o fornecedor continue competitivo ([01:10:04](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.cl52t9wrd4yd)). No entanto, foram identificadas latências elevadas em mensagens nas filas SQS, chegando a 30 minutos em casos específicos, o que demandará uma análise futura detalhada pela equipe de Trust ([01:10:59](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.mkptds1o41oo)).
  - **Estratégia de Retentativa e Timeout**: O sistema atualmente não utiliza backoff exponencial para falhas de processamento. O timeout de visibilidade está configurado para 900 segundos (15 minutos), o que significa que, caso uma mensagem falhe, ela aguardará esse período antes de ser reenviada para processamento ([01:12:18](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.hg18r0vu7oyq)).
  - **Biometria via Link e Legados**: Existe uma discussão sobre a descontinuação ou padronização da biometria via link, visto que a manutenção duplicada entre o legado e a nova esteira gera ineficiências e divergências de contratos ([01:13:38](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.i2bd81g0z3zb)). O objetivo é remover a dependência de integração com o Hermes para envios, transferindo a responsabilidade do template e do envio para a unidade de negócio, minimizando o acoplamento ([01:14:49](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.ira0ns4tc1au)).
  - **Agentes Conversacionais e Integrações Futuras**: O time de inteligência artificial está desenvolvendo agentes conversacionais na nova esteira e ventilando a possibilidade de utilizar documentoscopia via link. Esse cenário pode exigir a criação de componentes de Machine Learning Platform (MCP) para suportar essas novas entradas de serviço dentro da arquitetura ([01:16:46](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.tqywqtw7eaei)).
  - **Visibilidade de Eventos no Mixpanel**: Os eventos de rastreamento via Segment estão disponíveis exclusivamente na nova esteira de automação. Consequentemente, o Mixpanel servirá como a fonte principal para a análise de métricas e comportamento dos usuários deste novo fluxo ([01:17:58](https://docs.google.com/document/d/1H55z4AiHoCbrPrwkaqHoKppi2v8Zo61u83zwv-py190/edit?ouid=108913238464406425154#heading=h.2tyjlot0znjq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=v8rPen3M1Brz0_vxRHvcDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 30, 2026

## **\[Monthly\] Trust x Components KTLO - Transcrição**

### **00:00:42**

  

**Samuel Cezar Da Silva Chagas:** E, Gabriel, eu ia te perguntar aquela hora, eu esqueci. Eu tô analisando um caso da Cácia aqui que o cliente principal recebeu o link de assinatura, foi gerado, mas pro garantidor não, cara. Você já pegou caso assim? Você lembra de já ter pegado caso assim? E aí, Akira? Bom dia.

**Gustavo Akira Uekita:** Ah, bom dia,

**Samuel Cezar Da Silva Chagas:** Bom

**Gustavo Akira Uekita:** pessoal.

**Gabriel Da Costa Alves Junior:** Bom dia,

**Samuel Cezar Da Silva Chagas:** dia.

**Gabriel Da Costa Alves Junior:** já às vezes o garantidor tá com contato errado ou acontece com estabilidade no clic mesmo. Aí não tem que fazer não. Nesse caso, a gente eh mandou o link mesmo.

**Gustavo Akira Uekita:** É clique sign se deu erro. Se deu, você tá com estabilidade, não tem que fazer não, gente. É aceitar que deu

**Samuel Cezar Da Silva Chagas:** É pior que para alguns casos tem alguns algumas gambiarras aqui que a gente faz

**Gabriel Da Costa Alves Junior:** M.

**Gustavo Akira Uekita:** errado.

**Samuel Cezar Da Silva Chagas:** que já regera o link, sabe?

  
  

### **00:01:36**

  

**Samuel Cezar Da Silva Chagas:** Mas para esse caso em que um recebe e o segundo não,

**Gabriel Da Costa Alves Junior:** É alto.

**Samuel Cezar Da Silva Chagas:** aí

**Gustavo Akira Uekita:** É só reprocessando o link.

**Gabriel Da Costa Alves Junior:** É alto

**Gustavo Akira Uekita:** O lead se

**Gabriel Da Costa Alves Junior:** por absur por causa de Ah,

**Gustavo Akira Uekita:** ainda.

**Gabriel Da Costa Alves Junior:** mas assim, nesse caso,

**Samuel Cezar Da Silva Chagas:** é

**Gustavo Akira Uekita:** É, não tem muito o que fazer, não. É processar e cancelar o último

**Gabriel Da Costa Alves Junior:** eu eu falo, mando o link pro consultor,

**Gustavo Akira Uekita:** contrato.

**Gabriel Da Costa Alves Junior:** consultor fala, manda aí pro cara.

**Samuel Cezar Da Silva Chagas:** mandei, né?

**Gustavo Akira Uekita:** É.

**Samuel Cezar Da Silva Chagas:** Mas como o do garantidor gerou para um e não gerou para outro?

**Gabriel Da Costa Alves Junior:** Não gerou o link, mas o documento é o mesmo.

**Samuel Cezar Da Silva Chagas:** Não gerou pro garante?

**Gabriel Da Costa Alves Junior:** O link é o mesmo,

**Samuel Cezar Da Silva Chagas:** Ah,

**Gabriel Da Costa Alves Junior:** né?

**Samuel Cezar Da Silva Chagas:** não sei. Eu acho que não, viu? pelo menos no Postman aqui e dois links

  
  

### **00:02:22**

  

**Gustavo Akira Uekita:** Eh,

**Samuel Cezar Da Silva Chagas:** aqui porque tem o link do proposer que foi gerado e tem o link do

**Gustavo Akira Uekita:** Eh,

**Samuel Cezar Da Silva Chagas:** guarentor garantidor que tá nulo. E aí a gente passando o mesmo, quando a gente entra no do propos dá que já foi assinado já, porque o cara já

**Gustavo Akira Uekita:** sim. É,

**Samuel Cezar Da Silva Chagas:** assinou.

**Gustavo Akira Uekita:** faz sentido porque aí são duas pessoas diferentes mesmo. Não é o mesmo link.

**Samuel Cezar Da Silva Chagas:** Uhum.

**Luiz Morais:** Bom dia,

**Samuel Cezar Da Silva Chagas:** Não.

**Gabriel Da Costa Alves Junior:** Bom dia,

**Samuel Cezar Da Silva Chagas:** Bom

**Luiz Morais:** pessoal.

**Gabriel Da Costa Alves Junior:** Luiz.

**Samuel Cezar Da Silva Chagas:** dia,

**Gabriel Da Costa Alves Junior:** Mas eh porque ontem houve um caso onde onde o documento era o mesmo e no mesmo naquele aquele documento estava tava pedindo duas assinaturas, então tava lá assinatura zero de dois, por exemplo,

**Samuel Cezar Da Silva Chagas:** Uhum. É,

**Gabriel Da Costa Alves Junior:** não eram diferentes.

**Samuel Cezar Da Silva Chagas:** eu reparei isso nesse aqui também.

**Gustavo Akira Uekita:** Mas eu acho que aí pode ser que gere dois links diferentes, mas eu seja o mesmo documento, sabe?

  
  

### **00:03:15**

  

**Samuel Cezar Da Silva Chagas:** É.

**Gustavo Akira Uekita:** Por causa que aí você garante que aquele link só teve um cara que acessou, não foi distribuído o link, né, podendo ser assinado por outras pessoas. Na verdade, já passar o link pelo consultor já um pouquinho de de uma brecha de segurança,

**Samuel Cezar Da Silva Chagas:** Mm.

**Gustavo Akira Uekita:** mas é é aceitável,

**Gabriel Da Costa Alves Junior:** Ah.

**Gustavo Akira Uekita:** vamos ser assim por dizer.

**Gabriel Da Costa Alves Junior:** É isso.

**Gustavo Akira Uekita:** Reprocessar o lead sempre é a pior opção, mas assim,

**Gabriel Da Costa Alves Junior:** Reprocessão

**Gustavo Akira Uekita:** realmente se for para reprocessar o lead ou tentar enviar o link, eu prefiro tentar enviar o link primeiro. Reprocessar o LD realmente tem que ser tipo, é, deu tudo errado, não tem mais o que fazer.

**Gabriel Da Costa Alves Junior:** geralmente é assim, né? O cliente tá louco lá, tá tritado, quero assinar o cancel. Vou fazer.

**Gustavo Akira Uekita:** Sim. Ó, bom dia, Luiz. Bom dia,

**Thiago Lobo da Silva:** Opa, bom dia, pessoal.

**Samuel Cezar Da Silva Chagas:** Bom

**Gabriel Da Costa Alves Junior:** Bom

  
  

### **00:04:14**

  

**Gustavo Akira Uekita:** Thaago.

**Luiz Morais:** Tô vendo o Cláudinho nós tá fazendo aqui. aqui.

**Samuel Cezar Da Silva Chagas:** dia,

**Luiz Morais:** Tô comentando muito.

**Gabriel Da Costa Alves Junior:** dia,

**Luiz Morais:** Pois ontem não, desculpa, eu já recortar o assunto com outro aqui. Acho que acabou o assunto, né?

**Samuel Cezar Da Silva Chagas:** ficar lá.

**Gustavo Akira Uekita:** Pode,

**Samuel Cezar Da Silva Chagas:** Acabou.

**Gustavo Akira Uekita:** pode começar.

**Luiz Morais:** Eu falei todo dia eu tô ficando com costume de quando eu saio assim, falo pro Claudinho, coloca o PC para dormir porque quando eu coloco, aí fica aqueles programas chato dizendo: "Ah, você não salvou e tal". Aí ele mesmo lá coloca para dormir, ele desliga, né? Para ele desligar rapidinho, ele dá um shutd. E aí ontem eu falei: "Coloca e desliga o PC". Aí ele não desligou nem a pão, cara. Eu tentei vários comandos e ele não

**Gabriel Da Costa Alves Junior:** Aí, ó,

**Luiz Morais:** desligou.

**Gabriel Da Costa Alves Junior:** você tá usando tanto IA que ela já tá até tomando conta já do seu PC.

**Luiz Morais:** Ele falou um monte de argumento lá.

  
  

### **00:05:13**

  

**Luiz Morais:** Não desligo porque vai matar seus processos,

**Samuel Cezar Da Silva Chagas:** Eu

**Luiz Morais:** não sei o qu. Mas eu eu autorizo. Pode desligar. Aí ele não. Caraca. Impressionante. Vocês souberam que o GPT hack outra empresa lá?

**Gustavo Akira Uekita:** Ah, sim. É, foi uma coisa lá de é um pouco intercecionalista a notícia também,

**Samuel Cezar Da Silva Chagas:** vi.

**Gustavo Akira Uekita:** porque ela ele só colou na prova,

**Luiz Morais:** Ah.

**Gustavo Akira Uekita:** talvez, mas assim, realmente saiu do sbox, mas nada que seja também não não seja esperado uma hora ou outra, né? Se Se ela sai do sandbox que a gente coloca aqui é e a gente tem um ambiente quase minúsculo comparado a Open AI, essas antropic, né? A

**Luiz Morais:** Muita coisa, muita coisa exagerada, né?

**Gustavo Akira Uekita:** gerante.

**Luiz Morais:** essa questão daí a o Fable mesmo que o pessoal fez uma propaganda terrível, a gente usa aqui o Fable, ele é um pouco melhor que o

**Gustavo Akira Uekita:** Ah, eu uso Fable muito pouco,

**Luiz Morais:** só

**Gustavo Akira Uekita:** sendo bem sincero.

  
  

### **00:06:29**

  

**Gabriel Da Costa Alves Junior:** Ja.

**Gustavo Akira Uekita:** Fable é tipo quando eu quero fazer um trouble shooting muito muito

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** específico e uma parte muito específica para mim não gastar muito pouquinho.

**Luiz Morais:** que ele gasta muita toca, né?

**Gustavo Akira Uekita:** Ele até que bom para fazer um trouble shooting,

**Thiago Lobo da Silva:** Eu

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** mas assim em outros casos,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** outros outros casos de uso, né, eu não vi muito ganho em relação ao Opos e se bem planejado,

**Thiago Lobo da Silva:** achei,

**Gustavo Akira Uekita:** o Sonetê também não vi ganhos

**Thiago Lobo da Silva:** eu achei meio estranho o Feb aí,

**Gustavo Akira Uekita:** substanciais

**Thiago Lobo da Silva:** mano. Achei ele meio as respostas um pouco,

**Gustavo Akira Uekita:** para para mim tá que nem aquele assunto de computação quântica, sabe? Tipo, muito bom para uma coisa muito

**Thiago Lobo da Silva:** exatamente. no final das contas

**Gustavo Akira Uekita:** específica.

**Luiz Morais:** É, só focou na ID a e a geral,

**Thiago Lobo da Silva:** é

**Luiz Morais:** parece para esses modelos iniciais aí.

**Gustavo Akira Uekita:** Eh, apesar de que eh AI ensina o conceito é impossível com a

  
  

### **00:07:31**

  

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Llm.

**Luiz Morais:** tem mais utopia.

**Gustavo Akira Uekita:** É mais o é tipo assim,

**Thiago Lobo da Silva:** também.

**Gustavo Akira Uekita:** matematicamente é impossível. Eh, um problema matemático, né?

**Luiz Morais:** Muito

**Gustavo Akira Uekita:** nem de computação, mas é um problema matemático. É, é tipo, sabe quando você vai ter aqueles problemas de é a hardware que vai deixar ou se é propriamente a física? Aí a gente chegou já no no platica,

**Gabriel Da Costa Alves Junior:** Ja.

**Gustavo Akira Uekita:** mas assim, pessoal, bora lá para para pras demonstrações, né? A gente veio compartilhar aqui com vocês a parte de customer journal edits, né? que é um novo contexto para vocês estarem cientes. Ele é o nosso novo repositório de microfrontends, né? Lá vamos ter tanto a parte de comprovante de renda, residência, que são novos os novos componentes, você vai ter a parte de biometria e documentoscopia e também vai ter e também a gente vai compartilhar sobre orquestração e os e as novas coisas que Trush entregou nos últimos tempos. Aí se você quiser começar falando sobre geometria e documentos copia

  
  

### **00:08:44**

  

**Luiz Morais:** tava puxando aqui. Tá carregando.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Parei. Pera aí, baixar essa aqui porque mais espaço.

**Thiago Lobo da Silva:** Ja.

**Luiz Morais:** Cadê? Acredito que dá para enxergar legal aí. Só esticar um pouquinho aqui, só um instantinho. Pronto, pessoal. Eh, conectando ao que o Akira falou, ah, custom journey da jornada da nova esteira de auto,

**Thiago Lobo da Silva:** อ

**Luiz Morais:** esse material tem muita documentação. No confluí, a gente vai achar umas 10 a 15 páginas. Eh, no Git também eu achei umas 30 páginas, então é material bastante rico por um lado, por outro lado acaba sendo denso também na questão de documentação.

**Thiago Lobo da Silva:** อ

**Luiz Morais:** Eu coloquei aqui abaixo algumas referências, mas eu trouxe um resumo aqui para esse primeiro momento a dar introdução. Pra comparação, eu fiz uma simplificação aqui do estado atual legado ah para o novo, né? Então, só para ficar fácil de comparar, hoje o usuário vem pela frontend da BU e chama seu backend, pede para criar o B ID ou doy ID que volta para eles e eles encaminham o usuário eh bedon, né, no embed na aplicação deles, eh onde o usuário vai eh fazer o uso, né, da biometria da câmera, se documentoscopia, upload, etc.

  
  

### **00:10:51**

  

**Luiz Morais:** E ainda no nosso Trust Apps, no Biometric CP, o document, acontece a captura, NAS, poli, conversando com BFF, Trust, até que chega onde completa e avança na jornada, né, esse fluxo conhecido. Agora, comparando esse fluxo com a nova jornada, o usuário ele vem direto no customor no web. Eh, equivale a pronte da VU. Custom web, ele bate, ele fica pedindo os steps, ele trabalha com steps. Então, tudo é um step. Biometria é um step, documentoscopia é um step, oferta é um step, eh, aquela dados adicionais, se não me engano, quando coloca o Pix, etc., outro step. E aí esse costume de web fica pedindo esse step a esse orquestrador aqui,

**Thiago Lobo da Silva:** M.

**Luiz Morais:** o low application orchestration, eh, que ele baseado em temporal io e ele é quem controla esses steps. Ah,

**Thiago Lobo da Silva:** M.

**Luiz Morais:** no caso Aqui nesse exemplo, por exemplo, ele devolve o biometric collecting, né, para coletar a biometria. Aí esse custom web que é, digamos assim, o, na verdade, ele é o shell da parte de fronte e ele é um shell. A gente pode ter outros shells, não vou entrar nesse detalhe agora, se não vai misturar, mas nesse caso aqui ele é um shell, é ele que eh embeda os MFS.

  
  

### **00:12:23**

  

**Luiz Morais:** Então ele sabendo os steps, ele vai ã embedar os MFEs. Ah, desculpa, ele ainda vai aqui em autoecas, eh, para através do do backend de autoecutas, ele vai gerar o BID. Deixei aqui só no caso de biometria, né? Então o BID é gerado aqui nesse momento, back to back, eh, é devolvido para custo meio de web. E agora sim carrega o MFE de biometria, né? Só nos casos de biometria, o documentoscopia é bem parecido. Então ele carrega e a partir desse momento acontece a jornada no próprio fronte mesmo, o próprio MFE de biometria, ele é chamado mais de widget nessa arquitetura. Eh, acontece o fluxo normal de SDK, carregamento de câmera, etc. E aí segue o nosso MFE, conversa com através do BFF dele, daqui a pouco fala um pouco mais, ele conversa com o trust, né? E aí acontece o fluxo eh back to back normal também. Depois que ele completa, chama a callback, que segue a jornada, esse ponto para frente é muito parecido, né? A conversa com o nosso MFE, o nosso novo Widget com Trust é muito parecida com a atual. O que muda mais é essa esse início aqui da jornada.

  
  

### **00:13:57**

  

**Luiz Morais:** Ele inicia com Lap ID. Essa é um das grandes principais mudanças, digamos assim. ele inicia com o lapid e depois é que ele vem criar um bi relacionado com esse lapid. Se vocês tiverem pergunta, pessoal, aí vocês já podem ir interrompendo e falando, tá? Eu vou seguindo aqui. Qualquer coisa no final abro outro espaço

**Gabriel Da Costa Alves Junior:** rapidinho. Então,

**Luiz Morais:** também.

**Gabriel Da Costa Alves Junior:** só o la ID, então, agora é o ID unificador de tudo, né?

**Thiago Lobo da Silva:** M.

**Gabriel Da Costa Alves Junior:** Isso evita aqueles problemas que a gente viu de um de IDs de fluxo serem diferentes. Aí você tem que ficar vinculando isso com a application depois.

**Luiz Morais:** É, agora vamos falar fluxo assim no nível de autoect. Essa aqui é a nova esteira de autoect. Não posso garantir que futuramente,

**Thiago Lobo da Silva:** อ

**Gabriel Da Costa Alves Junior:** Угуm.

**Luiz Morais:** se mais eh arquiteturas forem migradas assim, eh vai ser sempre esse fluxo.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Mas vamos considerar que essa é uma nova esteira de auto e esse lap ID ele é ele tá tá representando todo lead, né? Então tudo fica relacionado a esse lapid, a oferta, a biometria, documentoscopia, eh dados adicionais.

  
  

### **00:15:08**

  

**Luiz Morais:** Aqui ela levantou a mão,

**Gustavo Akira Uekita:** Ah, não,

**Thiago Lobo da Silva:** M.

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** é só para complementar mesmo, tá? O padrão hoje em dia, pessoal, é tudo que a gente faz tem uma lápid, tá? Então, basicamente, o nosso principal external ID, né, que a gente chamava antigamente, é a LAP. Tanto que a gente representa LAP hoje em dia nos nossos, nas nossas entidades. Você vai ver aqui em biometria, você vai ter o L application ID, você vai ver que em documentation ID lá, explícito, não é mais external ID, é o long ID. Isso foi um pedido diretamente do Aurélio pra gente colocar isso,

**Gabriel Da Costa Alves Junior:** Uhum.

**Gustavo Akira Uekita:** pra gente ter representação que aquele é o padrão, tá

**Luiz Morais:** Isso aí o padrão.

**Gabriel Da Costa Alves Junior:** Sim, sim.

**Gustavo Akira Uekita:** bom?

**Gabriel Da Costa Alves Junior:** É,

**Luiz Morais:** Desculpa.

**Gabriel Da Costa Alves Junior:** é que esse esse esquema ele é semelhante ao que foi feito no no por consignado, mas com diversas melhorias. Eu tô vendo aqui uma evolução bem bacana, mas no caso na época esse Láp era o BPL que causou vários eh divergências ali nas esteiras de de vários produtos,

  
  

### **00:16:16**

  

**Gustavo Akira Uekita:** É, pior que a BPL também é baseado numa lap,

**Gabriel Da Costa Alves Junior:** né?

**Gustavo Akira Uekita:** cara. É literalmente a BPL aponta para uma láp que no final tudo é

**Luiz Morais:** Eh, eh, eh, eh,

**Gustavo Akira Uekita:** lápis.

**Gabriel Da Costa Alves Junior:** Então teria que apontar e depois referenciar e recuperar.

**Gustavo Akira Uekita:** Exato.

**Gabriel Da Costa Alves Junior:** Agora não. Agora bacana.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** П.

**Luiz Morais:** A ideal que tudo tá relacionada ela até agora. Eh, então a principal diferença é essa, né? Eles, a a jornada começa com a LAAP, a gente tem alguns ends. Eh, vi para outra tela aqui, mas não tô compartilhando na tela só, mas já uns hands também que busca biometria, documentoscopia pela LP também a gente criou e introduziu esse, trocou esses carinhas no lugar da o da BU, esse custom web aqui. E os nossos tudo que é de trust apps fica aqui, ó. Journe, oig entrou também essa comunicação com a autoec de lance que é mais ou menos equivalente ao backend da BU, mas a lógica bem parecida além do da introdução do Lap ID aí como, né, eh, ID, mais principal, CID principal, na verdade.

  
  

### **00:17:27**

  

**Luiz Morais:** Aqui tem algumas documentações para entender como funciona essas integrações aqui. Deixei os links, ão, são documentações bem extensas para vocês dar uma olhada, mas não vou entrar em detalhes aqui porque sen não vai consumir muito tempo. Mas trouxe aqui outra coisa que é importante também, que é a estrutura do customer de no web e custom nogets.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Ah, eles são parecidos, né? Eh, inclusive é um é um padrão arquitetural. Se você for olhar no backoffice também, ele tem essa estrutura. ura também parecida, vai ter algumas diferenças, mas o na parte estrutural eh basicamente um padrão. Ele se divide nessa parte aqui de app, eh, desculpe aqui, ó, apps e package. Esse apps aqui, ã, você vai ver aqui, ele basicamente para ter rotas, coisas bem iniciais da montagem do app, né? Eh, e as telas, as telas, os, ã, deixa eu vir para esse aqui que tá mais completo, você vê que é a mesma coisa, tá? Só falando ainda desse shell custom web, ele aqui no no pack de Auto nós temos eh essa pasta de pages que tem uma de biometria e outra de documentoscopia que basicamente esse carinha aqui ele chama o nosso MFE de biometria.

  
  

### **00:19:01**

  

**Luiz Morais:** E aqui, por exemplo, se você entrar lá no arquivo, você vai ver que tem uma flag que a diz: "Eu quero que carregue o MFE novo, eu quero que carregue o MFE legado." Isso é possível? Existe uma flex, você passa na URL, você pode testar os dois aqui nessa nova esteira, tá? Eh, desse shell tem pouca coisa da gente, basicamente isso daí para fazer a o o embed do MFE. E os nossos MFE ficam aqui no costume de Widget. H, onde segue também essa arquitetura aqui, apps, fica todos os apps, ó, biometria, documento injection, vai ter todos os vídeos, vão ter um diretório nessa parte daqui, onde vai ter as rotas, essas coisas, eh, o life cycle, coisas, eh, pouca coisa, na verdade, fica aqui. O principal fica em packages, por exemplo, biometria em app tem uma um diretório pro client HTTP, as libs, ah, onde tem pages, né, hooks, etc. Nossos SD ficam aqui, ó, e tem o BFF. As chamadas HTTP ficam aqui no gateway e os CFs ficam aqui. Aqui documento injection segue a mesma linha. Eu criei aqui até onde para, né, para ajudar a localizar. Por exemplo, as telas antes ficavam aqui em presentation, agora fica em packages, biometric.

  
  

### **00:20:31**

  

**Luiz Morais:** Ah, os hooks em librahooks. Ã, o o as chamadas HTTP, ó, para client, tá vendo? As rotas. Eh, deixa eu ver se tem mais alguma coisa. Pronto. Importante. Regras de negócio sempre ficam aqui em service. Eh, desculpa que eu cliquei aqui, foi tela, não mostro para vocês. Voltei.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Yeah. É infra aqui em gateway e os contratos que antes ficava em type, agora fica em esquemas. Eh, é o mesmo padrão. Eu simulei aqui biometria, mas documentoscopia segue o mesmo padrão. Já indo para outro ponto, qualquer dúvida vocês podem interrompendo, tá? Já indo para outro ponto aqui na questão de configuração ambiente, rodar localmente, etc. H, é preciso criar essa variável de ambiente aqui com o token do JF. Cria lá o token do JF, coloca aqui, exporta dessa forma aqui. Eh, no meu caso, a forma que eu exportei de igual a documentação não funcionou. Precou de um ajustezinho bobo que o Claudinho mesmo resolveu, tá? alguma coisa que pode variar de ambiente para ambiente, mas aí com a documentação que já está aqui, o Claudinho ele consegue se virar.

  
  

### **00:21:59**

  

**Luiz Morais:** A gente consegue rodar localmente o nosso MFE, apresentar outra coisa aqui, ó. nosso MFE. Eu subi ele aqui localmente, mas tá dando esse erro aqui. Deve ser alguma coisa no Pronto, que carregou. Questão doente. Pegar rapidinho aqui, pessoal. Mas depois eu vou ver pode ser alguma coisa aí no no lead, tá? Mas vocês já viram aqui, ó, dá para montar o MF localmente pra gente fazer o teste local. OB, a gente não vai fazer a jornada inteira devido o bloqueio da bloqueio que tem do fornecedor. Tô mudando de janela aqui devido o bloqueio que tem do fornecedor, mas dá pra gente testar algumas coisas localmente. Eh, por exemplo, para ver se o MFE tá montando direito. É, essa semana o pessoal colocou um uma liber load e aí quebrou. E aí eu precisei fazer o teste local para ver se nosso MF tava montando. Então, em algumas situações vai ser útil você fazer essa você subir localmente. Não é possível subir nosso MFE diretamente em stagem, porque eles não colocam em um servidor web, eles colocam lá no Art Factory só com a libertada pelo Shell.

  
  

### **00:23:43**

  

**Luiz Morais:** Então, pra gente fazer o teste em stage, tem que ser eh através do shell, já seria esse daqui, ó. Ah, mas antes de falar em stage, eh, você também consegue rodar ele localmente aqui os comandos, por exemplo, esse daqui, ó, na dev auto act, ele vai subir essa URL aqui. Eh, para demonstrar, eu demonstro mais aqui abaix, mas também é possível você subir localmente com o lead e testar, tá? Eh, considerando que localmente você vai achar alguns desafios, inclusive a questão de MOC. E tem outro carinha que vai ajudar aqui. Eu já falo para vocês que o lapis step edito. Eh, deixa eu ver se tem mais alguma coisa para falar aqui.

**Samuel Cezar Da Silva Chagas:** Você

**Luiz Morais:** Aqui tem um guia de desenvolvimento onde vocês vão achar e essas informações mais completas aqui sobre rodar localmente, etc. Tá bom?

**Samuel Cezar Da Silva Chagas:** falou que não é possível subir em stage o o nosso microfrontend separado, né?

**Luiz Morais:** Yes.

**Samuel Cezar Da Silva Chagas:** Mas é possível subir ele ali eh em stage todo ele dentro do fluxo do CJ web e testar a parte de biometria, creio eu, né? Ou não, não é

**Luiz Morais:** O CJ web.

  
  

### **00:25:07**

  

**Luiz Morais:** Sim,

**Samuel Cezar Da Silva Chagas:** possível.

**Luiz Morais:** no CJ web você consegue eh você consegue aqui, ó, na verdade em stage, desculpa, eu misturei aqui, em stage, você consegue testar o fluxo da esteira de autoec.

**Samuel Cezar Da Silva Chagas:** Угу.

**Luiz Morais:** E aí, para isso, eh, vou fazer o seguinte, vou te responder já juntando com essa outra informação, porque já te responde e responde melhor e mais rápido, viu? adiciona mais informações. Então, já falando de teste em stage, eh, tem esse formato aqui, ó, URL barra o passo que tá biometria, por exemplo, Lapadi. Eh, e aqui o, não, desculpe, aqui o Cláudio misturou, acabei não tendo muito tempo de revisar. Desconsidera isso aqui, que isso aqui é um é uma forma de testar o nosso web diretamente. Daqui a pouco eu explico, desculpem aí. Vamos lá. Testando em stage. Stagei um pouco

**Samuel Cezar Da Silva Chagas:** Eu

**Luiz Morais:** aqui. Pronto. Agora ter colocado esse aqui primeiro. Desculpa aí, pessoal, que pouco tempo para preparar esse material.

**Samuel Cezar Da Silva Chagas:** hoje quando a gente for até fugindo um pouco do assunto que traz lemb pensando no escopo aqui do

  
  

### **00:26:19**

  

**Luiz Morais:** Deixa.

**Samuel Cezar Da Silva Chagas:** cateló, quando a gente for agora atualizar a versão da SDK, temos que atualizar aí dentro também do CJ web, né? Mais um local.

**Luiz Morais:** Isso aqui ele até subiu um PR para atualizar ultimamente.

**Gustavo Akira Uekita:** Isso

**Luiz Morais:** Aí qualquer coisa serve até como referência qual

**Gustavo Akira Uekita:** eu já deixei padrão,

**Luiz Morais:** local.

**Samuel Cezar Da Silva Chagas:** Hum.

**Gustavo Akira Uekita:** tá? Tá baseline os dois. Então, Trash Apps e Customer Jour Widget agora tá na mesma versão do Seraid FSDK, pelo menos.

**Gabriel Da Costa Alves Junior:** Beleza.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Gabriel Da Costa Alves Junior:** Ah,

**Samuel Cezar Da Silva Chagas:** Всё.

**Gabriel Da Costa Alves Junior:** 14, 15 já

**Luiz Morais:** B

**Gustavo Akira Uekita:** É, tá.

**Gabriel Da Costa Alves Junior:** será,

**Gustavo Akira Uekita:** Da última vez que eu vi o Trusp tava na 13, pelo menos ontem.

**Gabriel Da Costa Alves Junior:** tá? M.

**Samuel Cezar Da Silva Chagas:** Угу.

**Gustavo Akira Uekita:** Aí tem que atualizar os dois para 14 ou para 15 quando vocês forem atualizar,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** tá?

  
  

### **00:27:08**

  

**Luiz Morais:** Isso, pessoal. Aí a experiência não muda muita coisa, né? Eh, basicamente aqui isso mudou a URL e esse foi introduzida essa barra aqui, esse foter.

**Samuel Cezar Da Silva Chagas:** Всё.

**Luiz Morais:** Ã, mas o fluxo, né, praticamente igual. Já tem uma diferença que tem uma tela mais aqui do do a tela de sucesso. Isso, tela de sucesso. Mas o resto continua mesmo fluxo, tá? E aqui, ó, barra biometria barra documentoscopia, documentoscopia viantes, inclusive ele vai mudando aqui e aí internamente ele vai fazendo aquelas coisas lá do fluxo, vai conversando com o orquestrador para pedir o step e aí ele vai lá e renderiza o step aqui. Voltar paraa outra tela. Pronto. Eh, esse hub aqui era para ficar da baixo. Ele em alguns momentos quando você sai da experiência e volta, às vezes ele te joga para cá, principalmente quando dá erro. E aqui, ó, barra hub, tá vendo? Eh, aqui você tem o steps todos aqui, ó. documento, reconhecimento, dados adicionais, pode ir diretamente para um step aqui. Você pode entrar diretamente no hub, mas o cliente na jornada ele normalmente vem para cá, quando às vezes acontece erros, ele clica, não volta pro MFE e vem para cá.

  
  

### **00:28:38**

  

**Luiz Morais:** Isso é uma coisa um pouco que a gente não se envolve muito, né? né? Então é importante saber, mas os nesses daqui são mais o pessoal de arquitet

**Gustavo Akira Uekita:** Só lá adendo, vocês vão ver muitos runs que vão ter esse fluxo que o Luiz falou, tá? Então, quando você tiver investigando o que aconteceu com tal cliente, muito provavelmente vocês vão ver essa tela quando tiver um erro e ele for redirecionado paraa hub.

**Gabriel Da Costa Alves Junior:** Eu

**Gustavo Akira Uekita:** Depois ele volta de novo para o step que ele tava e vai ser esse caminho. Tanto que eu já peguei casas que ficou em loop infinito quase. Então é interessante vocês saberem que isso não é nosso.

**Luiz Morais:** É.

**Gabriel Da Costa Alves Junior:** fiz um teste em staging desse fluxo e e voltou realmente para isso aí,

**Gustavo Akira Uekita:** Так.

**Gabriel Da Costa Alves Junior:** mas ele não sei o que aconteceu. Você resolveu sozinho continua depois pro step que faltava.

**Luiz Morais:** É, hã, nos testes, eh, a gente vai ter que passar por, por exemplo, step de oferta para poder chegar no nosso, no nosso de documento injection e depois biometria. E aí a gente pode passar alguns desafios com Mox, com dados, etc. Então, para isso existe esse cara aqui, ó, Lapstep Editor, que ele já gera dados com essas regras.

  
  

### **00:29:54**

  

**Luiz Morais:** Por exemplo, a data de nascimento tem que ser mais do que 50 anos. Zap. placa eh normalmente só funcionou com essa daqui. Outra coisa, o deixa eu ver se ele já tá aberto aqui.

**Gustavo Akira Uekita:** É que senão vocês vão ter que enfrentar todos os moques, tá? É que tipo assim, sem o lápis de apeditor vocês vão ter que passar por todos os moques, passar em todos os mocos. Eu já tentei uma vez. É, é bem chato.

**Luiz Morais:** É bem bem bem chato. Quando vocês abrem aqui,

**Samuel Cezar Da Silva Chagas:** Ч.

**Luiz Morais:** tem outras coisas, né? Eh, depois que você começar a usar já fica links aqui que você usou. Bem bacana. Mas a princípio vem aqui em geração de dados. E aqui você pode gerar dados. Ó, ele fica gerando dados. E aí eu fiz questão dear aqui por causa do zoom. Mas esse ponto aqui, tá vendo? você na hora que vai configurar, você precisa colocar seu e-mail de eh aqui tem a documentação, depois você lê mais o reading, mas o tirando a parte que mais eh eh necessária, vai precisar ter uma umas um desculpe, umas que você vai colocar seu login, senha de consultor e aí se você tiver fazendo teste, tiver dando um erro que tá inválido eh seu login de consultor, no meu caso, quem consertou foi Vinícius daquestra, você pode pedir para ele que ele habilite seu login em consultor.

  
  

### **00:31:17**

  

**Luiz Morais:** Depois que você habilita, ele fica gerando assim, ó, o seu e-mail mais eh um CPF aqui, o mesmo CPF mais o resto do seu e-mail. Que que acontece? Quando você tá na jornada, você vai precisar de códigos para poder eh validar a identificação, espécie de login. E aí o Gmail ignora isso daqui. Então ele acaba mandando esses códigos para os para sua conta. viu? Então é assim que funciona para você receber seus códigos. Eh, o resto, o resto do preenchimento, normalmente CEP, celular, você pode colocar qualquer um de formato válido, tem não tem muito problema, mas com CPF, data de nascimento, aplar aqui essa questão do e-mail aqui. Eh, esse link aqui você pode você vai clicar, ó, ele já abre.

**Gabriel Da Costa Alves Junior:** Fernando.

**Luiz Morais:** Aí você vai preenchendo com essas informações que veio aqui, essa primeira etapa de identificação, então as três telas que você preenche. Depois você vai cair na etapa de oferta, onde seleciona o parcelamento, já cai depois em documentoscopia.

**Gabriel Da Costa Alves Junior:** Não pode.

**Luiz Morais:** Aqui tem um, se você precisar acompanhar no backoffice, a tela de buscar propostas, ele acabou indo para outra tela. Deixa eu ir direto aqui mesmo, mais teórico, não vou gastar muito tempo.

  
  

### **00:32:42**

  

**Samuel Cezar Da Silva Chagas:** Так.

**Luiz Morais:** Eh, nessa tela aqui você vai achar, tipo, basicamente, as informações completas de um lead. Ajuda muito quando você tá pesquisando sobre um lead, fazendo trobos shoot, etc. Você vai cair no backof, faz o SSO e você tem um resumo completo do lead aqui lá no Bec, tá? Falando sobre trobo observabilidade, eu tô já terminando, viu pessoal? Isso aqui já tô estourando box aqui falando de troubot e observabilidade. Eh, aqui já deixei alguns links. Deixa eu compartilhar a tela inteira para vocês poder ver na janela se abrir aqui. Aqui, ó. Cliquei nesse primeiro link, veio para cá, onde a gente já vê o run de de biometria, segue alguns links, algumas coisas de fronte, biometria, você vai conseguir ver por aqui. Aqui consegue assistir algumas uns runs, ó, o mesmo para documentoscopia. Eh, aqui tem alguns logs aqui

**Gabriel Da Costa Alves Junior:** Ja.

**Luiz Morais:** só deixar alguns logs. É o mesmo para documentoscopia. Log vai ser importante quando for fazer um troboot mais profundo. Ele vai vir aqui. Ele acho que não cliquei certo. Logs de backend.

  
  

### **00:34:25**

  

**Luiz Morais:** BFF filtrou aqui no segundo. Filtrando pelo step de biometric collect, a gente vai ver os logs e backend relacionados, tá? Eh, documentoscopia, a mesma coisa, precisa abrir dashboard. Esse dashboard aqui, dashboard que o pessoal de orquestração consulta, mas é importante a gente conhecer também porque a gente consegue ver nossos MFEs no meio dos do do dos leads, ó. Então, por exemplo, aqui, tá? Conforme a consulta, quantos já passaram para pela escolha da proposta, autenticação? E aqui vai chegar identificação, que é eh não, desculpa, identificação é questão de login, etc. Escolha de biometria e documentoscopia. Documentoscopia não, desculpa aí, tá certo mesmo. Aqui é documento de identificação, né? Aquele step de identificação. Você clicando aqui, apontando, clicando, vai abrir algumas questões de logs desse lado aqui que ajuda no troboshookot, tá? Eu vou abrir aqui, senão extraim box. Mas esse seguindo as consultas deste dashboard é muito útil para alguns troublhooots. Eh, tá sendo criado um dashboard novo. O Thiago, eu iniciei esse essa demanda, o Thiago tá finalizando devido a uma um rearranjo aí de de demandas.

  
  

### **00:35:58**

  

**Luiz Morais:** Aqui tem algumas. consultas já também, algumas foram tiradas lá, outras tiradas do de dashboardes antigos para poder consolidar essa parte nova. Depender da consulta, às vezes aparece informação aqui, não. Esse dashboard, desculpa, tá inacabado ainda, tá em desenvolvimento aqui, ó, valve, mas quando terminar ajudar a fazer observabilidade. Nossa, já estudei bastante o time box. Vamos lá. Olha, ele usa o segment e o run, como já foi eh observado. Eh, aqui tem mais algumas informações sobre os segment, sobre onde fica essas configurações aí, como adicionar eventos. Aqui tem um link também que leva para algumas docs. Eh, para não estourar o muito tempo, né? Depois vocês dão uma olhadinha aqui nessas nesses links, nessas docment. Eu também deixei referências de documentações. Aqui está os épicos e os spikes que foram feitos relacionados a essa demanda. Eh, principalmente o spike, você vai achar mais coisas técnicas, tipo o fluxo de dados, eh, e, e outras coisas, eh, de arquitetura do da nova arquitetura que impacta mais nos nossos MFS. Aqui é a questão de modernização da arquitetura e tal, né? Eh, eu trouxe essas principais documentações aqui, documentações de arquitetura que já não a nossa, mas arquitetura da da nova jornada, eh, do da nova esteira, a nova arquitetura creditas geral.

  
  

### **00:37:42**

  

**Luiz Morais:** Eh, mas a gente não vai atuar muito aqui, tá? é só mais para entender, a gente vai atuar mais internamente nos nossos widgets mesmo. Então, a princípio, é melhor dominar a forma como o ID eh funciona. Aqui sobre guia de teste, eh, e coloquei outras referências aqui que são bem importantes, né, mais coisas arquiteturais, alguma coisa de deploy se precisa ver. Eh, é importante entender aqui esse import, tal. Viu? Então, no geral é isso. Vocês querem fazer mais alguma pergunta, alguma dúvida antes de passar pro outro? Eu já estouri bastante o time box, por isso que falando um pouquinho pesado. Tem fazer mais alguma pergunta, alguma dúvida ou não?

**Samuel Cezar Da Silva Chagas:** Acho que tá tá bem completo aí, só compartilhar com a gente ali. Eu ia perguntar, mas talvez vocês até vão falar aí na sequência, né? Eu vi algumas trads ali nesse último mês, vocês eh expondo ali que lançaram novos componentes, por exemplo, de ingestão de acho que de comprovante de renda de endereço.

**Gustavo Akira Uekita:** comprovante renda e residência.

**Samuel Cezar Da Silva Chagas:** Exato. Eu achei.

  
  

### **00:38:58**

  

**Samuel Cezar Da Silva Chagas:** E que isso, tá? estaria dentro do novo idget, pelo que eu vi.

**Gustavo Akira Uekita:** Isso está.

**Samuel Cezar Da Silva Chagas:** Não está ou está.

**Gustavo Akira Uekita:** Eh, é a minha parte agora.

**Samuel Cezar Da Silva Chagas:** Ah, boa.

**Luiz Morais:** Aí, a Kira já entrou aí,

**Samuel Cezar Da Silva Chagas:** Então vem na sequência.

**Gustavo Akira Uekita:** Bora lá então,

**Luiz Morais:** você já puxar

**Gustavo Akira Uekita:** pessoal. Então, vamos lá.

**Luiz Morais:** aí

**Gustavo Akira Uekita:** Vocês estão vendo a minha tela?

**Samuel Cezar Da Silva Chagas:** Não.

**Gabriel Da Costa Alves Junior:** Não.

**Gustavo Akira Uekita:** Tão vendo minha tela?

**Gabriel Da Costa Alves Junior:** Sim.

**Gustavo Akira Uekita:** Beleza? Então eu vou dar uma encurtada,

**Luiz Morais:** agora.

**Gabriel Da Costa Alves Junior:** Yeah.

**Gustavo Akira Uekita:** já que o Luiz já explicou boa parte do de como funciona a parte de customer journal wid. Então basicamente a gente vai ter o pacote de structure document, tá? Então o novo componente que a gente tá falando de comprovante renda e residência é dentro desse instructor document. Ele vai fazer dentro dele as coisas se vai ser o documento de renda ou residência a partir do tipo de documento que foi enviado pro DOY.

  
  

### **00:39:53**

  

**Gustavo Akira Uekita:** Ou seja, aqui no DOY vocês vão ter o declaration residence quando for declaração de residência, né? E vocês vão ter o income statement quando for de renda, tá bom? Esses são os dois tipos que a gente adicionou dentro de DOI, dentro de document também para representar essas dois novos comprovantes. O que que acontece? Já vou mostrar mais a experiência em si do que falar sobre o técnico, porque o técnico já foi falado e é igual, tá, gente? Você vai ter o step também lá dentro do lá dentro de customer journey web, você vai ter os mesmas os mesmos. É só verificar o Enum e tá tudo tranquilo. Essa é a tela do envio do comprovante de residência, tá bom, pessoal? Aqui você vai ter alguns tipos de dicas de como, qual é o documento aceito, etc. A gente vai até adicionar uma nova dica depois de não colocar um documento com 100. Ã, aqui você vai ter um modal de como vai ser o o de como a gente aceita, não aceita o tipo de documento, certo? Você vai ver que a gente envia eventos do segment para isso, tanto que a gente tem um mix panel para quando a gente quiser analisar algum tipo de comportamento ou algum tipo de de dropof, tá?

  
  

### **00:41:16**

  

**Gustavo Akira Uekita:** Eu já tenho alguns alguns dashboards, se vocês quiserem ver, tá? Depois eu mando o link para vocês. Aqui você coloca um arquivo tipo PNG, PDF ou mesmo um JPEG, certo? No caso de residência, você só pode mandar um. No caso de renda, você vai mandar vários, tá bom? Quando você envia, ele vai carregar, processar e tela de sucesso. Beleza?

**Luiz Morais:** O legal é que você pode testar todo aí localmente,

**Gustavo Akira Uekita:** É sim.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Aqui eu tô tudo local, tá pessoal? Então, tipo, na as eu não vamos falar de deficiência, mas as limitações que biometria e documentoscopia tem, a gente não tem em relação a comprovante de renda e residência. É tudo nosso. Beleza? Agora falando um pouco sobre income statement, o que que acontece no comprovante de renda? O comprovante de renda tem vários tem vários tipos de tel, tá bom? Eu escrevi errado em com statement. Sério? A SAR Slip, desculpa, é salar slep statement.

  
  

### **00:42:34**

  

**Gustavo Akira Uekita:** É o é o grupo muito innercing aí. O que que acontece? Para vocês testarem localmente vocês vão ter que fazer duas modificações, tá? Vocês vão ter que apostar para stage. A minha recomendação é apontar para stage no MV Development, certo? Aqui em structure document token de acesso. Vocês podem pegar o seu token de acesso de stage em no postman mesmo, tá? aquele to aquele token de stage e vocês podem trocar o contract plataforma id pelo que vocês querem testar, certo? Minha recomendação é sempre dar o deb structure document de novo para vocês não terem nenhum tipo de cachê, beleza? Ah, uma dica também, se vocês não quiserem ver toda a experiência de novo para ver a tela de sucesso ou a tela de erro, vocês podem pular diretamente para elas, tá? Então, se você, se vocês quiserem para um barraças aqui, ó, e direto para cá, tem problema. Se vocês só tiverem fazendo uma modificação de tela ou se vocês quiserem fazer só a parte de erro, vocês podem ir diretamente, beleza? Pode falar,

**Samuel Cezar Da Silva Chagas:** Eu

**Gustavo Akira Uekita:** Gabriel.

  
  

### **00:44:08**

  

**Gabriel Da Costa Alves Junior:** Existe algum SDK envolvido nesse momento?

**Gustavo Akira Uekita:** Não, e nem vai ter.

**Samuel Cezar Da Silva Chagas:** ia ver,

**Gustavo Akira Uekita:** Não é preciso,

**Samuel Cezar Da Silva Chagas:** eu tava com essa dúvida

**Gustavo Akira Uekita:** não é preciso ter para comprar pontes. Por quê?

**Samuel Cezar Da Silva Chagas:** também.

**Gabriel Da Costa Alves Junior:** Угу.

**Gustavo Akira Uekita:** porque eles não têm padronização, por isso eles são unstructured. Pensem pelo seguinte, o SDK em si, ele é feito por causa que os documentos têm como ser identificados e serem barrados diretamente no frontend. Para a identificação dos comprovantistas de renda e residência, nós temos que mandar pro back end para uma análise. Então aqui não vale a pena a gente ter um um SDK para análise ou captura em si,

**Gabriel Da Costa Alves Junior:** Tá?

**Gustavo Akira Uekita:** tá bom?

**Gabriel Da Costa Alves Junior:** Então essa ideia ela foi validada e abortada,

**Gustavo Akira Uekita:** Proposição.

**Gabriel Da Costa Alves Junior:** mas existia a intenção de utilizar um SDK para validar a estrutura o assim a desestrutura correta do documento.

**Gustavo Akira Uekita:** É que você é que era quase impossível.

**Gabriel Da Costa Alves Junior:** Isso tá

**Gustavo Akira Uekita:** Eh, eh,

  
  

### **00:45:05**

  

**Gabriel Da Costa Alves Junior:** bom.

**Gustavo Akira Uekita:** na verdade vocês vão ver muitos casos da CAF que eles vão falar que eles não sabem qual o documento. Eles vão dar um one no, one no.

**Gabriel Da Costa Alves Junior:** Então, eh, esse é o é o era o a dúvida assim se a CAF ela então ela não foi aplicada nesse momento,

**Gustavo Akira Uekita:** aqui neste momento não, mas sim no momento de análise,

**Gabriel Da Costa Alves Junior:** só da análise,

**Gustavo Akira Uekita:** ou seja,

**Gabriel Da Costa Alves Junior:** tá bom?

**Gustavo Akira Uekita:** quando você manda pro backend, você manda para document manager, ele aí sim entra a CAF. Aqui em document ainda não tem nada em relação a CAF, nem a CAF barra certa, né, gente? E 99 é certa.

**Gabriel Da Costa Alves Junior:** É, eu sempre esqueço da

**Gustavo Akira Uekita:** Eh, sempre será uma dúvida. em um futuro próximo a gente vai adicionar o OCR da certa durante o envio do documento, tá? Mas isso é em segundo plano, por enquanto,

**Gabriel Da Costa Alves Junior:** Так.

**Gustavo Akira Uekita:** a gente ainda vai ter que fazer o spike, implementar, então isso ainda vai demandar um tempo. Por enquanto aqui é puramente e sempre vai ser puramente no front end upload,

  
  

### **00:45:59**

  

**Samuel Cezar Da Silva Chagas:** Угу.

**Gustavo Akira Uekita:** tá bom?

**Gabriel Da Costa Alves Junior:** Угу.

**Gustavo Akira Uekita:** Beleza? Aqui você pode mandar somente PDFs para o o comprovante de renda variável, certo? Aqui vamos ter quatro tipos de renda possíveis de serem enviadas, tá? Renda variável, renda de funcionário público, renda de eh funcionário público, aposentado e CT normal. Certo? Por que a gente fez essa subdivisão? Porque tem diferentes dicas, diferentes apontamentos para cada um, tá? Isso faz com que a gente tenha diferentes modais também para cada um. Isso faz alguns comportamentos diferentes por causa que o que que acontece pra gente saber o tipo de profissão que o cara tem, a gente pega diretamente persons, tá? lá no informações de de profissão, a lá dentro vai ter a parte de de ah, se ele é um funcionário público, se ele tá aposentado, etc. Certo?

**Gabriel Da Costa Alves Junior:** Mas então, eh, não, aí nesse fluxo mesmo tem uma tem uma página que que a pessoa fala o que ela é, né? Qual o vínculo prigatício dela?

  
  

### **00:47:25**

  

**Gabriel Da Costa Alves Junior:** Não

**Gustavo Akira Uekita:** Todo lead form.

**Gabriel Da Costa Alves Junior:** tem.

**Gustavo Akira Uekita:** Ou seja, você pensa assim, na esteira sempre vai ter para comprovante de renda.

**Gabriel Da Costa Alves Junior:** Uhum.

**Gustavo Akira Uekita:** Eh, que toda esteira que precisa de um comprovante de renda sempre vai ter o tipo de profissão que é o cara exército. Então, antes no litform eles fazem a captura dessa informação, certo?

**Gabriel Da Costa Alves Junior:** M.

**Gustavo Akira Uekita:** O aqui a gente tá se importando do comprovante em si. A gente separou e segmentou para ficar mais fácil para cada tipo. de envio, tá? Pra gente poder dar dicas mais efetivas. Mas se eles quisessem mandar de qualquer de qualquer forma,

**Gabriel Da Costa Alves Junior:** Ne.

**Gustavo Akira Uekita:** igual eles fazem para todo mundo, não teria problema. A grande questão é que a gente segmentou para ficar mais forte, para dar um atendimento melhor pro cliente,

**Gabriel Da Costa Alves Junior:** PLT, você envia o Lerit, você é autônomo, por exemplo, ou tem outras formas

**Gustavo Akira Uekita:** extrato bancário. Tanto que aqui, ó, aqui no extrato o de renda variável, que é o que você acabou de falar, né?

  
  

### **00:48:29**

  

**Gustavo Akira Uekita:** Aqui você tem estrato bancário dos últimos 90 dias. Se é motorista de aplicativo, é 6 meses relatório do aplicativo. Então tem essas nuances. Tá bom, pessoal? O F é igualzinho do de renda, tá? O de residência. Então você coloca aqui um PDF. Eh,

**Samuel Cezar Da Silva Chagas:** Ô Akira,

**Gustavo Akira Uekita:** pode

**Samuel Cezar Da Silva Chagas:** eh, aí nessa tela a gente tá vendo aí envio de comprovante de renda variável.

**Gustavo Akira Uekita:** falar

**Samuel Cezar Da Silva Chagas:** A gente tá vendo esse trecho pedindo um envio efetivamente da renda variável,

**Gustavo Akira Uekita:** que ele

**Samuel Cezar Da Silva Chagas:** porque lá atrás no lead ele já colocou que era um informal de renda variável.

**Gustavo Akira Uekita:** informou

**Samuel Cezar Da Silva Chagas:** Assim, se ele tivesse colocado que tinha um emprego fixo de CLT, a gente veria outra tela aí, outra mensagem pelo menos,

**Gustavo Akira Uekita:** isso tanto que eu vou,

**Samuel Cezar Da Silva Chagas:** certo?

**Gustavo Akira Uekita:** eu acho que dá tempo, dá. Eu tô quase comendo tempo com Thiago também, mas assim, eu vou tentar ser o mais rápido possível para mostrar para vocês também, tá bom?

  
  

### **00:49:22**

  

**Gustavo Akira Uekita:** Pá, tem uma conversa com o Thiago aqui. Realmente essa apresentação, na verdade, pessoal, ela foi meio que eh relâmpago pra gente também.

**Luiz Morais:** É, foi ontem de ontem, ontem de tarde

**Gustavo Akira Uekita:** Foi para ontem para hoje. Então, a gente é a primeira vez que a gente tá fazendo isso aqui também.

**Luiz Morais:** já.

**Gustavo Akira Uekita:** Então a gente vai ter alguns

**Samuel Cezar Da Silva Chagas:** Não, mas tá Tá,

**Gustavo Akira Uekita:** impecías.

**Samuel Cezar Da Silva Chagas:** sucesso total. Tá, tá dando para entender legal.

**Gustavo Akira Uekita:** É, deixa eu ver aqui se eu encontro. Então, seria criar p tals. Caraca, não vou encontrei isso agora, mas eu adicionei lá nos nos confluenc de station. a gente já tem confluência pronto dessa parte de renda em residência, tá bom? Ou seja, aqui você vai ver que no confluência a gente tem a parte de nossas soluções verify componente de renda de residência e o componente de renda também a gente tem, tá bom? Então a gente já tem essas duas partes aqui falando sobre station, tudo certinho, beleza? como se conectar, quais são os pontos.

  
  

### **00:50:47**

  

**Gustavo Akira Uekita:** E é o que o Luiz falou, a gente hoje em dia a gente tem um fluxo muito pequeno dentro de form, tá pessoal? Quando vocês verem, provavelmente vai ser um problema de um lead específico por enquanto. Bem provável que seja assim: "Opa, pessoal, chegou um lead que teve um problema, como já chegou pra gente, por exemplo, de um lead com problema com comprovante de residência, porque ele mandou o documento com senha, então a gente não pode fazer a análise por causa que tinha senha no documento. Depois eu mando todos os links para vocês, tá? Se vocês quiserem também eu mando o link do Mixpen se vocês tiverem acesso, mas se não tiverem eu recomendo que peguem o acesso, tá bom?

**Samuel Cezar Da Silva Chagas:** Boa.

**Gustavo Akira Uekita:** Perfeito.

**Gabriel Da Costa Alves Junior:** aqui.

**Gustavo Akira Uekita:** Para não comer mais tempo. Se você quiser tentar apresentar,

**Luiz Morais:** E ô ô ô Akira,

**Samuel Cezar Da Silva Chagas:** Beleza.

**Luiz Morais:** eu acho que vale também rapidinho falar pelo menos 2 minutos sobre o backoffice,

**Gustavo Akira Uekita:** Thaago.

**Luiz Morais:** porque quando cria renda, pessoal, às vezes essa renda vai precisa ser aprovada por analista lá no backofice, provavelmente precisa dar suporte essa área também.

  
  

### **00:51:57**

  

**Luiz Morais:** Pode ser pouco, porque é uma área pequena. Tem alguma coisa aí? É que

**Gustavo Akira Uekita:** Backofice. Backoffice.

**Luiz Morais:** dá,

**Gustavo Akira Uekita:** Basicamente vai ser o Vocês conhecem o Backo Platform? Na verdade o Gabriel conhece já,

**Luiz Morais:** ó, ó,

**Gabriel Da Costa Alves Junior:** falando daquelas tarefinhas, né,

**Luiz Morais:** vou ó,

**Gabriel Da Costa Alves Junior:** para provar lá.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** vou tomar só dois minutinhos, mas da tua da tua do teu time box, viu, Thagão? Bom, pessoal, bec portal de operação chega aqui em gerenciamento de atividades e aí vai

**Gustavo Akira Uekita:** Mas assim, sendo bem sincero, não, vocês vão ver que basicamente tudo vai ser ir para lá, tá? hoje em dia, porque as nossas a política tá tudo como GRE zone. Então, a gente sempre vai ter uma tarefa de GR de de residência e renda para

**Thiago Lobo da Silva:** อ

**Gustavo Akira Uekita:** cada lead que precisar desses espaços, tá bom? Eh, lembrando que nem todo lead vai precisar passar por renda e residência, eles têm isenções. Então, tem gente que é isento de mandar residência, tem gente que é isento de mandar renda e tem gente que é isento dos dois.

  
  

### **00:52:57**

  

**Luiz Morais:** Isso aí quando cai em renda de residência, automaticamente a política tá respondendo greayone hoje e cai aqui,

**Thiago Lobo da Silva:** อ

**Luiz Morais:** gera uma eh atividade aqui de análise. Você entrando aqui vai ver, ó, aqui tem os comprovantes que são anexados. Clicando aqui, dá para visualizar aqui, dá para ver o resumo todo da proposta. Eh, e tem essa essas modais aqui, ó, que o consultor ele pode aprovar, penciar ou reprovar. Tem a questão dos motivos. O Thigo até trabalhou aqui ultimamente. Thiago tá fazendo essa questão aqui, salvar a renda confirmada. Aí, essas coisas aqui são nossas, ó. Essa tab, essa tarefa aqui é nossa. A gente tem aqui também essa renda mínima que foi a gente que fez. E aí pode ser que precisa vocês precisam se envolver em algum momento com isso. Essa questão de de aprovar penciar e e reprovar também envolve aqui as

**Thiago Lobo da Silva:** อ

**Luiz Morais:** nossas eh os envolve renda e residência em geral.

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Yeah.

**Gustavo Akira Uekita:** Isso se chama decisões assistidas da pessoa. Então, diferentemente de quando a gente tinha persono de

  
  

### **00:54:02**

  

**Luiz Morais:** Exato.

**Gustavo Akira Uekita:** person, por enquanto é específico de formalização, depois a gente vai colocar tarefa de consultor também futuramente.

**Luiz Morais:** Segue a mesma arquitetura lá do do Journe WID get web, aquela mesma estrutura, só muda os arquivosamente.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Gustavo Akira Uekita:** É, Thaago, eh, deixamos com você agora.

**Luiz Morais:** Deixando um prejuízo para Thaago.

**Thiago Lobo da Silva:** Não, de boas. Passamos um tempo aqui,

**Gustavo Akira Uekita:** Nossa,

**Thiago Lobo da Silva:** mas acho tem uns minutinhos ainda, né? Poucos, mas fechou. Deixa eu compartilhar a tela aqui. Então, eu vou falar rapidamente. Acho que vocês não pegaram esse contexto ainda.

**Gustavo Akira Uekita:** Угуm.

**Thiago Lobo da Silva:** E aí, a Kira e Luiz pode me corrigir se eu falar uma besteira aqui, tá? Mas é sobre o orquestrador de fornecedor de fornecedores de biometria e o controle de cotas, né? Então, a gente implementou nos últimos dois meses aí. eh o controle de cotas, eh também o orquestrador automático dentro do sistema da entre os fornecedores.

  
  

### **00:55:09**

  

**Thiago Lobo da Silva:** Então, eh, até maio a escolha era estática, né?

**Gabriel Da Costa Alves Junior:** อ

**Thiago Lobo da Silva:** E aí a gente construiu em cima disso um orquestrador que decide o processador por chamada, considerando a seguinte ordem: primeiro, a saúde do fornecedor, a taxa de erros observada em tempo real, é uma janela no redis. a gente tem a cota mensal contratada, então a gente consegue definir ali no mongo eh o orçamento de requisições por fornecedor por mês. E a gente tem a ordem do fallado por fluxo de negócios, né? Também no mongo ali a gente decide esse esse fallback. Então se o fornecedor primário está saudável com cota, usa ele. Se está saudável, mas sem cota, bloqueia com 429 e eh passa pro fallback, né? E aí decide se o próximo fallback saudável e com cota. Se eh os dois estão sem cota, ele não para, ele vai pro próximo que está pro primeiro de ordem, né, que tá saudável. E a gente consegue também ter um exceeded usage que marca que qual momento, né, e o quanto a gente ultrapassou da cota utilizada, né? Então ele só vai travar mesmo se tiver os dois sem saúde.

  
  

### **00:56:21**

  

**Thiago Lobo da Silva:** Essa é a nossa a nossa regra. Aqui a gente tem, eu vou mandar para vocês esse documento aqui, tá? Ficou bem legal, mas aqui tem o os termos, né, que a gente tá usando. Então vocês conhecem, né, o os providers, os vendors e a gente tem ã a cota mensal, o snap o snapshot de saúde e o provider de fallback, a regra do de quando ele passa pro outro ou não, né? Aqui também a gente consegue ter algumas classes lá dentro do Detrust que já mostra para onde ele cai, né? S se o provider, dep. do provider primário do flow. Até ele colocou documente manager aqui, mas a gente tá focando em biometria, né? E tem esse aqui pra gente para vocês verificarem mais rapidamente onde no código tá esse cara aqui. Aqui a gente tem eh o fluxo de chamada. Então é legal ver também o que acontece, se aonde ele para quando tá com cota, onde ele não para quando tá sem cota. Bem interessante para vocês entenderem também o que tá acontecendo, se precisarem dar uma olhada nesse cara. Hum. Tá.

  
  

### **00:57:33**

  

**Thiago Lobo da Silva:** Deixa eu descer aqui. Aqui a gente tem um moldo de contingência, né? Se o primário não tá saudável, eh, existe fallback, existe fallável com cota, ele usa o fallback, senão ele, eh, como falei, né? Cai no fall incrementa nosso exceeded usage que tá lá no no mongo também. A gente consegue verificar esse car. Aqui tem algumas eh regras aqui. Então, a gente tá usando hoje na biometria em documento manager, mas é o que importa aqui pra gente é biometria. Hoje aqui a gente tem um modelo, né, do de dados no mongo que a gente usa. Então a gente consegue definir até vou pedir pro pro Aquil consegue mandar o Postman lá na na trad depois a gente consegue definir,

**Gustavo Akira Uekita:** Ah, sim. É,

**Thiago Lobo da Silva:** né, se tá enabled para aquele para aquele provider ou a cota ou não.

**Gustavo Akira Uekita:** mano.

**Thiago Lobo da Silva:** Eh, e a gente tem também aqui o modelo de escrita. Então, a gente consegue ver eh como que o increment usage, né, passa quando não tem quando tá troll. Aqui a gente também tem o contrato de bloqueio, né, quando tá saudável mais sem cota, a gente dá o 429, que é o menu requests ali.

  
  

### **00:58:55**

  

**Thiago Lobo da Silva:** Eh, tá documentado também no Open UPI do nosso documento de trust. A gente tem algumas métricas no Data Dog. Eu também, eu acho que a gente não fez um um dash específico para isso. Ou a gente fez só para Ah, é isso, a gente fez, mas eu consegue mostrar rapidinho aqui aqui.

**Luiz Morais:** Tem, tá aqui, ó.

**Gustavo Akira Uekita:** Có

**Luiz Morais:** Tá aqui o link aí,

**Thiago Lobo da Silva:** Ah, boa. Deixa eu abrir aqui.

**Luiz Morais:** ó.

**Thiago Lobo da Silva:** Esse é legal a gente ver. Ah, ah, boa. Isto é, não tava muito ficado aqui. Aqui a gente consegue ver também o o a orquestração. Então, deixa eu colocar um tempo maior aqui. A gente consegue ver quantos eh entrou aqui. processamento por fornecedor, estado atual dos vendors, eh o error rate por vendor e a métricas de infraestrutura de orquestração. A gente tem um outro aqui,

**Luiz Morais:** M.

**Thiago Lobo da Silva:** que mostra. Eh, para onde ele cai, se o outro travou, né?

  
  

### **01:00:03**

  

**Thiago Lobo da Silva:** Você mandou esses dias pro Henrique?

**Gustavo Akira Uekita:** Ah, para onde ele manda se ele travou? É que assim, aí já meio que falo basicamente é,

**Luiz Morais:** Verdade que nos outros, né?

**Gustavo Akira Uekita:** tá nos outros.

**Thiago Lobo da Silva:** É.

**Luiz Morais:** Nos outros gerais lá tem alguns painelizinhos que mostram,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** não lembro qual é.

**Gustavo Akira Uekita:** é que lembrar de cor, mas eh eh assim,

**Luiz Morais:** É bastante coisa.

**Gustavo Akira Uekita:** pessoal, basicamente é o quê? Se Serasa cai único.

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** Se único caiasa

**Thiago Lobo da Silva:** É basicamente esses dois, né?

**Luiz Morais:** E mostra se tá aceitando o tráfego lá. Mostra lá,

**Gustavo Akira Uekita:** é lá no no outro

**Luiz Morais:** Thagão. Lá em cima ele mostra se um tá aceitando o tráfego ou não,

**Gustavo Akira Uekita:** dashboard,

**Luiz Morais:** que é o mais que é bem legal no anterior.

**Gustavo Akira Uekita:** no dashboard do provider, você vai ver que

**Luiz Morais:** Isso. O primeiro é mais acima.

**Thiago Lobo da Silva:** У.

  
  

### **01:00:45**

  

**Gustavo Akira Uekita:** lá

**Luiz Morais:** É interessante porque ele ele controla isso conforme a quantidade de ele vai contando o processamento, tá vendo, ó? Processa e erros.

**Gustavo Akira Uekita:** aí, ó.

**Luiz Morais:** Baseado nisso, ele calcula a saúde conforme a o erro rate que alguém que a gente configurou lá no tem um um postman, a collection que o Thiago colocou, ele salva esse error rate e ele vai calculando a quantidade de processamento de erros e quando estourar esse erro rate limite ele vai lá e colocar ac traffic false. E a partir daí quando começa a pedir ele, ele vai lá e troca pro outro saudável. Ele tem um mecanismo que ele procura qual é o outro saudável e aí ele procura. Aí está as consultas, ó. Então, aí legal pra gente ver como é que tá o estado de saúde dos provides, se o Serasa tá saudável,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** tá aceitando tráfego ou não, se o ônibus tá aceitando tráfico ou não. E depois daí, quando algum não tá aceitando tráfego, a gente pode ir pro segundo que é o do fall, ou seja, se o Serasa ficar ruim e trocar por da único, nesse segundo painel aí já vai mostrar a hora que ele fez o paback.

  
  

### **01:01:44**

  

**Gustavo Akira Uekita:** quando fez

**Luiz Morais:** E aí explicando, você pode ir paraa consulta e ajudar até no troubute, ver qual foi o impacto que teve, porque ele vai trabalhar com a métrica aí a métrica, você buscando o contexto da métrica, pode relacionar com logs, etc., né? Aí ele mostra o horário que teve o fall, tá vendo?

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Isso aí é bem legal. é mais abaixa. Os outros painéis são mais para ver performance mesmo, a questão se tá estressando a quantidade de processamento e error rate do fornecedor. Mais abaixo tem outro que é mais para saber se a latência tá muito alta pra gente ver se iso a latência do daquestração, mas normalmente ela ela funciona bem legal. Aí o SQS também para ver se se tá tendo pressão na fila, mas é mais paraa questão de infra mesmo,

**Thiago Lobo da Silva:** อ

**Luiz Morais:** esses dois de baixo. Os principais são esses quatro de cima para ver o estado de saúde. Esses gráficozinhos aí ajudam também a entender qual foi o horário que teve as situações. E só para fechar, quando tá tendo incidente com único, por exemplo, a ideal é a gente olhar aí para ver se ele jogou pro Ceará, se tá fazendo fallback.

  
  

### **01:02:49**

  

**Luiz Morais:** E aí a partir daí ajuda a ver o impacto, se teve algum impacto, eh, qual impactou.

**Gustavo Akira Uekita:** Só só um ladendo. Eh,

**Thiago Lobo da Silva:** Да.

**Gustavo Akira Uekita:** eh. Lembra que o Thiago falou no começo que é uma janela deante? Então é a cada 5 minutos.

**Luiz Morais:** Isto.

**Gustavo Akira Uekita:** Então a gente pega janelas de 5 minutos para o quê? Pra gente também não punir um fornecedor que provavelmente voltou também. Pensa assim, senão a gente teria que verificar verificando no status blockerados se eles voltaram, né? Então a cada 5 minutos você vai ter uns um meio que um reset, né? Você vai se considerar os 5 minutos de 5 minutos para trás. você vai continuar com a jornada de 5 minutos. Beleza?

**Luiz Morais:** Aí uma melhoria que tá no backlog é que por exemplo, ele tá considerando muito agnóstico demais. Eh, por exemplo, se a documentoscopia do Cerasa tiver ruim, ele já fecha a biometria do Casasa porque ele tá fechando por por provider.

**Gustavo Akira Uekita:** documentos p digital

  
  

### **01:03:46**

  

**Luiz Morais:** Aí a gente vai ter que fazer essa melhoria aí de

**Thiago Lobo da Silva:** por por tipo de serviço.

**Luiz Morais:** serviço.

**Gustavo Akira Uekita:** por tipo de serviço. Mas assim, só só uma denda documentoscopia digital tiver com erro, ele fecha a biometria, tá? Se documentoscopia manager falhar não tem nada a ver,

**Thiago Lobo da Silva:** Isso a gente passou por isso

**Gustavo Akira Uekita:** tá, pessoal?

**Thiago Lobo da Silva:** aí voltou foi para único 100%,

**Luiz Morais:** E

**Thiago Lobo da Silva:** né? Mas não precisava no serviço de documento. Aí deve ser algo que a gente vai priorizar aí no no nos próximos.

**Gustavo Akira Uekita:** Temos

**Gabriel Da Costa Alves Junior:** Cara,

**Thiago Lobo da Silva:** Exatamente.

**Gabriel Da Costa Alves Junior:** que isso é muito bom e bacana terem terem,

**Luiz Morais:** é o sonho, né?

**Gustavo Akira Uekita:** Ah.

**Gabriel Da Costa Alves Junior:** eu cheguei a ver o as ideias iniciais nisso aí,

**Thiago Lobo da Silva:** Tem um espaço

**Gabriel Da Costa Alves Junior:** mas tem incluído a questão das cotas também. Achei legal.

**Thiago Lobo da Silva:** legal. Tem o tanto orquestrador de provider aqui, né?

  
  

### **01:04:34**

  

**Thiago Lobo da Silva:** A gente tem spike que eu vou deixar o documento para vocês aqui.

**Gustavo Akira Uekita:** Угу.

**Thiago Lobo da Silva:** A gente mostra. Acho que o Akira começou, a gente terminou, terminou juntos. E o outro documento também aí eu mando para vocês. Tem uma umas pegadinhas aqui, pontos de atenção pro pro, né, pro time de vocês. Então, eh, Max Max Cot existe em dois lugares, então dá para ver ali. Eh, a gente também ficou de unificar isso daqui, né? uma proposta de unificar, porque eh acabou que quando a gente criou teve uma razão para ir em dois lugares, mas aí isso vai ser unificado e a gente atualiza esse documento aqui. Tem também o um runck aqui de no próprio rep, né, do momento de rollout. Ã, mas tem outras coisas interessantes aqui, ó. Eh, Rascotable usa run block na trad de aquisição. Isso é interessante. Enfim, obviamente não existe no vendor. E a matrizica de flags tá nãoionada no R. Então, tem bastante coisa aqui interessante, mas é basicamente esse cara.

  
  

### **01:05:40**

  

**Thiago Lobo da Silva:** A gente tem também esse spike aqui, né, de implementação de rate limit. er tem uma coisas, mudanças interessantes aqui, dá para ver também algumas decisões. E aí é isso.

**Gustavo Akira Uekita:** Oh.

**Thiago Lobo da Silva:** Vou deixar na trades dois spikes, né, que a gente discutiu o MarkD e aí também eh aquele eh métrica que o que o Luiz criou aqui pra gente. Что?

**Gustavo Akira Uekita:** Ah, lembrando que esses são filas esquest, tá? Então, tipo assim, o processado e o erro e os erros também são via vila SQS, que podem ter delay, tá, pessoal? Eu fui verificar esses dias old messages, o oldest message por time,

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** né? Eu vi que tava em teve alguns momentos de pico e de processamento que a gente ficou em 4 minutos de a mensagem mais velha. Eh, mas assim,

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** comparado a algumas filas SQS que eu vou ter que falar com o time depois, até que tá tranquilo.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Eu acho que performa muito bem aí a latência. Tudo bom.

**Gustavo Akira Uekita:** Вот.

  
  

### **01:06:51**

  

**Luiz Morais:** Interessantíssimo, importantíssimo, pessoal, que aí é o caminho super crítico, mais crítico de trecho. Então por isso a gente fez sempre assíncrono. Ele não trava na biometria para ficar consultando saúde, nada. simplesmente quando dá, ele joga paraa fila e processa síncrono, exatamente para não ter cinco ponto fail no caminho no caminho eh crítico. É ideal que toda extensão continue com esse cuidado, com a resiliência disso aí. Então ele processa em segundo plano. Eh, por isso que a gente manda pra fila para que vá lá e o segundo processo que não tá no caminho crítico eh faça, porque se aí tiver problema em consultar o R, consultar o o Mo, etc., quebrar, já não quebra a biometria, viu?

**Gustavo Akira Uekita:** É tudo feio. É bypass tudo que falhar é bypass basicamente.

**Thiago Lobo da Silva:** Yes.

**Gustavo Akira Uekita:** A gente só não dá bypass no mongo porque aí também se não tiver conexão com o mongo não ia funcionar nada.

**Luiz Morais:** É, se aí falhar não quebra nada em biometria doetoscopia porque tá assíntrono, tá fora do do caminho crítico.

**Gustavo Akira Uekita:** Sim, os camis, na verdade isso conta tanto bem para documentoscopia manager também a gente já adicionou essa parte de

  
  

### **01:07:47**

  

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** orquestrador, a gente só não deixou habilitado ainda o novo fornecedor, que a gente ainda tá esperando algumas questões com a política. Então o os vocês vão ver que os eventos existem, mas que não estão sendo utilizados ainda para definir tráfico.

**Luiz Morais:** B importante cuidar disso.

**Gustavo Akira Uekita:** Lembrado que pode

**Luiz Morais:** É importante eh sempre lembrar disso,

**Thiago Lobo da Silva:** Угуm.

**Luiz Morais:** porque vamos adiciona novo por estudo,

**Gustavo Akira Uekita:** falar

**Luiz Morais:** adiciona qualquer coisa. Se você faz a consulta para ver se provar ele tá saudável de uma forma eh não feia ou safe, já quebramos a biometria, eh o fluxo crítico. Então é é é muito importante lembrar dessa questão da resiliência aí para qualquer extensão.

**Gustavo Akira Uekita:** que tudo é RS, tá pessoal? Então, tipo assim, a gente manda para uma fila SQS que no final ela vai voltar para pra Tr. A TR processa e manda pro RS. Basicamente é isso.

**Thiago Lobo da Silva:** Show de bola. Temado bem, né? A gente passou por umas experiências aí.

**Gustavo Akira Uekita:** Ô, funcionou muito bem, sendo bem sincero,

  
  

### **01:08:59**

  

**Thiago Lobo da Silva:** aqui.

**Luiz Morais:** Salovo que é de l,

**Gustavo Akira Uekita:** já salvou mais 50 já,

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** então pra gente já e sem a gente fazer nada, entendeu? O que é o melhor de tudo.

**Samuel Cezar Da Silva Chagas:** Muito bom,

**Gustavo Akira Uekita:** Alguma pergunta,

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** Muito bom,

**Gustavo Akira Uekita:** pessoal?

**Thiago Lobo da Silva:** Exatamente.

**Gabriel Da Costa Alves Junior:** cara. Não, agora vou vamos estudar aí a documentação com com atenção. Provavelmente vão vir algumas depois disso e até para algumas análises que eu preciso fazer. Isso vai ser bem

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo da Silva:** Show de bola.

**Gustavo Akira Uekita:** eu tô subindo a tag também lá, pessoal. Eu não sei se eu tô subindo os negócios de tag lá do CASDF STK,

**Gabriel Da Costa Alves Junior:** importante.

**Thiago Lobo da Silva:** อ

**Gustavo Akira Uekita:** que basicamente o que que é? Eh, cada ação do usuário dentro do SDK, ele gera uma tag no callback pra gente. Então, a gente vai ter, por exemplo, se o usuário clicou dentro do SDK, clicou para ele escolher o documento físico, a gente vai saber se ele escolheu o documento digital, a gente vai saber se ele clicou no upload documento, vamos saber se tive erro no loading, também vamos saber.

  
  

### **01:10:04**

  

**Gabriel Da Costa Alves Junior:** Isso ajuda muito,

**Samuel Cezar Da Silva Chagas:** Muito

**Gabriel Da Costa Alves Junior:** muito, porque a visibilidade que a gente tem,

**Samuel Cezar Da Silva Chagas:** bom.

**Gabriel Da Costa Alves Junior:** talvez, de uma queda de conversão, tendo em vista que o que tá acontecendo na nossa plataforma tá certo. Agora, o que tá acontecendo dentro do SDK nem sempre ficou claro, né?

**Gustavo Akira Uekita:** É,

**Gabriel Da Costa Alves Junior:** A não ser analisando run,

**Gustavo Akira Uekita:** na verdade quase nunca ficou claro.

**Gabriel Da Costa Alves Junior:** olha lá ainda com limitação.

**Gustavo Akira Uekita:** Eh, a gente quer analisar replay porque nenhum evento chegava às vezes.

**Gabriel Da Costa Alves Junior:** É.

**Gustavo Akira Uekita:** Então essa ideia é para melhorar a qualidade de vida,

**Gabriel Da Costa Alves Junior:** Ah.

**Gustavo Akira Uekita:** principalmente do time, para equipamento dos times de observabilidade de KLDO paraa gente também por para possíveis melhorias futuras. E pensando na eh que a gente não vai se livrar do Serasa tão cedo, principalmente por causa de preço, tá? O preço do do Serasa é bem agressivo. Eh, bem possível que a gente não se desse, é bem capaz. Então é conviver com o Seras.

  
  

### **01:10:59**

  

**Luiz Morais:** Aí com certeza ele vai baixar mais ele baixaindo o truput reduzindo o truput lá indo para

**Samuel Cezar Da Silva Chagas:** Ne.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** Único, ele vai baixar o preço. a lei da oferta da

**Gustavo Akira Uekita:** Vocês vão ver o que é agressivo.

**Luiz Morais:** procura.

**Gustavo Akira Uekita:** Eu já achava o preço de Serasa bem agressivo. Agora, nossa senhora. Ah, mas é isso, pessoal. Eh, também a gente tem algumas eh alguns problemas em documento eh documento Pia digital, mas esse daí é de menos. Eh, como é um fluxo bem específico de benefícios, é um pouquinho menos pior que tenha problema, mas depois eu mostro para vocês. Eh, principalmente pro time de trusth, que eu peguei casos que teve mensagem da fila, a mensagem mais velha da fila era 30 minutos, o que é um tempo absurdo.

**Samuel Cezar Da Silva Chagas:** gigante. Ч.

**Gustavo Akira Uekita:** É, é que tipo assim, absurdo, não é nem tipo um tempo OK, é um tempo absurdo, mas isso daí deixa para depois. A gente pode parar um tempo para analisar isso bem certinho, mas para quem tiver curioso, eh, pesquisem o old M, o Max Timer old do da fila de documento tr, tá?

  
  

### **01:12:18**

  

**Gustavo Akira Uekita:** Vocês vão ver que lá tem umas tem umas mensagens bem

**Gabriel Da Costa Alves Junior:** Ja.

**Gustavo Akira Uekita:** velhas. Eu não eh respondendo, provavelmente uma dúvida do Luiz ou do Gabriel, não tem exponencial backof,

**Samuel Cezar Da Silva Chagas:** Beleza.

**Gustavo Akira Uekita:** ou seja, a gente não tá fazendo nenhum tipo de eh falhou, a gente não tá fazendo exponencial, né? A gente tá o timeout de visibility tá em 900 segundos, ou seja, 15 minutos. E toda mensagem espera esses 15 minutos se falhar. Ou seja, se se tiver um erro dentro desse processamento e e chegar até a mensagem, a mensagem ser reenviada para filo, eh, 15 minutos. Espera 15 minutos, depois volta aí, professor.

**Luiz Morais:** Dá uma melhoradinha nisso aí.

**Samuel Cezar Da Silva Chagas:** Nossa\!

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** Ó, outra coisa, aproveitando espaço aqui, pessoal, eh, a biometria via link ainda não está nesse novo. A não tem biomet link e está tendo uma discussão ainda se a gente colocaria um

**Gustavo Akira Uekita:** Uhum.

**Samuel Cezar Da Silva Chagas:** Что?

**Luiz Morais:** shell equivalente ao trust apps e o Y, que é quem importa biometria que fica no servidor web para embedar, mas o pessoal tá com a resistência que eles não definiram esse padrão na arquitetura deles, eles estão com medo da gente criar, depois ficar mudando e ficar uma baguncinha lá.

  
  

### **01:13:38**

  

**Luiz Morais:** Aí estão querendo adiar.

**Gabriel Da Costa Alves Junior:** Так.

**Luiz Morais:** A gente tá dando um tempo para vocês definir, senão a gente vai ter que criar do nosso jeito mesmo, fazer um in source. Eh, a gente precisa desusar os legados porque a gente já vai começar a fazer manutenção duplicada e vai começar a ter diferença também. Já tem a tela de sucesso nos novos que não tem no legado. Eh, possíveis manutenções vai ter que ficar mantendo os dois. É só que para desusar o Guilherme tá vendo aí com as duas que utilizam, porque eles vão precisar ou eles ou a gente fazer algum inersor, porque existe diferença de contrato. Biometria, por exemplo, a nova préja de autenticação, ah, a os contratos de de consumo é diferente. Então, eh,

**Gustavo Akira Uekita:** versões do

**Luiz Morais:** a gente até avaliou, eh, a gente até para encurtar conversa,

**Gustavo Akira Uekita:** React.

**Luiz Morais:** a gente até avaliou um work around de a gente desviar o o fluxo, fazer o, o fluxo antigo consumir os MFS novos, mas por crow que a gente iria fazer para essas diferenças, o custo seria um pouco grande, que pode não compensar. ser melhor a gente fazer um um salto mais direto.

  
  

### **01:14:49**

  

**Gustavo Akira Uekita:** Ah, lembrando também, pessoal, que a gente vai ter que migrar todas as partes de do, provavelmente dos nossos antigos consumidores. Então, autoact hub. Ah. Ah, benefício. Se eles não migrarem pra Nova Esteira nesse meio tempo, vamos ter que migrar por eles.

**Luiz Morais:** vai ser nós ince aí a gente vai comitar nos

**Gustavo Akira Uekita:** Ah, não. Esse n se vai rolar solta. Eh,

**Luiz Morais:** repositórios da Acredita tudo aí.

**Gabriel Da Costa Alves Junior:** อ

**Gustavo Akira Uekita:** e e eu te eu cometei uns seis repositórios diferentes nesses últimos dias. Mas assim, é importante vocês estarem cientes por causa que um a ideia é a gente não ter mais biometria via link por trust, tá? a gente não quer mais fazer envios pelo Hermes e a gente é o não é a

**Luiz Morais:** Mas lembrando que é o envio, não é o o é não é a aplicação,

**Gustavo Akira Uekita:** capacidade, mas o envio. Segundo a gente o envio que é a própria biometria Link,

**Luiz Morais:** envio do link.

**Gustavo Akira Uekita:** né? Link em si é uma parte de uma página,

  
  

### **01:15:44**

  

**Luiz Morais:** Isso. Mas a aplicação para receber,

**Gustavo Akira Uekita:** o o o

**Luiz Morais:** ela vai precisar tendo aquele a mesma arquitetura lá em em nosso como

**Gustavo Akira Uekita:** o íris, a migração para íris,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** provavelmente a gente não vai fazer por causa que isso vai ser uma parte das be. Isso foi uma conversa com o Auredro falando que a ideia de envio do link e da comunicação é uma parte é uma parte mais da este em si do que nós é porque se a gente é simplesmente um um componente, né? Se a gente for pensar, a gente é uma parte da comunicação e da jornada.

**Gabriel Da Costa Alves Junior:** Então a ideia é o envio não acontecer mais em tranche mesmo,

**Gustavo Akira Uekita:** Esse o envio

**Gabriel Da Costa Alves Junior:** não ter mais a integração com Hermes é toda aquela complexidade de entender template e tudo.

**Gustavo Akira Uekita:** não, não.

**Luiz Morais:** Faz sentido.

**Gustavo Akira Uekita:** A ideia é a gente mais

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** Porque a BU que é dono do template, da mensagem, essas coisas.

**Gustavo Akira Uekita:** do número também, porque se for pensar, ó, cada vez eu tenho seu número para contato com o cliente, WhatsApp, etc.

**Gabriel Da Costa Alves Junior:** Faz sentido.

  
  

### **01:16:46**

  

**Gabriel Da Costa Alves Junior:** M.

**Gustavo Akira Uekita:** A ideia é a gente ter menos coisas acopladas em communication, né, por causa que tecnicamente não faz sentido. E a gente tem mais coisas acopladas, entre aspas com Luans. A gente tá campando bem acoplado com los perto.

**Luiz Morais:** Pessoal de AI Factor estão criando um agente conversacional step by step lá na Nova Esteira e estão ventilando a possibilidade de documentoscopia via Link. Até perguntaram se já existe tudo. Óbvio que tem aí uns tradeof pra gente fazer, né, de autoindicação, de segurança, porque é porta para upload, como isso fica na arquitetura que não tem um meio que um bloqueio de arquitetura para biometria via, quanto mais desse outro novo, mas importante saber que eles já estão ventilando essa possibilidade aí para facilitar o agente conversacional.

**Gustavo Akira Uekita:** Daqui a pouquinho a gente vai ter que fazer um MCP para esses agentes.

**Luiz Morais:** Pode crer.

**Gustavo Akira Uekita:** A gente provavelmente vai ter que fazer uns MCPs para esses agentes,

**Luiz Morais:** He.

**Gustavo Akira Uekita:** tá pessoal? Mais uma camada de entrada em trecho, mas aí é detalhe. Mas beleza, pessoal. Mais algum ponto?

  
  

### **01:17:58**

  

**Gustavo Akira Uekita:** Mais alguma dúv?

**Gabriel Da Costa Alves Junior:** Não, só parabenizar aí, pessoal.

**Samuel Cezar Da Silva Chagas:** Não,

**Gabriel Da Costa Alves Junior:** Bastante coisa

**Samuel Cezar Da Silva Chagas:** muita coisa, hein? Nov aí.

**Gabriel Da Costa Alves Junior:** legal.

**Samuel Cezar Da Silva Chagas:** Legal

**Gustavo Akira Uekita:** Ah, e o lembrando, os eventos do segment só existem na nova esteira,

**Samuel Cezar Da Silva Chagas:** mesmo.

**Gustavo Akira Uekita:** então o mix panel só vai ser um retrato da nova esteira de auto equity. Se essa fors, vocês podem ver pelo mixpanel.

**Gabriel Da Costa Alves Junior:** É

**Samuel Cezar Da Silva Chagas:** Boa.

**Gabriel Da Costa Alves Junior:** também.

**Gustavo Akira Uekita:** Boa. Fechou, pessoal.

**Samuel Cezar Da Silva Chagas:** Show.

**Gustavo Akira Uekita:** Valeu, um bom dia,

**Luiz Morais:** Valeu,

**Gabriel Da Costa Alves Junior:** Olha,

**Luiz Morais:** pessoal.

**Gabriel Da Costa Alves Junior:** pessoal,

**Gustavo Akira Uekita:** bom trabalho.

**Gabriel Da Costa Alves Junior:** muito obrigado,

**Samuel Cezar Da Silva Chagas:** Valeu demais,

**Gabriel Da Costa Alves Junior:** viu?

**Luiz Morais:** Valeu.

**Samuel Cezar Da Silva Chagas:** pessoal. Top demais.

  
  

### **A transcrição foi encerrada após 01:18:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
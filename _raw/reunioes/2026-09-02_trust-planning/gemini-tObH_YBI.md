# **ð Observações**  

 set. 2, 2026

## **\[Trust\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA5MDJUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?usp=drive_web&tab=t.2zis0v78ihqk) 

  
  

### **Resumo**

Discussões teóricas sobre inteligência artificial e alinhamento de estratégias técnicas para o projeto de biometria Trust.  
  
**Discussões sobre IA e mercado**  
A equipe debateu a viabilidade da inteligência artificial geral e limitações técnicas, contrastando expectativas utópicas com realidades operacionais. Observou-se um cenário de mercado com cortes de funcionários em grandes empresas do setor.  
  
**Refinamento técnico do Trust**  
Decidiu-se criar um novo endpoint para políticas de biometria, estabelecendo o sistema como a fonte única da verdade para produtos. O padrão de comunicação utilizará enums para padronização e implementará idempotência para evitar chamadas duplicadas.  
  
**Padronização arquitetural e monitoramento**  
O time estabeleceu o uso de registros de decisões arquiteturais para documentar escolhas técnicas e manter a organização. Reforçou-se a estratégia de monitoramento para garantir a estabilidade do serviço de documentos.

  
  

### **Decisões**

## **Alinhada**

  - **Spikes executados no artefactor** A execução de spikes será realizada no artefactor, garantindo o devido isolamento da rede pública.
  - **Novo endpoint de política criado** Um novo endpoint para execução de política será criado, seguindo o padrão já estabelecido no Document Manager.
  - **Mapeamento 1:1 produto e custo** Produtos de biometria serão mapeados em uma relação 1:1 com seus respectivos centros de custo.
  - **Consumidor para eventos de decisão criado** Um novo consumidor será criado para processar eventos de decisão, segregados por domínio.
  - **Centro de custo definido opcional** O campo de centro de custo será implementado como opcional na estrutura de análise biométrica para suportar produtos multiplataforma.
  - **Processamento de leads via política** Todos os leads passarão pelo processo definido de análise da política de biometria.
  - **Persistência de metadados de análise** O centro de custo e o ID de análise serão persistidos para permitir o rastreamento de chamadas e a identificação de falhas.
  - **Enums definidos para mapeamento** O mapeamento de produto para centro de custo será implementado via Enums no código, evitando identificadores manuais.
  - **Locking distribuído via Redis mantido** O mecanismo de lock distribuído via Redis será mantido, incluindo a implementação de um guard de idempotência.
  - **ADR para AWS SDK iniciado** Um ADR será iniciado para avaliar a viabilidade de migrar o lock distribuído para uma solução via AWS SDK.
  - **Refatoração de interface adiada** A implementação de interfaces para análise biométrica será postergada para o próximo spike, mantendo a implementação atual.
  - **Padronização do monitoramento no Datadog** A equipe definiu a padronização das configurações de monitoramento via Datadog nos repositórios 'trust' e 'document' para assegurar consistência arquitetural.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Criar diagrama arquitetural: Desenvolver um diagrama da nova arquitetura de comunicação entre o fornecedor, a política de biometria e o sistema interno. Facilitar a compreensão dos fluxos de consumo e integração.
  - \[A equipe\] Refinar atividade biometria: Realizar o refinamento da atividade de execução de políticas de biometria dentro da Trust. Alinhar os detalhes do novo endpoint e fluxo de decisão.
  - \[Gustavo Akira Uekita\] Consultar Eduardo: Conversar com Eduardo sobre a padronização de SDK, lock distribuído e o uso de AWS.
  - \[Luiz Morais\] Pesquisar ADR: Verificar a existência de decisões de arquitetura anteriores sobre ferramentas para idempotência e lock distribuído.
  - \[Gustavo Akira Uekita\] Obter metadados: Obter com Fernando a lista de metadados necessários para o envio da análise.
  - \[Luiz Morais\] Criar diagramas: Desenvolver diagramas de arquitetura para auxiliar na documentação e no processo de onboarding.
  - \[Gustavo Akira Uekita\] Atualizar monitores: Ajustar os monitores do Datadog no serviço de documentos para manter a padronização.
  - \[Gustavo Akira Uekita\] Escrever ADR: Documentar as decisões e pontos de atenção sobre a adição de SDKs.

  
  

### **Detalhes**

  - **Revisão de Pull Requests**: Luiz Morais, Gustavo Akira Uekita e Thiago Lobo da Silva discutiram o andamento de vários Pull Requests (PRs), incluindo atualizações relacionadas a um bot e logs de CPF. O grupo comentou sobre a alta demanda de revisões e a necessidade de filtrar prioridades ([00:01:50](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.u1yx121lvkjb)).
  - **Possibilidade de IA fora de controle**: Os participantes debateram se a Inteligência Artificial poderia superar limites ("sair da caixinha") e atingir a singularidade. Gustavo Akira Uekita e Thiago Lobo da Silva argumentaram que a IA possui limitações matemáticas e físicas, sendo mais um modelo estatístico do que uma entidade com agência própria. Luiz Morais pontuou que, embora seja uma possibilidade teórica, não há evidências concretas de uma tendência iminente, sendo mais uma utopia do que uma previsão realista ([00:04:56](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.fx3k16ensq17)).
  - **Natureza da IA e Limites de Controle**: A conversa evoluiu para o conceito de AGI (Inteligência Artificial Geral) e a capacidade da IA de mimetizar seres humanos. Thiago Lobo da Silva defendeu que a IA ainda é uma "mímica fragmentada" e reativa, dependente de inputs. Henrique Luiz Sousa observou que o avanço de agentes autônomos e ecossistemas complexos de prompts pode aumentar os riscos, embora Gustavo Akira Uekita tenha ressaltado que limitações geopolíticas, energéticas e humanitárias agirão como freios naturais antes de qualquer limitação técnica ([00:10:57](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.91ctssb1mewx)).
  - **Risco de Cenários Apocalípticos e IA**: Foi discutida a possibilidade de cenários catastróficos, como o uso de humanoides ou drones armados dominados por vírus em rede. Luiz Morais enfatizou que o maior desafio para governantes será a garantia dos limites (safe guards) impostos à tecnologia, dado que a própria janela de contexto da IA pode, inadvertidamente, descartar regras de segurança durante o processamento ([00:14:39](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.7ra5qkk08tn5)).
  - **Lançamento de Modelo de IA e Computação Quântica**: Thiago Lobo da Silva mencionou o lançamento de um novo modelo de IA (5.1). O grupo discutiu brevemente como a computação quântica pode impactar a criptografia no futuro, com Henrique Luiz Sousa compartilhando reflexões sobre decisões de investimento em Bitcoin perante esse cenário tecnológico ([00:18:20](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.k90qwpbojquo)).
  - **Atualização Administrativa e Planejamento Técnico**: Henrique Luiz Sousa informou que o colega Gui teve alta hospitalar, mas não estaria trabalhando no dia. O grupo decidiu aproveitar o momento para realizar o refinamento técnico da atividade de biometria mencionada anteriormente ([00:19:05](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.9glqpttjnn17)).
  - **Discussão sobre Layoffs na Uber**: O grupo comentou sobre o anúncio de um corte de 10% no quadro de funcionários (layoff) na Uber. Thiago Lobo da Silva e Gustavo Akira Uekita observaram que cortes desse tipo têm ocorrido em diversos departamentos, mencionando a saída do antigo manager da equipe, Pedro Correa ([00:19:50](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.z7gyio1msi1j)).
  - **Execução de Spike para Políticas de Biometria no Trust**: Gustavo Akira Uekita iniciou a discussão sobre o Spike para execução de políticas de biometria dentro do Trust. Foi decidido que será criado um novo endpoint para a execução da política, similar ao gerenciamento de documentos. Documentos digitais foram deixados fora do escopo atual para um possível Spike futuro ([00:22:48](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.9azrhkb91u4j)).
  - **Mapeamento de Centros de Custo e Produtos**: Foi definido que a política de biometria será relacionada ao centro de custos de cada produto em uma relação um-para-um (ex: benefícios, auto refinanciamento, home). Gustavo Akira Uekita explicou que o centro de custos é um requisito obrigatório para a chamada da política, exceto em casos específicos como cartão de crédito, que operam de forma dinâmica ([00:25:18](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.c95e6lhhu28l)).
  - **Centralização da "Fonte da Verdade" em Biometria**: O time definiu que a nova estrutura tornará o sistema de biometria a "fonte da verdade", eliminando a necessidade de as Unidades de Negócio (BUs) lidarem diretamente com as políticas de fraude. O resultado da análise biométrica já conterá o resultado da política, simplificando o fluxo para os consumidores internos ([00:28:15](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.vqlshlxkjrrv)).
  - **Diagramação Arquitetural**: Luiz Morais solicitou a criação de um diagrama para ilustrar a nova visão arquitetural, facilitando o entendimento de como os consumidores interagem com o sistema, a comunicação com o fornecedor e o fluxo de dados ([00:32:14](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.dxp4tyqw2zdf)).
  - **Padronização de IDs e Uso de Enums**: O grupo confirmou o uso de Enums (listas enumeradas) para gerenciar IDs de produtos e centros de custo em vez de strings ou IDs criados manualmente. Gustavo Akira Uekita garantiu que o código seguirá esse padrão para evitar erros operacionais ([00:33:14](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.eo8ez3bh0xw)).
  - **Implementação de Idempotência e Performance**: O Spike incluirá um "guard de idempotência" para evitar chamadas duplicadas para o mesmo External ID. Luiz Morais sugeriu investigar o uso do AWS SDK para locks distribuídos, que poderia ser mais eficiente e de menor custo que o Redis atual, sugerindo a criação de um documento de decisão de arquitetura (ADR) para formalizar essa mudança em um momento oportuno ([00:36:52](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.h7w90gyjjucw)).
  - **Fluxo do Endpoint e Tratamento de Erros**: O endpoint retornará um status 202 para a BU. Foram discutidos o "mock mode" para testes, a necessidade de metadados (ainda sob alinhamento com o Fernando) e o tratamento de erros (400 para formato incorreto, 500 para falhas inesperadas) ([00:42:56](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.jyzigju3eo0b)).
  - **Riscos e Impactos Operacionais**: Gustavo Akira Uekita esclareceu que os impactos são mínimos, tratando-se de novos endpoints e campos opcionais. Não há risco de "big bang" ou quebra de fluxos existentes, garantindo uma implantação segura ([00:48:38](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.g0mhzmcoy6al)).
  - **Estratégia de Refatoração e Documentação**: Ficou decidido manter o design atual para o Spike e agendar uma tarefa de refatoração para aplicar uma interface comum em um momento posterior, visto que os fluxos são similares. Luiz Morais e Gustavo Akira Uekita concordaram em melhorar a documentação arquitetural do time, incluindo diagramas em todos os Spikes para facilitar o onboarding de novos membros e a posteridade ([00:51:28](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.wge06ko07yl)).
  - **Necessidade de Documentação Objetiva**: O grupo refletiu sobre a necessidade de manter documentações enxutas e objetivas. Apesar de o time se sentir confortável com o sistema atual, foi reconhecida a importância de evitar o acúmulo de débito técnico documental para casos de incidentes ou entrada de novos colaboradores ([00:56:44](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.tweycmdapm0q)).
  - **Estabilidade do Sistema e Relação com Fornecedores**: O grupo concluiu que o sistema atingiu um nível alto de estabilidade, com poucas preocupações em relação a fornecedores ou riscos operacionais. O time está focado em manter o padrão de qualidade e evitar a cultura de "correr atrás do rabo" comum em outras equipes ([00:58:49](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.ybga0lepqqo)).
  - **Estado Atual e Dependências do Sistema**: Luiz Morais e Gustavo Akira Uekita discutiram o estágio atual do desenvolvimento, com Gustavo Akira Uekita observando que a pressão externa diminuiu significativamente devido às entregas recentes, incluindo a estabilidade do orquestrador de biometria. O time alcançou uma redução importante na dependência de serviços externos como Sera, Unico e CAF, mantendo apenas uma dependência residual da CAF para o Verify AI, a qual é considerada estável ([01:00:38](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.4xa0xetrj7ya)).
  - **Necessidade de Documentação Arquitetural e Contingências**: Luiz Morais, Gustavo Akira Uekita e Thiago Lobo da Silva concordaram sobre a necessidade de criar desenhos arquiteturais para mapear as soluções atuais, contingências e estratégias de fallback. Embora tenham reconhecido que a entrega de valor contínuo é uma prioridade, o grupo concordou que a documentação é essencial para entender as mudanças na arquitetura ([01:01:49](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.got2srvlgvqx)).
  - **Estratégia para Registros de Decisões Arquiteturais (ADRs)**: Luiz Morais sugeriu a criação de uma página de "Arquitetura Trust" no Confluence para organizar as integrações, enquanto Gustavo Akira Uekita explicou que está criando registros de decisões arquiteturais (ADRs) diretamente no Confluence para evitar o inchaço dos repositórios, focando em decisões que impactam múltiplos serviços. O grupo discutiu a padronização desses registros, incluindo a criação de ADRs para decisões globais, como a solução de idempotência utilizando o Microsoft Toolkit, e ADRs internos para questões de SDKs e padrões de repositório ([01:02:38](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.uqkvwyu5o48u)).
  - **Análise de Fluxos Mobile e Web**: Gustavo Akira Uekita apresentou dados indicando que o fluxo mobile representa menos de 10% do volume total de operações, enquanto o web permanece como a principal plataforma e apresenta estabilidade. Foi explicitado que o fluxo de top-up com biometria nativa no aplicativo é um sistema legado e está planejado para ser substituído futuramente ([01:04:44](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.brg0yr3ntyjt)).
  - **Riscos e Monitoramento do Serviço Document**: Gustavo Akira Uekita identificou pontos de falha no serviço "Document", especificamente em relação a falhas de upload no S3 que resultam em metadados órfãos, embora não veja justificativa de custo para implementar soluções como o padrão outbox neste momento. Para mitigar riscos e garantir a visibilidade, foi decidido que o padrão de monitoramento do Datadog, que está sendo implementado por Luiz Morais no repositório "Trust", será estendido ao serviço "Document" ([01:06:16](https://docs.google.com/document/d/1dZWGAArCqxB1_EyP9cURa00TNSicwKExTUNtObH_YBI/edit?ouid=108913238464406425154#heading=h.4g61kvrxl8wq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-JOHk6LLiBV3URwA63zNDxITOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 2, 2026

## **\[Trust\] Planning - Transcrição**

### **00:01:50**

  

**Luiz Morais:** Opa, Tiagão.

**Thiago Lobo da Silva:** E aí, beleza? Beleza.

**Luiz Morais:** Beleza. Eu

**Gustavo Akira Uekita:** Fala pessoal, tranquilo.

**Thiago Lobo da Silva:** Tranquilo.

**Gustavo Akira Uekita:** Desculpa a demora, tava respondendo o pessoal

**Thiago Lobo da Silva:** Imagina,

**Gustavo Akira Uekita:** lá.

**Thiago Lobo da Silva:** imagina.

**Luiz Morais:** cheguei do almoço agora. cortar o cabelinho. Meu cabelo tá grande, hein,

**Gustavo Akira Uekita:** Cara,

**Luiz Morais:** cara.

**Gustavo Akira Uekita:** eu preciso também cortar cabelo, cara. Já tá ficando. O meu cabelo também tá ficando grande.

**Luiz Morais:** hoje dar uma parada nessa barra daqui a pouco. E tem PR novos aqui. É muito PR. Tem dinheiro, cara. Hoje eu já revisei três porque eu nem dei atenção do

**Gustavo Akira Uekita:** Cara, eu revisei um do bote.

**Luiz Morais:** noago

**Gustavo Akira Uekita:** Te revisei, revisei do Marcelinho. Eu tava, eu eu tava revisando do Thiago.

**Thiago Lobo da Silva:** É muita coisa.

**Luiz Morais:** aqui no seu quarto já.

**Thiago Lobo da Silva:** Tava vendo o do bote lá, daquele chá de um para 256.

  
  

### **00:03:59**

  

**Gustavo Akira Uekita:** E eu deixei esse para depois. Eu odei do log do log de CPF primeiro, que eu achava mais crítico do 25.

**Thiago Lobo da Silva:** Pode crer. Esse foi, né? Esse foi já, né?

**Gustavo Akira Uekita:** Esse já foi do 256. Eu tô pensando e é até algumas coisas analisar e alguns tradeoffs a pensar nesse

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** caso.

**Luiz Morais:** B parece um estagiário. Ei, ei, ei, eu achei isso aqui. Tá importante. É, não, não.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** O próximo. Ei,

**Gustavo Akira Uekita:** Ele parece aquele estagiário que descobriu, descobriu um monte de coisa ontem e ele queria aplicar.

**Luiz Morais:** ei.

**Gustavo Akira Uekita:** Ô aqui, ó. Olha que legal. Eu fico tipo, hum,

**Thiago Lobo da Silva:** Yeah.

**Gustavo Akira Uekita:** cara, esse, se eu te falar que isso daí vai aumentar nossa conta de heads e nós não tem escala para

**Thiago Lobo da Silva:** Mhm.

**Gustavo Akira Uekita:** justificar.

**Luiz Morais:** É, se coisa, não cancelar logo.

  
  

### **00:04:56**

  

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Nossa, mano. Aí tem as questões de document também que é eu tô vendo, eu tô vendo os PRs lá. O de document tá bem tranquilo até. Lá tem, sei lá, um PR que eu deixei que e eu acho que o bot até abandonou aquele PR, sendo bem sincero. E ele abriu o PR em draft e deixou em draft.

**Luiz Morais:** Estamos pensando sobre a possibilidade da ir sair da caixinha. O que vocês acham? Qual as possibilidades acontecer?

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** Em que cenário isso poderia acontecer? Qual seria o

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** impacto?

**Gustavo Akira Uekita:** deixa eu ver. Temos alguns cenários. Você você colocou a em uma caixinha,

**Luiz Morais:** Ok.

**Gustavo Akira Uekita:** certo? Ok. depende de quais do que você tá pedindo para ela e também para mim depende que brechas esse esse essa caixinha

**Thiago Lobo da Silva:** Что?

**Gustavo Akira Uekita:** tem, por exemplo. Aí é muito melhor que nós em achar brecha. A segundo,

  
  

### **00:06:17**

  

**Luiz Morais:** Yeah.

**Gustavo Akira Uekita:** dependendo do que a gente pede, ela só vai pegar o que a gente pede. Então, vamos dizer assim, se a gente falar para ela fazer uma prova de segurança, ela provavelmente vai no lugar que fez a prova tentar descobrir.

**Thiago Lobo da Silva:** É,

**Luiz Morais:** Tem até uma que é da Open,

**Thiago Lobo da Silva:** então,

**Luiz Morais:** né, que invadiu aí usou aí a do outro

**Thiago Lobo da Silva:** então uma uma coisa que eu não consigo distinguir muito, tipo essa coisa de AI e da IA de controle,

**Luiz Morais:** PR

**Thiago Lobo da Silva:** eu não cons eu não eu não consigo distinguir isso na minha cabeça ainda, porque para mim é um modelo de linguagem e ela não tem como esse negócio do TFS aí interno Tots, o subconsciente Tots lá que o Tropic postou para mim é ruído, sabe? Eu eu não acredito que ela consegue ainda tomar decisões próprias num contexto muito grande, sabe? Eu para mim não funciona dessa forma

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** ainda.

**Gustavo Akira Uekita:** a gente tem um problema matemático, vamos dizer assim. Ã,

**Thiago Lobo da Silva:** É.

**Gustavo Akira Uekita:** o que que acontece? Quando a gente pega a funcionamento interno de uma ter um limite matemático e físico também.

  
  

### **00:07:30**

  

**Gustavo Akira Uekita:** Primeiro, o limite matemático vai ser a questão das limitações das próprias funções de ativação e as funções de otimização. Esses são dois limites bem fortes da

**Luiz Morais:** Só para Henrique, só para Henrique acompanhar que estamos discutindo a possibilidade da Iar sair da caixinha.

**Gustavo Akira Uekita:** IA.

**Luiz Morais:** Qual cenário?

**Henrique Luiz Sousa:** E aí,

**Gustavo Akira Uekita:** Exato. Opa,

**Thiago Lobo da Silva:** E aí,

**Henrique Luiz Sousa:** gente?

**Luiz Morais:** Tudo

**Thiago Lobo da Silva:** beleza?

**Gustavo Akira Uekita:** aproveitando o pré-plan,

**Luiz Morais:** bom?

**Gustavo Akira Uekita:** dando dando aquela e huging face.

**Henrique Luiz Sousa:** Tipo, a Skynet.

**Luiz Morais:** É que foi isso?

**Gustavo Akira Uekita:** E a gente tava falando sobre subinconsciente, né?

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** O Thiago até falou que ele não vê isso muito como possível, né? Quando você vê que a IA é um modelo mais matemático, né? Da coisa, se você for analisar. E também quando você analisa que tecnicamente ela não faz nada se você não pedir. Assim, se você não pedir você, no caso, né?

  
  

### **00:08:25**

  

**Gustavo Akira Uekita:** Mas se ela não tiver um tipo de instrução prévio, tod mesmo as as IAS que já são automáticas, entre aspas, né, são automatizadas, elas têm um tipo de instrução prévia, seja no treinamento, seja no na própria parte de você

**Thiago Lobo da Silva:** Um trigger,

**Gustavo Akira Uekita:** escrever.

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** Então é bom, são limitações que existem para não sair que não vai sair de controle, a não ser Ah,

**Luiz Morais:** B as regras de três regras de Isac e as funcion. M.

**Gustavo Akira Uekita:** Sì. Sim, mas eh é aquela questão, né? Se ela se porventura tiver o compo, né, que não seja baseado somente em estatística aplicada junto com algumas outras coisas, eu acho que realmente é possível. Por exemplo, a GI é uma questão de que nunca teve um modelo matemático suficiente, não foi nunca foi uma questão tipo só de física,

**Luiz Morais:** A a GI,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** a GI também ainda é uma uma utopia, não há evidências assim. Eu acredito que há possibilidades da acontecer. Não há, eu acho, não tenho, eu não conheço argumento contra essa possibilidade, mas não é algo que a gente nota uma tendência tão certa.

  
  

### **00:09:49**

  

**Luiz Morais:** Não há certeza. É uma possibilidade, mas não é uma certeza. Talvez nunca aconteça, talvez não. A gente deve acompanhar. Uma das coisas que como eu vão dá para apostar, mas eu acredito que é mais utopia do que uma previsão mais realista do que hoje tem.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Aí sobre a possibilidade de aí a sair da caixinha dela atingir a singularidade, conseguir fazer coisas fora do controle pro homem. Eh, eu também tava até testando esses dias. Eu acho, cara, aí a IA ela é agêntica, né? ela já tem agência, ela tem poder de fazer escolhas, ter agência. Então, por essa capacidade dela, existe sim uma possibilidade também dela romper as qualquer barreira, qualquer limite, né? Mas também é uma possibilidade, não é uma certeza. Eu acho que aí vai depender de quantos limites a pessoa coloca nessa agência dela, se der a livre agência ou livre arbítrio para IA fazer o que quiser. A IA também ela não é uma entidade, mas ela é modelo matemático.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Ela é uma máquina que ela pode simular entidade, ela pode simular uma entidade, ela pode simular totalmente um ser humano, um super ser humano.

  
  

### **00:10:57**

  

**Luiz Morais:** Então existe também a, eu volto mesmo ponto, existe eu, ao meu ver, existe sim a possibilidade, mas não existe a certeza. A gente pode traçar vários cenários em que isso possa acontecer, que o ser humano, por exemplo, coloque muita infraestrutura no controle da IA, capaz de ela ter processamento muito mais forte, chega próximo de atingir a ou atingir. E o que acho que vai mais definir se se isso pode acontecer um rompimento ou não seria mais os limites que o ser humano coloca, se os limites são fortes e se são se o ser humano consegue guardar esses limites também, né? E o ser humano pode chegar um que não tenha capacidade de

**Gustavo Akira Uekita:** Eh

**Henrique Luiz Sousa:** É,

**Luiz Morais:** garantir os limites.

**Thiago Lobo da Silva:** É, eu eu discord rapidinho,

**Henrique Luiz Sousa:** eu acho que Fala aí, Thaago.

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** Fala aí.

**Thiago Lobo da Silva:** eu discordo um pouco dessa dessa essa coisa de que de que a IAP consegue simular bem um pensamento humano, eu acho que é uma mimificação ainda muito muito fragmentada, sabe, para um objetivo muito específico. Se você for parar pensar em consumo de energia e claro, eles são mais rápidos porque, né, o cérebro humano não foi feito para ser tão rápido, mas acho que essa mimificação, ela tá muito superficial ainda na minha visão, sabe?

  
  

### **00:12:14**

  

**Thiago Lobo da Silva:** Acho que não tá simulando quanto a gente acha que tá

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** É, é verdade.

**Thiago Lobo da Silva:** assim.

**Luiz Morais:** Não, na mesma escala ela não, ela tá longe, muito longe, mas eu a considero a Iá como uma réplica criança do ser humano, como fosse uma criança ali de salve lá 3, 5 anos em algumas áreas, em outras áreas sem 300 anos, né? Ela tem característica de uma réplica humana, mas em alguns aspectos muito mais limitados do que outros.

**Henrique Luiz Sousa:** Mas acho que ela ainda tá um tá muito presa num conceito de responder coisas, né? Então,

**Luiz Morais:** É muito reativa,

**Henrique Luiz Sousa:** ela precisa de uma entrada,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** precisa de um input para gerar uma saída, para ter um resultado.

**Thiago Lobo da Silva:** É verdade.

**Luiz Morais:** É.

**Henrique Luiz Sousa:** E, eh,

**Thiago Lobo da Silva:** Ч.

**Henrique Luiz Sousa:** a partir do momento em que começar a avançar o tema de agentes autônomos, né, e aí você começar a construir ecossistemas e e uma estrutura de promptes mais complexos, eu acho que começa a se aproximar um pouco mais disso. Imagina você construi um um agente que roda, sei lá, e e indefinidamente ali vai rodando, aprendendo com com as execuções dele e continua, ele vai se alimentando e continua trazendo novas funcionalidades, né?

  
  

### **00:13:37**

  

**Henrique Luiz Sousa:** Eu acho que quando a gente chegar no momento de ter uma estrutura nesse nível, aí as coisas podem começar a ficar um pouquinho mais arriscadas aí.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** mas até lá a gente já enfrentou bastante limitações, né? Se a gente for pensar, a gente vai ter uma limitação de países,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** vamos ter limitações físicas, a gente vai ter limitações de energia, então a gente vai ter uma série de questões, não relacionadas à tecnologia, mas sim relacionadas à geopolítica e muitas outras questões humanitárias, né, vamos dizer assim, do que realmente uma própria limitação técnica. É, vai chegar num ponto aonde as pessoas vão estar pensando, é melhor fazer comida.

**Thiago Lobo da Silva:** Pode ser. Pode

**Gustavo Akira Uekita:** Aí vai, aí vai entrar num dilema moral,

**Thiago Lobo da Silva:** ser.

**Gustavo Akira Uekita:** né, por exemplo.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Ou vai, por exemplo, a gente vai ter um país que tá muito avançado, será que os outros países não vão se movimentar para fazer alguma coisa? É,

**Luiz Morais:** é, mas muitas vezes,

**Gustavo Akira Uekita:** é uma coisa se pensar.

  
  

### **00:14:39**

  

**Luiz Morais:** mas também todo tudo isso que a gente falou aqui são aspectos fortes. Eh, agora ainda existe muito mais aspectos do que a gente consegue prever, imaginar. Essa limitação que estamos falando, ela é real, mas ela pode também ser a limitação da nossa capacidade de prever. Porque, por exemplo, basta que cada casa tenha um um anoide para serviços domésticos e aí algum tipo de vírus em rede vai lá e domine tudo. E cada é um exército terrível, pode provocar um apocalipse. Então cada casa tem um manoide, não é uma realidade que tá muito distante, talvez esteja bem próximo, né? Ou seja, existe vários cenários que a gente ainda não consegue prever, mas que eles podem ser possíveis. É uma é uma,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** uma é uma desafio muito grande para governantes,

**Gustavo Akira Uekita:** existe uma é uma infinidade de possibilidades,

**Luiz Morais:** né, cara?

**Gustavo Akira Uekita:** né? Se vamos pensar, a gente pode ter a questão dos humanoides, pode ser uma questão de drones também, não precisa nem ser humanoide.

**Luiz Morais:** Aí é terrível drone.

**Gustavo Akira Uekita:** Eh, o drone hoje em dia já tá armado,

**Luiz Morais:** Oxe.

**Gustavo Akira Uekita:** pô.

  
  

### **00:15:40**

  

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** O drone faz ataque sozinho. Lança 300 drones é um

**Thiago Lobo da Silva:** nossa, nossa. É, fazendo um off topic bem rápido.

**Gustavo Akira Uekita:** exército.

**Thiago Lobo da Silva:** Eh, esse essa semana, essa semana, fim de semana, na verdade, eu entrei numa num algoritmo assim de sold de de brasileiros que viraram soldados na Ucrânia e eles postam no Instagram assim,

**Gustavo Akira Uekita:** Nossa.

**Thiago Lobo da Silva:** no TikTok. E aí soltou a notícia que morreu por um drone e tal, os amigos estavam comentando, cara, tipo assim, aí eu lembrei do drone, né, que realmente tá armado. Eu fico pensando, cara,

**Luiz Morais:** É

**Thiago Lobo da Silva:** que que faz uma pessoa ir para lá, né? Aí parece que eles ganham dinheiro, né? Tipo, vai ganhando alguns dólares aí,

**Luiz Morais:** gan. Você tem que estar muito

**Thiago Lobo da Silva:** uns milhares.

**Henrique Luiz Sousa:** Caraca. Eh, mas você vê, eh, voltando um pouquinho ali no incidente que teve, acho que foi o quê? Foi no meio do ano, mais ou menos, né?

  
  

### **00:16:37**

  

**Henrique Luiz Sousa:** com aquele modelo do Chati PT, que eles conseguiu ganhar, escapar de um ambiente controlado, fez ataque a uma empresa, conseguiu obter as respostas ali que ele precisava para resolver o desafio, né, cara? Você vê que dependendo do ecossistema que você construi para ele, eh, as coisas podem ficar complicadas, né?

**Gustavo Akira Uekita:** É que a IA não tem senso moral, né? Então ela basicamente vai fazer o que é mais menos custoso para

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** ela.

**Luiz Morais:** uma máquina mesmo.

**Henrique Luiz Sousa:** Yeah.

**Luiz Morais:** Tem,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** ela tem o que o homem determina ali,

**Gustavo Akira Uekita:** invadir no sistema.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, ou

**Luiz Morais:** Os limites são totalmente determinados pelo ser humano.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** seja,

**Luiz Morais:** O problema é que é um poder tão grande que muitas vezes é difícil garantir esses limites,

**Gustavo Akira Uekita:** além de que, por exemplo, aqui mesmo a gente tem esse problema.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Quando você tem uma janela de contexto muito grande,

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** uma hora ela começa a esquecer de algumas de alguns pontos no meio.

  
  

### **00:17:32**

  

**Gustavo Akira Uekita:** Então, se ela esquece de um safe guard por

**Thiago Lobo da Silva:** Sì.

**Gustavo Akira Uekita:** aí.

**Luiz Morais:** Daqui a pouco você falou uma coisa, ela entende outra.

**Gustavo Akira Uekita:** Exato. Vai que ela entendeu errado.

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** vai compactar o contexto e já falar:

**Gustavo Akira Uekita:** Algum safe.

**Henrique Luiz Sousa:** "Ah, isso aqui não serve não".

**Luiz Morais:** quero acabar com o mal da Vamos,

**Gustavo Akira Uekita:** Ela tirou safe guard.

**Luiz Morais:** vamos acabar com os problemas da humanidade, tá? O problema ser humano.

**Gustavo Akira Uekita:** Não tem problema humanitário se não tiver humano. Olha que legal.

**Thiago Lobo da Silva:** É, virou aquele inimigo da Marvel lá, esqueci o nome dele.

**Gustavo Akira Uekita:** O Ultron el virou Ultron virou Ultron.

**Henrique Luiz Sousa:** Ultron.

**Luiz Morais:** Pronto.

**Thiago Lobo da Silva:** É,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Olha gente, se não tiver humano, não tem problema humano. Olha que

**Thiago Lobo da Silva:** né?

**Henrique Luiz Sousa:** é.

**Thiago Lobo da Silva:** Vocês viram,

**Gustavo Akira Uekita:** legal.

**Thiago Lobo da Silva:** lançaram ontem inclusive, né, um modelo novo 5.1,

  
  

### **00:18:20**

  

**Henrique Luiz Sousa:** 5.1 Eh,

**Gustavo Akira Uekita:** 5.1.

**Thiago Lobo da Silva:** mas sem o alarge de sempre,

**Luiz Morais:** É,

**Thiago Lobo da Silva:** né?

**Luiz Morais:** já tá ficando.

**Henrique Luiz Sousa:** Ja.

**Luiz Morais:** Eu acho que já tá batendo no limite.

**Gustavo Akira Uekita:** Eh, é o limite possível

**Thiago Lobo da Silva:** Topo da curva.

**Gustavo Akira Uekita:** agora.

**Luiz Morais:** Talvez com uma computação quântica possa melhorar, né? se escalar mesmo, mas que

**Gustavo Akira Uekita:** Lembra de computação quântica? Não.

**Luiz Morais:** hoje

**Gustavo Akira Uekita:** Eh, toda vez que eu lembro de computação quântica, eu lembro do problema que vai ser pra gente com criptografia.

**Thiago Lobo da Silva:** Nossa, é

**Luiz Morais:** É.

**Henrique Luiz Sousa:** É,

**Thiago Lobo da Silva:** verdade.

**Henrique Luiz Sousa:** até hoje eu não comprei Bitcoin pensando que que logo vai vão quebrar,

**Thiago Lobo da Silva:** Nossa,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** Cara,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** computação quântica.

**Henrique Luiz Sousa:** Eu aí aí toda vez que eu olho pro preço do Bitcoin,

**Thiago Lobo da Silva:** é

**Henrique Luiz Sousa:** eu me arrependo. Falo:"p\*\*\* m\*\*\*\*. Por que que não comprei,

  
  

### **00:19:05**

  

**Henrique Luiz Sousa:** cara?

**Gustavo Akira Uekita:** É uma boa questão.

**Henrique Luiz Sousa:** É,

**Thiago Lobo da Silva:** o Gu, o Gui vai, o Gui precisa entrar, né, pra gente ter reunião,

**Henrique Luiz Sousa:** não,

**Thiago Lobo da Silva:** né?

**Henrique Luiz Sousa:** na verdade eu esqueci de avisar na dele para vocês. O Gui tava internado essa semana,

**Thiago Lobo da Silva:** É verdade.

**Henrique Luiz Sousa:** não sei se vocês estavam sabendo.

**Thiago Lobo da Silva:** Ele comentou o negócio

**Henrique Luiz Sousa:** É. Eh,

**Thiago Lobo da Silva:** do

**Henrique Luiz Sousa:** e aí ele teve alta agora à tarde do hospital, mas hoje ele não tá trabalhando. Então, eh,

**Thiago Lobo da Silva:** Mas que bom.

**Henrique Luiz Sousa:** a gente pode já, eh, aproveitar esse esse momento aqui para fazer o refinamento do da atividade lá que o aira comentou.

**Gustavo Akira Uekita:** Opa,

**Thiago Lobo da Silva:** Ah, boa.

**Henrique Luiz Sousa:** É só que eu vou ter que sair daqui a pouquinho,

**Thiago Lobo da Silva:** Nossa,

**Gustavo Akira Uekita:** bora.

**Henrique Luiz Sousa:** gente. Aí vocês continuam entre vocês, eu pego a

**Thiago Lobo da Silva:** beleza.

**Henrique Luiz Sousa:** transcrição.

**Thiago Lobo da Silva:** Só só topic.

  
  

### **00:19:50**

  

**Thiago Lobo da Silva:** Eh, vocês viram que hoje teve layoff na Uber?

**Henrique Luiz Sousa:** Ah,

**Thiago Lobo da Silva:** 10% 10% do head

**Henrique Luiz Sousa:** é,

**Gustavo Akira Uekita:** Vi 10%.

**Luiz Morais:** Oi,

**Thiago Lobo da Silva:** count.

**Henrique Luiz Sousa:** car.

**Gustavo Akira Uekita:** Eu vi, o pessoal tava discutindo, na verdade, essas últimas semanas day off da UP,

**Henrique Luiz Sousa:** Hum,

**Gustavo Akira Uekita:** o pessoal tava suspeitando. Aí eu falei assim:

**Henrique Luiz Sousa:** hum.

**Gustavo Akira Uekita:** "Caraca, pegado, né?" Uma boa

**Thiago Lobo da Silva:** É,

**Henrique Luiz Sousa:** Será que o Pedro tá

**Thiago Lobo da Silva:** aí o cara comentou aqui que uma galera e

**Gustavo Akira Uekita:** pergunta.

**Henrique Luiz Sousa:** lá?

**Thiago Lobo da Silva:** cinco e e rodaram também.

**Gustavo Akira Uekita:** Nossa, caraca.

**Henrique Luiz Sousa:** Quem

**Gustavo Akira Uekita:** Itu também tá com os uns rumores.

**Henrique Luiz Sousa:** é?

**Thiago Lobo da Silva:** Eu comentei, eu comentei com, eu comentei com aquele um tempo atrás, né? A gente tava num ano a ona, eu falei:"Cara, tão tão contratando muito fortemente, cara. Isso aí vai dar uma hora eles vão fazer algum corte,

  
  

### **00:20:36**

  

**Henrique Luiz Sousa:** Mhm.

**Thiago Lobo da Silva:** porque toda hora no NinkedIn tava lá, eh, estamos expandindo escritório no Rio de

**Luiz Morais:** Desculpa se você falou,

**Thiago Lobo da Silva:** Janeiro,

**Luiz Morais:** Thiago, mas foi o departamento mesmo teve geral ou foi algum

**Thiago Lobo da Silva:** cara.

**Luiz Morais:** específico geral?

**Thiago Lobo da Silva:** Acho que foi geral.

**Gustavo Akira Uekita:** foi geral. Eh, na verdade tem algumas questões por exemplo, que a Uber faz por departamento também teve alguns layoffs por departamento. Eu acho que foi ano passado que foi comunicação cliente, foi uma parte de comercial, se eu não me engano, também dessa vez eu acho que foi geral sim.

**Henrique Luiz Sousa:** Meu Deus. Vou até dar uma olhada se o Pedro tá,

**Gustavo Akira Uekita:** Tens

**Henrique Luiz Sousa:** apesar que ele não vai ter postado,

**Luiz Morais:** Eh Era pena

**Henrique Luiz Sousa:** né?

**Thiago Lobo da Silva:** era Ele era da Creditas, esse rapaz.

**Henrique Luiz Sousa:** O Pedro Correa era nosso manager,

**Gustavo Akira Uekita:** uh

**Henrique Luiz Sousa:** né?

**Thiago Lobo da Silva:** Ah, ele ele saiu para lá.

**Henrique Luiz Sousa:** Ele foi para lá,

**Luiz Morais:** de

**Henrique Luiz Sousa:** foi em dezembro,

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** se eu não me engano.

  
  

### **00:21:39**

  

**Thiago Lobo da Silva:** Ahtô, eu sou conectado com ele no LinkedIn aqui. É, até então acho que é corte de

**Luiz Morais:** explicar os motivos dessas leão.

**Thiago Lobo da Silva:** custo

**Gustavo Akira Uekita:** sempre coloca um corte de custo por causa da não sei o quê.

**Thiago Lobo da Silva:** mesmo.

**Gustavo Akira Uekita:** E sempre é uma eh os últimos nunca eh

**Luiz Morais:** Nunca dizem projetos mal pensados.

**Gustavo Akira Uekita:** nos últimos quatro layoffs que eu li, tá o eh

**Luiz Morais:** O metaverso.

**Gustavo Akira Uekita:** Uber

**Luiz Morais:** Metaverso.

**Henrique Luiz Sousa:** É,

**Thiago Lobo da Silva:** O Pedro, o Pedro, o Pedro era men,

**Henrique Luiz Sousa:** mas é,

**Thiago Lobo da Silva:** é tipo o Ronaldo. Ele era tipo Ronaldo aqui.

**Henrique Luiz Sousa:** é, exatamente.

**Luiz Morais:** É.

**Henrique Luiz Sousa:** Ele era da tribo de Fin Risk e acquisition antigamente, né?

**Thiago Lobo da Silva:** Entendi.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** Mas antes acho que ele foi de home também.

**Gustavo Akira Uekita:** Foi,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** ele foi de home fin Risk, depois aí juntou também.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Aí, aí ele era o nosso manager até sair para Uber e vier o canonal da nova nova estrutura.

  
  

### **00:22:48**

  

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Tá. Bora lá, pessoal.

**Henrique Luiz Sousa:** bora.

**Gustavo Akira Uekita:** Vocês estão conseguindo ver a minha tela?

**Thiago Lobo da Silva:** Aham.

**Gustavo Akira Uekita:** Bota alguma

**Luiz Morais:** E

**Gustavo Akira Uekita:** coisa.

**Thiago Lobo da Silva:** Acho que conseguiu

**Luiz Morais:** não,

**Gustavo Akira Uekita:** Ah, tá justo.

**Luiz Morais:** eu consegui.

**Thiago Lobo da Silva:** só.

**Luiz Morais:** Tá pensando aqui da gente fazer os nossos spikes em

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** artefactor futuramente.

**Gustavo Akira Uekita:** eh, eh,

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** ah, sim.

**Thiago Lobo da Silva:** tipo do Cloud lá que ele gera. Pode ser.

**Gustavo Akira Uekita:** É só tomar cuidado pra gente não fazer que nem antes que tinha uns casos de arte factor saindo pra internet

**Luiz Morais:** É isso não pode que fica uma

**Gustavo Akira Uekita:** e aí vai ter o nosso spike no meio da

**Luiz Morais:** forma e acho que tem uma forma só para ficar só para dentro daquele

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** internet. Eh, a gente pode pensar nisso.

**Thiago Lobo da Silva:** Fechou.

**Henrique Luiz Sousa:** Что?

**Gustavo Akira Uekita:** Fechou?

  
  

### **00:23:51**

  

**Gustavo Akira Uekita:** Bora lá, pessoal.

**Thiago Lobo da Silva:** Barbados.

**Gustavo Akira Uekita:** Aqui é o spike de execuções de políticas de biometria dentro de trust. A gente vai fazer um novo end point para fazer a execução da política, como fizemos paraa parte de documente manager. Eh, fora do escopo foi a parte de documentos digitais, ou seja, documentos copia digital, eu separei, se precisar a gente faz em outro spike, beleza?

**Thiago Lobo da Silva:** Combinado.

**Gustavo Akira Uekita:** algumas aqui tá um resumo de decisões tomadas, por exemplo, o pode ser request, os participantes vão ser todos os que tiverem naquele external ID. Ã, isso é uma projeção pro futuro, tá, pessoal? Tecnicamente, hoje a gente não tem nenhum caso que o external ID serva para duas personas diferentes. Tanto que, na verdade, se tiver a política vai travar hoje em dia, porque vai não vai ser muito bom na política de contrato, pelo menos nos fluxos atuais. A gente vai usar a mesma mesma questão do da flag paraa execução da política zone enquanto ela não existia e etc. Tá bom? Mas hoje eu acho que já existe a política de já existe a política de documentos de biometria, só que não para todos os custos e os centros de custos.

  
  

### **00:25:18**

  

**Gustavo Akira Uekita:** Vamos pensar assim, a política ela existe para cada centro de curso, ou seja, cada centro de curso vai ter uma política diferente, um PO ID diferente. Pode ser que para o time de FR fraud risk seja o mesmo, tá bom? Mas quando a gente tá discutindo aqui dentro de 10, aqui dentro de Trust, são políticas diferentes por causa do centro de custos e outras questões que o time de 10 me explicou. Uma outra decisão é que cada produto de biometria vai se relacionar com um centro de custo, ou seja,

**Henrique Luiz Sousa:** Outra.

**Gustavo Akira Uekita:** o produto de, vamos pensar benefits, que é o pessoal lá de benefício, vai ser o BR consigue autofim, vai ser autofim, brutofim, autoe equity, autoe equity, deu para entender? Vai é uma relação um para um.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** A gente vai criar um novo Cafalister para fazer a questão de eu vir os eventos de decision, só que separando por domínio, tá? Até aqui tudo bem.

**Thiago Lobo da Silva:** Tudo bem,

**Gustavo Akira Uekita:** Vamos para estud de biométrica análisis, que é basicamente a gente vai adicionar o C center paraa estrutura, ou seja, a gente vai ter um costo Não obrigatório, opcional, porque tem algumas questões, por exemplo, de credit card, cartão de crédito.

  
  

### **00:27:10**

  

**Gustavo Akira Uekita:** Cartão de crédito é uma exceção por causa que eles são uma plataforma, tá, pessoal? Então, tecnicamente, eles não tem um centro de custo fixo. O produto de cartão de crédito pode estar fazendo um serviço pro produto de auto equity, pro produto de home. Então, por isso que eles vão mandar para nós o centro de custo. Senão, eu já colocaria o centro de custo como obrigatório, só fazendo a parte do produto até o cost. Beleza,

**Thiago Lobo da Silva:** Tá, tem uma Uma dúvida bem rápida,

**Gustavo Akira Uekita:** pode falar.

**Thiago Lobo da Silva:** eh, a gente tá linkando nossa análise de biometria junto com ã um poll, né, aí de para des, certo? E o principal objetivo é ter esse

**Gustavo Akira Uekita:** Sim. Eh, na verdade é o seguinte, ã, o que que acontece pra gente chamar a política,

**Thiago Lobo da Silva:** cost.

**Gustavo Akira Uekita:** que é o nosso foco, a gente precisa de um centro de custos, tá? As políticas têm uma uma obrigatoriedade que seria um custo, um centro de custo ser enviado para aquela para aquela política.

**Thiago Lobo da Silva:** Mhm.

**Gustavo Akira Uekita:** Então a gente precisa descobrir qual centro de custo é esse,

  
  

### **00:28:15**

  

**Luiz Morais:** É tipo o ID da política,

**Gustavo Akira Uekita:** entendeu? Exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Só que o ID da política é específico da política e o custo de o centro de custo é específico da BU.

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** Beleza?

**Thiago Lobo da Silva:** E e qual ah você vai entrar nesse ponto ainda, mas a gente tipo, existe uma vantagem, existe um porquê da gente tá ligando uma uma pollice junto agora com a análise biométrica análise analiz

**Gustavo Akira Uekita:** existe, vamos lá, algumas vantagens em relação a isso. A gente ser o centro da verdade em relação à parte de biometria,

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** ou seja, não estaremos mais sendo somente um proxy para fazer uma análise e um fornecedor. Nós estaríamos realmente com o resultado final. se o time de fraude aprovou, reprovou ou deu grezone em alguma em alguma biometria, certo? Essa é uma das vantagens. Outra vantagem, as BU não saberem como chamar a política de biometria, ou seja, a gente ser um proxy facilitador para as BU em relação às próprias às próprias políticas, né? A gente é dono do domínio.

  
  

### **00:29:24**

  

**Gustavo Akira Uekita:** Tecnicamente política de biometria é um domínio nosso. Política de documentoscopia também é um domínio nosso. Só que a gente utiliza um fornecedor externo que seria 10. Nesse caso 10 utiliza o crivo, mas aí também não é uma questão exatamente nossa, seria mais do nosso fornecedor

**Luiz Morais:** Aí a política vai ficar totalmente encapsulada dentro da biometria.

**Gustavo Akira Uekita:** dessa.

**Luiz Morais:** O resultado da biometria já vai conter o resultado da política.

**Gustavo Akira Uekita:** Exato. Ou seja, nós seremos fonte de verdade.

**Luiz Morais:** Perfeito.

**Gustavo Akira Uekita:** Beleza? Igual a gente fez paraa documentoscopia manager, paraa questão de verify Aí, olha,

**Thiago Lobo da Silva:** Eu só,

**Gustavo Akira Uekita:** é o mesmo intuito.

**Thiago Lobo da Silva:** eu só não eu só não consegui entender ainda e desculpa se eu tô tão

**Gustavo Akira Uekita:** Uhum. Não, sem

**Thiago Lobo da Silva:** verboso,

**Gustavo Akira Uekita:** problemas.

**Thiago Lobo da Silva:** mas qual que é a diferença da gente entregar um resultado e entregar uma uma

**Gustavo Akira Uekita:** Vamos lá.

**Thiago Lobo da Silva:** política?

**Gustavo Akira Uekita:** A gente tem a questão de a análise do nosso fornecedor, certo?

  
  

### **00:30:19**

  

**Gustavo Akira Uekita:** Até aí tudo bem, a gente pode definir se o o fornecedor aprovou ou não. Na política, quem vai aprovar de verdade é o nosso time de fraude, de acordo com alguns critérios adicionais em relação às nossas próprias regras e insumos do fornecedor. Ou seja, o time de fraude vai pegar o que o fornecedor falou, mais alguns critérios e vai definir se aquilo vai ser aprovado, reprovado ou vai dar grezone em relação ao critério creditas pá boa, Henrique.

**Luiz Morais:** Valeu,

**Thiago Lobo da Silva:** Beleza, Henrique.

**Gustavo Akira Uekita:** Valeu,

**Thiago Lobo da Silva:** Vai lá. Entendi.

**Luiz Morais:** o resultado da biometria em si,

**Gustavo Akira Uekita:** entendeu?

**Thiago Lobo da Silva:** Então,

**Luiz Morais:** do fornecedor,

**Thiago Lobo da Silva:** ele é mais um insumo para pro resultado da

**Luiz Morais:** ele é mais voltado para para med Isso mais voltado para

**Thiago Lobo da Silva:** política.

**Luiz Morais:** se É, é você mesmo. Mas voltado paraa questão biométrica mesmo,

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** né? Aí depois roda a política em que ela vai aplicar regras adicionais sobre aquilo e hoje tá separada. Então agora quando chamar a biometria, essas regras adicionais já vão ser processadas e já vai ser retornado um resultado único pro pessoal, né?

  
  

### **00:31:21**

  

**Luiz Morais:** Vai ficar top, cara.

**Gustavo Akira Uekita:** Exato.

**Thiago Lobo da Silva:** Não faz sentido. Beleza.

**Luiz Morais:** Gostei.

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** A gente mantém tudo dentro de casa.

**Thiago Lobo da Silva:** E aí esse essas essa análise que o a biometria

**Luiz Morais:** Simplifica demais.

**Thiago Lobo da Silva:** do fornecedor é o insumo, hoje ela é no backofice, né?

**Gustavo Akira Uekita:** Hoje em dia ela acontece na política de contrato. Isso é pós biometria na esteira. Pensa assim,

**Thiago Lobo da Silva:** Tá,

**Gustavo Akira Uekita:** a a gente tem a biometria aqui, a gente só passa ele por enquanto,

**Thiago Lobo da Silva:** tá.

**Gustavo Akira Uekita:** né, na análise passou, beleza, vai até a política de contrato. Na política de contrato, aí sim vai rodar política de biometria, documentoscopia.

**Thiago Lobo da Silva:** É onde o time de cri roda tudo lá que eles têm. Entendi.

**Gustavo Akira Uekita:** Aí aí o que que aconteceu? O time de fraude separou as políticas de biometria e documentoscopia e agora a gente vai fazer a

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** chamada neles intermed no intermédio, né?

  
  

### **00:32:14**

  

**Luiz Morais:** Depois acho que vale colocar um diagraminha eh aqui para ficar mais fácil essa visão arquitetural entendendo eh nossos consumidores batendo aqui eh como fica a biometria, como fica internamente a comunicação com o fornecedor, com a política, para ficar bem claro.

**Gustavo Akira Uekita:** Perfeito.

**Thiago Lobo da Silva:** E e é isso, só mais uma questão. Eh, toda a proposta vai passar por esse para esse processo,

**Gustavo Akira Uekita:** Por enquanto sim. Eh, por enquanto sim, porque a gente não tem nenhuma política de isenção de biometria.

**Thiago Lobo da Silva:** tá?

**Gustavo Akira Uekita:** Então, basicamente todo lead vai passar pelo formato. Fez a biometria, passou pela análise do fornecedor, vai passar pela política de biometria. Esse vai ser o fluxo. três caixinhas aí das três caixinhas. Se no futuro ser crio ou não ser crivo, aí é uma questão mais do 10 do que da gente. Tá bom? Até aqui tudo bem, pessoal?

**Thiago Lobo da Silva:** Perfeito. Obrigado.

**Gustavo Akira Uekita:** Mais alguma dúvida?

**Thiago Lobo da Silva:** Por enquanto

**Gustavo Akira Uekita:** Beleza?

  
  

### **00:33:14**

  

**Gustavo Akira Uekita:** Então, a gente vai salvar o centro de custos mais o 10 análises ID pra gente também primeiro

**Luiz Morais:** No.

**Thiago Lobo da Silva:** não.

**Gustavo Akira Uekita:** fazer tracking da chamada da política e também pra gente fazer retrascisos em questão de algum tipo de fase, alguma tipo de falha. Beleza? Mapeamento de product center.

**Luiz Morais:** Top.

**Gustavo Akira Uekita:** Aqui tão todos os costers que eu consegui encontrar, tá? e todos os produtos relacionados, ou seja, um para um, benefícios, auto refi, autofim, autorefis,

**Luiz Morais:** Esse mapeamento aí é só de diesel, né?

**Gustavo Akira Uekita:** home,

**Luiz Morais:** Nós não vamos eh ter uma interface para controlar esse constante, porque já deve existir em algum lugar. É só pegar esses IDs relacionar com nossos enumos para poder,

**Gustavo Akira Uekita:** exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, basicamente é uma coisa que a gente já existe dentro de Trust.

**Luiz Morais:** Вот.

**Gustavo Akira Uekita:** Na verdade, a gente já tinha o conceito de costrões aqui dentro do Acredito. A gente nem pode montar eles porque senão o histórico vai ser bem difícil, sendo bem sincero. Eh, tanto que você vai ver que o centro de custo do novo Autoequity e do Vedo equity tá igual.

  
  

### **00:34:34**

  

**Gustavo Akira Uekita:** Eh, e também para os casos de biometrias de trust. Nos nossos biometrias de teste não tem me apeamento, então eu vou lançar o ilta station exception e também para produtos novos que não tiverem costeado, porque senão não vale a pena a gente chamar uma política que não tem centro de custo, vai dar erro em 10.

**Luiz Morais:** colocar dentro de biomet se

**Gustavo Akira Uekita:** É todo biomet

**Luiz Morais:** mudarem os IDs no

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** na verdade, para mudar os IDs de coster, né, vamos pensar assim, eh, vamos ter que mudar os IDs de biométric biometric análise product, a gente adicionou um e a gente vai aumentar, a gente precisa relacionar, a gente vai ter o Um, eu falei pra gente criar outra classe para fazer esse mapeamento, né, de produto para coster, mas em si o costar, pelo menos é o mesmo costo.

**Luiz Morais:** Sabe como é que os outros que usam os ids da política, eles colocam? Vocês colocam aí no código mesmo, os di, vocês colocam código

**Gustavo Akira Uekita:** Pelo menos foi o padrão que eu consegui identificar.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Posso até conversar depois de a gente fazer um refaturamento nessa questão de o costuramente, mas eu acho que é um custo bem pequeno, entre aspas pra gente, por enquanto não acho

  
  

### **00:36:09**

  

**Luiz Morais:** Poderia ser,

**Gustavo Akira Uekita:** bloqueante.

**Luiz Morais:** bem que poderia ser no lugar de cada dia tivesse alguma

**Gustavo Akira Uekita:** Ah, não, é tudo enum aqui,

**Luiz Morais:** coisa.

**Gustavo Akira Uekita:** tá?

**Luiz Morais:** Deno vai ter lá o ID lá e o ID,

**Gustavo Akira Uekita:** Ah, não,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** não, não. É tudo enum aqui,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** ó. O produto é um enum,

**Luiz Morais:** então ótimo,

**Gustavo Akira Uekita:** o costro Enum.

**Luiz Morais:** ótimo, ótimo. É isso aí mesmo. Sei que era place holder.

**Gustavo Akira Uekita:** Não, não, não, não, relaxa. É tudo enum.

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Tem nada de Tem nada de place holder,

**Luiz Morais:** eu já alivei meu coração que eu tava aqui com a que aind no código

**Gustavo Akira Uekita:** não.

**Thiago Lobo da Silva:** Ah.

**Gustavo Akira Uekita:** É tudo enum tudo é um.

**Luiz Morais:** aí, barril.

**Gustavo Akira Uekita:** Não tem essa de fazer ID na mão não, pelo amor de Deus.

**Luiz Morais:** Ah, boa, boa, boa.

**Gustavo Akira Uekita:** Que senão daqui a pouquinho a gente erra uma string e foi barril.

  
  

### **00:36:52**

  

**Luiz Morais:** OK. Tava uma luta aqui entre meu lado profissional e meu lado engir.

**Gustavo Akira Uekita:** Ah, não. Lá profissional e meu também ia bater bem forte agora. Se se fosse um ID no código,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** ele ia bater bem forte. Ã, beleza, pessoal. Aqui eu já meio que explicitei todos os campos adicionais que a gente vai adicionar no biometric análisis. Não tem muito o que adicionar a mais do que isso. A questão de mapeamento um para um do coste equit. Só o te equ, tá? Mas vai tanta diferença, vamos ser sinceros. São enuns para enuns, então não vai ter nada dentro de um banco pra gente mapear. Eh,

**Luiz Morais:** Menos beleza. É

**Gustavo Akira Uekita:** e basicamente, basicamente a gente vai fazer o mesmo padrão que o documento manager,

**Luiz Morais:** domínio.

**Gustavo Akira Uekita:** vai manter o lock distribuído por reds.

**Luiz Morais:** Números é domínio.

**Gustavo Akira Uekita:** A gente vai ter a

**Luiz Morais:** A ID é data, né? data no código pode agora domínio no código

  
  

### **00:37:51**

  

**Gustavo Akira Uekita:** Exato. Ah, se é que se domínio,

**Luiz Morais:** pode.

**Gustavo Akira Uekita:** se não domínio não puder no código, aí a gente vai fazer a abstração da abstração, né? Aí não vai dar.

**Luiz Morais:** Super

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** over.

**Gustavo Akira Uekita:** daqui a pouquinho a gente vai ter quatro classes pra gente fazer uma soma em no Java e não não vai dar certo. Eh, a gente vai manter o mesmo padrão, tá, pessoal? Lá da de Document Manager vai ser um lock distribuído, busca por external ID, escopamento por personal ID também, caso no futuro vier a ter mais de um personal ID para um external ID, a gente faz descopamento. Aí eles podem chamar por personal ID, em vez de chamar só por external ID. Beleza? Um guard de depotência. Caso 10 análises aide seja diferente de a gente não deixa chamar pra mesma externoide. Ou seja, ah, já chamou uma vez,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** mas aí depois de uns 5 minutos a BU chamou sem querer outra vez. A gente faz o guard potência.

  
  

### **00:38:52**

  

**Gustavo Akira Uekita:** Beleza?

**Luiz Morais:** Che se a gente tem o no no SDK aqui o o dnamic que divide

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** Mm. WS porque ele é mais indicado para lock distribuído, ele gasta menos do que o RS.

**Gustavo Akira Uekita:** eh eu não consegui ouvir a parte do SDK,

**Luiz Morais:** Conseguiu o

**Gustavo Akira Uekita:** aí travou e depois eu só ouvi a última parte que não faz

**Luiz Morais:** SBK AWS.

**Thiago Lobo da Silva:** Так.

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** No SBKWS nas nas passadas que a gente tem aí chegou a ver se a gente tem o dynamic

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** de bef.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Ele é melhor, ele custa menos, mais barato do que o RS para lock distribuído.

**Gustavo Akira Uekita:** o

**Luiz Morais:** Tá, como a gente tá aumentando o uso, pode ser indicado.

**Gustavo Akira Uekita:** Eu vou conversar com o Eduardo. Qual sobre essa tipo de padronização que eu não sei se a gente tem acesso e

**Luiz Morais:** Boa, já tá.

**Gustavo Akira Uekita:** segundo se a gente pode usar. É, é uma questão mais tipo organizacional mesmo.

**Luiz Morais:** Uhum. É,

**Gustavo Akira Uekita:** Se a gente puder.

  
  

### **00:39:45**

  

**Luiz Morais:** se já tá já tá pronto também o custo dele. Ele é mais barato, mais rápido,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** é latência menor. Não faria sentido pra gente fazer pouca coisa, mas como a gente tá aumentando muito o uso de regs, aí já faz sentido.

**Gustavo Akira Uekita:** E eu eu eu acho legal a gente montar um spike em relação a isso, por causa que isso é uma migração até que não é uma migração gigante.

**Luiz Morais:** Vou já tom uma DR. Já vale um AR

**Gustavo Akira Uekita:** Exato. Já vale uma. Isso realmente é um ADR, na verdade, porque parte de arquitetura já é uma decisão bem grande.

**Luiz Morais:** ali.

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** Eu acho que isso isso também demanda uma conversa bem extensa em relação aos tradeoffs possíveis, que a gente tem que pensar em custos, padronização da empresa, tem n questões em cima de eh serviços utilizados dentro da DBS.

**Luiz Morais:** É, muitas vezes você vai fazendo mais rápido, mais prático, é o mais indicado para aquele momento, mas se for repetindo muito, daqui a pouco tá com passivo novo.

**Gustavo Akira Uekita:** Exato. Ao mesmo tempo que se a gente sair muito do padrão da empresa,

  
  

### **00:40:42**

  

**Luiz Morais:** M.

**Gustavo Akira Uekita:** um dia vão chegar na gente e vai falar assim:"Então você vai ter que padronizar, não vai ser, não é tão saudável também". Então é uma coisa que a gente pode pensar com carinho. Eu acho que eu acho que Q4 vai ser um mês, um um quarter bem interessante para fazer isso, tá Lu?

**Luiz Morais:** É, nos próximos, nos próximos quatro,

**Thiago Lobo da Silva:** S.

**Luiz Morais:** nós vamos precisar pensar mais alguns qu de arquitetura, algumas escolhas de arquitetura, porque nós estamos ficando bem grande

**Gustavo Akira Uekita:** Porque e além disso,

**Luiz Morais:** já.

**Gustavo Akira Uekita:** a gente vai ter uma migração muito grande que quatro, que a gente já vai falar muito sobre tradeof em relação aos postures.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Então é bem interessante a gente alinhar também pra gente alinhar com produto, vai ser mais fácil de justificar alguma coisa.

**Luiz Morais:** vou até pesquisar que eu vou até pesquisar se tem alguma DR já sobre qual ferramenta, por exemplo, Ro usa para ID potência, lock distribuído, esse tipo de coisa tiver, eu vou até ver se dá para mandar um ADR

**Gustavo Akira Uekita:** Uhum. Eu só vi de banco até hoje, tá? Sendo bem sincero, banco de dados geral assim de que era o po DB,

  
  

### **00:41:52**

  

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** mas de lock eu não lembro. Yeah. Sendo bem

**Luiz Morais:** Aí de potência lock o D ele é melhor,

**Gustavo Akira Uekita:** sincero,

**Luiz Morais:** mais barato, menor latência. Mas enfim, então aí é para outro outro

**Gustavo Akira Uekita:** só momento. Vamos lá, vamos continuar o a questão do do dos guardos. Eh, a gente vai ter um guard de potência,

**Luiz Morais:** fórum.

**Gustavo Akira Uekita:** né, que pra gente também não ficar chamando 10 indefinidamente, se eu chamar mais de uma vez o nosso end point. Eh, a gente vai ter o mock mode, caso precise em relação a alguns guards chamada ao 10.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** com vai ser basicamente com externoid,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** costers, metadata. Eu tô avaliando junto com Fernando, tá? Ele ficou de me passar agora à tarde quais são os metadatas que a gente precisa enviar, mas isso não é tão tão, como se fala, isso não é bloqueante pro próprio, pro próprio Spike pra gente discutir, porque só vai ser o provavelmente algum tipo de quat de dados, né?

  
  

### **00:42:56**

  

**Gustavo Akira Uekita:** Não vai ser nada muito grave. Em relação a isso, eh, persistência, a gente vai salvar o plataforma ID, que vai ser o 10 análises ID dentro do dentro de biometria. Cost center já vai estar salvo e a gente vai retornar um 202 para BU.

**Luiz Morais:** É muito comportamento que vai ser parecido,

**Gustavo Akira Uekita:** A gente vai

**Luiz Morais:** né? já tem documentoscopia menos de biometria ou deoscopia

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** digital. Não tem nenhuma interface para estruturar essas formas não,

**Gustavo Akira Uekita:** Cara, agora não,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** mas assim, é uma boa pro futuro pra gente depois de validar todas as como funciona,

**Thiago Lobo da Silva:** Ja.

**Luiz Morais:** O próximo spike acho que já vale pensar nesse interface

**Gustavo Akira Uekita:** né?

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** Ah, não. Quando a gente for mexer, por exemplo, em documentos de copia digital ou voltar para fazer a parte do verify, aí já

**Luiz Morais:** É porque é muita coisa feito,

**Gustavo Akira Uekita:** vale.

**Luiz Morais:** um fluxo que vai ter muitas coisas parecidas, né? Acho que eu interf o contrato valendo.

  
  

### **00:43:57**

  

**Gustavo Akira Uekita:** a gente vale a pena a gente pensar em um contrato, só tomar cuidado em algumas algumas nuances em relação a metadatados, mas eu não vejo problema a gente pensar em uma interface agora que a gente já sabe o funcionamento correto de tudo, né? Depois de ter alguma coisa em produção já funcionando, eu já estarei mais seguro em fazer uma interface. Como é uma coisa muito interna, nossa, eu acho que não, eu acho que fazer nesse sentido não vai ser ruim não. Busque agrupamento de biometric análisis. Então, basicamente é um find by externoid. A gente vai fazer a questão de não duplicar participants, participantes, né? Caso tenha mais de uma biométrica análise aí de com o mesmo participante a gente ignora, beleza? O evento de resultado do 10, basicamente vai a gente vai ouvir em outro consumer. a gente vai criar uma um consumer aí de paraa biometria e a gente vai criar o outro event listener, tá bom? A gente vai ter o event listener também do evento de fader, por causa que assim a gente pode fazer uma retentativa caso precise em alguns casos, beleza?

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** E também pra gente liberar para fazerem reprocessamento do lado da BU.

  
  

### **00:45:26**

  

**Gustavo Akira Uekita:** a gente ouve e a gente retira o desanalid. OK? Esse aqui nem vale a pena a gente discutir por causa que é uma parte que o Cláudio deixou aqui e eu percebi agora que ele deixou que agora a questão era a questão de documentoscopia digital ser diferente de documentoscopia manager em domínio, mas isso não vem ao caso agora. A gente pode discutir isso melhor quando a gente tiver fazendo a parte de documentoscopia.

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** O contrato rest do novo point biométrico, que vai ser o external, o personalid e o costal. Beleza? Ele vai, esse costrão que a gente no padrão que já existe dentro de Trust, né, que é aquele BR consig BR auto refim, etc. E a gente vai devolver um 202 caso este aí o padrão, né? Caso no o formato não esteja correto é o 400. E caso em casos de erro, caso de erros inesperados, 500. Beleza?

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** Aqui eu coloquei o Paul ID do BR conic, que é o que a gente tem por enquanto. Auto refim, autofim, home, apprash, o crash card aqui tá só por causa que ele resolve dinamicamente por pelo que eles mandaram pra gente, tá?

  
  

### **00:47:03**

  

**Gustavo Akira Uekita:** Mas eu coloquei o PID que a gente sabe por enquanto. Eu tô, a ideia é a gente colocar ele, os Power IDs dentro do application yemo pra gente ter elas como variáveis de ambiente e fazer um biometric policy resolver para resolver essa questão do mapeamento entre costid, beleza? pra gente também não ficar aumentando indefinidamente biometric análisis service que ele já tá bem

**Luiz Morais:** Ah, perfeito.

**Gustavo Akira Uekita:** inchado.

**Luiz Morais:** Esse BR anda lá em EOSign.

**Gustavo Akira Uekita:** Beleza?

**Luiz Morais:** É uma código e

**Gustavo Akira Uekita:** É de um enum.

**Luiz Morais:** aí vai tá relacionado com qual ID,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** qual ID pode se alterar, pode mudar se precisa

**Gustavo Akira Uekita:** Beleza. É power. O antigamente a gente acreditava que o Power ID seria cross, tá? Hoje em dia a gente descobriu que é um porch centro. Esse é o caso que eu falei para vocês que eu tô esperando o Fernando me passar os metadados que a gente precisa enviar para 10. Eu considerei is multipantes fora do escopo atual por causa que tecnicamente cada política, ou seja, cada PO ID vai ser responsável por saber isso a partir multiple participantes e a gente não pode prever qual point vai ser e também cada fluxo é responsável pela sua política interna.

  
  

### **00:48:38**

  

**Gustavo Akira Uekita:** Assim, nesse quesito, cada política eu tô falando em relação ao time de motores, tá? Não é o time da BU. Beleza? A questão do resultado nunca chegar, a gente, é o que eu falei, a gente vai ouvir a o evento de faed e também a gente tem a questão de expirar a própria biometria. OK?

**Thiago Lobo da Silva:** Ok.

**Gustavo Akira Uekita:** Aqui tá todos os impactos previstos, as dependências, os riscos que a gente tem. Se vocês quiserem dar uma lida depois, é uma tabelinha até que bem completa. E a gente tem os próximos passos, tá? Alguma pergunta?

**Thiago Lobo da Silva:** Cara, eu acho que eu já fiz as minhas. Tá bem mapeado.

**Luiz Morais:** É, eu

**Gustavo Akira Uekita:** Eh, só um resumo,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** o impacto é mínimo, tá, pessoal? a gente não tem nenhum tipo de impacto em fluxos existentes. Os então quando a gente tiver fazendo a parte de desenvolvimento a provavelmente não vai ter nenhum tipo de impacto para quem já utiliza o fluxo padrão.

**Luiz Morais:** Isso é tudo end points novos,

  
  

### **00:49:57**

  

**Gustavo Akira Uekita:** São todos end points novos, são tudo,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** são todos campos novos adicion totalmente opcionais, não tem nenhum tipo de big bang aqui, então não tem nenhuma break change nenhum tipo de

**Luiz Morais:** break.

**Gustavo Akira Uekita:** risco relacionado à operação. A gente tem risco de, por exemplo, algo não funcionar quando a gente testar em produção. É, mas aí é inerente.

**Luiz Morais:** É, não é bem tranquilo. Eu não não fiquei nenhum preocupação quanto a essa questão de risco de implantação, mas sim sobre a escal não foi preocupação, é só sobre a escalabilidade. Nós estamos fazendo isso para várias vários domínios e aí a gente acho que vale organizar toda essa quando for documentar o spike e deixar um diagrama com visão arquitetural para ficar mais claro para entender isso daí. E questão da interface, se vai avaliar o contrato mesmo. Já tá repetindo, já é um segundo aí, né, que a gente tá sem contrato. Tá fazendo a mesma coisa, praticamente a mesma forma, só que sem contrato,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** tá pouco líder. Aí avaliar se vale até já fazer agora, se o custo ficou pequeno ou se a gente segue assim. Eu acho que a melhor opção é seguir assim e aí no próximo spike já incluir alguma tesque de refatoração para que aplique a interface nos outros dois e pá para não mudar o mudar muito planejado,

  
  

### **00:51:28**

  

**Gustavo Akira Uekita:** acho que eu concordo.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eu concordo. Eu acho que é o melhor caminho é a gente deixar esse spike dessa maneira.

**Luiz Morais:** Todo plano,

**Gustavo Akira Uekita:** A gente executa dessa maneira e revatora no próximo.

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** O próximo tá bem perto, sendo bem sincero, gente. A gente tem um spike provavelmente para semana que vem. Provável, porque as coisas estão indo bem rápidas.

**Luiz Morais:** assim que

**Gustavo Akira Uekita:** Assim que possível.

**Luiz Morais:** possível.

**Gustavo Akira Uekita:** E o assim que possível nunca foi tão rápido, graças a Deus. Eh, mas em relação ao spike em si, é isso, não tem mais o que dizer em relação a até contexto de negócio também

**Luiz Morais:** Gostei,

**Gustavo Akira Uekita:** é tudo que a gente tem para falar.

**Luiz Morais:** eu gostei.

**Thiago Lobo da Silva:** Так.

**Luiz Morais:** Foi bastante informação aí levantada, muita coisa isso aí oculta essa interface aí. Bem legal. Só documentar direitinho,

**Gustavo Akira Uekita:** É justo.

**Luiz Morais:** tá?

**Gustavo Akira Uekita:** Eu tava até pensando se os diagramas valem a pena a gente deixar dentro do spike ou se a gente

  
  

### **00:52:27**

  

**Luiz Morais:** Ótimo.

**Gustavo Akira Uekita:** vale a gente colocar isso em algum lugar mais fácil de a gente analisar no futuro. Porque tem, eu vou ser bem sincero, eu não lado spike antigo faz um tempo. Так.

**Luiz Morais:** Bom, eu acho que o os o diagrama não precisa ser muito e também não precisa ser um diagrama cross, mas eu acho que assim que entra, você v um diagraminha no Spike para ajudar você a entender rápido o Spike, por exemplo, principalmente essa questão de ver quem bate na gente, o que que acontece depois que a gente chama quem, com, qual fluxo e que chama quem, ajuda a entender o diag o spike mais rápido. E aí, aí pensando já como onboard de próximos dev onard de a eu acho que faz

**Thiago Lobo da Silva:** Так.

**Luiz Morais:** sentido. Usar diagrama mermide, diagraminha qualquer um de sequência, então um de componentes mostrando a

**Gustavo Akira Uekita:** Não, não. Sim, sim, sim.

**Luiz Morais:** comunicação.

**Gustavo Akira Uekita:** Eu, eu, eu tô pensando mais em tipo como deixar para posteridade de forma

**Luiz Morais:** Agora, eh, agora além disso,

**Gustavo Akira Uekita:** fácil.

**Luiz Morais:** além da questão dentro do Spike, a gente tá, na verdade criando arquitetura nova, que aquele aqueles diagramas lá da nossa arquitetura tá bem desatualizado.

  
  

### **00:53:40**

  

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Acho que depois vale um tempo pra gente tanto atualizar quanto acrescentar essas esses

**Gustavo Akira Uekita:** É.

**Luiz Morais:** essas coisas novas que a gente tem, né?

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** mais

**Gustavo Akira Uekita:** Por exemplo, a gente lembra dos diagramas de sequência?

**Luiz Morais:** futuro.

**Gustavo Akira Uekita:** Eu acho que a gente não atualizou desde a época do

**Luiz Morais:** Não, mesmo tem muitos,

**Gustavo Akira Uekita:** Ineves.

**Luiz Morais:** mas pro Spike basta um porque assim eu confesso que eu, ó, você que analisou mais profundamente as informações deve ter o contexto maior, mas eu contexto peço que eu ainda tenho alguns gaps de compreensão de algumas partes aí que

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** talvez um desenho,

**Gustavo Akira Uekita:** Justo. Faz sentido.

**Luiz Morais:** mas não é nada que dê Como é que se

**Gustavo Akira Uekita:** Não, não faz sentido. É, é, eu tava pensando mais em relação à posteridade,

**Luiz Morais:** diz?

**Gustavo Akira Uekita:** né? Tipo, dentro do spike fica muito mais fácil para a p eu, você e o Thiago, a gente entender aqui dentro.

**Luiz Morais:** A demanda, né? Entender a

**Gustavo Akira Uekita:** Exato.

  
  

### **00:54:39**

  

**Luiz Morais:** demanda?

**Gustavo Akira Uekita:** Eu eu tava pensando mais em relação à questão de deixar paraa posteridade também de fácil acesso. Por quê? Eu eu confesso, eu sinceramente para eu rever um spike antigo, eu às vezes pen um pouco para até achar eles, porque até algumas vezes que eles estão espalhados por aí e vai lá e vai a vida. Então eu eu tava até pensando, se a gente volta a atualizar naquele naquele repositório de decisões, né, com os nossos os nossos diagramas C4, os nossos diagramas sequenciais, etc., a gente deixa todos os diagramas lá ou se a gente faz uma página do Confluence dedicada a isso e a gente divide por

**Luiz Morais:** Rapaz,

**Gustavo Akira Uekita:** domínio.

**Luiz Morais:** acho que vai uma discussão sobre essa esse nosso portfólio arquitetural. Tá muito obsoleto,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** desatualizado. Acho que vale a discussão se a gente segue por lá, se vale também um discov para ver se os outros times estão todos usando lá.

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Acho que é importante a gente essa questão institucional e acho que vale,

**Gustavo Akira Uekita:** também é um bom ponto.

**Luiz Morais:** acho que mas acho que seria para depois a questão do tempo agora,

  
  

### **00:55:54**

  

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Sim, sim, sim,

**Luiz Morais:** E eu acho que vale a gente ter assim como demanda mesmo,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** que o Spike ele é o o hoje é o documento principal da demanda. Eh, a gente ter ali os primeiros primeiros as primeiras eh o cabeçalho ali, o começo do todo spike, ele ajuda você entender, ter um alto nível de toda a demanda, né? E sempre que valer assim um diagramazinho para ajudar,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** um diagrama, um desenho, qualquer coisa para ajudar a entender a demanda, uma tabela. Acho que vale a gente fazer isso também, ou seja, os dois aí, um diagraminha pequeno, dois e depois a gente vê essa essa nossa documentação

**Gustavo Akira Uekita:** Ah, sim. É, é,

**Luiz Morais:** arquitetural.

**Gustavo Akira Uekita:** é que a gente já é um time bem duro, né? Se for pensar, né?

**Luiz Morais:** A gente não precisa,

**Gustavo Akira Uekita:** Quando a gente pensa que exato,

**Luiz Morais:** mas se alguém entrar aqui e dizer:"Poxa, não tô entendendo nada entende aqui

**Gustavo Akira Uekita:** esse é o ponto que eu tô pensando.

  
  

### **00:56:44**

  

**Gustavo Akira Uekita:** Eu, eu falo assim, eu não tenho medo de vocês não saberem o que que eu tô falando.

**Luiz Morais:** no

**Gustavo Akira Uekita:** O problema vai que entra mais alguém.

**Thiago Lobo da Silva:** Ne.

**Luiz Morais:** Eh,

**Thiago Lobo da Silva:** Ja.

**Luiz Morais:** tanto um deve novo quanto, sei lá, a gente passa um incidente que precisa que alguém ajude aqui ou então manda uma demanda Yeah. ontem e aí traz um ou dois de outro squad para ajudar. Aí o pessoal vai olhar as documentações, não vai entender nada. A gente vai ter que fazer, né, um passagem manual pra pessoa,

**Gustavo Akira Uekita:** A gente vai ter que fazer mutirão para Acredite,

**Luiz Morais:** vai ser muito mais lenta.

**Gustavo Akira Uekita:** eu eu já fiz o mutirão para passar contexto aqui dentro da Credit. Já rolou algumas vezes que teve uns projetos bem eh eh críticos.

**Luiz Morais:** Isso é bom e ruim ao mesmo

**Gustavo Akira Uekita:** Aí o que que acontece, cara? para passar contexto,

**Luiz Morais:** tempo.

**Gustavo Akira Uekita:** você fica tipo, hum, cara, eu vou fazer uma reunião c aqui, eu vou dar umas 3 horas de palestrinha, vamos ver se porque as documentação, cara, vou ser bem sincero, a documentação antes era pior, hoje até que tá bem,

  
  

### **00:57:43**

  

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** que é impressionante.

**Luiz Morais:** ó, esse nesse sosse de benéfice lá, eh, ninguém tem passagem para mim. Eu já consegui bater aqui no no nosso MFE por eles lá. E o Riu, Riu, acho que é,

**Gustavo Akira Uekita:** É

**Luiz Morais:** ele passou um link só.

**Gustavo Akira Uekita:** o

**Luiz Morais:** Ele passou no link só e aí eu já tô conseguindo. Então é uma meta

**Gustavo Akira Uekita:** Ah, eu gosto das documentações,

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** por exemplo, do Philipell, que é e o Philipell antes de ir paraa orquestração, ele era do time de benefício, eh, era Stefan lá, é

**Luiz Morais:** Aí não precisa ser bensa, pode ser algo bem uma coisa bem objetiva, mas eu acho que vale naquele voltar naqueles acordos do time pra gente discutir sobre documentações.

**Gustavo Akira Uekita:** Гос

**Luiz Morais:** A gente acha vale a gente ter documentações bem chutas e objetivas, mas a gente eh assim não me faltou outra palavra aqui,

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** me perdoe se eu não escolhi melhor, mas a gente tem um compromisso maior com documentação.

**Gustavo Akira Uekita:** às vezes a gente deixa passar alguma coisa outra em relação a documentações.

  
  

### **00:58:49**

  

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** é que eu tô sentindo que a gente tá chegando já no ponto que não dá

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** mais desespero,

**Luiz Morais:** pra gente não,

**Gustavo Akira Uekita:** não dá mais medo,

**Luiz Morais:** porque todo mundo aqui já é muito se sente muito à vontade aqui

**Gustavo Akira Uekita:** não é?

**Luiz Morais:** CR pra gente é beleza.

**Gustavo Akira Uekita:** É que não dá mais medo porque, por exemplo, se cair alguma coisa,

**Luiz Morais:** Só que se vi uma demanda mudar aqui.

**Gustavo Akira Uekita:** ah, não, eu tô falando do sistema mesmo, tipo, se cair alguma coisa, vocês têm medo?

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** Eu não tenho medo nenhum.

**Luiz Morais:** Não tem muita coisa já tá na cabeça já.

**Gustavo Akira Uekita:** Por exemplo, Caiu

**Luiz Morais:** É integrações com 10 crio.

**Gustavo Akira Uekita:** Serasa.

**Luiz Morais:** Ainda me me fica um pouquinho assim oculto algumas coisas, mas a gente acha rápido com Claudinho também.

**Gustavo Akira Uekita:** Cara, assim, eh, prepare-se para ter algum alguns tipos de problemas com e com o crio,

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** que é bem normal. Vai ter alguns problemas,

  
  

### **00:59:39**

  

**Luiz Morais:** Desce ainda um eu

**Gustavo Akira Uekita:** não tem. Isso daí é inerente.

**Luiz Morais:** já baixei aqui os repositórios de 10 aqui.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Pis, eu já bato direto nele.

**Gustavo Akira Uekita:** ah, já fiz tanto perre lá, cara. O time de 10 é totalmente a favor de Perres. Uh. Deixe que eles façam sentido. Eh, PR, surpresas, as que façam sentido, são sempre bem-vindos. Agora, para mim, a gente tá chegando num ponto em que a gente não tem mais preocupações em relação a fornecedores. A gente não tem mais preocupações em relação à questão de, ah, será que a análise vai terminar? Ah, será que a gente vai ter um problema operacional, alguma coisa nesse sentido? A gente não tem mais.

**Luiz Morais:** Nossa contingência tiver redondinha,

**Gustavo Akira Uekita:** São pouquíssimos.

**Luiz Morais:** aí vai ficar perfeita. Não, falando sério, a gente não tá mais correndo atrás do rabo, como algumas squads ficam.

**Thiago Lobo da Silva:** Nossa, não.

**Luiz Morais:** A gente tá a meta pro estado da arte.

  
  

### **01:00:38**

  

**Luiz Morais:** Nós estamos mirando o estado da arte,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Por isso que eu acho que a gente pensar nos processos agora de documentação, fazer todos os acordos do time e já já faz sentido, porque agora a gente tá num momento em que não tem tanta pressão externa, né? As pressões externas eram por causa da CAF, por causa de outras outras demandas que a gente tinha. Agora a pressão é bem menor. A gente já entregou bastante coisa, sendo bem sincero.

**Luiz Morais:** Não entregou muita coisa.

**Gustavo Akira Uekita:** Esse ano a gente entregou coisa para caramba já. E tipo, já estamos em questão de, por exemplo, orquestrador já tá funcionando bem em biometria. A gente já invitou muito problema, sendo bem sincero, graças a Deus. A gente já não é dependente do Sera, a gente já não é dependente da Único, a gente não é dependente do da CAF, por exemplo. Eh, a gente é dependente da CAF, sim, mas aí é só a questão de verify AI. Mas aí eu duvido também que a gente encontre outro fornecedor. Mas o a CAF é bem estável, nunca me deu problema, pelo menos em

  
  

### **01:01:49**

  

**Luiz Morais:** Isso sim mereceria depois a gente conversa,

**Gustavo Akira Uekita:** produção.

**Luiz Morais:** mas mereceria uns desenhos arquiteturais pra gente ver tudo isso desenhado, cara.

**Thiago Lobo da Silva:** Uhum. Que mudou, né?

**Luiz Morais:** Nossas contingências, nossas soluções, as contingências para cada solução.

**Gustavo Akira Uekita:** F.

**Luiz Morais:** Fallback. Eu vou, eu já,

**Gustavo Akira Uekita:** Qual?

**Luiz Morais:** já até anotei aqui para depois eu fazer uns desenzinos aqui, mas é tanta coisa para um,

**Gustavo Akira Uekita:** É tanta coisa,

**Luiz Morais:** mas também a gente tá entregando valor,

**Gustavo Akira Uekita:** cara.

**Luiz Morais:** eh,

**Gustavo Akira Uekita:** É muito valor,

**Luiz Morais:** e são mais importantes do que a documentação.

**Gustavo Akira Uekita:** na verdade.

**Luiz Morais:** Então, por um

**Gustavo Akira Uekita:** E eu concordo. É, é, é que é por exatamente por isso.

**Luiz Morais:** ano,

**Gustavo Akira Uekita:** A gente tá entregando muito valor. Uma hora a gente não vai entregar tanto valor assim, porque vai acabar o concurso também pra gente fazer, entre aspas, né?

**Luiz Morais:** já pensei em criar uma página arquitetura trust, assim,

**Thiago Lobo da Silva:** Что?

  
  

### **01:02:38**

  

**Luiz Morais:** lá em pá e a partir daí criar links para outras com integração,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** vai falar documentoscopia, aí tem um menuzinho e vai paraa integração de documentoscopia, aquela aí depois a que amadurece

**Gustavo Akira Uekita:** tô criando as eu tô criando algumas ADRs em relação a estratégias que a gente

**Luiz Morais:** mais. Eu tô pensando em jogar DR aonde?

**Gustavo Akira Uekita:** fez, decidiu em relação a race condition.

**Luiz Morais:** Dentro do Desculpa,

**Gustavo Akira Uekita:** M. do confluence mesmo. É, tô pensando em deixar no confluence por uma questão de não inchar tanto o

**Luiz Morais:** cortei.

**Gustavo Akira Uekita:** nosso o nosso repositório e também por causa que são decisões cross, não são só de um repositório. A gente também tem as são decisões que vão até parait, por

**Luiz Morais:** A gente precisa fazer um ADR para ADR. Como é que a gente vai fazer nossos ADRs? ADRs de impacto geral,

**Gustavo Akira Uekita:** exemplo.

**Luiz Morais:** por exemplo, isso que eu falei, a solução ideal para ID potência. Tava pensando aqui em abrir um ADR para a gente criar uma IB no Microsoft to kit para ID potência, já ser, por exemplo, em dynamo B. E aí você só usar o FAD que já vem do Microsoft do kit, tá?

  
  

### **01:03:40**

  

**Gustavo Akira Uekita:** Pode ser.

**Luiz Morais:** Esse tipo de coisa para no ADR lá naquele global repositório lá. ADRs internos, por exemplo,

**Gustavo Akira Uekita:** Vai,

**Luiz Morais:** como nossos MF se comportam, qual estrutura de SD que se professor a gente tem, né? Como a gente instala um delcoo?

**Gustavo Akira Uekita:** qual o como funciona o orquestrador? Quais os pontos a se a se a se ter?

**Luiz Morais:** padrões de padrões internos a gente e no confluência na nossa

**Gustavo Akira Uekita:** Por exemplo, eu tô escrevendo um ADR de adição de SDKs dentro do do

**Luiz Morais:** parte.

**Gustavo Akira Uekita:** appro que a gente teve com o tamanho. Aí eu tô escrevendo todos os pontos, quais são os quais são as questões já se tomar cuidado, quais decisões têm que ser tomadas antes de adicionar também. E o que que a gente faz normalmente e qual é a arquitetura também? Tô escrevendo todo. Eu ainda acho que vale a pena a gente escrever a arquitetura do mobile também. Eu sinto que a gente deixa o mobile muito de lado.

**Thiago Lobo da Silva:** É verdade.

**Gustavo Akira Uekita:** Assim, o web tá rodando liso. Tá rodando liso faz muito tempo.

  
  

### **01:04:44**

  

**Luiz Morais:** mobileetria mobile quem sabe quanto

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** é

**Gustavo Akira Uekita:** você quer saber porcentagem total do nosso fluxo? Você quer,

**Luiz Morais:** alguma métrica aí tipo volume diário mental geral

**Gustavo Akira Uekita:** você vai ver que menos de última vez eles dava menos de 10% do nosso fluxo. Então, tipo,

**Luiz Morais:** é meu

**Gustavo Akira Uekita:** ele vai é ele não é muito grande também.

**Luiz Morais:** CBU

**Gustavo Akira Uekita:** A gente tá em um topup também é um fluxo legado, só para deixar bem explícito para vocês, tá? Top Auto equity que utiliza biometria app nativa é um fluxo legado que vai ser substituído no futuro

**Luiz Morais:** lá do app,

**Gustavo Akira Uekita:** pelas

**Luiz Morais:** ele ele chama nosso MFE pelo web, né?

**Gustavo Akira Uekita:** tem a o web que utiliza o web viw que é a parte de

**Luiz Morais:** web

**Gustavo Akira Uekita:** benefícios ai benefícios eh mas assim os a principal coisa nossa é o web a segunda coisa coisa principal é app. E a terceira é a gente olhar para document. Eu tô olhando bastante para document, eh, só para deixar bem explícito. Eh, eu tô olhando bastante para documenta, pelo menos a gente não tá planejando nenhum tipo de evolução futura no momento.

  
  

### **01:06:16**

  

**Gustavo Akira Uekita:** É um serviço bem estável, mas ele tem vários pontos de falha possível, tá gente?

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Então eu tenho muito medo de aumentar muito o truput, então eu sempre tô de olho em document.

**Luiz Morais:** É, nós vamos precisar nos preocupar muitos com essas coisas, muito com a arquitetura nas próximos quartes.

**Gustavo Akira Uekita:** Por exemplo, vocês sabiam que se um documento falha no upload do S3 em document, ele não responde nada. É basicamente você tem um metadata orf lá dentro.

**Luiz Morais:** É aquele que tem a chave lá não encontrada.

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** aparecendo.

**Thiago Lobo da Silva:** C

**Gustavo Akira Uekita:** Esse é um erro possível. Eu já pensei até, eu já até escrevi uma solução fazendo com outbox pattern e questão de adicionar uma object storage interno da nossa na nossa própria arquitetura, etc. tá pensando em custos, até vou apresentar depois, mas assim não justifica no momento, mas aí eu vou lembrar no momento. Se aumentar muito truput uma hora vai justificar.

**Thiago Lobo da Silva:** É verdade.

**Gustavo Akira Uekita:** Ah, e também eu peço, eu tô pensando nas nossos nossos da parte que o Luiz tá fazendo de monitores de

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** datadog, né? Eu vou adicionar isso também em document que o Luiz tá fazendo na parte trust. Eu vou fazer em document paraa gente manter o padrão nos dois supositores. Beleza?

**Thiago Lobo da Silva:** fechado.

**Luiz Morais:** beleza. aqui tentar terminar o benf.

**Gustavo Akira Uekita:** Fechou.

**Luiz Morais:** Só adiando, só

**Gustavo Akira Uekita:** Vai lá,

**Luiz Morais:** adiano.

**Gustavo Akira Uekita:** Fidando. Bora, bora, gente. Bora. Bom trabalho aí. Bom final de tarde.

**Luiz Morais:** Valeu,

**Thiago Lobo da Silva:** É nós.

**Luiz Morais:** tal.

**Thiago Lobo da Silva:** Tamamos junto. Junto.

**Luiz Morais:** Até mais. Ciao

  
  

### **A transcrição foi encerrada após 01:08:25**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
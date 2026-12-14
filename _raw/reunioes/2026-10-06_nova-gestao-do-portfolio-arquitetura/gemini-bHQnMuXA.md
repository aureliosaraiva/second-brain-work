# **ð Observações**  

 out. 6, 2026

## **Nova gestão do Portfólio - Arquitetura**

convidado [Andre Zandona](mailto:andre.zandona@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Caio Quini](mailto:caio.quini@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Camila Vilela](mailto:camila.vilela@creditas.com.br)

Anexos [Nova gestão do Portfólio - Arquitetura](https://calendar.google.com/calendar/event?eid=MXRrZTIzZDFmNnI2MTdldmtpYmZ1NjA0Nm0gYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?usp=drive_web&tab=t.hutv1zwe1vfl) 

  
  

### **Resumo**

Reunião de arquitetura discutiu dados e inteligência de decisão e modelos de propensão e mvp.  
  
**Arquitetura e Modelo Mental**  
Proposta de arquitetura separou dados brutos e Decision Hub. Alinhamento definiu a separação entre canais e processos.  
  
**Paradigma e Modelos**  
Discussão avaliou modelos de propensão e inteligência artificial. Foco mudou para processos operacionais simples.  
  
**Visão de Longo Prazo**  
Proposta sugeriu criar um produto mínimo viável em 15 dias. Catálogo fixo de alternativas viabilizou ofertas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação da ferramenta CDP e registro de eventos** A utilização da plataforma Segment para o registro centralizado de eventos e linha do tempo do cliente foi debatida quanto à sua adequabilidade para agentes de IA e ferramentas alternativas, com a análise diferida para aprofundamento técnico.
  - **Complexidade e escopo do Decision Hub** A arquitetura do Decision Hub baseada em múltiplos modelos de propensão foi questionada quanto à sua complexidade na gestão de fluxos paralelos e atendimentos reativos, exigindo validação de um escopo mais simples para MVP.

  

## **Alinhada**

  - **Criação de camada de dados transversal** Definição de estabelecer uma camada transversal de informações do cliente para conectar e coordenar as atuações internas de diferentes áreas em paralelo.
  - **Adoção de hub de ofertas padronizado** Adoção de um hub de ofertas centrado em um catálogo com alternativas parametrizadas para o cliente, estruturando opções em vez de um motor de decisão algorítmico complexo.

  
  

### **Próximas etapas**

  - \[Camila Vilela\] Enviar mensagem: Enviar uma mensagem para o Renato conforme combinado durante a reunião.
  - \[Thiago Goncalves\] Enviar artigo: Compartilhar o artigo sobre o novo tema discutido para análise do Aurelio Saraiva.
  - \[O grupo\] Consultar especialista: Procurar a especialista de Segment localizada no Rio de Janeiro para obter suporte técnico.
  - \[O grupo\] Documentar ideias acordadas: Documentar as ideias e definições discutidas durante a reunião. Esclarecer os papéis e responsabilidades de cada componente na jornada do cliente.

  
  

### **Detalhes**

  - **Apresentação da Arquitetura e Modelo Mental**: Ana Lucia iniciou a apresentação de uma proposta de arquitetura dividida em etapas para validar o modelo mental antes da contratação de soluções específicas ([00:10:14](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.dq4rmq4wwvrt)). A estrutura conceitual separa dados brutos, inteligência de decisão no Decision Hub e inteligência de canal no Channel Hub ([00:11:47](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.ho9gttsndwjq)). Sergio questionou a nomenclatura e a separação entre canal e a execução de processos como a retomada de veículos ([00:13:00](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.x6wtr6s2ja2v)). A discussão alinhou que o Channel Hub define frequência, horário e abordagem, enquanto frentes de cobrança operam em outras instâncias ([00:14:36](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.j0rg3c57dohy)).
  - **Rastreabilidade e Registro de Negociações**: O grupo debateu a necessidade de unificar dados cadastrais, aplicações e contratos, introduzindo novas entidades para registrar o histórico completo de acordos e negociações ([00:15:59](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.b6q174nhcmc7)). Sergio apontou a carência duma linha do tempo unificada que registre todas as interações e ofertas independentemente do canal ([00:17:15](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.3ijy8ajgksou)). Aurelio Saraiva e Thiago Goncalves discutiram a adoção de plataformas de CDP (Customer Data Platform) para registrar eventos conversacionais e contratuais em formato de linha do tempo lógica ([00:18:39](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.v1p52l2zx3bn)).
  - **Avaliação do Uso do Segment**: Thiago Goncalves demonstrou o funcionamento do Segment no registro de eventos de acesso e propostas vinculados ao perfil da clientela ([00:21:06](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.lgjelqwqjjy2)). Sergio Furio questionou se a arquitetura do Segment é suficiente para abranger dados externos complexos, como alterações no Serasa, multas e limites ([00:22:34](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.mcocguqym5si)). Aurelio Saraiva esclareceu que o Segment atua como um índice de eventos estruturados cujos dados completos residem em microsserviços dedicados, como o serviço de negociação ([00:23:56](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.4hdd6pa7tb9a)). A discussão abordou se ferramentas de pilha de eventos do mercado atendem plenamente a essa estrutura ([00:26:20](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.97p8af8g8s9g)).
  - **Paradigma de Contexto em Inteligência Artificial**: Sergio Furio introduziu uma reflexão sobre tendências em empresas nativas de inteligência artificial que priorizam a maximização do contexto por indivíduo ($N=1$) em detrimento de visões agregadas tradicionais ([00:27:30](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.4ngw7iwe9xsk)). Sergio Furio questionou se o paradigma de bancos de dados centralizados é compatível com agentes de inteligência artificial que exigem profundidade máxima de contexto ao serem acionados ([00:29:51](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.4ren46m7h2gu)). Aurelio Saraiva e Thiago Goncalves avaliaram a adequação do Segment para cenários de baixa latência, mencionando a existência de especialização técnica na ferramenta no Rio de Janeiro ([00:32:11](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.tkbuxv6k3klf)).
  - **Crítica ao Modelo de Decisão e Propensão**: Sergio Furio criticou o modelo do Decision Hub por assemelhar-se a um sistema tradicional de propensão de marketing para disparos em massa, inadequado para contextos reativos onde a clientela entra em contato espontaneamente solicitando produtos específicos, como seguros ([00:36:35](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.l5q2w3f29utu)) ([00:41:32](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.l1863d13zwl7)). Aurelio Saraiva e Thiago Goncalves defenderam que o Decision Hub serve como ponto de partida tático com rankings e regras de negócio ([00:46:01](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.z34jf8wx0wje)), mas Sergio Furio argumentou que abordagens proativas e reativas exigem clareza sobre como os agentes operam e retomam fluxos principais ([00:44:34](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.vwki2klbf7ay)).
  - **Complexidade de Modelos e Processos Operacionais**: O grupo debateu a complexidade de combinar dezenas de modelos de propensão em um único ranking ([00:47:57](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.m1u67b1xbug)) ([00:50:49](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.3yik49oxqwk4)). Sergio Furio enfatizou que o principal entrave não reside na sofisticação dos modelos preditivos, mas na ausência de processos operacionais funcionais e tecnologia para gerenciar fluxos paralelos ([00:52:43](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.8ngek5hv76ev)). Sergio Furio defendeu a adoção de abordagens simples e testes determinísticos para validar MVPs em vez de construir estruturas complexas com milhões de variáveis que falham na prática ([00:51:47](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.o0v0glkkeqdn)).
  - **Fundação Estrutural e Visibilidade Transversal**: A reunião concluiu que existem desafios estruturais fundamentais de visibilidade transversal de dados paralelos aos problemas de otimização de modelos ([00:56:02](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.eeh0ucylcheq)). Sergio Furio reiterou que, sem uma fundação operacional sólida e regras claras para gerenciar fluxos concorrentes — como reestruturação de dívidas versus processos judiciais ou retomada de veículos —, a aplicação de modelos avançados torna-se inviável ([00:57:45](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.u59jbzxdxayy)). O alinhamento final destacou que a arquitetura deve viabilizar a coexistência desses fluxos para humanos, agentes e canais digitais de maneira integrada ([00:59:03](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.utox8g1pw2ah)).
  - **Alinhamento e Descoordenação nos Canais de Atendimento**: Sergio Furio aponta que a empresa possui equipes de vendas e cobrança operando em paralelo verticalmente, o que pode gerar abordagens desconordenadas ao cliente. Aurelio Saraiva concorda com a necessidade de conectar as comunicações. Sergio Furio destaca que é fundamental criar uma camada transversal de informações para evitar conflitos, como oferecer um desconto de 50% enquanto se executa outro procedimento exato no mesmo dia ([01:00:18](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.l9si8h84s889)).
  - **Visão de Longo Prazo e Criação de um MVP**: Sergio Furio discute a criação de uma camada de inteligência transversal com regras determinísticas para garantir a consistência das informações internas e no atendimento ao cliente ([01:00:18](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.l9si8h84s889)). Sergio Furio propõe a criação de um produto mínimo viável (MVP) em 15 dias para simplificar a complexidade operacional antes de avançar para modelos de propensão mais sofisticados ([01:02:42](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.spxczpy3h9e2)).
  - **Definição do Problema Real com os Clientes**: Sergio Furio e Aurelio Saraiva discutem sobre o objetivo de otimizar a melhor decisão diária para cada cliente. Sergio Furio argumenta que, para clientes inadimplentes há 60 dias, o foco não é a otimização ideal, mas sim aplicar alguma solução disponível (reestruturação, desconto, via judicial), visto que o cliente frequentemente rejeita abordagens excessivamente complexas ([01:03:48](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.wsdjsjpvam6)). Aurelio Saraiva e Sergio Furio alinham que a calculadora de propostas precisa ser melhorada, dependendo mais de dados e coordenação entre Camila, a equipe de cobrança e operações para evitar que ofertas de marketing sejam lançadas para clientes em processo de reestruturação ([01:04:55](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.y45sanpmbif5)).
  - **Papel dos Modelos de Propensão e Enablers**: Sergio Furio explica que o conceito inicial de Next Best Action baseia-se em modelos clássicos de propensão de marketing, funcionando como um viabilizador para duas frentes: direcionar a ação correta com o cliente e garantir a coordenação entre diferentes áreas. Sergio Furio reforça que essa estrutura serve tanto para o modelo preditivo quanto para habilitar a sincronia operacional ([01:06:04](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.zfw0a8du1u6e)).
  - **Gestão de Controle e Canais Proativos**: Sergio Furio e Aurelio Saraiva discutem a operação do controle de comunicação (\*control desk\*) ([01:07:19](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.9cckeerij2fi)). Sergio Furio argumenta que a visão tradicional de encontrar o "cliente certo" assume recursos limitados, enquanto o foco deveria ser encontrar a abordagem correta no momento certo, tratando a cobrança como uma ação proativa equivalente a uma campanha de marketing ([01:08:26](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.xqizv48xko5d)).
  - **Arquitetura de Inteligência e Catálogo de Soluções**: Sergio Furio detalha a separação entre propensão de marketing, inteligência de atendimento e motores de pricing ou políticas de aprovação ([01:10:38](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.fus7z6k8d53t)). Sergio Furio propõe a criação de um catálogo fixo de alternativas (um menu ou \*shelf\*) para clientes inadimplentes — contendo opções como redução de parcela, reestruturação, desconto, retomada de veículo, troco (\*top-up\*) ou migração para crédito imobiliário (\*home equity\*) —, acessível por canais como aplicativo, consultores e WhatsApp ([01:13:44](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.yzbcjejuq9rb)) ([01:18:00](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.4yio27yz9pzq)). Aurelio Saraiva e Sergio Furio discutem se isso deve ser tratado como um "hub de ofertas" gerenciado por uma unidade específica de cobrança que mapeie as 8 alternativas padrão e suas condições de viabilidade ([01:16:59](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.v6ph3ikbiy7z)).
  - **Paralelos com Operações de Seguros**: Sergio Furio utiliza o exemplo da área de seguros para ilustrar o motor de ofertas, onde um sistema central consolida cotações, faz o ranking e apresenta as melhores opções, adaptando-se caso o cliente escolha uma via alternativa durante a conversa ([01:20:11](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.6kyo1x6q06ai)).
  - **Dinâmicas de Tela no Aplicativo e Estratégias de Portfólio**: Thiago Gonçalves relata que discussões em andamento sobre o aplicativo envolvem a construção de telas dinâmicas e o uso de agentes para organizar dashboards e estratégias baseadas no comportamento do cliente ([01:22:29](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.h43cjxqwaxe2)). Sergio Furio amplia o conceito para além da cobrança, incluindo estratégias de venda cruzada (\*cross-sell\*) e conversão de produtos (como crédito com garantia de imóvel ou \*auto equity\*), ressaltando a necessidade de disponibilizar menus de ofertas integrados para maximizar o aproveitamento de cada contato com o cliente ([01:23:52](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.uct9ymkhrfy0)). Ao final da reunião, Sergio Furio sugere que as ideias debatidas sejam formalizadas por escrito para consolidar o alinhamento entre os participantes ([01:26:45](https://docs.google.com/document/d/1p8f0zrv-0uCqE-6l1jvfPM-KU3RSFuDXI4xbHQnMuXA/edit?ouid=108913238464406425154#heading=h.bj9w891bffe1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1_aQD6zcnCaXhy85bf4TDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 6, 2026

## **Nova gestão do Portfólio - Arquitetura - Transcrição**

### **00:00:41**

  

**Camila Vilela:** Oi,

**Thiago Goncalves:** E aí, Camila, tudo bem? Eu não sei se o pessoal vai entrar, tá? A presencial.

**Camila Vilela:** eu tô de casa já. Eu fui presencial hoje de manhã só.

**Thiago Goncalves:** Ah, tá. É porque quando é com Sérgio assim, geralmente a gente evita fazer modelo híbrido.

**Camila Vilela:** Aham.

**Thiago Goncalves:** Mas vamos ver, vamos esperar um pouquinho, galera.

**Camila Vilela:** Ah, tá. Mas eles sabem que precisa conectar, certo?

**Thiago Goncalves:** Eles sabem, mas eu falei que se tivesse ruim lá para conectar, gastar tempo por causa disso, eles não se preocupavam que eles poderiam tocar lá.

**Camila Vilela:** Tá.

**Thiago Goncalves:** Depois eu pegava com

**Camila Vilela:** Vou mandar uma mensagem pro Renato. É, por mim também. Eu tô tranquila aqui. Ontem numa conversa com o Sérgio, ele pediu pra gente fechar um pouco do tema no final dessa reunião. Então, por isso que eu pedi para ela me incluir.

**Thiago Goncalves:** a tá. Obrigado.

**Camila Vilela:** Mas eu mando uma mensagem aqui Ja.

**Thiago Goncalves:** CP É, não, não.

**Camila Vilela:** M.

  
  

### **00:09:02**

  

**Ana Lucia:** Mas eu acho que pera aí que eu vou mexer no áudio que acho que tá saindo. Ele não tá reconhecendo. Vocês estão ouvindo?

**Camila Vilela:** Estamos Nice.

**Thiago Goncalves:** Tá me ouvindo?

**Ana Lucia:** Mas o áudio de vocês acho que não vai sair porque não tá detectando.

**Thiago Goncalves:** Põe para sair do seu computador.

**Ana Lucia:** Para sair do seu computador. Hum. tá saindo no meu computador. Pera aí um minuto. Abrindo aqui.

**Thiago Goncalves:** Alô, não se preocupa não. Não gasta tempo com isso. A gente se vira aqui.

**Ana Lucia:** Fala de novo, gente.

**Thiago Goncalves:** Fica tranquilo aí. Não gasta tempo com isso não. A gente dá um jeito aqui.

**Ana Lucia:** Agora não sai em lugar nenhum

**Thiago Goncalves:** Gastou o tempo que não

**Ana Lucia:** não. Mas é que vai dar problema no meu. Vocês podem falar no textão ou

**Thiago Goncalves:** Eu sou um agente aqui.

**Ana Lucia:** tenta de novo,

**Thiago Goncalves:** Tô escutando.

**Ana Lucia:** ti. Tá bom. Beleza.

**Thiago Goncalves:** Tá ouvindo?

  
  

### **00:10:14**

  

**Thiago Goncalves:** Tá ouvindo?

**Ana Lucia:** Eu vou começando aqui a apresentação,

**Thiago Goncalves:** Tá.

**Ana Lucia:** tá? Vou compartilhar com vocês. É, é aqui arquitetura. Isso aqui vai continuar isto não terá mais estratégicando verticalizando na plataforma vai ajudar a gente a continuar essa conversando é primeiro ponto é uma conversa numa apresentação. Eh, a gente ainda não vai falar de solução. A ideia é validar modelo mental. A ideia de arquitetura no modelo mental tá fazendo sentido para todo mundo e a ideia ser de fato uma discussão. Com certeza vai ter pontos aqui que até a gente fez aqui em uma semana e meia alguma coisa não passou, quer dizer, passou, a gente deixou faltar e etc, mas eh é de fato a gente entender se a gente tem uma estrutura comum de entendimento para daí a gente começar próximos passos. solução temos hoje, não temos, tem que contratar, conseguimos começar com alguma coisa que a gente tem e a gente começasse do outro lado. Bom, eh, a gente fez um desenho de arquitetura que que basicamente a gente eh separou em três etapas, apesar que ainda tem uma adicional ali da parte da execução, mas que é depois da inteligência, que separa dados brutos.

  
  

### **00:11:47**

  

**Ana Lucia:** Ah, não apresentei. Perdão. Rodrigo, Sérgio. Sérgio, Rodrigo. Rodrigo pegar algumas de engenharia. engenharia de láso. no na prática, no dia a dia, quem vai me ajudar com essa frente vai ser o Rodrigo e o Edu, que é o Princon, que vocês conhecem, mas tá de férias, tá? Eh, então vamos lá. A gente falou aqui de três partes de solução nessa inteligência. Uma são dados brutos, person asset, as applications do cliente na acreditas que ele foi simulando, fazendo coisas aqui dentro. ali embaixo a gente vai descer melhor, dado bruto, eh, e também os dados calculados, dados de birô que a gente pega. a gente tem uma etapa que a gente tá chamando por enquanto de inteligência de decisão. E aí aqui a gente tá falando muito de modelos, então variáveis alimentadas que alimentam uma camada que a gente tá chamando de decision hub nesse momento e que vai aplicar regras, calcular o NPV de cadação pra gente entender hoje, nesse momento, com o NPV e tudo que eu tenho de conhecimento desse cliente, o que que eu deveria ofertar para ele de ação, tá?

  
  

### **00:13:00**

  

**Ana Lucia:** E tem uma outra camada que a gente tá chamando de inteligência de canal. que aqui é o Channel Hubing. Então, conhecendo por onde esse cliente mais fala com a gente, a disponibilidade, os optins que ele deu pra gente, etc., como eu chego com essa ação para esse cliente? Apesar de no desenho parecer sequencial, que a gente vai mostrar aqui embaixo, não é sequencial, só tá sequencial para facilitar os impedimentos, mas depois a gente vai ter uma parte de use cas não ser linear e ela ser cíclica, fica mais clara. comentar. Pode comentar assim. Eh, o nome inteligência de canal. Uhum. Eh, não parece serado. Uhum. Eu acho que ele chamou ele de execução. Uhum. E o nessa camada tem canais para relacionamento com cliente depois tem processos que não são de cliente, senão que são processos de retomada do carro, buscar apreensão, uma série de coisas que estão envolvidas isso também tem inteligência. Sim, mas na verdade na discussão tínhamos o decision a que pensar o que aí chamamos inteligência de logo e inteligência de canal que tinha que ver com era só e qual é o melhor canal, qual é o melhor momento é a recurrência certa e logo debaixo da camada que era inteligência execução que aqui no estado.

  
  

### **00:14:36**

  

**Ana Lucia:** É, não tá nessa parte, mas tá embaixo ali no desenho geral. Depois a gente colocou, acabou ficando aqui. Também no gusto do canal porque não é un tema de canal frequencia de voces inteligent Fical Não é como acontece por isso estou querendoir porque você está perguntando sobre o framework mental que acho que o framework não funciona porque só lum o channel hub recebe working e decide canal contato horário e abordagem sem mudar a oferta o control 10 leva ao plano a execução como uma voz só Uhum e a frente a lência cobrança automata. Eu posso descer no desenho? Acho que pode ficar mais. Exatamente. Por que retomar não executar no canal? Uhum. Executar em outra frente. Sim, sim. Que eu mostrei ontem tava separado, né? Uhum. Esse do vai direto pra retomada. É, acho que pode ter uma evolução aqui, né? Então aqui quando a gente fala de dados brutos, a gente colocou alguns exemplos, obviamente são mais do que isso.

  
  

### **00:15:59**

  

**Ana Lucia:** Então aqui persons e aí a gente dividiu em dados cadastrais, então o que o cliente informa pra gente de alguma forma ou que a gente vai capturando durante a jornada dele com a gente, os dados enriquecidos, os dados que vem de birô e dados calculados, né? Então, dados da pessoa, dados da garantia, application são todas as solicitações de empréstimo que ele solicitou para pra gente. Isso tendo ido até o final a lo application hoje, né, que a gente tá vendo de mudar de lo application para application para abarcar também seguros e tal. Eh, a parte de L, então, que é a representação de fato das operações de empréstimo, dos contratos que a gente tem aqui. Desculpa, paralela um application, uma isso. Bom, eh, e a gente tá começa, começa, começou a falar de três entidades novas, eh, que a gente tá começando a discutir naquela frente de modernização, de collections e tudo mais que a gente tava falando ali mais cedo, que são as negociações de fato. Acordo a gente hoje não consegue ter uma base única que a gente vê todos os acordos, promessas que a gente já gerou para um cliente, o que que histórico, coisas que já já aconteceu histórico, é por qual canal a gente fez isso?

  
  

### **00:17:15**

  

**Ana Lucia:** ele aceitou. A gente não tem, a gente quer começar a ter essa base da verdade, independente do canal de todas as negociações quebradas ou que o cliente seguiu, né? Eu, o problema é esse um problema um pouquinho um pouquinho superior. Uhum. A gente não tem trazabilidade que acontece na nossa relação com os que Uhum. Compre uma dessas coisas são as ofertas que fazemos para ele. Uhum. ofertas de crédito defapestação, da reestruturação, de desconto, etc. Mas isso são só uma parte das coisas que não temos para direitar. Uhum. Então acho que aí que é algo que marca você também para não é como a gente pode ter aquele timeline de cliente relação começou aqui a partir desse momento o que que acontece é uma linha. Uhum. falo para o cliente isto, o cliente me fala isto, o cliente aperta um botão ou a gente aperta esta oferta, o cliente aceita oferta, o cliente a gente fecha este contrato, sabe? Hum. Hum. Esos eventos, alguns son eventos conversacionais que vão para módulos asociados a o que que aconteceu na minha conversa o que que eu quer falou historicamente e às vezes son eventos contratuais contratos que searon seca de contrato e a ve ofertas ofertas de diferentes tipos.

  
  

### **00:18:39**

  

**Ana Lucia:** Eu só queria que se a gente mergulha negocio que arquitetura de registro de todas as negociações que aí ofereço para o cliente que temos algo que seja eh uma solução un pouco mais transversal que escal componente de segment os eventos do cliente parece que a CP registrad é mas só mas aí na CP deveria talvez abarcando todas as interações que o cliente fez na CRD totalmente construir uma imagem completa no Mas é isso mesmo. O banco é assim, o o o Nubank vai ter um registro tipo linha de tempo de todas. O que está evoluindo a as plataformas que são é tudo que acontece com cliente tudo é um eventinho de tudo isso para você termória ter memória que tudo que aconteceu naquele temp não só o que ele sino que a gente pensa o que a gente propõe e o que ele faz tudo isso são eventos e esses eventos têm um uma categorização do evento. Tem um evento que é uma palavra falada pelo cliente, um evento que é uma palavra falada por nós, tem um evento que é negativa do cliente na casa.

  
  

### **00:19:55**

  

**Ana Lucia:** Nem a gente nem o cliente um símbolo de negativa da ceração. A linha do tempo é só uma representação visual pra gente conseguir entender, mas na prática não é uma linha do tempo sequencial. Uhum. Sim, mas sim sequencial, mas não tem uma forma de ordenar ordenação. Na verdade são todos a história, qual é a história daquele cliente? Não, a história daquele cliente incorporaria fatos que não tem a ver com a relação com a agente. O cliente foi negativ o cliente teve um aumento no negócio do paciente, publicação do paciente do cliente. Isso é um evento do cliente categorizado de uma forma X, porque você não quer ver isso todo o tempo, da mesma forma que tampouco quer ver todas as mensagens ao mesmo tempo. Assim, esse tipo de solução e a a Ana Luciae eu acho que pode ser uma eu investigaria que a solução fundacional nos serve como ponto de partida para criar iso que você está falando aqui e também concordo com isso. Em teoria iso é o que estamos tratando de ter com o comentar ou não pode a gente não tá ouvindo muito bem falar que não

  
  

### **00:21:06**

  

**Thiago Goncalves:** Vocês não estão me ouvindo ainda, né? Então,

**Ana Lucia:** tá reunião um pouco nessa

**Thiago Goncalves:** tá.

**Ana Lucia:** linha eu resolv eu resolv aí pera

**Sergio Furio:** Pera aí,

**Ana Lucia:** aí pera aí pera aí Yeah.

**Sergio Furio:** para, para, para. Estou só eu. Você me está escutando? Pode falar agora.

**Thiago Goncalves:** Tô escutando, tô escutando, Sérgio.

**Sergio Furio:** Todo mundo tem esotado. Sempre tem gente problemas. É um builder.

**Thiago Goncalves:** hoje ah,

**Sergio Furio:** Conseguia resolver para sempre. É que não pode conseguir resolver. E concordo. O builder é o cara que resolve os problemas da sala. Nunca resolveu essa vai fala.

**Thiago Goncalves:** eu tô até tentando abrir aqui. aqui. Daqui a pouco eu vou abrir e mostro para vocês até uma questão mais visual, tá? Mas hoje na segment a gente mapeia uma série de eventos sobre aquele cliente que é na nossa CDP. Então, toda vez que o cliente ou acessa o nosso ambiente ou gera algum tipo de evento, né, seja uma alteração de proposta ou alguma coisa do tipo, isso é registrado na segment, fica vinculado ao perfil daquele cliente.

  
  

### **00:22:34**

  

**Thiago Goncalves:** Então, lógico que tudo que eu quero ter lá dentro da nossa CDP, a gente precisa mapear, então precisa emitir esses eventos paraa CDP e ela fica registrada naquela visão única daquele cliente. Então, posso ter n informações da vida daquele cliente dentro da Creditas lá dentro da da segment, todas as propostas que ele já teve, se ele tem inadimplência, todos os contratos, todo tipo de informação. É, aí depende do mapeamento dos eventos e tudo que a gente quer trazer lá dentro de informação. Então hoje, por exemplo, a gente tem todas as informações de endereço, todas as informações de acessos daquele cliente nas nossas plataformas, tela que ele parou,

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** tela que ele continuou, pré-aprovado. Eh,

**Sergio Furio:** Só para não a gente acho que só para a gente não se estender e a

**Thiago Goncalves:** claro. Ah.

**Sergio Furio:** o ponto que eu estava trendo e este mesmo problema que a fala em dados cadastrón de coisas e que agora na lu fala sobre negotiation eu estou tracendo con mudança de serasa e con dados do carro que mudou uma multa que teve o cara no carro e tomou um empréstimo conro tal escais de límite e a que a pregunta sen querer meio que matar aí o mundo e tentar resolver todos os máis do mundo, a pregunta é se tem alguma se a arquitetura que estamos tentando desenvolver com os segments ou com o que

  
  

### **00:23:56**

  

**Sergio Furio:** seja é a solução certa para resolver todos estes problemas ou não? Eu eu acho que arquitectonicamente é porque é un

**Thiago Goncalves:** Ja. É.

**Sergio Furio:** registro de eventos basicamente o que temos un registro de eventos do cliente. O tema é que temos que definir esos eventos orien da señal está diferentes componentes internas externas o que temos que criar conexão para que todos os servitores que queramos ter estando mas o segment simplemente una rista de eventos en un arquivo ou

**Thiago Goncalves:** Não, não Eh

**Aurelio Saraiva:** pode ser tipo linhas, né, num arquivo, né, eh, tem um dados estruturados e eu tenho um nome do evento, uma data, informação do cliente e alguns complementos de dados adicionais, tá? Mas o ponto que a gente tem que ter de visão é segment não é um banco de dados, né? Eu não vou salvar um evento com todos os detalhes da proposta do cliente. Eu vou falar: "Olha, existe uma negociação X. Essa negociação X, onde que tá os dados completos dela? Tá no serviço de negociation, tá? a pregunta que fica para

  
  

### **00:25:00**

  

**Sergio Furio:** vocês se essa solução que você estão falando é uma solução que nos serve para esse outro troço que também estão falando. Ele serve como se fosse um índice.

**Aurelio Saraiva:** estou entendendo só que eu não sei se

**Sergio Furio:** O índice serve para fazer isso que estamos falando.

**Thiago Goncalves:** Eh,

**Aurelio Saraiva:** eh não sei dizer atualização do

**Sergio Furio:** Eu não sei.

**Thiago Goncalves:** mas esse tipo de informação pode ser mapeada lá. É, no final, assim, sendo bem honesto, a a segment ou qualquer outra ferramenta de CDP, ela é só um uma casca com uma certa inteligência lá dentro do que a gente quer mapear de informações relevantes sobre aquele cliente. O mais importante é a gente mapear quais são os eventos que eu quero ter informações sobre aquele cliente nessa nessa base ou recuperar esse dado e emitir esse evento.

**Sergio Furio:** Eu

**Thiago Goncalves:** O mais importante tá na organização e na padronização de como os eventos são gerados e quais são os eventos relevantes do que necessariamente dá na ferramenta em si. Hoje o mecanismo que a gente tem para fazer isso é através da SEC, que eu tenho uma série de informações lá dentro do dessa base.

  
  

### **00:26:20**

  

**Sergio Furio:** entendi e a minha pregunta continua sendo se a gente pesquisou para garantir que essa solução que a gente adotou com a segment world e qualquer empresa fazendo

**Thiago Goncalves:** Hoje a hoje em relação

**Sergio Furio:** mapeamento de eventos de cliente dessa forma. Sim.

**Aurelio Saraiva:** O que o que o que pode ser questionável aqui, tá? Em termos talvez de ferramenta,

**Thiago Goncalves:** isto

**Aurelio Saraiva:** eu posso fazer isso via segment, posso fazer via CAFCA, que existe soluções, mas assim, no final do dia e as soluções do mercado são pilhas de eventos, ou seja, eu tenho vários eventos estruturados em sequência em forma de timeline, né? Segu apenas uma ferramenta,

**Thiago Goncalves:** Ah.

**Aurelio Saraiva:** então eu poderia substituir por outro, né?

**Sergio Furio:** e para o Marco também uma eu nem sei de onde tenho isto, uns que chamam torre. Eae, tá bom? E então eles se vendem como real time user activity, não? Então ele veio que o conceito dele é cada coisa que o cliente me fala o que faz e cada coisa que eu penso sobre o que acontece com aquele cliente, eu quero ter registrado porque isso me dá informação, me dá histórico, me dá trazabilidade, etc.

  
  

### **00:27:30**

  

**Sergio Furio:** Isto e que nem sei se é para o que estamos falando, tá?

**Thiago Goncalves:** Угу.

**Sergio Furio:** Tom a depois me fala não torre A não serve não non é isso que estou falando, tá? Mas quando vejo isto, não se me está xerando a que tem um mundo que está surgindo em empresas que são nativas de IA que querem maximizar a capacidade de contexto de uma pessoa e que um approach muito diferente ao approach antigo que era você queria ter o contexto de muitas pessoas, então você limitava a quantidade de contexto para muitas pessoas, mas quando você está em um n de igual a um, você não quer ter quatro dados colocados de 10 milhões de pessoas. Você quer ter 1 milhão de dados de uma pessoa e quer acessar esse milhão de dados quando você quer tomar uma decisão hiperpersonalizada.

**Aurelio Saraiva:** Ora

**Sergio Furio:** Isso me me dá a sensação de que tem algum bom, tem turma que está tendo este mesmo problema que a gente está descrevendo, é um problema novo. E isso estou meio que querendo fazer um pressure testing de que a solução dos segmentos que eu escuto de lá desde tempos prehistóricos que seja a solução que também é adaptável para eh na mundo que está a solução é o uso que a gente faz.

  
  

### **00:28:42**

  

**Sergio Furio:** ese está clarísimo. Ou sea, o negócio da do uso que a gente faz está clarísimo que a gente não está facendo uso. Eu estou esforzando a facer provocación para garantir que quando a turma veña con porque a gente está falando com consultores, o consultor está olhando aí a ristras de comunicación de conente e está vendo aí as propostas que a gente fez de se ou se uner que estaba falando antes a Jensar

**Aurelio Saraiva:** de casa, vamos analisar esse tema. Se você tem um artigo, alguma coisa aí,

**Thiago Goncalves:** Vai dar acho que só para trazer um ponto.

**Aurelio Saraiva:** manda isso aí para mim então para eu ver o que que esse tema novo aí,

**Thiago Goncalves:** Так.

**Aurelio Saraiva:** porque eh esqueci é que toda hora surge um tema novo.

**Sergio Furio:** Esto só querendo tentar garantir que você sempre

**Aurelio Saraiva:** flexão vou passar, mas está

**Sergio Furio:** arquitectura eu acho que o esquema conceitual é o mesmo de pode ser outra ferramenta pode está de diferentes

**Aurelio Saraiva:** e o que é o dado bruto para estar descentralizado Ja.

**Sergio Furio:** componentes, não?

  
  

### **00:29:51**

  

**Sergio Furio:** Aqui o que estamos creando un reisto centralizado de todos os eventos do cliente que parcial porque senão estaríamos creando un banco único de dados para toda a crédit mas iso é o que queria provocar só para eu sei que o que falo é uma estupidez e que historicamente nunca teria sido feito assim, tá? Ou sea, você nunca vai ter toda a informação histórica com todo o detalhe de todos os clientes disponível. Tipo, por isso não é bom, claro, tá tendo, tá querendo ter o mundo, tá? Isso nos tempos antigos não fazia nenhum sentido para que vai fazer iso no mundo que a gente está falando de que temos uma gente que está dormindo e que a gente acorda a gente para trabalar e acordamos determinado por algum estímulo que acontece aí de repente p\*\*\* será que o paradigma é o mesmo e o paradigma não é diferente porque se eu tenho 3 milhões de agentes que estão dormindo e eu hoje acordo a uma agente eu quero que aquele agente tenha Sim. toda a profundidade máxima. Então, como faço para fazer, cara?

  
  

### **00:30:54**

  

**Sergio Furio:** Acorda então aparece como transformer. Então, sai com tudo, não? Ele era pequeno, estava dormido, então sai com tudo,

**Thiago Goncalves:** Nej.

**Sergio Furio:** não? Então claro, se ele acorda, ah, pero, vamos a revisar aqui onde que estava aquele banco de dado que est buscar aqui o banco de dado não me parece que o mundo está feito assim,

**Thiago Goncalves:** อ

**Sergio Furio:** não. Mas o para que mudou? Está claro antes non para que, agora ten agora o como fazer o que eu tenho a dúbida de que a solução arquitectónica de sistemas tenha que ser ter un banco de dados único para todos. que vamos a ter un registro cada cliente un registro totalmente completo a nivel de eventos é o primeo que eventos queremos que basicamente todos os eventos de cliente queremos ter un reistro centralizado do cliente logo a profundidade non pode ser toda porque senão é que vamos a decomisionar todos os bancos dados que temos e crear un no únicoo parece como imposible ese equilibrio entre reisto completo con la profundidade parcial que a profundidade completa nos componentes de etc.

  
  

### **00:32:11**

  

**Sergio Furio:** É o é o equilíbrio que temos que encontrar. É que conceitualmente

**Aurelio Saraiva:** eh, emitir vem, registrar ele em formato de timeline de forma lógica. Isso é um conceito claro, independente da tecnologia, se é de A ou no. O ponto que a gente pode questionar aqui é qual que é a ferramenta que a gente tá usando para trabalhar. Se é segment, se é sei lá outra ferramenta do gêno. No final do dado, eu tenho dado que eu posso levar qualquer lugar.

**Sergio Furio:** para que muda? pode ser que para que mude é como aquele negócio tipo antes estábamos tendo eh a história do brain que estava pensado para texto e no momento em que a gente quer ir para a voz aí fodeu a latência, não? Então já não serve. Então esse é o tipo de provocação que estou mesmo que tentando fazer. Se o segment estava pensado para quê? Para de onde vem o segment de marketing para ter os eventos e pode crear modelos de propensão ou seja que não tem nada de necessidade de latência.

  
  

### **00:33:04**

  

**Sergio Furio:** E agora de repente está querendo usar isto ou mesma solução para uma agente que acorda no momento determinado e fala com o cliente é a mesma história. Não, essa provoca sim. Então para temos duas provocações, essa e logo a a provocação a profundidade que queremos centralizar ou manter descentralizado. Vamos e foi um pouco solução quando a gente foi construir porque a gente sabia falar que a gente tem

**Aurelio Saraiva:** Isso que a gente não falou.

**Sergio Furio:** hoje podia limitar. Ah, perfeito. Só só informação que na Tío tem uma especialista de segment que tá no Rio que o Erica falou comigo hoje sobre isso da Tib tá então tem uma especialista de segment tá no Rio que pra gente procurar ela para poder ter essas essa probabilidade aí na na técnica. Tá, tá bom.

**Thiago Goncalves:** É,

**Sergio Furio:** Eu passar mais

**Thiago Goncalves:** se você não, só ia comentar aqui que eu abri a segments quisessem ver como é que é o perfil pessoa mostrar, mas acho que não agrega nada.

**Sergio Furio:** é acho que sóis.

**Aurelio Saraiva:** a gente conseguir passar pela maior parte do material, a gente depois

  
  

### **00:34:03**

  

**Sergio Furio:** A gente também começou a falar aqui de interações. A gente não tem de fato hoje alguma coisa que tá estruturada, carregando todos os contatos do mensagem que a gente tá conversando com cliente, a gente trouxe aqui e uma frente de preferências. Então quais são as do cliente, quais são os canais de dados preferidos? E aqui pode ter também uma questão de enriquecimento, são dados de virou que traz contato, no mercado, o pessoal tá respondendo esse contato, etc. Tá? Obviamente no final tem uma aprovado de uma 360 clientes que tudo isso os ls do etc

**Aurelio Saraiva:** A gente tem uma camada de dados brutos

**Sergio Furio:** decisão que a gente colocou nome de e não se apeg exemp a ideia

**Aurelio Saraiva:** aqui necessariamente só os modelinhos que a gente colocou

**Sergio Furio:** aqui é a gente Então,

**Aurelio Saraiva:** crédito, modelo de cobrança, modelo de propensão.

**Sergio Furio:** e aqui o quanto as coisas vão mostrar a gente, a gente foi entrar e etc. Mas a ideia é esse J ele ser,

**Aurelio Saraiva:** Seja disparado.

**Sergio Furio:** né, por simples, a gente colocou um exemplo diariamente, a gente pega tudo que tem na base e a gente tentando maximizar o MP de cadação junto isso aqui com algumas regras mais duras e etc, puxando os dados que a gente esqueci e entende eh o tipo de chegar aqui, que é um, né,

  
  

### **00:35:32**

  

**Aurelio Saraiva:** ofertas por NPV.

**Sergio Furio:** uma alterada com uma oferta principal aqui, uma decisão principal e algumas alternativas de acordo com probabilidade limite de da negociação até onde a gente pode ir. Eh, além do diário, tem essa questão dos eventos que a gente tava falando. Então, a questas, né? A gente colocou alguns exemplos, claro que isso não é tudo, mas a gente teve uma nova dívida no mercado, comprou alguma coisa, a gente tem que atualizar os os dados que estão aqui em cima e recalcular alguma coisa com com esse novo dado. A garantia mudou, o cliente entrou em pagamento, eh atrasou um pagamento ou fez um pagamento. Então tudo isso alimenta de novo a camada de dados. A camada de dados atualizada, a gente roda alguma coisa real time, porque a gente sabe que depende bet falou que hoje

**Aurelio Saraiva:** estar poderia mandar uma notification.

**Sergio Furio:** José avisando que o boleto dele vai vencer, mas ele, eu reconheço que ele acabou de fazer param de novo, tá? Acho que a conversa de ontem trazendo ela aqui, não?

  
  

### **00:36:35**

  

**Sergio Furio:** Eh, para para mim o modelo do decision, do jeito em que está explicado aqui, como tem um monte de coisas aqui, é conhecimento, eu eu boto na trituradora e tomo uma decisão e essa decisão já não é só uma, senão é um ranking, não? 1 2 3 4 5 eh é um tipo de comportamento que conceitualmente faz muito sentido na no tipo de trabalho de marketing. Modelo de pensão, pá, propõe isto para o cliente. Só que quando você entra lá nessa conversa ou a gente entra ou um consultor entra, aí a conversa te leva para outro mundo. E a o que tenho dificuldades em entender que aí tem um agente que está trabalhando com o cliente e que esse agente tenha que voltar para tomar outra decisão. Aí eu não entendo bem como fica a quebra entre o que é um modelo simplesmente de propensão para criar um estímulo que seja só um estímulo inicial. ponto de partida. Isto será quase como eu sou um comercial e eu tenho três balas para

**Aurelio Saraiva:** Tur

**Sergio Furio:** o dia ligações.

  
  

### **00:37:53**

  

**Sergio Furio:** Quais são as desligações e quais são os pit daquelas desligações? Mas isso é algo que um input meu. Você me entrega às 9 da manhã e eu já tenho, já tá, tá num papel, é fixo. E aí eu como comercial pego primeiro a ligação, faço a ligação, tá bom? Então, na ligação aí comercial ou um agente, ele passa a interagir e começa a entrar novas variáveis. Essa segunda fase, eu enxergo ela muito mais como a fase que está dentro do cérebro do agente. O cérebro da gente, um cérebro rápido, é como thinking slow, thinking fast. E cara, tá, tá lá. Eu falo isto, eu pensava ó, eu te proponho que faça um top e a cara da cima me botou na lista lead de top, não? Então fala te propap e cara, sei lá, me responde qualquer coisa. Automaticamente o a gente vai ter que pensar para ver como reage. Esse pensamento sobre que reage, obviamente tem as quatro propostas que estavam por aí, mas já mudou alguma coisa. Alguma coisa já mudou.

  
  

### **00:39:04**

  

**Sergio Furio:** Então ele volta ou ele fica aqui embaixo? E então, portanto, o decision é só um cara que tem uma missão marqueteira de startar o jogo. Eu acho que a a a primeira derivada é o modelo que você falou, não? que a propens que ter tarefas e já se executan con inteligência cursal eu veria que essa essa parte de abaixo é uma delegação por atribuições, não como você tem que fechar un top de un marco de actuação con inteligencia da gente executers no que tornar de volta quando de ter sentido falar con ese cliente. de porque o que ten que falar é de uma renegociação mais ampla, não? Então para mim é um pouco como o espaço da atribuição peloente, se você se move dentro deste espaço, você pode conversar, pode negociar, pode far, etc. Mas se você precisa e essa conversa de repente mudou e o cliente não quere falar de papi, quere falar de que quere facer yendo ao extremo, de que quere facer una contrataxa de un seguro, non? caso claro não pode continuar a gente executando que ter uma forma de voltar arriba para dirigir eh se novo caso com o cliente, não então mandar para um agente de vendas para começar o processo de venda desse mundo.

  
  

### **00:40:34**

  

**Sergio Furio:** Então, mas é que voltamos ao mundo de aquele agente é um agente único, são múltiplos agentes, um agente de relação com o cliente, tem o negócio da execução e tal, não sei, não, a mim não me está gerando bem, tá? Do jeito em que estamos falando e e algo que nós mesmos temos discutido, tá? Mas do jeito em que estou vendo, eu vejo que tem um componente daqui que não tem nada a ver com seu cerebro empresarial, senão que é uma modelo de propensão para um estímulo de campanha. A mim me está dando essa sensação. Se o cliente me ligasse, não teria esse estímulo. E o cliente me está ligando com um objetivo e aí teria que ter, igualmente teria que ter uma capacidade de decisão de como faz coisas, como reestruturo, como tal. Então isso me está indicando a que toda aquela árvore que você criou é só um modelo de propensão para uma primeira oferta, mas tem outro mundo. É uma coisa, mas eu acho que ele tem, ele vai ter uma, vai ter o ranking de várias coisas.

  
  

### **00:41:32**

  

**Sergio Furio:** É, ele vai ter os rang de onde coisas estão permitidas, vai meio da negociação e isso vai tudo da inteligência da gente. Agora, mas pega peg pe p pega o lado contrário. Não é você quem liga para o cliente, é o cliente quem te liga. Uhum. Como funciona? Ele vai chamar rapidinho o que já estava rodado para aquele para aquele cliente que rodou todo dia. Não, mas é que o cliente não te está pedindo que você pensava que era bom para ele. você tinha falado no seu no seu mundo, no seu mundo legal era oferece top, oferecer reestruturação, oferece tralá e tal e o cliente te liga falando o que é e ele quer um seguro. Pera aí, vou eu vou perguntar pro meu gerente. Tá tudo bem? Eu acho igual aquela discussão maluca lá que a gente tava tendo de putz, a gente tem hoje um agente, outro agente, mas será que no futuro não vai ser o mesmo agente, porque vai ser inteligente demais? É isso. Acho que uma questão de tema.

  
  

### **00:42:25**

  

**Sergio Furio:** Por isso que eu quando eu vejo essa eu não me preocupo tanto com isso. Para mim isso é um negócio tático de curto prazo. Aonde me preocupa na falar desse cara que o pique ele faz uma continha lá porque isso é um modelo que o cai tem que tem que fazer o modelo que você tá mas aí vai de novo a outra provocação que a gente fez ontem. Ontem na a gente falou cuidado com a história do decision hubis hubo um tema de propensão de ofertas mas tem um tema que são regras regras duras regras duras se você não pode dar um empréstimo de mais de un 50% da LTB para o perfil de cliente você não pode dar um preço que você defina. Então, quem é o que cara que estrutura a operação que estrutura a proposta? Não é o decision, isso está no outro lugar. Então, por isso te estou falando, cara, é um modelo de propão só. O decision que estamosando aí é um p\*\*\* modelo de propão de marketing. Não tô vendo mais inteligência aí dentro.

  
  

### **00:43:32**

  

**Sergio Furio:** Outra coisa, ele está falando: "Eu quero propor um top, tá? Eu quero propor um top. Tu calcula top que top posso oferecer? Mas ele fez modelo de propensão. Ele foi lá e perguntou: "Me dá, fala o que fala, o que faço?" Isso foi um modelo de propensão que está pensado em informação que tenho do cliente para atacar ele. Agora falou esse negócio de novo, o cliente é quem entra em contato e te fala: "Eu quero um seguro, você vai voltar essa cara do modelo de propensão?" Não, você fala este quer um seguro, vou vou cotar um seguro e me vou ir ao cara que faz a precificação e estruturação do seguro e resulta que aí esse agente pode ser até que vaia para outro tipo de gente que fala cara se un quer un seguro, lo normal é que você também ofereça un crédito para fazer o limite e faza aí un crosself. Mas por que iso que tem a ver con todo o modelo daquele de propensão das cinco ofertas que estaban pensadas originalmente en base a un monche de de cousas que aente tinha pego ou de datos brutos do cliente?

  
  

### **00:44:34**

  

**Sergio Furio:** Aí que me estou perdendo mas também uma viagem. Você eu entro numa loja de carro, aí eu falo o vendedor, eu quer não vai te responder, pera aí, deixa chamar e o que é vendedor de moto, qual que é o problema disso? Por que que eu tenho que estar preparado e para um caseado desse? Não é que não é isso, cara. E que a diferencia entre você ter un tres caras que están nessa mesma concesionaria dentro deun call center la fecha ligando a cliente para facer uma proposta que ele ten que ir con un scrit específico e convendo un cartão se não é um empréstimo e se não é un seguro versus o cara que está o vendedor de loja que não estáendo ligações e que está recebendo clientes. Son do perfis completamente diferentes con inteligencias diferentes. Uma é prochiva, a outra é reachiva. Uma tem um pensamento de cara vou propor isto, se não isto, se não isto e reajo, a outra é o cara me fala e eu faço aqui um trabalho já sabe o que ele tem de disponível de tudo para oferecer que não bom tá entendido na sua porque temos um plano que está avisado inteligência um pouco concentual todo deciso temos outro plano que sonentes que talvez no futuro como falamos va ser um único que vai fazer todo que é o que temos unente orquestador o siente conecta con va a orquestador no que va a comer ego dependendo que cliente estáendo va direccionar para

  
  

### **00:46:01**

  

**Sergio Furio:** unente especialista de seis de colección cada um por produtos o que temos hoy agentes inteligando aquí de não falamos Está tem inteligente quer di que a inteligência está no próximo está dentro da pero pronte os espíritos não combinação pronte então a inteligência de cursal de de top de está aqui de se deveria estar em caso de estado portó a inteligência de venda está aí sim não a condição não a condição para o cliente não os limites de aprovação são iss Bronte, skits e conect a inteligência o bron skills son casísticas específicas que tener, non? Os conectores son aos motores en que son os que traen as regras, non? Si. Então iso é o que temos aquí. Então isto é o que quando falamos de inteligencia de ser usado máis ou menos é o mesmo que estamos falando, non? E o ATV teve essa intelicência de como fazer como negociar um top ou a cor de uma 30 ou que seja. Se vamos a decision conecta ou não conquest parecido, não orquestador que sabe completar o cliente se o cliente está llamando e pide fazer o teu paper se orquestrador está llamando alente contactando cliente precisa ter essa inteligência de conoente quero vender algo estruturado contrato, não exatamente o Estamos falando aqui com a inteligentar un pouco são as inteligentes que estamos falando.

  
  

### **00:47:57**

  

**Sergio Furio:** Isto pode ficar complexo porque temos un montón de modelos de propens etc. que precisamos ter un MVP, eh, porque isto que temos aquí conceptualmente é perfeito, mas é tan multivariável, é infinito. Vamos a combinar todos estes modelos que temos aqui para traducir iso enri para fazer um rango. Tudo isso que tem aquí, o que que é? As caixinhas que são essas caixinhas modelos modelos de quê?

**Aurelio Saraiva:** habilidade influenza

**Sergio Furio:** 20 modelos de provenso como vamos a traducir un MP que un ranking un poco loucura, não trataria de crear um MVP para entender que estamos falando prtic MPo se traduce la inteligencia doente la práctica ser conocida entre unente

**Aurelio Saraiva:** dúvida se a gente vai falando, se

**Sergio Furio:** uma coisa ou se um tem uma forte relação com o outro. Uhum. Talvez eu acho que é porque tem essa questão. Uma coisa é a gente tá vendo o que tá acontecendo com o cliente, rodou um círculo diário e entendeu que precisa startar uma comunicação com o cliente, né? E aí eu acho que pode acontecer essa comunicação com base nos guardios.

  
  

### **00:49:28**

  

**Sergio Furio:** Aí tem um pouco de certo, tá? Mas eh o cliente tá contactando a gente e aí a gente tem várias coisas para calculadas, mas ele quer contar como seguro. Não faz depende se é um cara que tá

**Aurelio Saraiva:** sair ofertando outras

**Sergio Furio:** vivendo e me liga para saber que ele quer comprar um seguro,

**Aurelio Saraiva:** air

**Sergio Furio:** se eu quero falar com ele que eu quero cobrar antes de vender o seguro ou se eu quero vender o seguro, devo cobrar. É uma decisão que a gente tem que tomar. Uhum. Então assim, se você entra hoje e o falar que eu fiz com C6, o C6 fala o cara tá devendo, ele não deixa o cara ultrapassar do app para outra coisa enquanto a gente faz o acordo, certo? É uma decisão que a gente tem que tomar isso ter aonde? Deciso na verdade Sim, mas só entre a situação de rápido, não existe hoje o que temos hoje, o que temos hoje são contextos fragmentados, completamente fragmentados, não? n conexão entre contextos é um extremo ass ideal de dentro de 5 anos pode ser un decision que rodando motores paralelo calculando facendo un ráico maso avisado logo pr eu que o desafio como podemos ser práticos entre as tu crear algo que é moor que a gente te olura de combinar 200 varbl

  
  

### **00:50:49**

  

**Aurelio Saraiva:** É por isso que me preocupa muito mais quando a gente tá discutindo isso. aqui.

**Sergio Furio:** O primeiro modelo, a primeira coisa que a gente queria oferecer já era complexo para caramba. E não era a planilhinha do Excel do put é muito simples calcular o NPV de simples é sempre que você queira fazer simples,

**Aurelio Saraiva:** muito

**Sergio Furio:** no momento que você bota este cara na sala e que quer botar 35 modelo aí esqueça. Não, não, tá na boa, não me não me malprete tanto. Os MMPs são simples não são complexos,

**Aurelio Saraiva:** são simples.

**Sergio Furio:** são simples e se fazem simples. Quando se liga para uma pessoa que cria coisas que são complexas, obviamente as coisas são complexas e por isso essas pessoas não se liga para fazer MBPs. A gente não tava pensando no MVP, a gente tava pensando que quando você fala assim, pô, mas eu devia ter feito essa retomada desse carro mesmo, que que teria acontecido se aconte? A gente tinha falado de não ligar para data sence. Ainda tinha falado.

  
  

### **00:51:47**

  

**Sergio Furio:** Ainda tinha falado. Tá bom. Tá bom. Beleza. Vai garantir porque que senão data science entra quando está todo feito e aí fala vamos a optimizar as coisas. Aí é quando entra no ano é uma p\*\*\* loucura. A gente tem cousas que temos millones de data points e que não están optimizadas porque datas não tem tempo e a gente tem algo que não tem nada que está a zero, estamos no mundo conceitual e queremos crear 45 modelos para resolver o problema. Não existe concordando, mas o ponto é o cliente que está com 33 dias de atraso com essas 20 conções, a gente fala assim: "Eu acho que eu devia oferecer essa primeira coisa para ele." Não, eu acho que devia ser a outra, porque você acha uma coisa, eu acho outra. Quem tem que fazer um modelo, modelo de probabilidade com campos possíveis de modela. Mas, mas, mas, Fabiofazer, a gente não começa a fazer todos. Então,

**Aurelio Saraiva:** Normalmente

**Sergio Furio:** múltiples cfounders normalmente não funcionam bem, não correm rápido e vão diar para c\*\*\*\*\*\*.

  
  

### **00:52:43**

  

**Sergio Furio:** Normalmente tem uma pessoa que toma a decisão e essa pessoa se cansa de ver que o dinheiro se está perdendo por fazer estupideces, que ao vez de testar algo determinístico, vou fazer isto e se não fazo isto e se não fazo isto e testa. É assim de simple, cara. para que vai montar algo com 8 milhões de variáveis quando pode fazer algo muito simples? Por que você vai fazer isso? Por que você quer criar algo complexo se você pode executar algo fácil? Qual é um exemplo? Porque vai ter uma performance que hoje não tem nada, só está melhorando. O problema de tudo isto não é se o modelo é bom ou ruim, é se a parada funciona, que que hoje não funciona. Hoje não temos capacidade de gerenciar um processo. Isso é o problema de hoje. Não é se somos inteligentes ou não, é que não temos um processo. Não tem tecnologia. As caixinhas onde se faz isto, se passa para aqui, se volta, isso não existe hoje. Então não é um problema de modelos.

  
  

### **00:53:41**

  

**Sergio Furio:** for variables, una terversal do cliente que no está fragmento que queremos criar como gerenciar de cliente para poder

**Aurelio Saraiva:** Ora

**Sergio Furio:** gerenciarmo de retoman Ho. Eso. Podemos fazer monto básico mais sofisticado ou por 100 modelos projetivo avisado transversal o mais rápido possível para testar importante transversalidade ao nível de sofisticação pode ser bem básico. Básico. né? E esse esse problema sobre eh o que ofertar pro cliente, né, que eu acredito que entra naquela parte de três opções, vamos simplificar, três opções. Se o agente não der conta, vamos dizer assim, se o cliente quiser uma outra coisa, hoje eu transbordaria

**Aurelio Saraiva:** esse assunto como resolveria como ele resolve hoje.

**Sergio Furio:** de NVP, tá? Mas não non resolve ho transpensidade porque você transborda mano de cobrança. Non não não conversalidade porque você transborda o mano de cobrança e o mano de cobrança está pensando cobrança. Um carro de cobrança aqui. Não sei. Voltando. Qual que é a expectativa? É qual que é a expectativa? Eu e de novo eu falei assim não se apeguem aqui nos modelos qualquer dizer que a gente vai fazer.

  
  

### **00:55:10**

  

**Sergio Furio:** Óbvio, a gente não vai esperar ter tudo isso aqui e entender se é tudo isso aqui para começar a mudar alguma coisa aqui de novo. É uma questão de modelo mental. É mais ou menos por esse caminho, etc. Tá bom. Não, aí na ras, etc. Ajustou o modelo mental, tá bom? Qual que é o MDP? Que é o que a gente tem hoje para rodar com as ferramentas que a gente tem, que podem ser as melhores ou não, pra gente validar a ideia. Si, mas mas hoje o problema hoje o problema está em identificar qual é a melhor solução que queremos fazer para aquele cliente. É aí onde está o problema, que eu não sinto que seja isso. O problema que ho tenho é que tem a Camila,que não fala com cliente e o que fala com cliente que não sabe o que está acontecendo no enchamento e umas coisas não se falan com as outras. E a gente sabe que a solução é uma solução que passa pelos dois lugares ao mesmo tempo.

  
  

### **00:56:02**

  

**Sergio Furio:** Então, como se resolve esse problema? Isso não não são modelos de propensão. A gente não tá ordenando os problemas para resolver o primeiro, depois segundo teriro. A gente tá tentando revisar o modelo como um todo com uma visão nova. Sim.

**Aurelio Saraiva:** Gente,

**Sergio Furio:** Então eu mais energético do modelo não não por urgência,

**Aurelio Saraiva:** eu concordo que

**Sergio Furio:** não por urgência mais crítico, eu que mexe mais a rolha mais ou bom ou de fato não está

**Aurelio Saraiva:** este problema a gente tá a carta 18.

**Sergio Furio:** problemas. Não, não está entendido, mas é que são eh deixame falar iso de outra deixa falar de outro jeito. Tem problemas que são estruturais, tem problemas que são de otimização. Modelos são problemas de otimização. Modelo é otimização. Você pode ter algo muito básico que performa X e você vai colocar cada vez modelos mais sofisticado para que melhorem a performance. Se você não tem uma fundação, se você não tem o como se trabalha, é impossível. Hoje não temos como se trabalha.

  
  

### **00:56:55**

  

**Sergio Furio:** Claro, falando isso. Por que que eu tava falando que eu não tenho mais clareza na parte dos modelos porque o a gente vai se alinhar é tempo de trabalho. OK. O que a estrutura, a transmissalidade, a informação, a informação tem que ter visibilidade

**Aurelio Saraiva:** pra gente essas coisas para mim elas são muito mais claras

**Sergio Furio:** sobre se o consultor tá falando e as coisas. Isso é óbvio. Isso para mim é uma questão de vontade.

**Aurelio Saraiva:** de estrutura do da ferramenta que

**Sergio Furio:** Isso para mim é uma questão de Mas que não é não é Camila,não é Camil ou pegando exemplo que você tá não pegando só o exemplo. A gente tem um problema deidade de informação transversal, a gente tem umas

**Aurelio Saraiva:** problema de coisas que acontecem em paralelo. Mas essas coisas para mim elas são não tem discussão. Ela é e a garal tá colocando aqui na arquitetura como a gente vai resolver.

**Sergio Furio:** óbvio que a gente tá resolv

**Aurelio Saraiva:** O que não é para mim é dos modelos.

  
  

### **00:57:45**

  

**Aurelio Saraiva:** Por isso que eu tava falando dos modelos.

**Sergio Furio:** a imagem que temos só duas soluções possí eh reestruturar o curso de parcelas ou dar um desconto de equitação

**Aurelio Saraiva:** F.

**Sergio Furio:** 50% restão de parcelas com só desconto de 20. Tá bom? E imagina o contrário, não? Eh, o ponto para mim não é se é não é criar um algoritmo para ver se proponho mais o A ou o B. Posso falar que 50% do são neutros. eventualmente eu tenho claro que seja melhor uma série de cálculos, de propensões, etc, para propor muito mais o A do que o B. Sim, mas hoje o desafio é garantir que eu posso atacar o problema de o cliente pagar com qualquer dos dois. E como são dois temas que são diferentes, eu não estou vendo claro como a gente resolve isso em tecnologia. Não estou vendendo claro, quando eu boto um terceiro que é aar, retomar, etc. ainda vejam mais complexo, mas não por modelos de propensão, não por toma de decisões, senão por como se gerenciam fluxos em paralelo.

  
  

### **00:59:03**

  

**Sergio Furio:** São fluxo judiciário, retomada, paro no paro, com uma conversa que está acontecendo com o cliente sobre me pageto com uma conversa de reestruturar. Isso eu não estou enxergando de como funciona isso. Isso que me está preocupando. É muito menos um tema de decisão sobre o que que é melhor que vá acontecer e acho necessário e tem que ter um módulo. Mas é que do jeito que estou vendo aqui é como estamos falando muito sobre isso, sobre queremos ter um monte de dados para poder tomar a maior decisão possível e estamos falando pouco sobre isso ou outro que é a arquitetura que me permite que a parada funcione. E eu estava meio que querendo que falar do contrário, não? O sea, abrir un pouco mais a caixa explica como funcionan esos fluxos na tecnologia que me viabiliz com humanos ou com agentes ou com o ou com os diferentes canais e em pequeno uma inteligência que me permite que todo iso funcione de uma forma mais eficiente. Okay. Não, melhores tomar de decisões se faz sentido que falei, porque toda essa arquitetura que está aqui tentando eh falar tem que funcionar para humanos, porque a gente já sabe agora que não só os agentes resolvem, que os humanos precisam, para agentes, para a web, para a web, para diferentes canais que tem que possibilitar que esos fluxos aconteçam ao mesmo tempo.

  
  

### **01:00:18**

  

**Sergio Furio:** Non sei se vou a falar conectado ou não vamos a falar que o na realidade do time de Renatotemos un time de ventas un time de time de cobes que traballan em paralelo verticalmente é o problema que podem estar falando en paralelo con novo cliente no extremo e vias paralelas personas que não ten coordenação

**Aurelio Saraiva:** Er

**Sergio Furio:** entendemos Estamos falando a capacidar una primera camada de transversal inclusive una inteligencia propens a cliente e a no desculpa falar cliente coisas que falo com o cliente e coisas que fazo estar o cliente e que as duas coisas se relacionan. Sim, sim, sim. Exato. Tipo, eu não posso estar falando para o cliente que faço uma proposta de desconto de 50% e ao mesmo tempo estar fazendo hoje mesmo um açamento. Exato. Faz sentido. Então as duas coisas tem que estar conectadas. dos camadas una inteligencia de que estou executando conoc de comunicação como una comunicação de mas esta camada importante crear transversal para ser podemos un mpisto en 15 días a forma de garantir de construc compresa o RP mesmo no que va a ser tal vez son reglas determinísticas de que acontece en que ordem dependendo situaente una segmenta básica no ser un salto importante porque pares descoordenados descoorden da negociado etcé Então é eh a a gente um dos componentes fundacionais de uma visão de longo prazo seria ter eh a informação disponível transversal com na atuação com o cliente e nas coisas que a gente faz por dentro de casa.

  
  

### **01:02:42**

  

**Sergio Furio:** Isso é válido tanto para o curto quanto para o para o longo. Sim. Hum. eh condição necessária, mas não suficiente, não te vai resolver o problema, mas ter a a informação disponível te permite depois criar ação sobre essa informação e aí você sugiere, será que dá para querer M.

**Aurelio Saraiva:** M.

**Sergio Furio:** para ver como funciona este negócio. Qual é o objetivo de MVP? O objetivo desse MBP é pronto é simplificar essa complexidade. Simplificado, mas esta complexidade não está por isso, esta complexidade está por outro motivo, está por a gente querer botar o foco em modelos de propensão. Sim, sim. Por iso antes de entrar nessa complexidade de modelos de os modelos de propensão e não é os modelos de propensão é como todo iso colapsa MV un ranking una transversalidade do cliente. Então o que estou falando é crear primeiro a transversalidade do cliente e a complexidade sofisticar isso todo o saquero hum eu não sei se esse é o nosso problema, tá? Lucas pode dar uma opinião direito para mim. Eu não acho que o nosso problema hoje é que eu tô falando duas coisas.

  
  

### **01:03:48**

  

**Sergio Furio:** Qual é o problema? Esse hã qual é o problema? O problema é que eu não sei o que fazer com cada cliente,

**Aurelio Saraiva:** Por isso que a gente falou tempo atrás.

**Sergio Furio:** porque você não sabe o que tá acontecendo.

**Aurelio Saraiva:** A gente não sabe qual é melhor

**Sergio Furio:** Falando a tá falando com os times dois meses atrás a gente começou discussões a gente falou assim: "A gente gostaria de ter uma decisão todos os dias qual que é a melhor decisão pro cliente". Concordamos que a gente falou e não temos certeza de que esse seja o caminho certo. Bem, eu eu porque quando a gente Fábio, quando a gente está falando por um cliente que está em 60 dias, você não se importa de qual é a melhor solução para o cliente, você se importa é que pegue alguma das soluções que você tem, tanto po reestruturação, desconto, entrável ou ir pela via judiciária. saber o que que é para fazer um bom exercício intelectual super legal, mas não tenho claro que seja esse o caminho. Eu vou ser o cara que melhor sabe o que vai otimizar a minha adisão com o cliente p\*\*\*\*, mas o cliente não quer fazer isso e que fica ali com cara de óbvio é um

  
  

### **01:04:55**

  

**Aurelio Saraiva:** a calculadora

**Sergio Furio:** rank estamos alineados com que a calculadora tem que ser melhorada e tem que ser feita melhor, etc. Eh, mas iso até que ponto é um tema que tem que ligar a tecnologia para isso porque é um tema de dados puro, não é? dados, fazer calculadoras, dados versus tecnologia que fazer ação, entrar para viabilizar que a Camila e o cara de cobrança e o cara de top estejan coordinados para fazer as coisas ao mesmo tempo, porque hoje não está acontecendo, isso não aconteceu hoje. lanza ofertas de marketing para a turma que você está fazendo reestruturações ou para a turma que você podia estar fazendo entregam. Isso não está sab que não se pode resolver se não entra a tecnologia. Então, só para reformar,

**Aurelio Saraiva:** Tout

**Sergio Furio:** quando a gente se propôs a fazer esse exercício, eu chamei só paraar, foi muito com base na última conversa que eu participei, né, do inversão que a gente falou do falar, não perfeito. Vou do next. Está entendido? E NextPX Action é o clássico terminologia de modelo de propensão de marketing.

  
  

### **01:06:04**

  

**Sergio Furio:** Sim. Beleza. E aí a gente evoluiu e a gente percebeu também nas nossas conversas sendo super transparente que a gente conseguia evoluir mais nessa camada de dados, etc. Conforme a gente foi descendo, a gente tinha mais aqui, né? E a gente não chegou ainda nessa parte das dessas caladas aqui na discussão. Talvez talvez seja a questão do desconforto, de entender um pouco mais como é que isso de fato se tangibiliza, como é que a gente entrega alguma coisa rate que pode ser a Express action ou pode ser alguma coisa que a gente não tá entendendo hoje para criar essa camada transversal.

**Aurelio Saraiva:** É

**Sergio Furio:** versão não é um objetivo, senão que é um viabilizador. Isso aí eu acho que para eu conseguir enable para duas coisas. Um enable para um next best action. Uhum. O que que faço hoje com o cliente? E é um enabler também para garantir a coordinação entre as diferentes ações que estou fazendo. Serve para as duas coisas. Por iso componente que eu acho que muito obvio que isso tem que ser desenvolvido e para ter uma convers não e era isso que eu ia perguntar porque a próxima conversa a gente conseguia sair aqui, né?

  
  

### **01:07:19**

  

**Sergio Furio:** Entend o objetivo agora não, mas quer quer ir para baixo aí que eu acho que tinha alguma coisa mais que queria conversar. É, não, super rápido. Aqui a gente tinha colocado aquela essa camada que a gente já falou o nome dela melhora, etc. que tem de como encontrar pessoa, horário, certo? Certo? E a gente tinha colocado essa visão do control des alguma coisa aqui que é que já a gente já veio trazer jeito amanhã, que é um pouco dessa questão de eh da execução mesmo da coisa. Então aqui a gente pode ter uma decisão que chega nessa camada para com cliente e pode ter alguns que a gente falou. A retomada direto uma decisão tomada. que estava no

**Aurelio Saraiva:** que eu mostrei ontem já pegou

**Sergio Furio:** você já mostrou o desenho, já está claro agora. Posso pegar rapidinho que eu acho que tem uma premissa

**Aurelio Saraiva:** aqui da operação funcionar hoje de uma dependência muito grande de qual que é a estratégia de control dessar

**Sergio Furio:** na na operação de conversa do que a gente de como a gente vai

  
  

### **01:08:26**

  

**Aurelio Saraiva:** o cliente. Boa parte dessa estratégia de começa hoje, como ela é formada, passa por como fazer essa gestão de control des

**Sergio Furio:** me corri se eu tiver errado. E acho que isso foi base um pouco para esse desenho.

**Aurelio Saraiva:** é melhorar essa capacidade de gerir essa essa comunicação, tá? O objetivo

**Sergio Furio:** Control desk. É como maximizo a taxa de sucesso de contato com sucesso. Isso chegar no certo. Isso os clientes não e a gente ainda mais em contato com eles, tá? Desculpa, chegar ao cliente certo é outra coisa, cara. Isso é uma visão muito. limitado, muito focado, desculpa, porque e pera, pera, pera, per não eh como encontrar ao cliente, certo? É uma visão que parte de uma premissa que os recursos são limitados. Você tem recursos limitados e você quer escolher com que clientes falar. No momento que tem recursos ilimitados, não se trata de encontrar o cliente certo, você tem todos os clientes e se trata de encontrar a coisa certa para falar no momento certo para o cliente.

  
  

### **01:09:28**

  

**Sergio Furio:** O gatilho certo, né? Gatilho certo no momento certo. Isso. Eh, mas eu acho que só queria trazer isso porque isso foi muito premis.

**Aurelio Saraiva:** aqui porque acho que falando sobre o que você tá falando de se a gente é reativo ou proativo,

**Sergio Furio:** é proativo aqui. Aqui a gente é proativo e eu acho que a natureza de cobrança da caixa de cobrança é proativo. Perfeito. E mas tá claríssimo, tá? Mas isso é o equivalente a uma campanha de marketing, gente. E portanto é modelo de profissão. E o modelo de profissão, a campanha de marketing é o começo da ação. É o e está claro que tem que ser feito e que tem que ser melhorado, otimizado e etc. Tá bom. Sim, eu eu não vou discutir que isso não é relevante. que mas agora vai quando vejo o tamanho da parada, então vejo decision algoritmos de propensal uma de grande e depois vejo aí embaixo três casinhas que a gente não está conversando sobre ela e de como se interagem sobre elas e quando falamos não mas espera um segundo quando ten um tema aí de retomada que estou fazendo uma reestruturação e não sei o que eu vou fazer e que vou fazer que se faz resposta como não sei, volta para arriba porque así vai estar a inteligência porque não o negócio da cima foi tirado para outro objetivo diferente.

  
  

### **01:10:38**

  

**Sergio Furio:** que era o objetivo de Next action. concepto de Netflix action tem uma série de algoritmos, uma série de dados de insumos, uma toma de decisão, uma umas réguas de quando me comunico com o cliente, com que palavras me comunico, em que canal me comunico, marketing puro, tipo e campanha proativa. No momento que essa campanha tem sucesso sentísima comunicação, aí é outro mundo, é outro mundo. Então esse outro mundo é é um mundo clássico dos agentes e esses agentes têm que ter uma inteligência que provavelmente a gente não não sabemos o que exatamente. E aí vamos para que também o que do que estamos falando inteligência que está no agente e o que que está fora do agente? Primeira pergunta, tá? Segunda pergunta, como esses agentes acessem ao contexto transversal? Terceira pergunta, como esses agentes interagem com o que é possível fazer? O que é possível fazer não é nada que ver comation. Next é marketing. O que é possível fazer é o engine de pricing ou de aprovação, as políticas, todo esse tipo de coisas que aqui a gente não fala de novo, não?

  
  

### **01:11:50**

  

**Sergio Furio:** Então tenho um ponto aí que é de propensão de marketing, depois tenho uma inteligência aí de relação com o cliente Depois tenho umas capacidades do que dá para facer e o que que dá para facer. Então aí a nivel prático euo aorar dear todas as preguntas de novo. estamos falando estado portfólio no origina falamos estado portfolio imaginemos por um segundo que estado portfólio não só temos a gente de cobrança e a gente deixente de eventapios que temos trente paso para esse cliente cliente transversal no estoy contactando si cliente está contactando entender si É um tema de venda é um tema de um tema de prestado oente único que é um poucoente

**Aurelio Saraiva:** Olha,

**Sergio Furio:** único

**Aurelio Saraiva:** mas que na verdade que fa

**Sergio Furio:** será que resolvendo esse problema de como criar este orquestador que inteligência de orquestar e ter uma conversa única com cliente sempre ter o contexto transversando cliente

**Aurelio Saraiva:** eto conectar conal

**Sergio Furio:** et será que resolvendo iso estamos resolvendo o problema que estamos falando, basicamente non e por certo no caso de autoequity iso va a ser a operação do ano que v autoequity vendas va a enembro corre 31 prticamente 2027 E a base vai ser autêntica e tem os cab, que são os clientes que eles têm outro canal que é web, não?

  
  

### **01:13:44**

  

**Sergio Furio:** Então essa mesma história que estamos falando de um cliente que está inadimplente 45 dias que soluções são a juízo, reestruturo, pulo parcela ou faz um top que tudo como isso se traslada no app?

**Thiago Goncalves:** Eu não.

**Sergio Furio:** perguntar um portal de negociação e a

**Thiago Goncalves:** Pode falar. Pode falar.

**Sergio Furio:** sequência de alternativas para ele. Sequência a lista de alternativas para ele, portal da negociação. A gente faz tempo já tá querendo fazer isso, não é? E o cliente intern hoje que ele faz, ele vê lá uma parcela está vencida, ele pode clicar,

**Aurelio Saraiva:** lá e pagar

**Sergio Furio:** pegar o boleto para pagar ou ele pode entrar em contato com a gente. Acabou.

**Aurelio Saraiva:** ficasse ali. fal assim,

**Sergio Furio:** A gente queria que pular a parcela.

**Aurelio Saraiva:** ó, eu posso Eh,

**Sergio Furio:** Eu posso entregar meu carro, eu posso fazer um monte de coisa, né? As alternativas que o que o consultor tem, a gente gostaria que elas estivessem disponíveis lá, porque o agente também vai ter a conversa textoria aplicativo.

  
  

### **01:14:43**

  

**Sergio Furio:** Isso é o que o agente vai terção, vai est lá no hoje o cliente, hoje é o cliente, hoje é o cliente ele entra dentro do aplicativo, tem um monte de cliente inanente que entra dentro do aplicativo, tá? opção isso. Estamos a falar é bom, temos uma lógica empresarial. Essa lógica empresarial fala que um cliente nada implente tem várias soluções. Reduzir a parcela, reestruturar eh fazer um desconto, retomar o carro, fazer um top, migrar para o crossel de home, seis alterna um cliente inad de 60 dias. Essas seis que estão disponíveis, essas seis que estão disponíveis de alguma forma o cliente deveria poder acessar a elas em todos os canais de comunicação, na app, na conversa com o consultor e no e a no WhatsApp e versão agente. Sim. Como a gente propõe isso para o cliente? p\*\*\*, is f\*\*\*\*\*\* wishful thinking, tá na boa, tá? Eh, hoje não está disponível, então não posso oferecer nada. Não está disponível no é, não está disponível no consultor, não está disponível no agente em nenhum dos lugares está.

  
  

### **01:15:53**

  

**Sergio Furio:** Então o que que se faz para viabilizar essas seis soluções diferentes? Noente estamos disponibilizando em 3160 porque a conversas não não tem duas mas aqui estamos com aquele tema, não? Eu posso duas soluções de cobrança, mas depois tem outra que é a retomar, tem a outra que é a autopapi, tem a outra que é o crossel, não? Então beleza? Então isso nos diferentes canais com a mesma lógica empresarial. E aí uma vez você tem isso montado o que eu posso fazer, aí o ponto é o que eu proponho para fazer, mas proponho que is funcione não sabe e a gente aprende como podendo propor, a gente aprenderá o que que é melhor propor. Mas não é que vou montar um algoritmo aqui sem saber nada, sem poder oferecer, não. Mas na na minha visão, sim, a as seis alternativas não.

**Aurelio Saraiva:** Coordenadas não priorizadas sairiam do

**Sergio Furio:** Quem diz o que dá para oferecer pro cliente, independente se ela tá priorizada,

**Aurelio Saraiva:** não. B na minha visão é o por quê? Rá consultou

  
  

### **01:16:59**

  

**Sergio Furio:** política do não sei o quê, consultou o preço não sei que lá consultou o pró. Então para mim nesse a gente focou muito na priorização do NPC lá, mas para mim ele alternativas consultar o que que ele

**Aurelio Saraiva:** também é o fornecedor das al que é o que o agente vai acontecer e quais são os os

**Sergio Furio:** pode oferentes e os e os carpos que ele pode oferecer. o que a gente cuspiria no portal de negociação dentro do app ou na web ou que o consultor acessaria se o cliente disputado. É isso que eu demonstração

**Aurelio Saraiva:** é que a gente foi mais profundo, porque a gente sim quer hoje nossa

**Sergio Furio:** é um cliente perfeito, ele entrou em contato com a gente e ou atendeu a primeira ligação do consultor, o consultor não,

**Aurelio Saraiva:** não sabe que ele qual é a ordem Mas vamos

**Sergio Furio:** mas independente da ordem as opções. Mas então beleza, mas então o nome não pode ser decision porque isto não se trata de decisão, tá? Isso se trataria de catálogo. É o Tul.

  
  

### **01:18:00**

  

**Sergio Furio:** Perfeito. Já foi,

**Aurelio Saraiva:** Ja.

**Sergio Furio:** a gente já passou começar foi para Hub de oferta. Hub de ofertas. Não, não, mas desculpem. Essa oferta é criada na casinha de cobrança. Na casinha é que eu seja muito contrário que há caixas grandes, é melhor de caixas pequenas com menos atribuições, não? Beleza? Então, se o Fábio quer uma uma caixinha que tenha como que que eu concordo, uma caixinha que tenha como missão saber o que que dá para fazer, acho que então essa caixinha ela tem para um cliente, para todo cliente de 30 a 60 ele tem oito pedacinhos, é um shelfito. Isso é todo o que se pode fazer, só que não todo o que se pode fazer se pode fazer com aquele cliente, certeza. Sim. Então, qual é a missão dessa caixinha? ir para cada um dessas oito alternativas, são oito alternativas padrão e ver se dá para fazer e em que condições.

**Aurelio Saraiva:** Oké,

**Sergio Furio:** Perfeito. Tá quem faz o cálculo de outro bicho ele vai top, quanto top posso oferecer?

  
  

### **01:19:04**

  

**Sergio Furio:** Reestruturação qual restrutura posso oferecer então que posso fazer desconto? Beleza.

**Aurelio Saraiva:** Eu queria

**Sergio Furio:** Agora desde o ponto de vista seria o agente único. Então é que não é um agente de acho que a gente ainda não chegou no agente é outra coisa, não. Mas agente está fazendo esse trabalho, mas ele consulta hoje em algum lugar. Si, claro. Non, mas ese é o punto, o que se queremos facer arriba, abaixo ou nas duas frentes

**Aurelio Saraiva:** Não.

**Sergio Furio:** e se ha arriba esa transversalidade quemos ter o detalle da oferta concreta con as condições para cliente para seis opções, estamos subsumindo que está bas o de cobrança aquí está facendo una negociação está facendo lamados, este problema é un problema que a gente ten em seguros, tá? En seguros a gente que faz? Tem a história do motor de ofertas. Para fazer o motor de ofertas tem um passo previo que é o cara que faz todas as cotações. Então o que facemos? Tem um CPF, tem uma application, se pega as 50 cotações,

  
  

### **01:20:11**

  

**Aurelio Saraiva:** Se

**Sergio Furio:** tem outro cara que o que faz é um ranking de cotações e mostra três e depois mostra o resto, mas escondida. E tem um carinha que o que faz é mostra isso. O equivalente isso tem um agente que o que faz é o quê? Ele estabelece uma conversa com o cliente oferecendo primeiro o quê? Primeiro a maior chance, depois a de segunda, depois a de terceira. Se o cliente falar algo que acontece que aí já tem que rebanquear porque ele falou uma coisa e afinal é a oito, porque o cliente acaba de falar que ele quer que iso, portanto é oferta oito. Então tem umas coisas que já estão inventadas em algum jeito e que se muda aqui se tem que mudar no outro lugar, tá? Mas a gente falou um monte de coisas. Sim. Alô. Tá gravando? Beleza. coisas. Eh, eu eu eu gostaria muito que a gente fizera a reflexão de quais são os jobs individuais de cada próximo diferenciar o que é um dominente e o que não é dominio da gente, no mínimo técnica muito claro.

  
  

### **01:21:10**

  

**Sergio Furio:** Prontor é bastante claro pensa que nós estamos falando só de conversa que temos uma que tem que fazer exatamente o mesmo. Tá? Voltou de novo para aplicativo por 60% clientes implentes a gente consegue contacto com eles a través do appara está no app entra lá dentro parcel perio você tem uma parcel pendente 1500 clica lá o que acontece é isso mesmo que estamos falando, tá? Que se pode fazer de se pode fazer com diferentes jornadas mas ao final o que tem atrás são oito alternativas. Sim. E cada uma desessas oito alternativas son parametrizes. Pode ter un top de 10.000 ou un top de 12.000 ou un top de 5.000. São infinitas, não? Mas tem oito tipos de alternativas. Essas oito tipo de alternativas se põe à disposição de um app com a jornada, a disposição de um consultor que está lá para falar com o cliente ou ligar com o telefone de um agente. ponto, não sinto que isso seja esse shelf preenchido, seja a responsabilidade do agente, senão que o agente tem esse shelf que aten outro carinha que tem essa missão e que esse carinha que tem essa missão interage com outros carinhas que cada um deles e tem atribuição para poder falar o que que dá para um cliente ou o que que não.

  
  

### **01:22:29**

  

**Sergio Furio:** Vai

**Aurelio Saraiva:** A gente tá se limitando, por exemplo, a como se fosse só conversacional, tá? Eu posso ter um agente no meio do caminho ali coletando dados, tomando decisão e estruturando isso de forma determinística. Não necessariamente ele tá em canal do conversacional, mas eu posso ter um uma inteligência que uma confusão

**Thiago Goncalves:** Sì.

**Aurelio Saraiva:** ali.

**Sergio Furio:** porque o cara que está codando essa solução decide que é melhor fazer isso por uma agência en vez de fazer com uma pesada de cois Então,

**Aurelio Saraiva:** A gente se limita a chat. Consegue liberar ali? Acho que tem.

**Sergio Furio:** fala aí. levantando

**Thiago Goncalves:** Eu eu o Aurélio, o Aurélio falou parte do que eu ia trazer aqui, que é uma discussão que a gente já tava tendo em app, né? App, por exemplo, a gente tá discutindo a construção de telas dinâmicas baseado no comportamento, na audiência que aquele cliente se enquadra, se ele é um cliente que tá devendo e afins, ele monta a dashboard, o que o cliente tem acesso baseado nisso. É, e na frente desse dessa montagem, a gente estava discutindo justamente a criação de um agente que decidia ali qual seria a melhor estratégia de de dashboard para aquele cliente, muito na linha do que Aurélio falou, é um agente que tá tomando uma decisão sobre o que o cliente, o que é bom para aquele cliente ou não ali para ser mostrado e afim.

  
  

### **01:23:52**

  

**Thiago Goncalves:** Então, não necessariamente é um agente conversacional, é um agente que tá organizando tudo isso por trás.

**Aurelio Saraiva:** Sol. S.

**Sergio Furio:** lembrar teoria. de toda esta conversa de mudar de concepto estreito de collections un concepto mais amplo de estado do portfólio era colections todo o tempo falando exemplo de collections da forma de falar de crochet de autoequity para home cliente buscando e ofrecendo alternativas proactivamente contactando ao cliente para fazer ofertas. Só iso. Cliente que está dentro do aplicativo vai fazer o pagamento do boleto de R$ 1.00 de auto equity e ele tem disponível lá fazer uma upgrade home equity e receba R 150.000. Mas o que queria dizer é que esse conceito de atrás de salidade toma toma peso aí, não? Porque você para o que nós estamos fazendo hoje, salvo campañas de top, as queas son básicas, não? e eh collections para seres ou ses para seres no ou o groser. Isso é o que nós estamos fazendo hoje, não? E tal iso que precisa transversalidade como aproveito esse contacto de ex para ofertar na estrategia de crucer muito rápido a cobrança para para ser também venda para mim ser um pouco objetivo de falar de não vai est Ricardo Sim e estamos praneados sim além disso, o que te acontece é que hoje você não pode oferecer aplicer un consultor

  
  

### **01:25:37**

  

**Sergio Furio:** conser então a facer aquí o que v montar un mon de dados que ser marabillosos para fazer de modelo de propensão de um monte de coisas etc e para poder ter aí a eh uma pensamento omnisciente hoje não dá para fazer não. Na segunda então ou a gente cria as capacidades para fazer isso ou o resto não funciona? Sim, sim. eu concordo con ter ese menú e de todo que tambén para comezar a ter transversalidade non precisa 20 modelos de propenso está matado alineado aí eh poderíamos poder o básico, não cliente de poer uma oferta ou duas ofertas um menico de dependendo do cliente que vai rentar de venda e aproveito todos os contactos para tratar de venda mas important da caixinha Porque, por exemplo, tem coisas que a gente não faz hoje que a gente implente no restitu uma maneira diferente de fazer top. Você estava na reunião anterior, mas falou sobre isso? Não, não. Ah, ele não estava. Tá, tava falando sobre isso. Mas é isso então essa questão dessas caixinhas.

**Aurelio Saraiva:** Hor

  
  

### **01:26:45**

  

**Sergio Furio:** A gente falava um cliente adimplente, o que que pode fazer com ele? O que primeiro vem na cabeça é top. Falou no top estruturação de prazo para reduzir parcela, posso fazer o crossel para o produto de home equity. Então, esse é min de todo o que posso fazer, garantir que a gente sabe todo o que posso fazer é o primeiro passo para depois construir acima não é não é suficiente o que que eu primeiro falar posso fazer todo isto mas agora a dura realidade é que não aqui na caixinha posso fazer um crossell não posso fazer um crossell de auto equity para home equity p já está então bota a gente a trabalhar boa boa sorte com a gente não porque vai ter que fazer um leit de um application de home equity vai ter que rodar aí Sei lá que biometria, claro tem complexidades, não que están aí também para a gente debater, não fechamos? E a então part twoa conversa muito bom. Obrigado aí, pessoal. Obrigado aí, Camila muito bom.

**Thiago Goncalves:** Valeu,

**Sergio Furio:** Tal vez como esta conversa é complexa, a minha sugerência seria escrever um as ideas saben que mais ou menos combinamos compartilhar para tratar a gente vai fechou. Co?

  
  

### **A transcrição foi encerrada após 01:28:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
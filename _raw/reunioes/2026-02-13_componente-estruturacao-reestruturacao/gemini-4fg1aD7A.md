# ð Observações  

 13 de fev. de 2026

##  Componente Estruturação/Reestruturação

Convidados [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Cintia Soares Da Silva](mailto:cintia.soares@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Vinicius Villar](mailto:vinicius.villar@creditas.com.br) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [ Componente Estruturação/Reestruturação](https://www.google.com/calendar/event?eid=M2Zzb2tiamI3MG81a2d1N3A4OGM0dmxjaGcgYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.pfpjhkdrleff) 

  

### Resumo

Amanda Martins Castanheira revisou um novo fluxo de reestruturação de empréstimos, abordando distinções entre "first loan" e o "negociation hub," com as etapas detalhadas incluindo *banking* para aprovação e desembolso. Marcelo Lucio Onofre Nogueira, Rodrigo Silva De Carvalho e André Paz discutiram o recálculo do IOF e a formalização de aditivos na fase de *banking*, onde ocorre a assinatura. Ivan Domingos Francisco, Eduardo Costa, e André Paz debateram a função dos componentes *Contracts* e *Banking*, bem como a criação de um novo componente de orquestração, possivelmente uma "Long Restructuring V2," com Vinicius Villar e Alexandre Santos discutindo a reutilização de código e o escopo do nome do componente. Marcelo Lucio Onofre Nogueira, Eduardo Costa e Alexandre Santos alinharam que o *Loan Application* (LAP) deve ser o componente central para rastreabilidade de propostas desde a simulação, e André Paz expressou preocupações sobre a descontinuação e migração de componentes como o "long restructuring" e o produto "Home".

### Detalhes

  - **Revisão do Fluxo de Reestruturação de Empréstimos** Amanda Martins Castanheira compartilhou e revisou uma nova versão do fluxo de reestruturação de empréstimos, mencionando que Alexandre Santos também havia analisado. O fluxo abrange casos de reestruturação de empréstimos, incluindo a distinção entre "first loan" (primeiro empréstimo) e aqueles que vão para o "negociation hub". As etapas incluem elegibilidade, oferta, precificação, registro (lancation), *workflow* com biometria e documentoscopia opcionais, política de risco e, finalmente, *banking* para aprovação, validação de Pix, assinatura e desembolso (*fund*).
  - **Detalhamento da Etapa Banking e Recálculo de IOF** Marcelo Lucio Onofre Nogueira levantou a questão sobre o recálculo do IOF na etapa de *banking*, além da crítica de assinatura ([00:01:34](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.vcl3cn6qtt1l)). André Paz confirmou a existência desse processo devido à diferença entre a data da proposta e a data do desembolso, o que pode alterar o saldo devedor e o cálculo do IOF. Paz sugeriu que, no desenho genérico do fluxo, esse detalhe poderia ser omitido por enquanto, mas reconheceu que o recálculo poderia ser necessário dependendo de como a situação se resolvesse ([00:03:12](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.3or0jiwhzcu1)). O recálculo resulta em uma redução do IOF, o que diminui a parcela e não gera reclamações dos clientes ([00:07:13](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.6qtclna117je)).
  - **Assinatura e Formalização de Aditivos** Rodrigo Silva De Carvalho perguntou onde a assinatura para um *top up* ou aditivo se encaixaria no fluxo, e Amanda Martins Castanheira indicou que seria na etapa de *banking*, onde ocorre a parte de BSP e assinatura. André Paz esclareceu que a formalização é concluída em *banking*, e é quando o contrato é apresentado e assinado pelo cliente antes do desembolso. A demora na assinatura pode gerar problemas de descompasso, pois o plano de parcelas mostrado pode não ser o mesmo após alguns dias, afetando o IOF e o plano, uma vez que o prazo diminui ([00:04:35](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.42h1czy3e132)).
  - **Componente Contracts e Banking** Ivan Domingos Francisco questionou se o componente *Contracts* sairia do escopo de BSP, como havia entendido, o que André Paz confirmou teoricamente. No entanto, Paz indicou que *Contracts* continuaria sendo o componente onde as ações ocorrem, trocando apenas de dono. Eduardo Costa complementou que, embora haja um componente de contrato, a integração com sistemas de BSP *Banking* continuaria, e essa caixa de *banking* no fluxo envolve vários sistemas ([00:07:13](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.6qtclna117je)).
  - **Componente para Orquestrar o Fluxo** A discussão se aprofundou sobre onde o novo componente de reestruturação deveria ficar e se o *Long Restructuring* existente seria reutilizado ou um novo criado. Eduardo Costa sentiu que um novo componente para orquestrar o fluxo faria sentido, mas o nome *Long Restructuring* seria apropriado, apesar do serviço atual ter outro objetivo ([00:08:37](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.p57c40cq4256)). A preocupação era de não deixar de usar o nome mais apropriado para o novo componente por causa do componente antigo que, em algum momento, seria descontinuado ([00:10:03](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.bkpjpiesbmbs)).
  - **Reutilização do Componente Long Restructuring** André Paz considerou a possibilidade de ser uma "Long Restructuring V2" ([00:10:03](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.bkpjpiesbmbs)). Vinicius Villar destacou que a maioria dos *tickets* de manutenção e problemas do time de *Loan* atualmente caem neste projeto. Embora haja esforços para melhorar com o versionamento V2, o V1 ainda está ativo. André Paz estava preocupado com o volume de interferência de times trabalhando em V1 e V2 no mesmo repositório, mas Vinicius Villar indicou que a demanda de evolução é baixa, e a manutenção principal se limita a *pastéis* (scripts) ([00:11:23](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.ysk4yynipps0)).
  - **Integração e Reaproveitamento de Código** Eduardo Costa questionou se haveria alguma vantagem ou reaproveitamento de código entre a versão nova e a antiga do componente. Vinicius Villar e André Paz mencionaram que, no máximo, a API do *Combo* e possivelmente a camada de apresentação poderiam ser aproveitadas ([00:14:00](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.y4rzp8eb6oju)). André Paz enfatizou que o *design* final não prevê o reaproveitamento da parte de regra que faz elegibilidade ([00:15:11](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.o0at6g2xtbz0)). No cenário ideal, a separação do código seria total, operando como uma V2 apartada para evitar quebrar as funcionalidades existentes que precisam ser mantidas ([00:14:00](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.y4rzp8eb6oju)).
  - **Nome do Componente e Escopo** Alexandre Santos levantou a questão de que, se o componente de reestruturação também trabalhar na decisão de "first loan", chamá-lo apenas de *Restructuring* não faria mais sentido, pois ele teria uma responsabilidade mais ampla. André Paz argumentou que responder à pergunta se há um contrato ativo para reestruturar não seria suficiente para mudar o escopo do componente ([00:19:19](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.o4fenbpko2z8)) ([00:23:43](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.9ks1yijqiymc)). A confusão surgiu porque o fluxo sugere que o componente faz a bifurcação entre *first loan* (indo para *acquisition*) e reestruturação, e depois unifica o fluxo em *offers*, mas com mecanismos de ofertas diferentes ([00:22:21](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.at3q3kqo2qll)) ([00:24:53](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.s076vx9ohrh)).
  - **Ponto de Entrada Acquisition e LAP** O debate se concentrou no papel de *Acquisition* e *Loan Application* (LAP) no fluxo. André Paz sugeriu que *Acquisition* não estaria no ponto mostrado no diagrama, mas em paralelo, sendo mais para rastrear entradas e novos clientes ([00:24:53](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.s076vx9ohrh)) ([00:29:05](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.8lw1oxhzmq6a)). Eduardo Costa indicou que a Lap deveria ser o componente central para orquestrar as políticas e o cálculo de oferta para todos os cenários, incluindo a primeira originação. O programa visa atender a todos os cenários (*first loan*, estruturação e reestruturação), mas o desenvolvimento está começando com *top up* ([00:26:17](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.33ruxbrt7kb)).
  - **Uso da Low Application (LAP)** A discussão sobre quando a LAP deve ser criada — no momento da simulação/interesse ou mais adiante no fluxo — foi central ([00:32:11](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.6nemshuw9zhf)). Marcelo Lucio Onofre Nogueira argumentou que a LAP representa uma proposta e não uma simulação ([00:34:25](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.1p3xhfra7mlo)). No entanto, Eduardo Costa e Alexandre Santos observaram que, em outras *Bus* (como Consignado), a LAP está sendo usada como "topo de funil" (no começo do processo, antes mesmo da aprovação) para rastrear simulações e análises de crédito. O uso da LAP desde o início é crucial para a rastreabilidade e padronização, permitindo que os IDs sejam utilizados em todo o processo, incluindo políticas e cálculo de oferta ([00:33:12](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.vyakqnrb8qua)) ([00:37:18](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.v7i9sb33of5a)).
  - **Rastreabilidade e Vinculação de IDs** A decisão de usar a LAP desde o início alinharia o novo fluxo com o padrão das *Bus* ([00:42:25](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.34ehb46evse9)). Alexandre Santos explicou que *Acquisition* captura dados iniciais do cliente e origem (UTMs, campanha), enquanto a LAP nasce a partir do momento da simulação, quando o cálculo e a decisão de proposta são feitos ([00:45:27](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.29enza783xd6)). Marcelo Lucio Onofre Nogueira e André Paz concordaram que a LAP é o ponto de referência central para agregar dados na esteira ([00:49:02](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.8eudkrxgl7dd)) ([00:51:38](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.7h384bsrc3qd)). A ideia é trafegar apenas o ID da LAP entre as APIs, e não os dados do cliente ou do contrato, garantindo o rastreamento ponto a ponto ([00:53:05](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.yag8n94q5v4n)).
  - **Mutabilidade da LAP e Versionamento** Marcelo Lucio Onofre Nogueira questionou a mutabilidade da LAP. André Paz explicou que a LAP seria mutável até certo ponto ([00:54:32](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.ppjm0k74ntk)). Eduardo Costa confirmou que, após o *onboarding* do empréstimo, a LAP é marcada como "Done" e não pode ser mais atualizada, o que previne problemas ([00:55:46](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.1xx7fp14axly)). Em fluxos de reestruturação, uma nova LAP seria criada para cada update ou renegociação, mantendo o histórico de updates vinculado a IDs de LAP diferentes, resolvendo o problema de rastreamento de histórico.

**Observação Final:** Amanda Martins Castanheira observou que os três pontos (uso de *Long Restructuring*, criação de um novo componente, ou renomeação) ainda não estavam totalmente claros ([00:54:32](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.ppjm0k74ntk)) ([00:56:59](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.obdkib6yp3hu)).

  - **Alinhamento e Padronização de Fluxos** Amanda Martins Castanheira e Eduardo Costa discutiram a necessidade de conversar com o time "alto" para entender seu pensamento e padronizar o fluxo de primeira originação e reestruturação, envolvendo Aurélio para fechar o fluxo padronizado. Eduardo Costa sugeriu que o componente "restricting V2" precisaria de um novo nome, e possivelmente não existiria em todos os cenários, mas o objetivo é padronizar todo o fluxo, seja para primeira originação ou não. Eles tentariam agendar essa reunião para a próxima semana, quarta ou quinta-feira ([00:58:21](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.dqsifz6p8f19)).
  - **Descontinuação de Componentes e Desafios de Migração** André Paz expressou preocupação com o tempo que levaria para migrar tudo, temendo que o componente de "long restructuring" fosse descontinuado prematuramente e o componente de reestruturação permanecesse ativo por anos devido a migrações incompletas. Vinicius Villar observou que muitos dos gargalos no "long restructur" hoje são fluxos pós-oferta e que, ao migrar para o novo fluxo com BU envolvido, esses problemas seriam provavelmente corrigidos, potencialmente tornando desnecessário o "long restructuring" ([00:59:42](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.1xd76b5nkpyt)). Vinicius Villar usou o exemplo do Home para realizar o termo, onde a geração de documentos já é conhecida pelas BUs, e ao migrar essa inteligência (incluindo cartório) para o novo fluxo, o processo seria mais rápido e evoluiria mais facilmente ([01:01:18](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.azs9ha8o3a15)).
  - **Preocupação com a Migração de "Home"** André Paz levantou um receio em relação à visão de longo prazo, especificamente sobre o produto "Home", que tem se arrastado em termos de migração. O medo de André Paz era de que, após priorizar e resolver problemas para "Alto" até meados do ano, a migração do "Home" ainda não teria ocorrido devido a limitações específicas (como "Home Banking" para Home), forçando a manutenção de dois componentes. Vinicius Villar concordou que "Home" é onde o processo emperra, enquanto "Alto" e "Benefícios" conseguem implementar mudanças mais rapidamente ([01:01:18](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.azs9ha8o3a15)).
  - **Próximos Passos e Avaliação da Reunião** Amanda Martins Castanheira informou que passaria os contatos de Aurélio e agendaria a reunião para a próxima semana. Eduardo Costa e Amanda Martins Castanheira concluíram que a reunião foi produtiva e os questionamentos estavam claros, mesmo que o desenho não tenha avançado tanto no papel ([01:01:18](https://docs.google.com/document/d/1vC5j-qvVSx_H8_0bxagc2YntovD2-EsIuYL4fg1aD7A/edit?ouid=108913238464406425154#heading=h.azs9ha8o3a15)).

### Próximas etapas sugeridas

  - O grupo deve conversar com mais pessoas, especialmente com a equipe que reconstruirá a esteira plequet, e com o pessoal do time lá de auto, para entender se o fluxo de orquestração de políticas e cálculo de oferta pode ser o mesmo para todos os cenários (reestruturação e primeira originação) e se tudo passará pelo mesmo sistema.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=T9egJ9cnrt0HFGfFsh4QDxIROAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 13 de fev. de 2026

##  Componente Estruturação/Reestruturação - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** não, Marita, mas é continuar a conversa que a gente tava tendo de componente e de fluxo. Eu vou compartilhar aqui a tela uma versão de fluxo. A gente pode também dar uma revisada e entrar mais no detalhe do componente, onde que ficará, qual será e onde ficará, né, o componente que a gente tá pensando em construir ou revisitar pra parte de reestruturação. Então, fiz essa versão, o Paz deu uma olhada também, não sei se mais alguém viu também, mas os cases aí teria aqui a PQibilidade, tá? L restricting, mas a gente vai definir ainda bater o martelo depois. Isso afeta app, web, WhatsApp, CRM, que é a parte de comunicação, backofice e recupera. Tá, tem é alimentado para essa informação aí. Restruturação de empréstimo aconteceria aqui. A gente vai fechar também instructing, mas tem esse passo aqui grande. E se first loan viria para acquisition, senão aqui para negociation hub. Essa quebra ainda continua por conta do negociation hub. Tem ainda uma parte de law, funding elegibility junto com servicing, que tem busca de saldo devedor de contrato.  
   
 

### 00:01:34

   
**Amanda Martins Castanheira:** Tem algumas informações que o Acquisition não precisa, por isso que tem essa diferença aqui. Aí, vocês me corrigem sei, não fora isso, mas isso que tá no fluxo. Depois vai pra parte de oferta. Aqui sim tem informação com motor, precificação, de parcela, motor uso crio e outros birô. Iria para lancation como registro, né, dessa dessa oferta. E aí aciona a parte de vos workflow, que tem várias telas. Eu até deixei as telas aqui em cima como uma referência, mas tem várias etapas. Então, biometria, documentoscopia, tudo isso sendo opcional para BU. Então, aqui tá uma caixinha pequena até, mas pode ter telas e etapas conforme necessidade. Tem uma eh de join aqui, uma política de risco também. Depois de aprovado, liberado, vai para banking. Banking ainda tem também um um contato com Decision, que é política de assinatura, a parte de validação de Pix, se tiver desembolso aqui também assinatura e por fim o fund. Essa é uma nova versão. Diga. Dúvidas?  
**Marcelo Lucio Onofre Nogueira:** Amando, acho que no em banking eu acho que ainda tem a a uma uma um recálculo em price, né, do IOF.  
   
 

### 00:03:12

   
**Marcelo Lucio Onofre Nogueira:** Além da da crítica da assinatura, tem um recálculo de não sei se é nessa etapa, ela tá em cont, mas acho Gente  
**André Paz:** Essa parada existe, mas ela é ela tem ela é rodeada de algumas controvérsias, tá? Eh, pode ser que a gente precise manter isso, pode ser que a gente tenha uma oportunidade no redesenho ali pra gente inclusive acabar com isso. Por que que isso existe? Porque a gente faz proposta pro cliente na na data de hoje, mas desembolsa daqui dias paraa frente. Então,  
**Rodrigo Silva De Carvalho:** M.  
**André Paz:** a gente tem diferenças ali, muda muda saldo devedor, muda cálculo de OF, mudam alguns parâmetros ali, eles não batem exatamente com aquilo que foi apresentado pro cliente no momento em que a simulação foi feita. Como a gente agora tá orquestrando a esteira inteira, eventualmente a gente tem oportunidade de lidar com isso também e corrigir esse problema ou se persistir o o modelo que a gente mostra pro cliente uma proposta, mas na hora de efetivar o pagamento ali a gente ainda faz modificações. Se eu não me engano, hoje a gente tem isso previsto em contrato, então por isso que passa e a gente acaba tendo que fazer. de fato, vai rolar um recálculo, um review disso no momento do desembolso, sa.  
   
 

### 00:04:35

   
**André Paz:** Mas nessa nesse desenho aí, como ele é um pouco mais genérico, acho que esse é um é um é um é um detalhe que a gente pode omitir por enquanto, mas é um é um é um ponto sim. Marcelo, dependendo de como essa parada ficar, tem que continuar recalculando.  
**Amanda Martins Castanheira:** mais alguém pergunta  
**Rodrigo Silva De Carvalho:** Quando, pegando um dos exemplos, né, quando há um top ou um aditivo, o cliente precisa voltar a assinar.  
**Amanda Martins Castanheira:** Sim,  
**Rodrigo Silva De Carvalho:** Onde que entra a setup? É no workflow.  
**Amanda Martins Castanheira:** é aqui em banking que aí a parte de BSP e assinatura tá aqui junto  
**André Paz:** Quando chega em banking, a gente conclui a formalização e dá sequência para desembolso, Rodrigo. Aí no momento de conclusão da da formalização,  
**Rodrigo Silva De Carvalho:** Угу.  
**André Paz:** é o momento em que a gente apresenta o contrato realmente pro cliente, em que ele assina e a gente desembolsa. Inclusive, é um dos pontos aonde entra o desafio do que eu tava falando ali com o Marcelo, porque normalmente você não dá um dia só pro cliente assinar e aí você escreve um contrato com um plano de parcelas chucumbado no contrato, mas se ele leva dois, três dias para assinar e você mostrou o plano de hoje, não, já não bate.  
   
 

### 00:06:05

   
**André Paz:** ele assina o atrasado. Quando você processou o desembolso, você processou numa data  
**Rodrigo Silva De Carvalho:** Uhum. É,  
**André Paz:** diferente.  
**Rodrigo Silva De Carvalho:** foi nesse ponto aí a minha dúvida,  
**Douglas Oliveira Apolinario:** Yeah.  
**Rodrigo Silva De Carvalho:** que se ele tem assinatura, ele pode eventualmente demorar dois, três dias ali para assinar.  
**André Paz:** É, então aí só que assim tem solução para isso, só que é uma é uma escolha de de negócio hoje, tá? Eh, o contrato precisa ser feito a termo, exatamente como a gente lida com isso no mundo das renegs. Você assina, você tem três dias para assinar o contrato, você tem três dias para assinar o contrato. Ele tá programado para valer depois da data de limite para você fazer a assinatura. Qual que é o problema? A gente gosta de argumentar, usa como argumento de venda que a gente desembolsa rápido. Quando você põe o contrato a termo, é aquilo, você vai fazer a burocracia e você vai ter que esperar o dia que tá programado pro dinheiro cair na sua conta.  
**Rodrigo Silva De Carvalho:** Uhum. E o IOF depende desse dessa formalização, né? Só só pode ser calculado depois disso, certo?  
**André Paz:** É, o IOF ele muda nessa nessa brincadeira porque à medida que você tem que assim, você passa uns dias e você tem que recalcular o plano, você mudou o plano, mudou o IOF.  
   
 

### 00:07:13

   
**André Paz:** E aí, por isso que ele precisa ser recalculado,  
**Rodrigo Silva De Carvalho:** Mhm.  
**André Paz:** precisa ser refeito e a gente tem essa essa distorção. M.  
**Marcelo Lucio Onofre Nogueira:** Isso não dá, não dá barulho, digamos, porque como o IOF sempre termina sendo a menos o valor, então a a diminui a parcela, diminui a sete. Se fosse para mais, com certeza os clientes estavam reclamando, mas para menos acho que não tem essa reclamação.  
**André Paz:** É, IOF é função de prazo com valor financiado. Quando, como o cliente demorou mais para assinar, o prazo diminuiu e o IOF cai. Então, ninguém reclama porque teve que pagar menos imposto.  
**Ivan Domingos Francisco:** Uma dúvida aqui e e nesse desenho a gente tá fazendo no Zis hoje de bank, né? Porque eu tinha entendido que com novo contracts essa parte de assinatura saía de bank, tá?  
**André Paz:** O contrax teoricamente sai do escopo de BSP, mas ele continua sendo componente aonde tudo isso acontece. Ele só meio que troca de dono naquele novo desenho.  
**Ivan Domingos Francisco:** Isso.  
**André Paz:** Pelo menos era o que eu tinha entendido. M.  
**Eduardo Costa:** É porque vai ter um componente lá de contrato, etc. Mas vai continuar tendo integração com sistemas ali de BSP Bank, como é hoje.  
   
 

### 00:08:37

   
**Ivan Domingos Francisco:** Tá, principalmente para fazer o desembolso ali todo,  
**Eduardo Costa:** Exato.  
**Ivan Domingos Francisco:** tá?  
**Eduardo Costa:** Uhum.  
**Ivan Domingos Francisco:** Não, beleza.  
**Eduardo Costa:** É que tá bem abstraído aí,  
**Ivan Domingos Francisco:** Sim.  
**Eduardo Costa:** mas vão ter alguns sistemas envolvidos nessa caixinha de banking, né?  
**André Paz:** И  
**Amanda Martins Castanheira:** Lisa. Então, acho que a ideia hoje é a gente entrar mais nessa parte do onde ficará o componente mesmo, se usaremos long instrucing, se fará um novo. Tem o C4 aqui também que o Past tinha feito.  
**André Paz:** Угу.  
**Amanda Martins Castanheira:** E esse aqui, né? Sei será louim. Acho que a gente falou mais de ficar em lua, né? Última vez.  
**Eduardo Costa:** Então, eu entendi que faz sentido ter um componente novo para orquestrar esse fluxo. Eh, se a gente pensasse em nomes de componentes, o nome que existe para um outro serviço que é o Long Restruct poderia fazer sentido também. O problema é que esse serviço que existe hoje, ele tem um outro objetivo que não é o mesmo daqui. Aí o meu receio é a gente tá deixando de usar um nome de um componente, que é o que de fato faz sentido, porque existe algo antigo.  
   
 

### 00:10:03

   
**Eduardo Costa:** Aí se de fato fizer sentido que esse novo componente tem esse nome, a gente só teria que se organizar de eh ou pega esse antigo e renomeia ou deixa os dois juntos e aí conforme o antigo vai se desidratando a gente mantém o novo, tal. Eu só não acho legal a gente deixar de usar o melhor nome, porque já tem alguém usando o nome que é mais apropriado e alguém que, pelo que eu entendi, vai ser descontinuado em algum momento. Ele vai perdendo algumas funcionalidades. Aí ficou meio que essa dúvida mesmo sobre eh firmar de fato o nome, se de fato vai ser aquele componente, se se reaproveita, se cria um novo ou se renomeia.  
**André Paz:** É quase longestrutura em V2, né?  
**Eduardo Costa:** É, aí assim, eu não conheço esse projeto, mas eu não sei o quanto é difícil a gente começar a desenvolver as coisas dentro dele e ele tá logicamente separado. Eu não sei se ao longo aí do ano vai ter muita demanda para mexer o que é esse componente hoje, o long restruct como se fosse V1, porque se tiver muita gente mexendo lá e aí tiver um time novo construindo o que seria só V2, aí pode ser ruim, né, ter times separados e muita gente mexendo no mesmo repositório. Ja.  
**André Paz:** Eh, esse ponto me ajuda aqui, Vini.  
   
 

### 00:11:23

   
**André Paz:** Eh, pastel, com certeza vai aparecer um monte.  
**Vinicius Villar:** Os principais tickets hoje do nosso time são lá. Mas isso tudo entra naquelas dores lá do da questão do person, né? A maioria, porque a gente às vezes tem um problema na geração de uma invoice, às vezes na geração de um documento para assinatura. E aí esse descasamento que a galera tá tentando resolver agora com o versionamento lá em, né, de usar o V2, tanto em long restruct, isso tende a melhorar. Só que, por exemplo, essa semana, como precisou desligar no SGM, tá um caos aqui de ticket do nosso lado, porque a V2, a gente cadastra as coisas na V2 e a V1 não tá atualizada, então a gente não tá conseguindo gerar documento, mas os principais tickets pro time de Lowon hoje, eles caem pro para esse projeto.  
**André Paz:** Mas eu digo assim, demanda de manutenção e evolução tem perspectiva de alguma coisa também? Porque os pastéis eu sei que a gente vai ter que tá subindo lá os scripts, as coisas, vai ter que estar fazendo deploy dessa aplicação regularmente,  
**Vinicius Villar:** É uma coisa que a gente tem discutido aqui,  
**André Paz:** né?  
**Vinicius Villar:** pelo menos nessa fase aí do KLO, é às vezes criar umas APIs ali para esses mais conhecidos e chamar tudo via post, ao invés de ficar subindo script lá no no serviço, mas isso aí acho que precisa entender lá se vale a pena fazer isso ou não.  
   
 

### 00:12:47

   
**Vinicius Villar:** O que que a gente faz? Às vezes coloca só para galera N1 tec mesmo para poder resolver já sem chegar no time, alguma coisa nessa linha. Ã, mas de evolução eu creio que não. Eh, com que as coisas que precisam rodar, como elas estão rodando lá, tá dando conta assim.  
**André Paz:** Aquelas reneg de home, aqueles negócios, não tem nada que ainda tá na no radar de ter que ter que mexer lá, não.  
**Vinicius Villar:** É que para mexer em home agora a gente esbarrou no problema de dados, né? Então tem muitos dados ali que a gente não tem onde consultar para poder gerar o arquivo automático lá. E aí tem aquela questão do cartório também que a gente não consegue automatizar, então esse fluxo ainda fica manual mesmo que a gente conseguisse gerar o documento. Então não sei se faz sentido aprofundar.  
**André Paz:** Não, o que eu tô tentando medir é só o o possível volume de interferência ali, que o que o Edu levantou foi, pô, daria para ter um time tocando isso mais ou menos autônomo ou a gente ficaria com os times ali, um acabando interferindo no trabalho do outro? Tá me parecendo que a gente vai vai precisar subir pastel,  
**Vinicius Villar:** Mhm.  
**André Paz:** mas pastel, por exemplo, não interferiria muito ali na na nas mudanças.  
   
 

### 00:14:00

   
**André Paz:** E parece que a gente não tem outras grandes demandas, então isso talvez não seja não não seja um problema.  
**Vinicius Villar:** Ja.  
**André Paz:** O que só não pode acontecer se é é assim, a galera que tá trabalhando no componente tá tá destruindo coisa,  
**Vinicius Villar:** Uma  
**André Paz:** né? A gente precisaria est construindo tudo como se fosse realmente uma V2 ali apartada, né? Não, não, não tá quebrando as coisas que existem, porque elas vão precisar ser mantidas e continuar funcionando durante um bom tempo  
**Vinicius Villar:** dúvida, Paz, é no Landing a service lá, o novo time,  
**André Paz:** ainda.  
**Vinicius Villar:** existe uma expectativa, por exemplo, de retomar aquela revitalização de service em quebra de contextos e tudo mais, porque aí se for tem uma parte de long restructuring que tá lá em servicing, né, o histórico ali que a gente falava de migrar e tudo  
**André Paz:** Então, mas nesse caso a gente tá fazendo uma mudança mais ampla isso daí.  
**Vinicius Villar:** mais.  
**André Paz:** Não, não, não sei se ele entra nessa, nesse escopo de discussão.  
**Vinicius Villar:** Uhum.  
**Eduardo Costa:** Vai ter alguma vantagem dessa versão nova antiga estarem juntos? Vai ter algum Vai ter algum reaproveitamento de código integração?  
**Vinicius Villar:** No máximo ali um pouco do motor do combo  
**André Paz:** É, o aquilo, acho que a gente conversou isso na na conversa passada,  
   
 

### 00:15:11

   
**Vinicius Villar:** só.  
**André Paz:** eh, talvez se aproveite a a parte ali da API do combo ali, o  
**Eduardo Costa:** É, tem clique.  
**Ivan Domingos Francisco:** Virando aquela parte de regra que faz elegibilidade,  
**André Paz:** não,  
**Ivan Domingos Francisco:** isso sairia do combo,  
**André Paz:** aquilo ali já não não se aproveitaria pelo design final,  
**Ivan Domingos Francisco:** né?  
**André Paz:** não. Talvez ali numa correria de uma primeira versão a gente ainda conseguisse extrair alguma coisa dali, mas o design final é que aquilo também não fique ali naquele componente, nem novo componente.  
**Ivan Domingos Francisco:** Sim.  
**Vinicius Villar:** É, até essa parte do combo lá também ainda tem aquelas coisas que eu comentei. tem, né? Ela ainda tá usando a calculadora de servicing, ela ainda tem toda aquela parte de criação da RENEG, respeitando a orquestração sendo feita por Long Restructur, a questão de geração de documento para assinar, né, boletos. Então, toda essa parte ainda tá tá meio que modelada em cima do combo lá dentro.  
**André Paz:** É, então é, quando eu falo a API do combo, eu tô pensando na camada de apresentação, tipo,  
**Vinicius Villar:** Ah,  
**André Paz:** nem chega na application mesmo,  
**Vinicius Villar:** nem chega na criação mesmo.  
**André Paz:** não. Assim, chegou na application já é a parte que tá mudando,  
   
 

### 00:16:22

   
**Vinicius Villar:** Pode crer.  
**André Paz:** tá? Não se aproveita. No máximo é o design da API ali, as controllers ali, algumas algumas algumas questões, mas não se aproveita tanto assim.  
**Ivan Domingos Francisco:** E a gente tá falando de long restructor,  
**Vinicius Villar:** Ja.  
**Ivan Domingos Francisco:** mas esse componente novo substituiria também a parte de long ou só evoluir long só para adequar  
**André Paz:** Não, não.  
**Ivan Domingos Francisco:** só?  
**André Paz:** Loan precisaria de modificações, mas eh Loan é outro bicho,  
**Ivan Domingos Francisco:** Uhum.  
**André Paz:** é outra história.  
**Ivan Domingos Francisco:** Tá. Tá. mais adequação aqui.  
**Eduardo Costa:** A gente pode inicialmente usar o mesmo componente que existe hoje, só tendo trabalho de separação e organização de quem me nele.  
**André Paz:** daria, eu acho que é só essa questão realmente de pesar o o  
**Vinicius Villar:** Что?  
**André Paz:** custo benefício, né? A gente vai reaproveitar talvez uma infra ali razoavelmente configurada, mas que também vai ficar compartilhada com o outro uso. Eh, vai ter ali talvez uns ganhos ali de reaproveitamentos ali de algumas algumas coisas, algumas nas lógicas. Eu acho difícil. Então assim, de utilitários, ah, ferramentas ali que a gente pendurou de monitoramento, alguns frameworks ali que a gente tem para construir as aplicações, facilitar ali o trabalho de construir as aplicações, que eu inclusive nem recomendaria.  
   
 

### 00:17:59

   
**André Paz:** A gente tem um, já tem um framework melhor para usar do que aquele que é usado em long restructuring. Então, e o nome, né,  
**Ivan Domingos Francisco:** Так.  
**André Paz:** a questão como você trouxe do nome aí?  
**Amanda Martins Castanheira:** O nome é é o difícil também,  
**André Paz:** O nome eu acho que é a parte mais chata de desapegar,  
**Amanda Martins Castanheira:** né?  
**André Paz:** velho. E, pô, só pelo nome me parece pouco, mas a questão do nome realmente vai dar uma confusão real se a gente não não lidar com isso.  
**Amanda Martins Castanheira:** Hum. Porque ele não vai só reestruturar,  
**Eduardo Costa:** Так.  
**Amanda Martins Castanheira:** né? Vai estruturar, vai ter regras.  
**Alexandre Santos:** tá vindo aí. É, então minha dúvida não tem nada a ver com utilizar ou não utilizar o componente. Eu fiquei matutando aqui enquanto tava rolando a discussão. E voltando no desenho lá no começo, Amandinha, acho que só para tirar uma dúvida, porque volta ali de novo no ponto que me buga quando a gente coloca estruturação junto com reestruturação. Eh, não, no C4, aquele aqui, ó. Então aqui a gente tá falando que beleza, tem ali aquela base que vai pré-processar lá na ferramenta de de data que eu esqueci o nome.  
   
 

### 00:19:19

   
**Alexandre Santos:** E esse pré-processamento já vai gerar quem tá elegível para reestruturações e tal. E aí depois tem ali a tomada do first l ou não, como exatamente esse fluxo vai chegar nessa decisão de se é first ou não?  
**Eduardo Costa:** Inclusive a primeira seta ali, ó, first low us APQ de elegibilidade de low restruct.  
**André Paz:** Ja.  
**Eduardo Costa:** Eu não sei se tá alinhado nas builds de originação, até mesmo o que a gente vai construir lá em Autocit que vai refazer, que o começo da esteira vai passar nesse componente de long restruct, por exemplo.  
**Alexandre Santos:** Exato.  
**Amanda Martins Castanheira:** M.  
**Alexandre Santos:** Porque se aqui esse componente ele também trabalha para alguma coisa ali de de tomar essa decisão de first, chamar ele de restructuring, talvez esteja, sei lá, que ele vai, ele não vai só reestruturar, n, ele vai estruturar também.  
**Eduardo Costa:** Inclusive nas esteiras de BU, para você rodar a PQ, você já tem que ter passado por acquisition.  
**André Paz:** M.  
**Eduardo Costa:** Isso é meio que uma coisa estrutural que um lead nasce na parte de marketing ali, de entrada de dados, ele nasce em acquisition, depois ele vai paraa bu. Então, tipo, hoje os fluxos de originação é acquisition, aí depois entra na bu e começa a rodar essas partes de de das políticas.  
**André Paz:** O teste de first loan, na verdade entraria proxion, bifurcaria para first loan, segue direto pra LAAP, pra Biu, senão vai pra negotiation hub.  
   
 

### 00:21:05

   
**André Paz:** Seria isso? A pergunta de se é first long, eu acho que ela cai nesse componente. Não tem muito como a gente fugir disso. Esse é o cara que tá tá fazendo a bifurcação, né, de se é o primeiro contrato ou não é o primeiro contrato. É o cara que tem todas as conexões ali, que conhece o o mundo ali de de loan, de funding, etc. é o o me parece que o o ponto de integração mais adequado para responder se é um cliente novo ou um cliente que já tem já tem coisa com a gente.  
**Eduardo Costa:** É isso, eu gosto porque eu acho que nas B tem esse fluxo hoje, sabe? Eles recebem um lead de aquisição, aí antes de eles começarem a rodar as políticas, eles precisam saber se aquele lead ele pode ser de repetição, topup, etc. Eh, porque assim, por mais que às vezes ele não vem por um fluxo de top, que seria o app, onde ele recebeu ali algum indicativo, às vezes o cliente tem um contrato ativo, acessa o leador e começa a preencher do zero, como se fosse um novo lead, mas na verdade não, ele é um lead que já tá dentro de casa. Aí hoje isso acontece na BU, ela primeiro tenta classificar esse lead para ver se ele é top, etc, para depois executar as políticas.  
   
 

### 00:22:21

   
**Eduardo Costa:** Então, ter essa lógica centralizada assim até em nível creditas, né, para todos os produtos que vai conseguir classificar e dizer se é ou não, se é fortal ou não, aí eu vejo o valor assim de estar centralizado nesse componente que a gente tá dizendo. Aí o fluxo seria esse, né? Aquisition. Eh, aí isso teria que cair nesse fluxo de eh para definir se é ou não first low. E aí se for ele ele não vai para para esse fluxo que a gente tá desenhando aqui de reestruturação para que passaria por negciation ali.  
**Alexandre Santos:** Isso. E aí até aqui no desenho, tipo, entendendo ali, né? Se putz, eh, se fortil vai porquisition, no fim do dia, a gente tá unificando as setinhas de novo em uma em uma caixinha de oferta, né? Mas são mecanismos de ofertas diferentes, né? Quando ele é um fertilão e vai pro Axition, a oferta é montada ali pela esteira da BU. Quando ele passa que não é um fortil e vai ser uma reestruturação, aí a oferta é montada pelo Negociation Hub aqui, pelo comp. ente de reestruturação,  
**André Paz:** Eu  
**Eduardo Costa:** É,  
**Alexandre Santos:** não é que volta para um cara único.  
**Eduardo Costa:** mas eu ol é, mas eu acho que o que tá gerando algumas eh dúvidas e provocações desse desejo é justamente isso.  
   
 

### 00:23:43

   
**Eduardo Costa:** Por que que quando é fortilo vão ser sistemas e um cam é um caminho a e quando não é vai por outro caminho. O pessoal queria que esse fluxo ali, né, que roda as políticas,  
**Alexandre Santos:** Tá cobrar muita coisa.  
**Eduardo Costa:** calcula a oferta, fosse o mesmo para todos os cenários, inclusive de fora. Ah.  
**Alexandre Santos:** Então, se a gente se a gente assumir isso como uma verdade, acho que beleza. Eh, faz bastante sentido o desenho aqui seguida dessa forma. E aí só a questão do de se chamar L restructuring, aí já não faz mais muito sentido, porque aí ele é um componente mais amplo, né? responsabilidade dele tá tanto em reestruturações como em primeiros empréstimos ali.  
**Amanda Martins Castanheira:** Ne.  
**André Paz:** não sei se eu se eu iria tanto só porque ele respondeu se ele vai fazer uma reestruturação ou não, se não tem nada para reestruturar o alê. Eh, porque basicamente é essa pergunta que a gente tá dizendo que precisa ser feito anteriormente na esteira. Eh, tem um contrato para ser reestruturado, já existe um um contrato ativo ou não? Aí, só por isso a gente dizer que o escopo do componente é diferente, eu acho que é  
**Alexandre Santos:** Não, não, não é, não é só por isso não. que no contexto eu tô entendendo que tipo ele responde essa pergunta,  
   
 

### 00:24:53

   
**André Paz:** pouco.  
**Alexandre Santos:** né? Aí se for um first long vai paraquisition, se não continua aqui. Mas depois tem uma etapa de oferta que tá tá o contrário de bifurcando.  
**André Paz:** Tá,  
**Alexandre Santos:** Não sei o termo contrário de bifurcando.  
**André Paz:** eu acho que assim,  
**Alexandre Santos:** Eh,  
**André Paz:** eh, a provocação do que você que vocês trouxeram, acho que ela é boa. O desenho nesse ponto aí, ele tá meio confuso porque eu acho que não é o momento onde a Xion entra na na esteira. E aí eu acho que é isso que tá errado. Na verdade, o que tá acontecendo é que existe o processo de que começa por acis, então ele tá lá atrás. Existe a decisão se é first low ou não, provavelmente para bifurcar no que começa essa esteira ali analisando préq e etc, blá blá blá. E aí quando sai dessa dessa estrutura já segue direto por negotiation hubando direto para offers, né? A integração teoricamente é acquisition bifurca para essa parte da esteira sem essa pergunta de first low ou não, ou ela esquipa, né, um pedaço de tudo e vai pra offer saindo de acquisition, entendeu?  
**Amanda Martins Castanheira:** Só  
**André Paz:** Mas Acquisition, eu acho que não tá nesse ponto. na verdade tá em paralelo com aquele blocão que tá mais para trás ali.  
   
 

### 00:26:17

   
**Amanda Martins Castanheira:** Então eu tenho que puxar,  
**André Paz:** M.  
**Amanda Martins Castanheira:** eu tinha entendido mais parecido com esse até aqui. Poder ter a liberação e entender esse existe um você de outra forma ficar dentro do  
**Eduardo Costa:** É, mas aí acho que o que eu já vi de provocação é é esse componente que vai orquestrar as  
**Amanda Martins Castanheira:** Sim.  
**Eduardo Costa:** políticas que vão aprovar o não incrédito e calcular a oferta.  
**Amanda Martins Castanheira:** Não, eles não tão  
**Eduardo Costa:** Ele ele ele não poderia ser o mesmo para todos os cenários de reestruturação e primeira originação? Acho que isso que eu vi de incômodo de algumas pessoas de negócio, isso tá separado. É, só que para isso eu acho que a gente tem que conversar com mais pessoas até fora aqui do do desse fórum, que é principalmente o time ali que vai reconstruir a esteira plequet, porque na teoria vai ser o novo padrão de de BU, assim de orquestração, até mesmo um padrão que depois é consignado, vai ter que fazer algumas adaptações. Então acho que vale a gente conversar com eles para entender se de fato isso poderia estar junto no mesmo fluxo ou de fato separa,  
**André Paz:** Sendi.  
**Eduardo Costa:** né?  
**Amanda Martins Castanheira:** A ideia é que o programa atenda tudo, tá? Assim, desde que, pelo menos que eu entrei aqui, desde fortil até estruturação e reestruturação.  
   
 

### 00:27:45

   
**Amanda Martins Castanheira:** O que a gente vai fazer é começar primeiro porap. Então, a gente vai trabalhar com os cases. Em algum momento a gente chegaria no for low.  
**Eduardo Costa:** É, mas esse é o problema, porque enquanto a gente vai est construindo algo em top, tem outro time que tá construindo estranova de first low. Então isso já já vai tá sendo feito em paralelo. Aí acho que a gente tem que conversar com eles para a gente usar o mesmo fluxo, o mesmo padrão.  
**Amanda Martins Castanheira:** Sim, é para não ter retrabalho, né? Faz lá, faz aqui, faz diferente. Eu vou então e puxar aqui o axis pro começo. É isso? ou coloca, deixa, a gente entende que tá dentro do verde aqui da reestruturação  
**Eduardo Costa:** na ele antes.  
**Amanda Martins Castanheira:** Ž.  
**Eduardo Costa:** Ele é um canal de entrada. É, é. Inclusive o fluxo hoje de auto top, ele primeiro tem que passar por aquisition para depois rodar esteja de alto.  
**Amanda Martins Castanheira:** antes dos canais ou como se fosse um canal?  
**Eduardo Costa:** É depois os canais. E hoje as B seguem esse padrão, tem os canais de entrada, né, seja app, web, WhatsApp.  
   
 

### 00:29:05

   
**Eduardo Costa:** Ele cadastra em acquisition e aí acquisition ele ele fala pras bus, olha, eu tenho lead disponível. Aí as bus reagem a isso e começam a esteira do lado delas.  
**André Paz:** Então é porque nesse caso o Acquisition é o canal de captação de um novo lead de top, mas por exemplo collections não vai bater em acquisition para seguir por uma renegociação ou ou a gente tá vislumbrando um desenho onde isso vai acontecer.  
**Eduardo Costa:** É, acho ter que conversar porque hoje topup de autoequit cria um leading acquisition primeiro. Tá, eu não sei se a gente quer manter essa premissa, né, de eh sempre que eu crio uma proposta, eu tenho um lead anterior. Acho que não tá definido isso no modelo  
**André Paz:** Então, que tá me parecendo que ais é mais pra gente realmente mapear e rastrear as  
**Eduardo Costa:** novo.  
**André Paz:** entradas, né? novos, novos clientes ou clientes entrando como se tivessem querendo pedir coisas novas, etc. Eh, eu tinha entendido que o ponto, na verdade, aonde a gente ia condensar as duas coisas tava na lap e não especificamente em acquisition.  
**Eduardo Costa:** Ah, não, isso sim.  
**André Paz:** minha cabeça vindo de acquisition, em algum momento ia entregar pra LAAP e a LAAP ia ser o ponto central pro resto da esteira. E teoricamente collections eventualmente faria o mesmo trabalho de botar alguma coisa na, na verdade Negotiation Hub eventualmente ia colocar alguma coisa na lap.  
   
 

### 00:30:46

   
**Eduardo Costa:** Acho que faz sentido. Tipo, eu tenho entradas, posso ter entradas diferentes, né? Aquisition funciona, pode funcionar melhor para forestow, mas necessariamente todos os casos de reestruturação. É que tem muito dado que só aquisião tem, salvo que são dados de marketing, eh, dados de campanhas ali, os comportamentos que tinham ali na tela, etc. vinculado e o pessoal consegue fazer o mapeamento, mas como esse fluxo não necessaria ele pode nascer um pouco diferente, acho que pode funcionar dessa forma, sabe? Eu concordo que o componente central disso é a low application, né, que é de fato a solicitação do empréstimo. Aí pode ter cenários que vai ter acquisition antes ou vai ter partidas de negociação. Acho válido. Tem que talvez só exercitar mais. e ver com o pessoal lá que tá construindo a estrela B1.  
**André Paz:** Então, eu acho que é porque é um fluxo que a gente não tem as telas desenhadas ali. Talvez por isso que esteja esteja confuso, porque o o topup inclusive ele tá previsto naquelas telas junto com as outras opções de de renegociações, né? Tem um cardzinho ali misturado no meio, por isso que a gente tá fazendo o desenho indo por essa linha e nem considerou acquisition. Eh, a gente tá entrando pro cenário que o cliente entrou na gestão do contrato dele que ele já tem, que é ativo, e ele marcou que ele queria um top.  
   
 

### 00:32:11

   
**André Paz:** Por isso que isso caiu para dentro de Negotiation Hub. O fluxo em que veio por acquisition, né, captamos de marketing, de uma campanha, de alguma outra coisa, ele não cairia exatamente nessas mesmas telas. Aí a gente não tem ele desenhado e talvez isso que esteja faltando pra gente complementar o o  
**Eduardo Costa:** Essas telas é,  
**André Paz:** diagrama.  
**Eduardo Costa:** em que momento a gente criaria o registro na Lua Application? Só depois que ele escolhe a oferta.  
**André Paz:** Eu entendo que sim. Não, não, não refleti muito a  
**Amanda Martins Castanheira:** Tem eh o que eu entendo é passa pela biometria,  
**André Paz:** respeito.  
**Amanda Martins Castanheira:** documentoscopia, a parte de beí no final tem uma oferta  
**Eduardo Costa:** É,  
**Amanda Martins Castanheira:** aprovada.  
**Eduardo Costa:** é, tem que ser antes de ir paraa BU.  
**André Paz:** Para entregar para cadastrou. É,  
**Eduardo Costa:** É.  
**André Paz:** para entregar para Bi teve que cadastrar na Lap.  
**Amanda Martins Castanheira:** Ah, então tá  
**André Paz:** Agora, aonde foi cadastrado na Lap?  
**Amanda Martins Castanheira:** aqui  
**André Paz:** Eu a gente acho que não chegou a entrar em detalhes na discussão, mas teoricamente assim, após a oferta precisaria tá cadastrado lá.  
**Amanda Martins Castanheira:** aqui. Tem essa escolha como organizar essa tela e super simples.  
   
 

### 00:33:12

   
**Eduardo Costa:** É porque uma coisa que é muito importante hoje é a gente usar os mesmos IDs para rastrear ao longo de toda experiência, principalmente dentro das políticas e até no cálculo ali da oferta. Então, idealmente,  
**André Paz:** No.  
**Eduardo Costa:** o ID que a gente usou para calcular a oferta e rodar as políticas tem que ser o mesmo ID que quando a gente chegar lá no final roda a política de de assinatura, por exemplo. E se idealmente isso deveria ser a Low Application, aí não sei se a gente anteciparia a criação dela, sabe? até no momento ali que a pessoa demonstra o interesse ali antes da gente fazer eh ela rodar as políticas, talvez já teria que ter, porque hoje nas BU eu crio a depende do produto, mas tem produto que o L é criado, até aí eu só tenho um monte de dados. Eh, quando chega na BU, a primeira coisa que ele faz é criar uma Low application. Aí ele cria o application, aí ele vai rodar a primeira política lá que é de PQ, eh, que aí já é no crio, tá? Não é aquela ideia de uma pré PQ que já é um volume maior. Aí ele pode rodar PQ, ser reprovado e aí acabou a LAP, né? A L application nasceu, ela rodou a primeira qualificação e foi reprovada e foi por isso.  
   
 

### 00:34:25

   
**Eduardo Costa:** Então a gente tem cenários assim, na BU que ela nasce logo no começo e pode ser que ela não siga mesmo, porque querendo ou não é uma análise de uma solicitação,  
**André Paz:** Lá.  
**Eduardo Costa:** né? Então a pessoa quer fazer essa análise, mas ela foi reprovada logo de cara.  
**André Paz:** Uhum. Mas será que a gente precisa rastrear todas as as todas as simulações que nem o Vini perguntou ali ou as simulações, por exemplo, em que ele resolveu dar sequência e foram rejeitadas por análise de crédito? Seria interessante que elas existissem na lá?  
**Marcelo Lucio Onofre Nogueira:** Eu eu tenho entender que a Láp ela é um conceito mais de proposta, né? Não é não é uma simulação. Simulação cliente pode estar brincando ali na ali na na qualquer telinha ali de de app, pode fazer milhões de simulações, mas uma que ele gostou ali se desencadearia para pra proposta, né? Tipo, no fluxo, quando trabalhei de de de seguradora, a gente tem esse conceito muito bem definido, simulação, proposta e a pólice. proposta é que a gente mantenha ali 30 dias que é suas inv valida Ah.  
**André Paz:** Então isso aí alinharia com a a LAP sendo criada depois que o cliente deu sequência na oferta que foi apresentada para ele.  
   
 

### 00:35:50

   
**Eduardo Costa:** Mas aí quando eu chegar na política de assinatura, como é que eu vou resgatar o os dados que foram calculados lá na política de crédito antes de rodar a PQ? Porque aí já vai ter um ID todo diferente, né?  
**André Paz:** na política de crédito que foi que rodou da PQ.  
**Eduardo Costa:** Isso. E e se não for, a gente vai ter que criar uma entidade. Qual que é a entidade que vai armazenar essas simulações?  
**André Paz:** Você consegue me dar um exemplo do que que são os dados da PQ e  
**Eduardo Costa:** Porque isso crente Ч.  
**André Paz:** da política que seriam importantes? Só para eu entender se não é uma coisa que na verdade na depois da oferta a gente ainda não conseguiria embutir tudo na LAP, por exemplo,  
**Eduardo Costa:** Você  
**André Paz:** no momento do cadastro. Talvez seja fosse esse o design.  
**Eduardo Costa:** diz lá na frente, ele não precisar coletar um dado de uma execução de política anterior, mas ele só usar os dados que estão vinculados a Lap atualmente. É isso.  
**André Paz:** Não, o contrário. Eh, ele guardar algumas informações ali da do ciclo de de partiu da PQ até a a oferta, mas isso ser parâmetro obrigatório de cadastro na LAP. Então ele precisa aguardar para na hora que ele fosse criar a LAP depois da oferta ele ter as informações. esse contexto que você falou da prep  
   
 

### 00:37:18

   
**Eduardo Costa:** É, é porque assim, por por mais que ele não reutilize lá na frente, como que vai, como que a gente vai traquear isso no futuro? Ah, eu quero analisar todas as análises de crédito que foram usados no fluxo de reestruturação. Qual que é o ID que a gente vai usar? Se não é lá, porque a gente vai ter que criar uma outra entidade que vai agrupar isso. A mesma coisa em pricing, tipo, é interessante que quando vai calcular a oferta esteja vinculado a algum registro de algum external ID pra gente ter esse esse mapeamento. Se não é alo application, vai ter que existir alguma outra entidade ali. É muito ruim calcular políticas e sem ter nenhum ID relacionado de uma entidade.  
**Alexandre Santos:** Olhando, olhando, olhando com o que aconteceu no consignado, a gente tinha criado lá na época o BPM da vida, que era uma uma entidade ali do da simulação do consignado. Mas eu vim, posso estar viajando, mas eu vi algum post do Renaton esses dias dizendo que a gente vai assumir a LAP para descontinuar o BPM. Então já é até um indicador que usar um ID que não seja Lap depois gerou algum problema que que fez esse movimento da gente começar a usar Lap para isso.  
**Eduardo Costa:** É,  
**Alexandre Santos:** Yeah.  
**Eduardo Costa:** eles eles viraram 100% hoje.  
   
 

### 00:38:30

   
**Eduardo Costa:** Então, eh, todas as execuções de política, cálculo de oferta consignado, eles estão usando o ID da Lap agora. não tô usando mais esse BPL, porque a a ideia é a gente construir soluções olhando paraa LAP e aí ser possível integrar em todo mundo. Então imagine que eu tenha um backoffice de Lapstruo e consigo dar a visão ali de tudo que aconteceu. Aí se cada BU começa a usar um outro identificador, aí a gente não consegue reaproveitar soluções, sabe? porque cada um tem o seu identificador de de proposta, de solução. Então isso no caso aí já consignado vai facilitar assim, tipo porque autofim, home todo mundo usa la e aí só consignado usava um ID próprio. Então isso ajuda a espadronização.  
**Alexandre Santos:** Acho que aqui é e acho que aqui é um pouco na mesma linha, tipo o componente deveria usar a láp ali para rodar todas as políticas, deixar tudo amarrado na lap. M.  
**Marcelo Lucio Onofre Nogueira:** Mas hoje, hoje hoje eu não sei se não no consignado, foi construído assim, mas eu creio que sim. Não, acho que quando roda as análises é atualizada a LAP, quando roda offer pricing é atualizada a LAP. O, eu acho que o que tem que, eu acho que o que tem que ter mapeado lá na lap é, é qual análise foi utilizada para, para para fechar o contrato, digamos, porque o cliente pode passar por várias análises de crédito, por várias por várias eh eh execuções ali do cripo.  
   
 

### 00:40:00

   
**Marcelo Lucio Onofre Nogueira:** Mas assim, independente, eu acho que depois é um ajuste na lap de de identificação dessa dessa dessa análise que foi análise de crédito de fato dele, né? Mas o o problema de de Aquisition criar a lap e ela ela ela seguir na esteira, eu entendo que acquisition B2B passa por acquisition também, né? ou não,  
**Eduardo Costa:** Sim,  
**Marcelo Lucio Onofre Nogueira:** ou é diferente.  
**Eduardo Costa:** sim. É o que as duas fazem hoje. Assim que o L é criado,  
**Marcelo Lucio Onofre Nogueira:** Eh,  
**Eduardo Costa:** elas criam uma lapida antes de passar na PQ, até antes de fazer qualquer qualificação.  
**Marcelo Lucio Onofre Nogueira:** mas beleza, então para esse fluxo estaria estaria a gente estaria coberto. Então, o problema é top, é isso. Você entende  
**Eduardo Costa:** Acho que a discussão esse desde o começo ali,  
**Marcelo Lucio Onofre Nogueira:** bem?  
**Eduardo Costa:** então a partir do momento que o cliente demonstrou interesse e a gente começa a rodar  
**André Paz:** M.  
**Eduardo Costa:** ali algumas análises de política e de preço, se ali a gente já deveria ter a L application criada, sabe? ou e não depois, porque se não tiver, a gente vai ter que ter uma entidade que tenha um ID rastreável e que a gente tem esse acompanhamento, como se fosse uma entidade que é simulação de reestruturação.  
   
 

### 00:41:26

   
**Eduardo Costa:** Vai, a gente vai ter que criar essa entidade nova. não pode executar uma política sem tá atrelado a um ID que guardou esses dados e e ficou  
**Alexandre Santos:** Então, mas qual que mas qual que é o malefício de já nascer criando a láp no componente de  
**Eduardo Costa:** armazenado. Não,  
**Alexandre Santos:** reestruturação?  
**Eduardo Costa:** acho que é mais conceitual aqui. A gente tá debatendo se a lapia ser tão topo de funil assim mesmo para porque muita gente vai começar e vai desistir, né?  
**Alexandre Santos:** deg a pared  
**Eduardo Costa:** Então talvez isso que pode gerar uma confusão no começo de de ideias, né? Tipo, a LAP é algo mais certo ou a lap é qualquer simulação deveria ter uma  
**Marcelo Lucio Onofre Nogueira:** É,  
**Eduardo Costa:** Láp.  
**Marcelo Lucio Onofre Nogueira:** eu ia na linha que a live deveria ser a parte, como você falou, Ed, a partir do momento de interesse. Acho que enquanto o cliente tiver brincando ali que é simulação, a gente não precisa, até porque senão isso a gente vai ter uma base gigantesca da Lap e a maioria que não que nem  
**André Paz:** M.  
**Marcelo Lucio Onofre Nogueira:** virou nem virou interesse, né?  
**Eduardo Costa:** Mas a me é o contrário.  
**Marcelo Lucio Onofre Nogueira:** E ah,  
**Eduardo Costa:** A meide era que tivesse desde o começo.  
   
 

### 00:42:25

   
**Marcelo Lucio Onofre Nogueira:** é,  
**Alexandre Santos:** É,  
**Eduardo Costa:** É.  
**Alexandre Santos:** então e e o ponto que eu ia trazer é isso,  
**André Paz:** Так.  
**Alexandre Santos:** tipo,  
**Marcelo Lucio Onofre Nogueira:** eu  
**Alexandre Santos:** eu eu entendo o ponto de discussão, tipo, a gente quer algo na lap quando o cliente já avançou pelo menos uma etapa ali na esteira ou desde o começo.  
**Marcelo Lucio Onofre Nogueira:** interesse, né?  
**Alexandre Santos:** Só só que eu tô entendendo que nas buus e aí usando o consignado como exemplo, ela não tá sendo preenchida quando ele avança, ela já é o ponto de simulação ali, cara. Entrou na jornada da IF e já vai nascer uma lap. Então qualquer decisão aqui, tá? Se a gente falar que ela é a partir de um ponto de interesse, tá contra o que a BU usa. Então, no fim do dia, ela tá sendo topo de funil para BU e pra gente não vai ser topo de funil. deveria seguir a mesma a mesma forma que a galera vai usar ali na nas.  
**Eduardo Costa:** É, o Econsignado, ele começa rodando a política, a PQ lá, que é a política de proposta. Eles criam a LAP. Se se ele for recusado, beleza, a Lap morreu ali. Se ele for aceito, receber uma oferta e ele eh desistir, beleza, a Lap morreu ali.  
   
 

### 00:43:27

   
**Eduardo Costa:** Mas é isso, tipo, a Lap vai ter muito registro ali e a maioria que não andou na esteira, mesmo olhando pras belas.  
**Vinicius Villar:** É que nesse cenário de BU, pelo menos de benefícios, até onde eu tô me lembrando aqui, eu acho que essa galera não tem muita opção ali para ficar brincando e simulando. É uma vez que nasceu já.  
**Alexandre Santos:** Tem, tem sim,  
**Vinicius Villar:** Ah, tem. Eles eles  
**Alexandre Santos:** tem. Eles podem ficar simulando o valor de parcela,  
**Vinicius Villar:** têm  
**Alexandre Santos:** a quantidade de parcela, valor do crédito lá na na jornada.  
**Vinicius Villar:** eu eu tô viciado no pensamento de do pós,  
**Alexandre Santos:** M.  
**Vinicius Villar:** né? Que que depois ali também tem ali um uma portabilidade,  
**Alexandre Santos:** É,  
**Vinicius Villar:** alguma coisa aí. Nesse cenário não, né? Nesse cenário segue o que já foi pré-estabelecido ali.  
**Alexandre Santos:** é na portabilidade,  
**Vinicius Villar:** Eu tô engessado,  
**Alexandre Santos:** é portabilidade compulsória, de fato,  
**Vinicius Villar:** né?  
**Alexandre Santos:** o cliente não não escolhe nada não. Na verdade, ele nem assina, ele só,  
**Vinicius Villar:** É.  
**Alexandre Santos:** só percebe quando ela for desconto na folha, mas no cliente,  
**Marcelo Lucio Onofre Nogueira:** Mas tem um filtro, né?  
   
 

### 00:44:21

   
**Marcelo Lucio Onofre Nogueira:** Tem um filtro de daquela préq,  
**Alexandre Santos:** opa,  
**Marcelo Lucio Onofre Nogueira:** né, que usa todos os fluxos usam a préq.  
**Alexandre Santos:** ou só usa préq fluxo que vem do Não, todos os fluxos usam, tá? Tá certo? Mas ela foi criada mais pelo fluxo que vem da data prévia ali, né? as solicitações na carteira digital por causa do volume.  
**Eduardo Costa:** É, mas nas outras nas outras não existem um pré-pq. Qualquer um pode entrar no site da Acreditas,  
**Marcelo Lucio Onofre Nogueira:** Ja.  
**Eduardo Costa:** criar um lead e aí ele já em seguida cria e já começa a rodar PQ e o  
**André Paz:** que a a LAAP nesse caso tá sendo usado como lead.  
**Eduardo Costa:** resto.  
**André Paz:** Aí eu fico me perguntando o que que a Aquisition faz,  
**Eduardo Costa:** Então aí é, esse é um problemão conceitual mesmo.  
**André Paz:** entendeu? Porque assim,  
**Amanda Martins Castanheira:** M.  
**André Paz:** o a sensação que tá me dando com a com a conversa que a gente tá fazendo é que as duas coisas meio que estão se misturando e a gente de certa forma não precisava ter as duas porque a gente já usa a LAP quase que como o conceito de capturar o troço desde o começo. Aí o que eu tô me perguntando é exatamente se a gente não deveria de fato fazer essa quebra e a LAP na verdade ser o ponto de interesse.  
   
 

### 00:45:27

   
**André Paz:** Paraa LAAP ser criada, ela precisar, por exemplo, do ID de Acquisition para você não perder o rastro de tudo que foi feito enquanto era acquisition. era lead, né, inicial ali e a LAP representa o momento em que o cliente de fato demonstrou interesse. Aí você vincula tudo que ele fez antes dele demonstrar interesse e segue po usando lápida ali pra frente para pelo menos você ter conceito separado,  
**Alexandre Santos:** é que é usando usando a forma que que tá construído no consignado  
**André Paz:** sabe?  
**Alexandre Santos:** ali, que foi onde eu participei mais próximo, acquisition a gente usa basicamente para capturar os dados do cliente iniciais. Então ele entra na jornada, ele faz um app ali, cria uma conta, eh coloca e-mail, coloca CPF, preenche o nome. Então, tipo, dados do cliente, beleza, foi para aquisition. A LAP nasce a partir do momento que a gente vai fazer uma simulação. Então, a partir da primeira simulação já nasce a LAP. Então, para mim, o conceito de acquisition e de lapis separa aqui, né? Tipo, acquisition é dados do cliente, é, eh, origem da onde ele veio, sei lá, dados de UTM, source, campanha ali do da web. E a LAP é a partir do momento que a gente fala: "Beleza, eu vou calcular alguma coisa para você. Eh,  
   
 

### 00:46:40

   
**Alexandre Santos:** eu vou rodar aqui um uma decisão para te dar uma proposta". Aí nasce a LAP. Então lá foi quebrado nesse nesse ponto.  
**Marcelo Lucio Onofre Nogueira:** É,  
**Eduardo Costa:** É.  
**Marcelo Lucio Onofre Nogueira:** acho que é uma discussão bem conceitual,  
**Eduardo Costa:** E aí na nas é nas builds de auto e home,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Eduardo Costa:** por exemplo, você vai lá no lead form, é comum ter duas ou três telas, né? Você passou da primeira tela, ele já criou um leadquisition já. E já tem muito drop aí, já tem muita gente que já desiste. Aí tem gente que, beleza, vou preencher a segunda tela. Aí, aí o lead aquis atualizado. Tem gente que desiste, beleza, continuou em Aquisition, um só. Quando ele termina de preencher todo lead form, aí eu tenho a entidade do lead completo, quisition. Eh, então eu só capturei os dados e aí acquisition fala: "Ó, eu tenho um lead novo". Aí as besagem a isso e aí começam a simulação, né? e que aí é onde ela cria a Low Application, que é a solicitação de empréstimo. Eu acho que o que a gente pode conversar é se no cenário, esses cenários de reestruturação que eh se precisa passar por aquis.  
   
 

### 00:47:45

   
**Eduardo Costa:** Eu acho que isso é realmente é questionável do tipo se pode direto paraa o application ou se ele passa só por uma questão de manter um fluxo ali. Mas eu acho que pro nosso fluxo aqui a entidade principal vai ser low application, né? Acho que aqui existe, se for necessário, é só vai acabar sendo só uma questão de transição mesmo.  
**Alexandre Santos:** É, eu acho que acquisition nesse contexto talvez faça sentido só pra gente identificar da onde o cara veio. Tipo, se a gente quiser registrar, putz, ele tá entrando no fluxo de reestruturação através de um push do app ou através de um e-mail que a gente mandou e aí a gente quer trackar a origem da onde esse cara tá vindo pra jornada. Daí aquis faz sentido na jogada porque hoje é quem controla essas informações de origem,  
**Eduardo Costa:** É,  
**Alexandre Santos:** mas do contrário,  
**André Paz:** Угу.  
**Alexandre Santos:** de fato não tem não tem muita coisa para gravar lá em Aquisition não.  
**Eduardo Costa:** por exemplo, se você pegar um contrato de autoecity que assinou eh top, resturação queção, se você quiser saber qual que foi a origem dele, se ele veio pelo app ou se ele veio pelo lead ali perdido e entrou na jornada de top, você só vai ter essa formação em Aquisition. A low application, ela não tem informação da origem, ela não sabe qual sistema originou, se originou a partir da web, do app, etc.  
   
 

### 00:49:02

   
**Eduardo Costa:** Então, eh, é o que o Alê falou, hoje o Aquisí funciona meio que só para capturar a origem da do leite, sabe?  
**Marcelo Lucio Onofre Nogueira:** Então, mas aí a o fluxo que o que o país falou e desenhou ali antes, né, de tipo aquisi ficar como transição e até ter esse esse esse identificador da obligation daquisition do Acquisition, acho que é interessante de para rastrear, né, a gente ter o low application e sei lá, digamos, a gente tem um BSP a gente tem um low ID. Então, se a gente sabe que tem um identificador de plataforma de low, a gente sabe qual foi quando foi o desembolso, qual foi a a o interesse dele, qual foram as análises que ele passou, qual foi a precificação e de onde ele veio. A gente manter um rastro, a gente tem que ter que fazer essa essa essa adição de aig plataforma eles eles vão ganhando, né? Vão ganhando força ali, né? Porque esse, eu sinto falta aqui, por exemplo, da gente ter, a gente, por exemplo, você vai falar em data lá, eles têm que fazer ligação de milhões de bases para tentar achar uma informação. Se a gente tem isso rastrear, um ID de logo tá vinculado a um ID de BSP, posso estar falando besteira aqui até do fluxo, tá?  
   
 

### 00:50:17

   
**Marcelo Lucio Onofre Nogueira:** Mas de BSP tá ligado a um ID de low, por exemplo, de lication. Lá no application eu tenho quais são os adis de análise, quais são os adis de precificação, eu tenho ID acquisition, eu consigo, eu consigo rastrear conta a ponto o que aconteceu, né? Hoje a gente não tem isso. Isso.  
**Eduardo Costa:** É, é tudo, até toda solicitação até gerar um uma LOA deveria ser tudo em low application. Só quero saber todos os cálculos de oferta deveria ser low application, todas as políticas deveria ser application, deveria ser uma edição, que é para onde o pessoal queria padronizar nas BU. E e hoje em low application existe já lá uma entidade que é a lead que ela relaciona o ID de Acquisition, mas ele é opcional, ele pode ter nascido a partir de um lead ou não, né? Então eu acho que o que não tem direto hoje é uma LOA com o application. Acho que o que se relaciona é o contrato, né? É a CCB. Hoje você não consegue dar low, chegar em low application. Você tem que usar o o número da CCB. Mas assim, se a gente quer usar que existe uma até a metade ou no começo l application, a gente precisa ainda conversar,  
   
 

### 00:51:38

   
**Vinicius Villar:** Ja.  
**Eduardo Costa:** mas vai ter que ser o mesmo fluxo da primeira originação. Não, não vai fazer sentido eles usarem low application desde o começo, a gente usar depois que calculou a oferta. Então acho que pra gente conseguir ter avançar mais esse desenho, a gente precisa conversar com o pessoal desse time lá de auto vai reescrever isso até para entender se tudo vai passar pelo mesmo sistema igual  
**Vinicius Villar:** É,  
**Eduardo Costa:** a gente tava considerando ali.  
**Vinicius Villar:** um pouco do que você comentou agora do dessa do vínculo ali long com long, acho que das conversas que a gente teve aqui por conta da portabilidade, de algumas coisas que provavelmente lowam vão ter que evoluir. Uma delas seria receber o L application, principalmente nesse cenário de renegociação em que a gente vai ter um plano de parcela montado antes ali para que low não tenha aqui de alguma forma, sei lá, hoje a portabilidade de gente chama long restructuring para gerar um novo plano a partir do que já foi feito pela BU lá de de benefícios. Então, se a gente teria, quem seria esse meio do caminho para chegar nesse plano, seria provavelmente longe.  
**André Paz:** é o ID da LAP mesmo. A ideia é que ele seja o o ponto de referência pra gente ir agregando os dados na esteira.  
**Vinicius Villar:** Так.  
**André Paz:** Vai chegar lá em banking, por exemplo, a gente não não deveria receber dados do contrato diretamente na API.  
   
 

### 00:53:05

   
**André Paz:** A gente deveria receber o ID da AP, aonde tudo foi preenchido, foi vinculado, todas as análises foram gravadas, etc. Tá tudo lá. o ID de simulação da oferta, etc. Tudo foi parado na LAP. BSP então lê tudo isso da LAP, gera o contrato, apresenta pro cliente, faz o ciclo de assinatura, BSP Contracts ali, entrega para eh banquinho ali fazer desembolso, etc. No mundo perfeito, ideal, inclusive a gente pega esse ID de LAP e manda no post de create update loan que vai precisar existir ali nessa nesse desenho final ali de reestruturações. Então assim, a ideia é a gente não trafega mais entre as APIs dados do cliente, os dados ali da da das questões dos contratos, etc. Tudo isso não é mais parâmetro que a gente passa entre as APIs, a gente passa LAP. de um lado pro outro.  
**Marcelo Lucio Onofre Nogueira:** E aí o que que a gente tá querendo mejjar? É, é um contrato de desembolso. A gente consegue desembolso, não, né? CCB consegue entender, chegar na LAP e na Láp ter todas essas informações, né?  
**André Paz:** É, essa é a ideia. A gente extrai sempre do mesmo local, é o mesmo local ali, né?  
   
 

### 00:54:32

   
**André Paz:** Então tá padronizado ali. A gente deveria ver os mesmos dados. Assim, os sistemas eles eventualmente vão precisar fazer cópia das informações, né? Lap vai virar uma coisa um tanto mutável ali e quem quem vai precisar preservar esses dados vai precisar fazer uma cópia. Mas a fonte dos dados passa a ser sempre a LAP, entendeu? Aí, eventualmente eu vou tirar um snapshot da Lap do momento em que eu recebi ela, né, para para rastreio ali, mas dali para frente segue  
**Vinicius Villar:** Aí agora pensando no first low ali,  
**André Paz:** láp.  
**Vinicius Villar:** esse cara uma vez que ele, né, tem o desembolso e é e é um bordado aqui em lowan, essa lapada encerrada, né? Se a gente tá falando de usar a LAP para renegociar contrato também tem uma nova LAP de renegociação, a gente teria que ter uma lista de laps também. Então, lá em relacionados a um low em específico, que é para pegar o histórico  
**André Paz:** para guardar todas as referências de update. Sim, mas aí a gente tá falando de histórico update, de updates, né? Eu falei que vai rolar um create your update. Então, teoricamente cada update vai vir com um ID de lap diferente, de referência para o que que foram as modificações que a gente foi lá e passou por cima da CCB,  
   
 

### 00:55:46

   
**Vinicius Villar:** É boa.  
**André Paz:** entendeu? Então assim, o histórico de updates viria com nesse dia a gente recebeu esse ID de Lap aqui, fez essas modificações, nesse dia fez essa. Seria assim que a gente manteria esse rastreio. M.  
**Vinicius Villar:** E aí entra um pouco naquelas questionamentos do pessoal de data lá, de passar a ter tudo rastreadinho, bonitinho, né? eles conseguirem o histórico todo do contrato.  
**André Paz:** Mhm.  
**Marcelo Lucio Onofre Nogueira:** Ter uma dúvida. Vai, você falou da questão da LAP, ela ser mutável, mas ela tem aquele mesmo conceito de versionamento que que as outras plataformas peçam ass essas coisas que você  
**Eduardo Costa:** Tem. E depois depois que fez o Borging,  
**Marcelo Lucio Onofre Nogueira:** falou.  
**Eduardo Costa:** a Láp muda para Don e aí ela nunca mais atualizada.  
**Marcelo Lucio Onofre Nogueira:** É porque o essa propagação de dados e essa esse snapshot de dados, eles poderiam ser minimizados através da versão, usar o ID e a versão que foi que foi naquele momento evitar de fato essa duplicação de dados aí, porque realmente é as as hoje as as nossas plataformas e e be terminam salvando muita coisa, muito até por causa de price mesmo.  
**André Paz:** Dá para dá para otimizar sim.  
   
 

### 00:56:59

   
**Marcelo Lucio Onofre Nogueira:** Eu  
**André Paz:** Dá pra gente não não precisar gravar e gravar só qual foi a versão recebida. Se a gente confiar que dali pra frente ela não tem mais alteração sem receber uma nova versão  
**Marcelo Lucio Onofre Nogueira:** lembro que você falou uma vez que vocês faziam isso lá em BSP e Lona,  
**André Paz:** funciona.  
**Marcelo Lucio Onofre Nogueira:** porque não confia nesses dados que são propagados, né?  
**Eduardo Costa:** Personal,  
**André Paz:** A gente estava fazendo isso lá porque tinha problema de atualizações,  
**Eduardo Costa:** né?  
**André Paz:** né, no emite principalmente que a gente experimentou ali com as dores.  
**Marcelo Lucio Onofre Nogueira:** Entendi.  
**Eduardo Costa:** É, na teoria a low application não deveria ter esse problema, porque uma vez que ela fez um boarding low, ela vai tá done e aí acabou. Eh, inclusive tem lógica lá na PI que quando uma application tá don, ela nem aceita receber mudanças nos end points lá de atualização. Aí sempre que a gente fizesse esses fluxos de reestruturação, a gente sempre criaria uma nova low application. Aí só tem que pensar em como que a gente vai vincular eh uma outra tal para ter todo esse esse track, né?  
**Amanda Martins Castanheira:** Eu tava mexendo aqui, então acho que ainda não tá muito claro esses três aqui, né? Assim, se a gente vai usar ou não.  
   
 

### 00:58:21

   
**Amanda Martins Castanheira:** Eh, negciation humble. Eu acho que a gente vai conversar ali com o time de alto, certo? ver que eles estão pensando,  
**Eduardo Costa:** Isso aí tem que ser o time alto novo, né? Time digo novo.  
**Amanda Martins Castanheira:** né?  
**Eduardo Costa:** Eh,  
**Amanda Martins Castanheira:** É o que tá fazendo o top.  
**Eduardo Costa:** não. Eh, eles vão refazer a esteira e o primeiro caso deles é first. É o, eu posso te passar as pessoas, eh, é o que hoje lá na tribo de Core Components eles estão chamando de implantação, que inclusive o Renato ali de consignado vai est lá. Mas eu acho que uma pessoa que tem que estar nessa conversa é o Aurélio para pra gente fechar como que vai ser esse fluxo padronizado. Vamos tentar marcar para semana que vem aí, quarta, quinta-feira.  
**Amanda Martins Castanheira:** Beleza. E aí o componente aqui restrcting V2, mas a gente precisa pensar num novo nome também, né?  
**Eduardo Costa:** É, acho que a gente tem que entender porque, sei lá, às vezes tem cenário que esse componente ele nem vai existir. E a gente quiser padronizar todo o fluxo para qualquer solicitação de primeira originação ou não,  
**Amanda Martins Castanheira:** É isso.  
**Eduardo Costa:** se o mesmo que vai fazer tudo isso, eu não  
   
 

### 00:59:42

   
**Vinicius Villar:** S  
**Eduardo Costa:** sei.  
**André Paz:** O problema é que até a gente migrar tudo vai tempo. E aí a minha preocupação é só essa, a gente assumir que a gente vai descontinuar o componente de long restructuring e daqui a 3 anos o componente de restrutor ainda tá lá de pé firme e forte porque a gente não terminou de fazer as migrações.  
**Eduardo Costa:** É, mas eu acho que uma vez que a gente entre ali num consenso, né, como que vai ser uma esteira de primeira originação e essa de reestruturação, aí acho que a gente vai est mais claro qual que é o componente que vai ter que ser criado e até dar um pouco o nome dele.  
**André Paz:** Mhm.  
**Vinicius Villar:** Mas, eu acho que muito do que do que trava ali long em long restructor hoje são fluxos que tão após oferta ali, né? Então, tipo, de alguma forma, se a gente volta com isso para esse novo fluxo, as antigas também, os o legado que tá ali, a gente tá falando de eventualmente os problemas que a gente não consegue resolver dentro de long restructur hoje evoluir, eles seguiriam para esses fluxos aí com bu envolvido e tudo mais. Então, muito provavelmente esses caras corrigiriam no novo fluxo a depender de como tiver nascendo, né, com todo mundo aí. E aí não justificaria mais ter vindo vindo lá no no que a gente conhece hoje lá de long restructing, né?  
   
 

### 01:01:18

   
**Vinicius Villar:** Por exemplo, essa V, a home para fazer a termo. Hoje já tem toda a parte de geração de documento e tudo mais que as BU já conhecem ali, né? Então, uma vez que a gente joga isso para lá, essa inteligência com cartório, tudo envolvida, que a gente não consegue evoluir aqui, isso lá já tá mais mastigado, já conseguiria ter uma tração mais rápida e evoluir mais rápido  
**André Paz:** Então essa é a visão de longo prazo.  
**Vinicius Villar:** lá.  
**André Paz:** Aí, qual que é meu medo? É, a gente vai lá e faz para alto e prioriza em alto e até o meio do ano a gente deu conta de ajeitar a boa parte do problema para alto. Aí vira o ano e a gente ainda não migrou nada de home porque a gente ainda esbarrou nas limitações que tem de home. Banking para home lá vai ser mais complicado, etc. Entendeu? Aí o meu receio é,  
**Vinicius Villar:** Yeah.  
**André Paz:** por exemplo, home se arrasta. Porque home se arrasta, a gente tem que manter os dois componentes vivos, porque home nunca migra e a gente fica com as duas coisas tendo que manter por causa de um produto, por exemplo, que não nunca prioriza para terminar essa migração. É esse meu receio quando a gente vai para esse movimento,  
**Vinicius Villar:** É, é. E ele vai ser em cima de home assim,  
**André Paz:** entendeu?  
**Vinicius Villar:** porque alto a gente sempre conseguiu rápido fazer as mudanças ali, benefícios também, as coisas saindo mais rápido, mas para home é onde garra.  
**André Paz:** É, então eu vou vou vou dizer que não foi não foi por acaso que eu escolhi home pro meu exemplo fictício e tal,  
**Vinicius Villar:** É,  
**André Paz:** não sabe? É onde eu sei que a gente passa às vezes umas dificuldades.  
**Vinicius Villar:** é o pior cenário ali mesmo.  
**Amanda Martins Castanheira:** Beleza, eu vou me passar os contatos agenda a próxima semana para ter o Aurélio e aí a gente ainda segue nessa nesse desenho, tá?  
**Eduardo Costa:** Tudo bem, mas eu acho que foi,  
**Ivan Domingos Francisco:** Yeah.  
**Eduardo Costa:** por mais que talvez a gente não saiu tanto do papel aí no desenho, mas eu acho que foi bem produtivo hoje.  
   
 

### A transcrição foi encerrada após 01:03:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
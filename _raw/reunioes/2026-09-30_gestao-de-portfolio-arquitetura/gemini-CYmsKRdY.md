# **ð Observações**  

 set. 30, 2026

## **Gestão de Portfolio - Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Gestão de Portfolio - Arquitetura](https://calendar.google.com/calendar/event?eid=NzRqbnZ0ZXM4bjY3bzM2c25tbXUwMTBxZWsgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?usp=drive_web&tab=t.jqwqdsoyfu42) 

  
  

### **Resumo**

Apresentação da arquitetura C4 e debate sobre canais via centralização de comunicação  
  
**Esboço de Arquitetura C4**  
Felipe Dias apresentou o esboço de arquitetura dividido em camadas de dados, execução e streaming.  
  
**Inteligência de Comunicação**  
Debateu-se a unificação de ferramentas fragmentadas e a criação de uma camada inteligente de canais.  
  
**Atribuições do Decision Hub**  
Definiu-se a responsabilidade do Decision Hub sobre modelos de propensão e a integração do fluxo.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura da camada de inteligência de comunicação** A equipe deliberou sobre a criação de uma camada de inteligência para gerenciar o timing e canais de comunicação, avaliando se esta responsabilidade deve ficar no Decision Hub ou em um componente separado.
  - **Unificação das ferramentas de comunicação na Braze** Foi debatida a centralização do ecossistema de comunicação na Braze para padronizar visibilidade e histórico, restando dúvidas se a ferramenta atende a todos os sinais comportamentais necessários.
  - **Estruturação unificada da inteligência de canal** A proposta de unificar as caixas três e quatro em uma camada de inteligência de canal ficou pendente de validação posterior.

  

## **Alinhada**

  - **Atribuição do modelo de propensão ao Decision Hub** Ficou alinhado que a responsabilidade pelo modelo de propensão pertence ao Decision Hub.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Gerar Descritivo: Elaborar documento para balizar a pauta da reunião com o Sérgio na próxima terça-feira.
  - \[Thiago Goncalves\] Reinstalar VPN: Reinstalar o software da Fort para restabelecer a conexão com a rede privada virtual.
  - \[O grupo\] Estressar Cenários: Analisar e validar cenários de negócio com base nas provocações sobre o NPV e questões de retomada apresentadas por Zandoná e Lucas.
  - \[Ana Lucia\] Atualizar desenho: Atualizar o desenho da arquitetura com os pontos discutidos na reunião.
  - \[Ana Lucia\] Validar racional: Validar o racional do projeto com Zandona e Lucas para verificar se a lógica faz sentido.
  - \[Ana Lucia\] Agendar reunião: Agendar reunião com Sérgio e Ricardo para coletar feedbacks e discutir a solução proposta.

  
  

### **Detalhes**

  - **Alinhamento de Agenda e Preparação para Reuniões**: Ana Lucia informou estar em deslocamento e organizou a agenda do dia seguinte incluindo Lucas Esperanzini e Zandoná para alinhar questões trazidas por eles no canal, visando consolidar um racional e material descritivo na sexta-feira para a reunião de terça-feira com Sérgio ([00:00:00](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.tecp3beantwd)).
  - **Apresentação do Esboço de Arquitetura C4 por Felipe Dias**: Felipe Dias apresentou um esboço utilizando o modelo C4 dividido em níveis, contemplando camadas de dados e inteligência determinística (modelos de aprendizado de máquina), comunicação, execução com ou sem intervenção humana, probabilística (agentes e canais), além da camada transversal de streaming para rastreamento canônico de eventos de decisão ([00:05:02](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.bchci6z2e5nn)).
  - **Comparação entre Versões de Arquitetura**: Thiago Goncalves e Aurélio Saraiva discutiram as diferenças entre a versão executiva de alto nível de Aurélio e o detalhamento técnico apresentado por Felipe Dias, concluindo que ambos os modelos se complementam para pensar nos próximos passos da arquitetura ([00:08:18](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.b1onh1u5sf47)).
  - **Indefinição na Tomada de Decisão de Canais**: Aurélio Saraiva apontou que ainda não está claro se a decisão de escolha do melhor canal para comunicar com o cliente pertence à camada superior do Decision Hub ou à terceira camada de comunicação ([00:12:01](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.hr6bnhil98pm)).
  - **Fragmentação das Ferramentas de Comunicação na Creditas**: Thiago Goncalves destacou que a Creditas possui diversas ferramentas fragmentadas com propostas similares, como Customer.io e Braze, que não se comunicam entre si, levantando a necessidade de centralização ou criação de uma camada de inteligência de comunicação ([00:15:30](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.e7mffmo6gw0a)).
  - **Papel da Plataforma Braze na Unificação de Histórico e Janelas**: Aurélio Saraiva defendeu que a unificação das comunicações na Braze resolveria problemas de visibilidade, histórico único, frequência e janelas de atendimento, embora Thiago Goncalves tenha questionado a capacidade da ferramenta de tratar dados de ligações e atendimento ([00:15:30](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.e7mffmo6gw0a)).
  - **Distinção entre Horário de Contato e Momento do Ciclo de Vida**: Thiago Goncalves diferenciou o horário ideal de contato (como o modelo simples usado pela equipe de cobrança mencionado por Caio Quini) do "timing" ou momento do ciclo de vida do cliente (propensão a cross-sell ou cobrança), gerando debates sobre onde essa inteligência deve residir ([00:20:48](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.gy3driyjdwz2)).
  - **Campanhas em Lote versus Audiências Dinâmicas**: Thiago Goncalves criticou o modelo atual de campanhas em lote (disparos para meio milhão de pessoas às 9h com base em regras básicas), argumentando pela necessidade de uma camada de inteligência de comunicação para criar audiências dinâmicas e encontrar o momento exato de abordagem ([00:25:35](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.weezvocf1d5o)).
  - **Desafios na Captura de Sinais de Interesse do Cliente**: Felipe Dias questionou como capturar sinais de interesse em canais externos ou aplicativos (como o aplicativo da Creditas e redes sociais), ao que Thiago Goncalves respondeu que a empresa ainda carece de know-how e sinais relevantes para executar essa personalização em tempo real ([00:28:05](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.v6ove1jdigb4)).
  - **Priorização entre Saúde de Carteira e Cross-sell**: Rodrigo Silva De Carvalho questionou como o Decision Hub prioriza ações concorrentes, como ofertas de cross-sell versus ações preventivas de inadimplência (saúde de carteira), ao que Ana Lucia sugeriu que essas frentes devem convergir para o que gera mais valor mútuo para a Creditas e para o cliente ([00:31:08](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.99r7z9smx5eh)).
  - **Codependência entre Oferta, Canal e Horário**: Ana Lucia argumentou que a oferta gerada, o canal e o horário possuem codependência direta (por exemplo, esteiras complexas como auto equity exigem horários noturnos para consulta de documentos, ao contrário de renegociações simples de dívida), sendo necessário repensar a experiência dinâmica também no aplicativo ([00:33:35](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.kx4fx4brfgq5)).
  - **Estruturação de Camadas e Regras no Decision Hub**: Caio Quini explicou que o Decision Hub pode acomodar múltiplas camadas de regras baseadas em decisões anteriores (como selecionar a opção mais rentável entre múltiplos produtos elegíveis) e modelos de propensão com diferentes janelas de validade ([00:35:58](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.dhlhfj5edwe7)).
  - **Necessidade de uma Camada de Inteligência de Comunicação**: Thiago Goncalves defendeu a criação de uma camada específica de inteligência de comunicação para capturar eventos em tempo real (como um cliente acessando um boleto no aplicativo às 8h) e otimizar a taxa de resposta e contato ([00:38:08](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.cs92ekkotw4d)).
  - **Segmentação de Comunicações Ativas e Experiências no Aplicativo**: Rodrigo Silva De Carvalho apontou que comunicações proativas de gestão de contratos (como alterar data de vencimento) e ofertas em menus específicos do aplicativo precisam coexistir com campanhas via Braze sem serem excludentes ([00:41:06](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.yauzk4bmryjc)).
  - **Riscos de Centralização Excessiva no Decision Hub**: Aurélio Saraiva alertou para o risco de transformar o Decision Hub no orquestrador de toda a empresa, sugerindo que é aceitável ter múltiplos componentes de decisão especializados (como hubs separados para comunicação, portfólio e negócios) ([00:47:23](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.f724h4bsmilh)).
  - **Limitações de Dados e Modelos de Propensão**: Caio Quini e Thiago Goncalves debateram as limitações atuais dos modelos de propensão e a exigência de negócios (mencionando o alinhamento com Sérgio) por taxas de conversão mais altas (como elevar conversões de 1% para 30%), esbarrando na falta de dados preditivos granulares ([00:48:28](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.de24aoo60ym)).
  - **Inviabilidade de Uso de Dados de Redes Sociais e Grandes Modelos de Linguagem**: Felipe Dias e Thiago Goncalves discutiram o uso potencial de dados de comportamento em mídias sociais e grandes modelos de linguagem (como ChatGPT e OpenAI), concluindo que não há produtos comerciais disponíveis que forneçam esse tipo de dado de pensamento do cliente, especialmente com restrições regulatórias do setor financeiro ([00:50:53](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.8bq6pgy3zpl4)).
  - **Uso de Birôs e Open Finance para Identificação de Timing Financeiro**: Caio Quini e Thiago Goncalves apontaram que alternativas baseadas em dados financeiros, endividamento e birôs de Open Finance podem enriquecer a identificação do timing do cliente para substituir dívidas caras por opções mais baratas, reforçando a necessidade de clareza arquitetural sobre onde esses modelos residem ([00:56:42](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.phd8soa2w3vm)).
  - **Integração de Agentes e Gatilhos no Modelo de Propensão**: Durante a discussão sobre um agente criado por um cliente para interagir e gerar sinais relevantes, Felipe Dias questiona a forma como esses elementos aparecem explicitamente no diagrama, enquanto Thiago Goncalves argumenta que tais interações funcionam como gatilhos para o modelo de propensão. A conversa conclui a estruturação de uma camada de inteligência de comunicação pós-decisão, posicionada como uma caixa abrangente de inteligência de canal no final do fluxo, contemplando canais como aplicativo, web e outros ([00:58:43](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.xlglye25hd6f)).
  - **Atribuições do Decision Hub e Atualização do Desenho**: Thiago Goncalves aponta que a responsabilidade por encontrar o time do cliente voltado ao modelo de propensão e afins recai sobre o Decision Hub, o que é confirmado por Aurelio Saraiva. Em seguida, Ana Lucia assume a tarefa de atualizar o desenho do fluxo com base nas discussões ao chegar em casa, combinando uma revisão com Zandona e Lucas no dia seguinte para validar o racional e tentar fechar essa parte final até sexta-feira ([01:00:10](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.uslh4778a162)).
  - **Planejamento da Reunião e Estruturação das Caixas do Diagrama**: Ana Lucia detalha a estratégia para a reunião com Sérgio, definindo que o foco será uma abordagem conceitual com uma folha em branco para buscar soluções em conjunto, sem debater ferramentas, prazos ou formas de execução, coletando inputs de Sérgio, Ricardo e demais participantes. Paralelamente, com base em uma provocação anterior de Rodrigo Silva De Carvalho, Thiago Goncalves sugere que as caixas 3 e 4 sejam integradas em uma única caixa maior que abrange as fases de inteligência de canal, proposta validada por Rodrigo Silva De Carvalho ([01:00:10](https://docs.google.com/document/d/1cJa1w99LJi7ARJsWd-PIXCAHYJiS3Qw6hKpCYmsKRdY/edit?ouid=108913238464406425154#heading=h.uslh4778a162)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SzVe0dLevKeo6xPVpuQBDxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 30, 2026

## **Gestão de Portfolio - Arquitetura - Transcrição**

### **00:00:00**

  

**Rodrigo Silva De Carvalho:** Olá,

**Ana Lucia:** Oi, Rodrigo, tudo bom?

**Rodrigo Silva De Carvalho:** tudo bem?

**Ana Lucia:** Você me ouve bem?

**Rodrigo Silva De Carvalho:** Ouço.

**Aurelio Saraiva:** Ó,

**Rodrigo Silva De Carvalho:** Uhum.

**Ana Lucia:** Tá bom.

**Aurelio Saraiva:** gente,

**Ana Lucia:** Oi.

**Aurelio Saraiva:** de ouvimos.

**Ana Lucia:** Eu tô em deslocamento hoje, tá gente? Mas eu tô aqui.

**Aurelio Saraiva:** É, na verdade, ela tá na praia, ó.

**Ana Lucia:** Só para ir adiantando com vocês, na agenda de amanhã, eu coloquei o Zandoná e o Lucas Esperanzini, porque eles estão trazendo ali no canal algumas questões que eu confesso que eu não sei nem como é que eu

**Miriam Komatsu:** Não.

**Ana Lucia:** começo para responder. Eu acho que seria legal a gente fazer um checkpoint com eles antes da sexta-feira.

**Rodrigo Silva De Carvalho:** Ja.

**Ana Lucia:** Na sexta-feira a gente já meio que tentando fechar um um racional, porque além daquele desenho, eu vou tentar gerar algum descritivo, alguma coisa para balizar a agenda, tá bom? M.

**Rodrigo Silva De Carvalho:** Boa.

**Caio Quini:** ด

**Rodrigo Silva De Carvalho:** Tarde.

**Caio Quini:** Gente, eu vou pular em outra sala dois minutinhos.

  
  

### **00:02:01**

  

**Caio Quini:** Já já volto aqui, tá? Yeah.

**Thiago Goncalves:** Fala pessoal, tudo bem?

**Rodrigo Silva De Carvalho:** Boa tarde, Вот.

**Felipe Dias:** Yeah.

**Rodrigo Silva De Carvalho:** Да.

**Thiago Goncalves:** Perfeito. Tudo bem?

**Felipe Dias:** Opa, cargas. Boa noite. Tá ouvindo?

**Thiago Goncalves:** Estamos

**Felipe Dias:** Ja.

**Thiago Goncalves:** A gente tá esperando K.

**Ana Lucia:** Tô em deslocamento, gente. Tava falando pro Rodrigo e pro Aurélio. Vou precisar de um pouco de ajuda hoje pra gente tocar aí, mas eu tô aqui com vocês. O que que eu sugeri para eles? Na agenda de amanhã eu já adicionei o Lucas e o Zandoná. Eu acho que a gente tá num bom momento de voltar com eles e repassar um pouco e até entender um pouco daquelas provocações que eles mandaram no canal, que eu queria na sexta-feira pegar um pouco de tudo isso que a gente tá discutindo, também colocar um material descritivo para pautar a reunião da terça-feira com Sérgio. É, mas me parece que para hoje minha sugestão seria, eu acho que o Felipe fez um desenho, né, Felipe, não sei se você quer falar um pouquinho ali do trabalho que você fez, mas talvez a gente só repassar os pontos que a gente tem mais dúvida.

  
  

### **00:05:02**

  

**Ana Lucia:** E aí eu queria te aproveitar que você tem um chapéu duplo, quádruplo, quítuplo, vários aí de atuação, principalmente ali nas réguas de CRM, etc. Para ver se essa parte que tá mais para baixo, se a gente consegue arredondar. Eu mandei no canal um esboço do que a gente tinha falado na agenda de ontem e ele até, o Clode até reescreveu um pouco essa parte dessa camada de comunicação. Talvez se alguém puder compartilhar e a gente repassar para ver se essa visão tá fazendo sentido, se a gente acha que o caminho é outro. Yeah.

**Felipe Dias:** Beleza. Eh,

**Thiago Goncalves:** M.

**Felipe Dias:** eu posso mostrar ali o C4? é um esboço só, mas como a gente tava falando muito ontem de capacidade de arquitetura, para mim tava muito abstrato e fal deixa eu fazer um negócio aqui. Eh, deixa eu só voltar. Eu tô com ele porque travou. Deixa eu abrir aqui de novo, tá? Eh, não, o que eu tava propondo assim até da gente, sei lá, para tentar ter algo mais concreto nas decisões, eh, utilizar o o C4 ali.

  
  

### **00:06:45**

  

**Felipe Dias:** Eh, aqui tá o primeiro nível de de contexto, sem detalhar muitos componentes. E eu avancei mais até a segunda camada do C4, falando aqui da do que que a gente teria de de camadas, né? teria camada de dados eh de inteligência determinística, que aqui eu entraria tudo relacionado aos modelos de aprendizagem de máquina, a camada de comunicação, eh, camada de execução, onde a gente tem intervenção humana ou não, camada probabilística, onde entram os agentes e os canais de comunicação. E aqui no final a o cliente eh da Creditas, tá? Aí, aí cada componente aqui, se vocês clicarem, tem um detalhamento eh do que que é cada um deles, tá? Eh, e aí tem os outros níveis aqui, mas acho que não vale a pena entro no detalhe, tá? Mas era mais pra gente tentar discutir eh quais camadas a gente já tem mais consolidadas dentro da Creditas e se a gente precisaria de alguma camada de plataforma adicional. Eh, aqui do lado esquerdo eu deixei o a camada de streaming como transversal a todas elas, tá? Eh, isso pensando muito que a gente vai precisar ter tracking das decisões que acontecerem no meio do caminho.

  
  

### **00:08:18**

  

**Felipe Dias:** Então, a ideia é que nessa camada de eventos a gente tenha uma estrutura canônica desses eventos relacionados à decisão, tá? E esse daqui também tá aderente ao que o Aurélio tinha comentado ali de a partir do momento que a gente, tipo, tiver um novo caso de uso, a gente conseguir eh habilitar esse caso de uso sem ter que criar um novo projeto do do zero, né? Eu não sei se alguém teve tempo de olhar isso daqui também, mas eu mandei ontem à noite.

**Thiago Goncalves:** Só não sei qual qual que é a diferença daquela. Aquela versão que o Aurel fez, ela tá mais executiva do Aurel,

**Aurelio Saraiva:** É, a minha tá mais alto nível, não tá entrando tanto no Так.

**Thiago Goncalves:** mais alto nível, né? Ah, não. Beleza, beleza. Mas eu acho que nesse momento talvez esse aqui é bom para pensar em próximo espaço, mas eu entendi aqui que a gente ainda quer tem uma camada para complementar ainda naquele desenho mais alto nível, correto? que essa parte do CRM a fins que a Malu comentou.

  
  

### **00:09:29**

  

**Ana Lucia:** Eh, eu acho que a gente discutiu bastante a parte de dados e inteligência e eu acho que amanhã com o Lucas e com o Zandoná, eu acho que é pegar um pouco aqueles inputs que eles estão trazendo e a gente entender como que aquelas provocações deles de NPV, da questão de retomada e algumas coisas que os donat trouxe, como é que se encaixa até talvez pra gente desenhar eh esse cima do desenho que a gente tá fazendo aí com Aurélio, a gente talvez estressar alguns cenários ali com eles, mas eu acho que tem uma camada que, por mais que a gente tenha falado ontem, ainda tá bastante abstrata, é a três e a qu do desenho ali, talvez a gente estressar um pouquinho mais.

**Thiago Goncalves:** Beleza. Ah, deixa eu só pegar o desenho da Aurélia aqui para ele pr tava agora um pouco aqui

**Aurelio Saraiva:** Ah.

**Thiago Goncalves:** parte.

**Ana Lucia:** Daí, só para falar, tem duas versões, tá? lá no canal tem uma versão que eu gerei ontem com as coisas que a gente

**Aurelio Saraiva:** Угу.

**Ana Lucia:** falou e tem a versão do Aurélio que tá um um passo antes com uma visão diferente.

  
  

### **00:10:44**

  

**Ana Lucia:** Eu acho que a gente poderia inclusive comparar e entender se o caminho que a gente quer ir é mais mesmo porque a gente estava antes da conversa de ontem ou se a nossa se essa nova versão a partir do papo de ontem é uma versão que faz mais sentido pra gente continuar essa discussão da parte de chegar de fato com essa próxima melhor ação pro cliente nos canais. M.

**Thiago Goncalves:** Você

**Aurelio Saraiva:** Deixa eu pegar o daal também aqui.

**Thiago Goncalves:** projeta aí, orelho, qual que é o nome do canal mesmo?

**Aurelio Saraiva:** Po,

**Thiago Goncalves:** Mas é Porto alguma coisa.

**Aurelio Saraiva:** pode ser. Eu vou compartilhar aqui só um minutinho. Pera aí.

**Thiago Goncalves:** Valeu, gente. Quando você vai compartilhando, como é que vocês estão conectando a TN? Eu não tô conseguindo mais conectar a VPN pelo Fort lá.

**Aurelio Saraiva:** Eh,

**Felipe Dias:** Acho que talvez você precisa reinstalar a o for.

**Thiago Goncalves:** Beleza, depois eu vejo isso. Já veio aí.

**Aurelio Saraiva:** que eu tiro esse negócio aqui. Você fez assim ou nalou com dark mode ou não?

  
  

### **00:12:01**

  

**Ana Lucia:** Eu fiz, mas eu acho que o que eu gerei ontem, eu eu mandei PDF lá no canal.

**Aurelio Saraiva:** Ah, tá. Acho que eu peguei o que eu se tinha mandado aqui. Pera aí. Achei. He. Eh, tá todo mundo vento, né?

**Thiago Goncalves:** Sim, só preciso, não sei por vocês estão ligando texto aqui.

**Aurelio Saraiva:** Ah, tá. o gatilho aqui que a gente mudou, né, que a gente tinha falado ali que ele deveria alimentar várias a camada de cima e também algumas coisas relacionadas à parte de baixo também, né? Eh, o output, né, que a gente comentou bastante, porque a gente não tem claro ainda a questão do output entre as camadas. Eh, uma coisa que não veio para cá, né, que aí a gente ficou no na questão de decidir ainda, é sobre como que a gente vai fazer a decisão de canal, né? Isso não tá claro se isso é uma decisão daqui de cima ou se é uma decisão da camada de da camada três de comunicação,

**Thiago Goncalves:** อ

**Aurelio Saraiva:** né?

  
  

### **00:13:50**

  

**Aurelio Saraiva:** Escolher o melhor canal para comunicar com o cliente. Eh, é, eu acho que essa parte aqui é o que tá mais confuso pra gente ainda, né?

**Thiago Goncalves:** Ah, beleza. Comunicação. Precisão.

**Ana Lucia:** Ali no decisjon hub, se vocês virem, saiu uma sugestão de output, que seria a uma uma ação e alternativas,

**Thiago Goncalves:** Uhum.

**Ana Lucia:** né?

**Thiago Goncalves:** Sim.

**Ana Lucia:** Mas é, mas que de fato seria uma ação e alternativas, mas eu entendo que nessa versão a decisão de mandar uma alternativa ou a ação principal eh em cada canal ficaria nessa terceira camada.

**Thiago Goncalves:** pensando só um pouco aqui, tá? Eh, bom, deixa eu pegar um exemplo,

**Aurelio Saraiva:** M.

**Thiago Goncalves:** tá? Eu vou pegar um exemplo que é a Brace como plataforma, tá? Em tese, a Brace deveria entregar pra gente uma série de features, eh, se a gente utilizasse ela bem como creditas, tá? Uma dessas features é o ponto que a gente tava conversando ontem, que é justamente, pô, qual é o melhor canal para eu conseguir falar com aquele cliente, qual é o horário e afin tese, eles têm modelos prontos para isso.

  
  

### **00:15:30**

  

**Thiago Goncalves:** Qual é o nosso desafio ali em communication? Não em communication, mas qual é o desafio das áreas que operam essas ferramentas? Na realidade, a gente tem eh diversas ferramentas de comunicação dentro da Creditas, eh como customer IO e e Braz, por exemplo, que tem propostas similares, mas que atingem o cliente de uma maneira eh elas não se comunicam entre elas no final das contas.

**Aurelio Saraiva:** O que é

**Thiago Goncalves:** Além disso, todo outro ecossistema de de plataformas e ferramentais de comunicação que a gente tem dentro da Acredit, tá? Eh, parando para pensar em como a gente resolve isso, talvez há duas formas de fazer. Ou a gente vai centralizar isso numa plataforma externa que entregue isso pra gente de maneira mais inteligente, levando informações de outras plataformas. para lá, por exemplo, de bracing ou a gente entende que a gente nunca vai conseguir ter uma ou duas plataformas de comunicação com creditas como um todo, eh, ou mesmo que a gente tiver, talvez essas plataformas não atendam e a gente cria essa inteligência aqui dentro, eh, que é um caminho interessante.

  
  

### **00:17:05**

  

**Thiago Goncalves:** Então, dentro desse ecossistema de comunicação, eu deveria ter algo similar ao decision hubing, mas eh no passado a gente chamou também de conversational ou coisas do do tipo, que fala pra gente qual é o melhor canal pro cliente ser acionável, quais são melhores horários e afins, qual a abordagem é usada com camada com cada cliente. Então é uma camada de inteligência de comunicação, assim como a gente tá falando de inteligência de decisão,

**Aurelio Saraiva:** Что?

**Thiago Goncalves:** mas uma camada de inteligência de comunicação que a gente precisa criar. Isso hoje a gente não tem, a gente já chegou a discutir algumas coisas no passado pra gente fazer isso, mas isso não tem. Inclusive, nunca foi priorizado isso até como aula estratégica, porque toda plataforma que que era adquirida prometia justamente ter esse tipo de inteligência. Qual é horário?

**Aurelio Saraiva:** É o é que é que assim que olhando pra comunicação, a gente tem esses problemas aí de tá tudo fragmentado, não acredito? assim, eh, tem um monte de coisa fragmentada,

**Thiago Goncalves:** Угуm.

**Aurelio Saraiva:** né? Eh, em tese, né, independente de se a solução é a melhor ou não, eu entendo que a gente deveria estar unificando na brez, tá?

  
  

### **00:18:28**

  

**Aurelio Saraiva:** Eu acho que isso por si só vai resolver uma série de problema pra gente que é visibilidade, histórico, janela, mesmo que a gente não esteja pensando nesse momento ainda de qual que é o melhor canal, né, de qual que é a melhor qual canal com a melhor probabilidade o cliente fechar, né, esse ponto,

**Thiago Goncalves:** M.

**Aurelio Saraiva:** né, eu acho que essa probabilidade de fechar uma camada anterior, né, talvez da brace e isso para mim deveria fazer ser um motor de inteligência nosso, né? Eh, essa parte da da propensão, né? Mas assim, frequência, janela, que é toda gente falando histórico único, tudo isso aí, isso aí para mim deveria estar sendo resolvido dentro da braze, né? Porque cara, ferramenta de mercado, né? Secou B praticamente Угуm.

**Thiago Goncalves:** É sim, mas eu não sei se a Brace ela capturou outras informações. Aí eu tenho que entrar no detalhe lá do do que a gente quer também. Quando a gente tá falando de disparo, campanhas e afins, a maioria dessas coisas na Braz vai atender. Quando a gente também quer trazer aqui talvez informações sobre ligação, atendimento de buscadores e afins.

  
  

### **00:19:39**

  

**Aurelio Saraiva:** Угуm.

**Thiago Goncalves:** Eh, eu não sei exatamente como ela trata isso, mas eu iria para esse caminho. Eu acho que o caminho, que é o que a gente tá discutindo lá, centralizar todo o ecossistema em duas, três plataformas, de uma maneira que tudo passe por comunication também, pra gente ter as informações. E aí depois é uma tomada de decisão, qual ferramenta dessas vai ter um certo nível de inteligência, tá? Só um ponto aqui,

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** uma dúvida. Eh, quando a gente tá falando de dados comportamentais, ah, aqui sendo bem honesto, eu não preciso ter tudo centralizado numa plataforma só, lógico que ela facilita para eu conseguir criar um modelo. Aí ele me fala se eu tiver errado, um modelo que me diz, pô, qual é o melhor horário de falar com aquele cliente, qual é o canal que tem mais propensão de sucesso para aumentar o meu contact rate. Eu posso pegar isso de todas as fases que a gente tem hoje descentralizada, lógico que traz mais complexidade, mas eu consigo fazer esse tipo de coisa. Em tese, deveria conseguir, correto, cara?

  
  

### **00:20:48**

  

**Thiago Goncalves:** Não sei se a gente já tentou fazer alguma coisa parecida.

**Caio Quini:** A gente tem com o time de cobrança. Minha internet parece que tá falhando muito, então se vocês não me ouvirem aí vocês me avisam que eu repito. A gente tem um negócio bem simples com o time de cobrança, né, que basicamente eu acho que faz parecido com o que a Brazy deve fazer, que é meio que olhar para trás e ver canais e horários que as as conversas têm mais sucesso e tomar isso como o melhor canal e o melhor horário para falar com aquela pessoa assim, sabe? Mas é uma Vzer que poderia evoluir bastante, né, por assunto, por por idade da pessoa, por segmentação da nossa base de clientes. Tem bastante coisa para evoluir.

**Thiago Goncalves:** Sim, esse esse é um ponto, esse é um ponto que dá pra gente melhorar bastante, mas eu acho que esse não é o ponto mais complexo quando a gente tá falando dessa camada de comunicação. Tem um ponto que para mim é mais complexo, que é quando falar para aquele cliente, eh, não em qual horário, mas qual é o momento de falar para telade, qual é o momento que ele tá mais propenso a ter um top, fazer um top?

  
  

### **00:22:10**

  

**Thiago Goncalves:** Qual é o o momento melhor momento para eu fazer uma cobrança daquele cliente? Não, o horário, tá? momento do do do tempo daquele cliente, do ciclo de vida daquele cliente aqui dentro. Você acredita? Tá, esse time de encontrar o momento de falar com o cliente para conseguir ofertar determinado produto ou uma determinada ação, isso na visão de vocês tá nessa camada de comunicação ou ele tá na camada do decision?

**Aurelio Saraiva:** Eh, eu acho que ele tá numa camada tal, eu diria que quase que intermediária, tá? Ou seja, eh, desse hub tem as decisões do que que a gente deveria ofertar. talvez eh alguns dados importantes, mas eu ainda talvez teria uma camada fina de roteamento ou de propensão de canais e horários ainda eh entre a ferramenta de comunicação de fato, tá, e as decisões que eu tenho, sabe? Eh, são quase como se fosse um bloco desse Gehub, é uma uma composição, sabe?

**Thiago Goncalves:** É,

**Aurelio Saraiva:** Poderia ser poderia ser um modelo, sabe? o modelo analisando qualquer melhor propensão, a melhor análise para para aquele ali, tá?

  
  

### **00:23:28**

  

**Thiago Goncalves:** ô F, deixa eu só pegar vocês aqui só para ver se se eu consegui entender ou se o seu horário também não entendeu.

**Aurelio Saraiva:** Угу.

**Thiago Goncalves:** Eu acho que tem um modelo que é esse modelo de falar que horário eu vou falar e tem um modelo anterior a ele que é o horário, como eu vou me comunicar com esse cliente que é o time do cliente, é encontrar o time do cliente. Você lembra que o Lucas comentou que, putz, o maior desafio que a gente tem hoje é o time do frente, que é quando eu vou oferecer um novo produto para aquele cliente, tá?

**Aurelio Saraiva:** Tá.

**Thiago Goncalves:** Não sei se Nesse com

**Aurelio Saraiva:** É,

**Felipe Dias:** Eh,

**Aurelio Saraiva:** é isso, isso. Mas aí, aí eu só vou comentar o, na verdade, o que eu ia comentar antes de acabei respondendo ti, né? Eh, é que assim, você falou, por exemplo, melhor time do cliente aí, tá? Mas tem uma coisa que eu não sei exatamente ainda como é que a braz vai resolver, né? Ou se ela resolve.

  
  

### **00:24:24**

  

**Aurelio Saraiva:** E aí eu a falta de conhecimento meu aqui, eh, tipo, a gente, a Brace vai ter campanhas cadastrado lá dentro ou ela vai ter gatilhos?

**Thiago Goncalves:** Você

**Aurelio Saraiva:** Eh, como que ela vai identificar, né, que olha, eh, o Thigo tá com uma alta propensão nesse momento aqui de pegar um top dado a um cenário específico, né? Eh,

**Thiago Goncalves:** chegou no meu

**Aurelio Saraiva:** isso se se eu tenho uma campanha, eu eu previ que existia uma campanha. Essa campanha tá configurada com uma série de triggers prontas, né? Ela não ela não configura automaticamente. Olha, roda às 5 horas pro Thiago, roda às 19 horas pro Felipe, roda, sei lá, para qualquer horário. Não, ela tem um macro de ela tem uma é é muito engessada de certa forma, mesmo que ela tem um livro de flexibilidade versus uma campanha individual, né? Ou seja, eh, eu tenho uma ação, né, uma propensão ali e eu quero fazer uma uma comunicação pontualmente ali assim às 19:02, né, da da noite via WhatsApp. Então, assim, eh, eu tô na dúvida dessa dessa camada aqui ainda, sabe?

  
  

### **00:25:35**

  

**Thiago Goncalves:** Perfeito.

**Felipe Dias:** Ah,

**Thiago Goncalves:** Eh,

**Felipe Dias:** o que eu tava pensando talvez eu ajude aqui nesses pontos que

**Thiago Goncalves:** perdão.

**Felipe Dias:** tá Aham.

**Thiago Goncalves:** Posso só pegar esse gancho do do Aurélio rapidão aí já abro para você, tá? que é esse gancho do Aurério que é o gancho importante para mim que eu tava falando que é a diferença communication. Ah, para mim e esse essa é a mudança do que a gente tem agora. Eh, por quê? Primeiro que a gente não tem essas comunicações que criam essas audiências de maneira dinâmica, que é o que você falou, de uma maneira mais personalizada. Hoje a gente não faz isso. Isso a gente até tem meio mecanismos para fazer isso, tá? Mas a gente não faz isso e não existe o modelo. Já a campanha é uma lógica só, tá? Básica. Eu tenho pessoas que cumpriram requisitos A, B e C, tem um pré-aprovado. Eu disparo 9 horas da manhã para meio milhão de pessoas essas campanhas. Vocês vão ver o que dá, sabe?

  
  

### **00:26:42**

  

**Thiago Goncalves:** Eh, e aí a minha dúvida é isso seria esse tipo de modelo que é para tentar achar o time exato de falar com aquele cliente, isso estaria no decision hubo estaria no na inteligência de comunicação que aí No. Minha na minha visão ali, tá na camad na na camada três de comunicação, a gente deveria colocar uma communication interess ou uma coisa do tipo, que é justamente esses modelos que vai dizer qual é o melhor horário, o time de falar com aquele cliente e que vai evoluir a nossa criação de audiência para audiências dinâmicas, que é conseguindo, talvez eu vou comunicar no horário X pessoa a agora porque eh eu tenho maior propensão dela aceitar o top. Mas isso eu ainda tô falando aqui no nível de comunicação, que é encontrar o time da comunicação para aquele para aquele cliente. Eh, e tem uma outra complexidade que eu acho que também pode estar intrínseca, pode tá aqui dentro, que é o time de ofertar isso, que é o momento daqueles clientes não acreditas. Esse eu tenho esse é complexo, mas é o que que eu tô querendo dizer, tá, cara?

  
  

### **00:28:05**

  

**Thiago Goncalves:** Eu tenho o maior desafio que a gente tem hoje, um dos maiores desafios ali, né, que a gente tem hoje. Eu tenho um auto equity, eu tenho um um seguro e a gente não sabe o momento do cliente ou a gente não tem sinais ainda suficientes sobre o cliente para saber o momento de ofertar um auto. Então, todo toda vez que a gente tentou fazer crossell e afins, o desafio ali é sobre esse time do cliente, conhecer o cliente para entender qual é o momento de ofertar, qual produtoria fixo, sabe? Essas coisas se misturam um pouco com o time de comunicação e com o time de oferta. Por isso que eu tenho uma dúvida, onde ele ele tá e também tô ser uma cena clara,

**Felipe Dias:** Ah,

**Thiago Goncalves:** tá? com o poder de síntese do Ricardo, ele é muito bom isso.

**Felipe Dias:** ah,

**Thiago Goncalves:** Tem que aprender.

**Felipe Dias:** uma coisa que eu tava pensando aqui, eh, eu fiquei bastante contente quando eu vi a apresentação da galera falando de CMS, sabe, de começar eh ofertar as coisas de acordo com o interesse do cliente ali no aplicativo da Creditas.

  
  

### **00:29:15**

  

**Felipe Dias:** Mas uma coisa que eu me pergunto a Indi é, por exemplo, se eu baixar o aplicativo da Acreditas, deixar o acesso ao microfone habilitado aqui do Instagram e do aplicativo da Acreditas, começar a ficar falando assim, acreditas, acreditas, Creditas, eu abri o Instagram e não tem uma propaganda de acreditos, sabe? Que tipo, eh, isso deveria acontecer, por exemplo, para para mim, tipo, por exemplo, se eu não sou ainda um cliente da Acredita, tô apresentando o que que é Acreditas. O que eu me pergunto é tipo se essa comunicação, se essa feature de saber que um cliente tá interessado, se isso estaria na race ou seria uma capacidade que a gente desenvolveria, sabe? porque eh eu não tô vendo aqui no pelo menos nesse nesse diagrama.

**Aurelio Saraiva:** M.

**Felipe Dias:** Eh, como que a gente lida com as redes sociais pra gente est delegando tudo pra braze ou ou não?

**Thiago Goncalves:** não estaria na Braz, tá? Eh, o Braz é para comunicação,

**Felipe Dias:** Aham.

**Thiago Goncalves:** comunicação de campanhas e esse tipo de coisa.

**Felipe Dias:** Sim,

**Thiago Goncalves:** Tudo bem que a Braz tem uma CDP lá dentro, tá?

  
  

### **00:30:19**

  

**Felipe Dias:** exatamente.

**Thiago Goncalves:** Aí seria um papel de uma de uma CDP, conseguir encontrar essas tagas e sinais e

**Felipe Dias:** Tá. E e aí eu a dúvida que até pô, por que que a gente não faz isso ainda hoje? Assim, é uma decisão que a gente tomou em algum momento.

**Thiago Goncalves:** porque ninguém sabe fazer,

**Felipe Dias:** Eh,

**Thiago Goncalves:** cara. Você não bem honesto, eu acho que ninguém sabe sabe fazer aquilo.

**Felipe Dias:** porque isso tem a ver com o que a gente tá discutindo aqui, relação de time, sabe? Tipo, se eu faz sentido eu entrar em contato com aquele cliente agora ou não. Eh, e vocês estavam falando muito de decisão em lote assim, sabe? E eu acho que nesse cenário de de timing que você tá comentando, entra mais um cenário de real time, porque senão a gente perde o timing do cliente, sabe? É, tipo, se eu deixar de falar creditos agora, tipo, amanhã eu não quero mais saber.

**Thiago Goncalves:** É, mas deixa eu só corrigir, tá? Não é só que a gente não sabe fazer.

  
  

### **00:31:08**

  

**Thiago Goncalves:** Eu acho que a gente ainda não conseguiu capturar os sinais que são relevantes para conseguir fazer esse tipo de coisa. A gente jáou várias vezes ainda não não foi muito bem sucedido

**Ana Lucia:** Gente, eu não sei qual que é a minha ordem na fila.

**Rodrigo Silva De Carvalho:** Eh,

**Ana Lucia:** Quando for minha vez, vocês avisam, tá?

**Thiago Goncalves:** é depois do Rodrigo.

**Rodrigo Silva De Carvalho:** o que eu ia comentar só é que olhando para esse desenho aqui, eu ainda fico com dúvidas de encaixar como é que a gente trata verticais diferentes dentro da gestão de portfólio. Que quero dizer com isso? Uma coisa é a gente olhar pro Crossell, entendendo o que que a gente pode oferecer como novos produtos, entre outras coisas. Já olhando pro pro caminho que ele fez aqui dentro na Brace, eu tenho o melhor horário de falar com ele, por exemplo. Eh, e aí eu tenho essa estratégia pro Crossel. Mas com esse modelo, olhando para saúde de carteira, por exemplo, eu poderia ter ações ou, né, ou subações ali que foi sugerido em que eu posso trabalhar eh de maneira preventiva a inadimplência desse cliente.

  
  

### **00:32:24**

  

**Rodrigo Silva De Carvalho:** E o que que é prioritário? O prioritário é eu trabalhar a saúde da carteira ou eu oferecer o novo produto. E aí se isso estaria dentro de decision ou se é uma outra camada de decisão. Então eu tenho meus dados sendo gerados aqui eh naquela camada de streaming ali que o próprio Felipe colocou. Eu tenho aqui a inteligência de decisão que eu vou saber se eu vou oferecer um novo produto ou eu vou trabalhar em cima de maneira preventiva para ele não se tornar um cliente na implante. E quando deixa? em decision hub o que que ele vai gerar ou o que ele vai levar em consideração para ser prioritário trabalhar a saúde ou oferecer um novo produto.

**Ana Lucia:** Eu acho que a decisão, eu acho que a decisão tem que ser que a saúde do portfólio pode ser ofertado em outro produto também. Eh, e aí eu acho que isso linca com a questão que o Lucas tem mandado ali no canal pra gente estressar um pouco do NPV, que na verdade assim, a gente tem que ofertar pro cliente aquilo que o próprio tablet pra gente é melhor, né?

  
  

### **00:33:35**

  

**Ana Lucia:** é o que é melhor pro cliente e o que é melhor para nós. Eh, então eu acho que no final tem que sair, eu acho, mas eu acho que essa conversa a gente precisa também amanhã num papo com Zandonai e com o Lucas e entender se do ponto de vista de negócio faz sentido, mas na minha cabeça tem de ser uma coisa só. E falando do ponto que vocês estavam discutindo do canal, horário, só queria lembrar aqui pra gente não se apegar em soluções, a gente pensar um pouco como deveria ser, depois a gente entende essa solução que a gente tem hoje eh o que vai fazer sentido. Mas eu acho que dependendo do que a gente vai ofertar pro cliente, o canal e o horário vai ser impactado. Por exemplo, se eu vou ofertar um crossell pro cliente, por exemplo, cliente tem um seguro, eu vou ofertar um autoecot, eu sei que a esteira de autoec é uma esteira que a pessoa precisa fazer com calma, que eventualmente ela tem que tirar foto do veículo, etc. talvez oferecer 10 da manhã e não seja uma boa.

  
  

### **00:34:40**

  

**Ana Lucia:** Seja melhor eu oferecer às 19, porque eu sei que essa pessoa tá em casa e tudo que ela precisar acessar de documento, veículo e tal, eh, vai ser mais factível. Agora, uma renegociação de dívida que simplesmente o cliente vai dar next e assinar um aditivo, eu posso ofertar ao meio-dia, né? Então eu acho que a oferta que a gente vai gerar e o canal tem uma relação de codependência. Eh, e aí eu eu converjo nesse sentido, converjo com virgo, sei lá, não sei como julgar o verbo agora, mas com essa questão do Aurélio, eu acho que tem uma questão de sair desse João Hub, que é a oferta primária com algumas alternativas entre a decision ou uma segunda camada dentro da decision huber na camada de comunicação, tem alguma coisa que me indique o horário onde eu deveria, né, fazer aquela pro cliente. Só queria trazer pra gente também não esquecer que não é só CRM, não é só eh e-mail, push, SMS, afins, também é o que o cliente vai ver no aplicativo, né? O aplicativo também precisa ser impactado aqui.

  
  

### **00:35:58**

  

**Ana Lucia:** de uma experiência mais dinâmica do que tem hoje, tá?

**Caio Quini:** É, eu eu ia falar dessa parte também, mas acho que em relação ao que o Rodrigo falou primeiro, eh eu acho que no no decision hub, Rodrigo, eh eu tô enxergando, quanto mais a gente fala, eu tô enxergando mais como eu posso ter uma regra, mas eu posso ter várias camadas de regra, né? Inclusive eu posso ter uma decisão que é basada em decisões anteriores, né? Então, sei lá, um exemplo bom é do crossell. Eu posso ter uma pessoa que ela é propensa a contratar um autoecity, um home equity e sei lá, um autofim, só para fazer sentido. Mas aí eu decido por uma regra, uma uma segunda camada de decisão que se a pessoa for propensa a esses três, eu vou decidir o que é mais rentável para creditas e aí eu vou oferecer para ela um autoe por exemplo. E aí é uma camada em cima de outra camada. E isso na na minha cabeça, isso precisa ficar dentro do decision hubli também pra gente eh dentro da mesma caixa.

  
  

### **00:37:04**

  

**Caio Quini:** Agora, aquele ponto que o o Thiagofalou no começo, eh, eu acho que a gente consegue ter níveis de de timing, assim, do quanto é quente ou quanto é eh, e do timing que a gente precisa atuar para cada decisão. Então, por exemplo, lá o sei lá, o modelo de propensão à conversão, ele ele é bom por duas semanas, então eu não preciso rodar ele a cada 10 minutos, mas uma vez que a pessoa entra naquela lista, que aí isso vai tá definindo lá pela propensão, aí eu tenho uma segunda camada que aí a gente precisa decidir aqui se isso fica dentro de communication intelligence que você inventou aí ou dentro do próprio decision hub, qual que é o melhor momento, qual que é o melhor canal. Se a gente evoluir para ter segmentação do nosso público, qual que é o melhor tipo de campanha, qual que é a melhor forma de falar? E aí o negócio vai crescendo quanto a gente quiser, sabe?

**Thiago Goncalves:** Ah. Vai lá na lua. É você a próxima.

**Ana Lucia:** Eu já falei, não consigo baixar a mão.

  
  

### **00:38:08**

  

**Ana Lucia:** Так.

**Thiago Goncalves:** Ah, tá, tá, tá, tá. Não, o eu o desejo hub dá para fazer tudo. Se a gente falar assim, vamos tomar todas as decisões para mim, ele também pode virar a nova plataforma de crédito. Eh, dá pra gente se estender para para todos os contextos possíveis. Eh, eu acho que o meu ponto aqui é também como que a gente divide os papéis e as responsabilidades dos contextos eh adequados, que são as áreas que vão ter as áreas não, né, os componentes que vão ter talvez todas as informações para conseguir compor isso. E o decision hubo no final pode até gerar a decisão final, mas vai ter alguém que vai ter que trazer esse input para eles. Minha visão é que a gente deveria ter uma camada de inteligência ali na comunicação.

**Aurelio Saraiva:** M.

**Thiago Goncalves:** para para apoiar nesses pontos, porque eu vou vou dar um exemplo de coisas que talvez não sei se precisa só se precisa ou não estar no decision, por exemplo. Eu já sei, eu já tenho um modelo, já conheço aquele cliente e eu sei que aquele cliente é mais propenso de falar na hora X eh 7 horas da noite.

  
  

### **00:39:23**

  

**Thiago Goncalves:** Na grande maioria vai ser 7 horas da noite, tá bom? só e é um um cliente de return, só que esse cliente ele acabou de entrar eh 8 horas da manhã para pegar um um boleto no app e ele tá dentro do app. Cara, eu quero ter o sinal do que esse cliente tá no app e mandar uma mensagem para ele na hora que isso acontecer, por exemplo, entendeu? Eh, será que o Decision Hubabilidade tem que ter toda todo esse olhar para todo esse ecossistema ou ele deve gerar os inputs para que uma camada de de inteligência responsável, que o objetivo é aumentar a taxa de contact rate, resposta e afins, seja o responsável. No final isso pode ficar dentro do decision rub, tá? Tem problema. Mas eu acredito que precisa ter essa camada de de inteligência, de comunicação. E aí vai ser numa ferramenta ou vai ser, sei lá, em lugares aí. Vai lá, Rodrigo.

**Rodrigo Silva De Carvalho:** ainda falando sobre a a aquela caixinha três ali, né, sobre comunicação, eh, eu ainda consigo enxergar uma camada entre A3 e Decision Hub, porque pensa assim, em em Superps de outras casas, aí a gente tem as campanhas em que eu tô oferecendo o Crossello, eu ainda tenho eh ações que são segment entadas.

  
  

### **00:41:06**

  

**Rodrigo Silva De Carvalho:** Então, se eu tenho aqui um contrato de autoect, por exemplo, e eu tô atrasando todo o pagamento, eu posso proativamente ali em gestão de contrato falar para ele: "Não é melhor você alterar sua data de vencimento porque você tem sempre pago na mesma data e com atraso de um, dois dias." Esse é um exemplo. E eu posso ter Push, eu posso ter SMS, eu posso ter WhatsApp informando um produto que ele pode pegar, um top aqui, seja qualquer coisa parecida. Então acho que a distribuição do que Decision Hub definiu podem ter

**Thiago Goncalves:** Что?

**Rodrigo Silva De Carvalho:** segmentações diferentes. Uma coisa é comunicação ativa e outra coisa eu entrei numa determinada área do app e eu tenho ali para mim algo específico de acordo com o meu perfil e com a minha trilha aqui dentro, não necessariamente genérica. Então, o próprio cartão de crédito poderia entrar numa estratégia dessa. posso oferecer um topup numa campanha, mas ele pode entrar ali no menu de autoequity, no empréstimo que ele já tem e de repente ver uma oferta do cartão de crédito, fazer um optim cartão de crédito.

  
  

### **00:42:08**

  

**Rodrigo Silva De Carvalho:** Então as comunicações elas não seriam excludentes. Acho que é isso que eu quero dizer. A olhando paraa Brazy, que é uma ferramenta assim, mas falando de solução, eles estão mais voltados em qual é a a assertividade do canal, horário, janela, entre outras coisas. Agora, como é que eu segmento isso? Como é que eu distribuo comunicações diferentes para canais diferentes de formas diferentes?

**Thiago Goncalves:** Isso não é criação de audiência não tá em

**Rodrigo Silva De Carvalho:** Um pouco.

**Thiago Goncalves:** audiência.

**Rodrigo Silva De Carvalho:** É um pouco.

**Thiago Goncalves:** Mas essa parte da segmentação de audiência, isso tá dentro do Sej,

**Rodrigo Silva De Carvalho:** Hum. Não vejo ali dentro.

**Thiago Goncalves:** eu também não vejo, tá?

**Ana Lucia:** Não, será que essa camada de que a gente tá colocando como comunicação deveria ser canais?

**Thiago Goncalves:** eh

**Ana Lucia:** Ja.

**Rodrigo Silva De Carvalho:** É quase isso, né? que eu posso inclusive ter ações com o time de CX, por exemplo, que é uma outra entidade que nem aparece aqui.

  
  

### **00:43:29**

  

**Ana Lucia:** É, falta canais, né?

**Felipe Dias:** Mas aquele componente canal e horário ali.

**Thiago Goncalves:** Sei se é só canais, tá?

**Felipe Dias:** Vocês ouviram que eu comentei?

**Rodrigo Silva De Carvalho:** No.

**Felipe Dias:** Não, eu só comentei que já tem essa caixinha de canal e horário nó. tá ali dentro de comunicação.

**Thiago Goncalves:** Ah, tá. Táendo de comunicação como canais horário, né?

**Aurelio Saraiva:** É,

**Felipe Dias:** Aham.

**Aurelio Saraiva:** é, mas eu acho que no, no geral acho que faz sentido. Na verdade, todo esse bloco aqui deveria ser canais, né? E aí dentro do bloco eu tenho comunicações, que aí eu tenho tipo WhatsApp, e-mail, coisas assim, né?

**Thiago Goncalves:** no final.

**Aurelio Saraiva:** Porque se for analisar e tem um agente trabalhando,

**Thiago Goncalves:** É,

**Aurelio Saraiva:** um agente um canal, um mobal, né? E assim por diante, né?

**Thiago Goncalves:** no final o que a gente tá falando é é de fato trabalhar com personalização de canais, sejam ele de comunicação, seja ele app, seja ele web, que eu vou vou cometer um crime que eu briguei tanto com o Felipe para ele na fazenda, que era o princípio lá das ideias da CP lá no passado, que aí não pensar nas soluções que a gente tem hoje.

  
  

### **00:44:57**

  

**Thiago Goncalves:** Não esqueça. Eu não fiz esse comentário. Eu tô falando que essa era uma das funções que a gente queria que ela tivesse lá no passado.

**Felipe Dias:** Você não precisa nomear,

**Thiago Goncalves:** Mas é,

**Felipe Dias:** você pode falar só capacidade mesmo.

**Thiago Goncalves:** mas na prática é isso, assim, acho que é essa é uma discussão que a gente tem bastante em app, tá? Tipo, como personalizar cada jornada eh por usuário dentro do app. Eh, a gente já vinha discutindo um pouco sobre isso faz um tempo lá, mas eu concordo. Talvez seja essa a camada. Isso abarca tudo que a gente tá falando aqui, que é que é eh o horário e afins, é como falar com ele, o que que eu vou ofertar quando ele tá entrando, seja na web ou seja por uma campanha de mídia paga que eu posso estar ofertando ou qualquer coisa do tipo. Eu tenho um ponto ainda que para mim não abarca aqui, que é a questão do time, o time de falar. Pode ser que abarque, tá?

  
  

### **00:46:08**

  

**Thiago Goncalves:** E eu tô simplificando um pouco aqui, mas pensem em todo o lifetime valor daquele cliente dentro da acreditas. A gente tem um cliente de cliente home appet de 20 anos. Eh, qual é o time de falar com ele? O time não é hora, tá? Tá, quando eu oferto ali, sabe? Isso deveria ser a responsabilidade dessa visão de canais, porque isso para mim são sinais de tentar entender a necessidade daquele cliente, sabe? É tipo, como eu consigo descobrir qual é a necessidade daquele cliente para aquele momento? Isso não necessariamente talvez vai est em canais. Pode ser que a gente chegue na conclusão que vai tá nessa nessa prestação de canais, sabe? Mas, mas algo me cheira que não, algo me cheira que tem um desafio maior aqui, eh, que eu preciso resolver ainda, que é inclusive encontrar aqueles sinais que são relevantes pra gente conseguir descobrir esse tipo de coisa, que é, sei lá,

**Caio Quini:** Oh.

**Thiago Goncalves:** aumentar a recência dele dentro do aplicativo para cada vez mais não ter informação sobre aquele cliente que, na minha perspectiva, entra um pouco dentro do escopo.

  
  

### **00:47:23**

  

**Thiago Goncalves:** desse Jub que é tentar saber qual é o produto que eu vou ofertar para ele, não só numa perspectiva de que eu tenho aprovado para aquele cliente, mas o que encaixa melhor para aquele momento de vida do cliente, sabe?

**Caio Quini:** Aurélio, você tá com a mão erguida. Você vai, vou falar

**Aurelio Saraiva:** Eh, eu não vou falar nesse ponto rapidinho, mas já passo a palavra já assim, mas eu só queria trazer que a gente falou antes do desse João Hub ali, né? E eh é só paraa gente não tomar cuidado de achar que deseja. Hub vai tomar todas as decisões de acreditas, tá? Eu acho que existe decisões isoladas em cada campo, em cada componente, né? E eu acho que não faz sentido a gente querer fazer com que eu decide o Rup toma decisão de todos, senão se for assim, ele vai ser o orquestrador da empresa inteira, né? Então é comum, né? Ou seja, tá tudo bem se a gente tiver dois decision hub, um para decision hub para comunicação e um para decis hub de negócio, um para portfólio e assim, sei lá, só pra gente trazer esse alinhamento aqui, tá?

  
  

### **00:48:28**

  

**Caio Quini:** Pronto, pronto. Eh, ô,

**Felipe Dias:** Mas deseja Relabelão,

**Caio Quini:** ti.

**Felipe Dias:** né?

**Caio Quini:** Ô,

**Aurelio Saraiva:** M.

**Caio Quini:** ô, ô, tii, esse ponto que você falou, esse ponto que você falou do momento, eu acho que aí aí tem um um componente específico aqui que é a propensão, que aí é é ela serve exatamente para isso. Aí a gente pode questionar, p\*\*\*, não tá no melhor lugar ainda, não chegou na qualidade que a gente quer que chegue. Mas eu acho que a encontrar o momento da necessidade de ofertar aquele produto deveria ser o papel do modelo de propensão, sabe? E aí a gente entra naquele outro ponto que você falou: "Tá, eu não tenho o dado que me faz esse modelo, que é uma discussão que eu já tive com o Sérgio. Pô, eu tenho uma base que converte na média 1%. Eu tenho um cara muito propenso ali que converte cinco. É um lift de cinco, mas pro Sérgio 5% não vale nada ainda. Ele falou: "Eu quero um cara que converta 30 com dado que a gente tem hoje, a gente não consegue chegar nesse cara que converte 30%. Aí é um problema de não ter o modelo na qualidade que a gente espera ter,

  
  

### **00:49:42**

  

**Caio Quini:** mas eu acho que o o a caixinha de necessidade, ela tá atendida ali, sabe? M.

**Felipe Dias:** O que eu comentar sobre esse cai? Eu tava até falando ali do tabelão zoando, mas tá falando sério, tá ali no C4 é de forma é descentralizada mesmo, que é o que o exatamente o Aurélio comentou, cada componente toma decisão. E sobre essa questão de você não ter o dado, Caio, e o que o Thiago falou assim: "Ah, recência em aplicativo, eh, eu tô pensando muito num modelo que vai trabalhar com variáveis dinâmicas e eu não vejo outra solução, a não ser a gente obter esse dado de comportamento do cliente em redes sociais ou sei lá, de em algum outro canto, eh, para ter esse timing que o Thiago tá comentando, tipo assim, ah, em que momento que eu vou saber um negócio, eu posso ter um modelo de propensão ali, mas ele vai receber uma variável dinâmica, tipo que vai ser de acordo com o comportamento do cliente. E as ferramentas que a gente tem hoje, pelo menos disponíveis para entender o comportamento do cliente, são ali, né, do das bigs, né, que fica olhando o comportamento de todos nós, né?

  
  

### **00:50:53**

  

**Felipe Dias:** Então assim, eh, eu não vejo outra fonte. Aí eu só tô me questionando, tipo assim, que entra naquela primeira Primeira pergunta, tipo assim, eh, que aí entra mais no detalhe, tipo assim, a, o que que a gente precisaria para ter essa capacidade? É a brace, é a segment quem que é, né? Porque de nada adianta ali desce ter o modelo de propensão, a gente ter toda a tecnologia ali em engenharia de dados, mas a gente não tem esse sinal, né? Que é o Caio comentou, tipo, eu ainda não tenho esse dado, né? Então, tipo, o que eu tô me questionando é por que eu não tenho esse dado? E aí quando o Thigo fala assim, app, eu tô me questionando, tipo assim, tô olhando aqui para daqui para a longo prazo assim, se faz sentido ainda a app, né? Será que a gente teria alguma variável que viria de um contexto conversacional, que não é rede social, por exemplo, o cliente ele não tá interagindo no Instagram, mas ele tá no chat com chat de EPT. Isso gera um sinal pra gente identificar o timing.

  
  

### **00:51:47**

  

**Felipe Dias:** Esse tipo de integração a gente ainda não tem até onde eu vem, sabe? E eu acho que issoia valor.

**Thiago Goncalves:** Só já fala sobre esse ponto da Mas só voltando pro ponto do Caio do modelo de propensão, eu concordo da Cai é o modelo de propensão que deveria achar esse time de fato. Então, nesse desenho, esse modelo de propensão de achar o time do cliente, ele tá dentro do decision. Então, para mim mata esse esse ponto, tá? Eh,

**Felipe Dias:** É só uma dúvida sobre o que você comentou. Tipo assim, esse conhecimento eu acho que ele ele não estaria no modelo de propensão.

**Thiago Goncalves:** não,

**Felipe Dias:** O modelo ele é trigado de tá

**Thiago Goncalves:** não. Eu ia responder sobre o seu. Ia responder sobre o seu. O o seu ele é um o seu para mim, eu tô pensando aqui, sabe? Eu não sei, esperei que conversar com a Ana Peres, muito provavelmente, para entender um pouco melhor de como funciona. Eh, porque na verdade a gente não tem acesso a esses dados, né?

  
  

### **00:52:54**

  

**Thiago Goncalves:** acesso, eu falo, a gente consegue direcionar baseado nas audiências que a gente conhece aqui dentro da Acreditas, a audiência da das plataformas eh em mídias sociais, mas eh é mais a gente mandando informação para eles do que necessariamente eles trazendo informação. O que a gente consegue saber hoje é aquele cara tá vindo por qual canal? Ele tá vindo do Facebook, ele tá vindo do Instagram, ele tá vindo da Open Ai, ele tá vindo de onde ele tá vendo. Mas essa informação a gente não consegue trazer ela para dentro de alguma maneira, não. Pelo menos nesse nesse momento. Eu não sei se tem alguma solução que traz eh esse tipo de informação aqui para pra gente, sabe? Então,

**Felipe Dias:** Aham. E naquelas conversas com, eu não sei se a gente já começou a ter conversa com Dropic,

**Aurelio Saraiva:** M.

**Felipe Dias:** com com essa galera aí, com com a Google, tipo, donos dos LLMs, eh, se a gente teria acesso ao pensamento do cliente, no caso, né, papel é o que eles estão conversando ali no chat, né,

  
  

### **00:54:09**

  

**Thiago Goncalves:** Eh Ja.

**Felipe Dias:** tipo assim, aí tava até conversando com ela, fala, p\*\*\*\*, o chat PT sabe tudo que eu tô pensando aqui, porque tudo eu abro uma trad, né? E isso entra nessa questão de de timing. Eh, a galera já tem algum produto para oferecer? Eh, tipo, olha, esse cliente aqui tá mais eh interessado num produto seu ali no no Jet.

**Thiago Goncalves:** Só o chat EPT que tá, tem duas formas da gente impactar essas IA, tá bom?

**Felipe Dias:** Uhum. M.

**Thiago Goncalves:** Uma é através de orgânico, então a gente ser relevante quando a gente tá pedindo, falando sobre impression e a gente precisa produzir conteúdo e estar na base de treinamento desses clientes. Então produzir conteúdos aos nossos blocos, reportagens que saem na internet e afins. Ser relevante para esses caras na base de treinamento. Geralmente para Open AI, por exemplo, é conteúdo de redit. Então tem empresas que tão imundando rito, spam só para se tornar relevante nessas bases, mas tem várias estratégias para se fazer isso. E aí a outra forma é a forma como mídia paga.

  
  

### **00:55:20**

  

**Thiago Goncalves:** O GPT é o primeiro que tá lançando campanhas de mídia paga. Entretanto, eles ainda não estão fazendo isso pro setor financeiro. Há um monte de de questões ali que eles ainda não liberaram para ser feito no do ser feito no para áreas de de setor financeiro. Eh, mas não há nenhum produto, tipo, que eles vendam informações e afins sobre aquele gente. inclusive eh ser a maior riqueza deles nesse momento.

**Felipe Dias:** E e isso, isso responde o ponto que você levantou de de timing assim, eu não consigo ver meio

**Thiago Goncalves:** Não, eu acho que tem outras formas de achar time, por exemplo.

**Felipe Dias:** M.

**Thiago Goncalves:** Eu acho que o, esse é o time de behavior, comportamento que, tipo, a gente tem que encontrar mecanismos de tentar buscar, mas outro também é o timing financeiro, como a gente tem mais informação financeira sobre aquele cliente, por exemplo, pra gente entender se ele tá no momento que ele tá precisando de grana, por exemplo. Então tem um outro viés de bases e birô que a gente poderia abordar que poderiam enriquecer esse tipo de informação, mas tem custos.

  
  

### **00:56:42**

  

**Caio Quini:** É, F, eu acho que isso vem do esse lance do endividamento que o Thiagocomentou, é minha aposta também, sabe que, pô, beleza, tem uma coisa que a gente não tá olhando muito, mas sei lá, o Open Finance, por exemplo, né? Hoje a gente tem birô de Open Finance que oferece isso.

**Aurelio Saraiva:** Что?

**Caio Quini:** E aí, de certa forma a gente paga mais, mas não sofre o lance da fricção lá.

**Felipe Dias:** Угу.

**Caio Quini:** Mas eu acho que isso pode entrar pensando no que você falou: "Ah, beleza, eu tenho um modelo que ele é mais estático". Pensando no conceito no conceito do dinamito, né? E eu tenho gatilhos ali que vão ajustando isso para baixo ou para cima, de acordo com o que a gente vai percebendo meio que em tempo real, olhando pra nossa base de cliente, pro nosso aplicativo, para esses dados todos que vão chegando, né?

**Thiago Goncalves:** M.

**Felipe Dias:** Eh, mas isso é paraentrada, né, do cliente. Então, por exemplo, assim, ah, o o cliente tá endividado, a gente entra ali com uma proposta de solução da vida financeira dele, né?

  
  

### **00:57:38**

  

**Felipe Dias:** Só que o Thiago tava falando ali de LTV também, tipo assim, ah, o cliente já tá 5 anos com a gente, eh, como que a gente oferece uma oferta ali para ele? seria também tipo olhando tipo, ah, o cara tá com mais dívida e a gente vai lá e oferece um top e Oh.

**Thiago Goncalves:** É, mas esse seria um caminho, entendeu? A gente, na verdade, não com abordagem de mais dívida, mas tipo como é que a gente pega e substituir dívidas caras que ele tem por dívidas mais baratas, por exemplo, sabe? Eh, mas isso vai est dentro do modelo de propensão. O modelo de propensão deveria ser inteligente suficiente para conseguir fazer esse tipo de coisa. encontrar esse time do cliente. Esse esse isso para mim é uma das coisas mais e mais complex. Se isso tá dentro do decision hub é um bom ponto,

**Caio Quini:** Ja.

**Thiago Goncalves:** mas eu acho que essa caixinha do time desse cliente que a gente tá falando aqui, ela tem que tá exposta nesse desenho de uma maneira mais clara, porque esse é o desafio que, sei lá, o Lucas tá tentando resolver lá em Auto Laped, que vai envolver informações de A também, tá?

  
  

### **00:58:43**

  

**Thiago Goncalves:** por exemplo, eles estão criando um agente lá só para conhecer mais cliente, ir lá e papear com o cliente. E aí a ideia isso sinais relevantes,

**Felipe Dias:** Mas hum tudo isso não entra ali em gatilhos que já tá no

**Thiago Goncalves:** tá?

**Felipe Dias:** no diagrama.

**Thiago Goncalves:** É um gatilho pro pro modelo de propensão.

**Felipe Dias:** Aham. É porque se comentou assim de deixar, sei lá, mais explícito no no diagrama, mas aí eu tô pensando em como deixar assim, mas porque para mim ainda é um gatilha, sabe?

**Thiago Goncalves:** Beleza. Só pra gente tentar fechar aqui, porque tá dando o tempo do que a gente conversou e estamos chegando chegando em conclusão. Eh, tem uma camada de inteligência de comunicação que tá pós decision, que é uma caixinha que abarca comunicação. inteligência de canal, sendo um pouco mais amplo aqui, comunicação é um canal que tá eh que seria talvez essa terceira caixinha, né, uma parte dessa terceira caixinha no final e aí tem ali todos os canais, app, web, Yeah. e e efends. Então, tem uma camada extra ali nessa caixinha três em cima dessas caixinhas menores.

  
  

### **01:00:10**

  

**Thiago Goncalves:** Eh, modelo de propensão afins. É o que a gente tava falando aqui do time do cliente. Esse time do cliente encontrar esse time do cliente fica na como responsabilidade do do decisão rub hub, correto?

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** Acho que é isso. Não sei se a gente alcançou muito mais que isso aqui. Não, isso foi uma boa discussão. Tem algum ponto aí?

**Aurelio Saraiva:** Nada acrescentar até o momento. M.

**Thiago Goncalves:** Beleza? Depois tem a parte de apresentação e execução. Aí eu não sei como encaixar essas esse ponto aqui. Páginha quatro.

**Ana Lucia:** É, mas eu acho que aí eh, eu chegando em casa, eu tento atualizar com o que a gente falou aí, o desenho. Amanhã a gente dá uma batida já com o Zandona e com o Lucas para ver se o se o Racional até aqui tá fazendo sentido e aí qualquer coisa na sexta-feira a gente tenta fechar esse pedacinho final.

**Thiago Goncalves:** Beleza.

**Ana Lucia:** É,

**Thiago Goncalves:** Eu tô pensando com essa estratégia.

**Ana Lucia:** e assim a expectativa na agenda, eu posso setar assim que ela começar com Sérgio, né, para falar, Sérgio, a gente não vai falar de ferramenta, a gente não vai falar de prazo, a gente não vai falar de como é que a gente vai chegar, a gente vai falar de sentamos, olhamos para uma folha em branco e pensamos o que que a gente precisaria ter de solução para chegar no que a gente tem falado e deixar ali também um pouco explícito que é uma agenda também de discussão e não uma agenda só pra gente apresentar e etc. A gente também quer os inputs dele, do Ricardo e tudo mais. M.

**Thiago Goncalves:** Sì. Beleza.

**Ana Lucia:** E beleza, obrigada, viu, gente? Desculpa o transtorno hoje.

**Caio Quini:** M.

**Thiago Goncalves:** Se você precisar de de ajuda ali para essas duas últimas caixinhas, porque eu tô pensando aqui, tá? Talvez com uma provocação que o Rodrigo fez que foi boa, essa não é uma caixinha separada, sabe? Talvez seja uma caixinha a 3 e4 essa caixa um pouco maior que tem algumas fases que é essa parte de inteligência de canal. Mas

**Rodrigo Silva De Carvalho:** Faz sentido.

**Thiago Goncalves:** aí dá uma validada depois aí qual coisa a gente conversa 15 minutos.

**Caio Quini:** Valeu, gente. Yeah. Até mais, hein?

**Aurelio Saraiva:** Valeu, gente.

**Rodrigo Silva De Carvalho:** Show.

**Aurelio Saraiva:** Tchau.

**Rodrigo Silva De Carvalho:** Valeu. Até mais.

**Felipe Dias:** Vale, já

**Thiago Goncalves:** Valeu,

**Rodrigo Silva De Carvalho:** Так.

  
  

### **A transcrição foi encerrada após 01:03:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
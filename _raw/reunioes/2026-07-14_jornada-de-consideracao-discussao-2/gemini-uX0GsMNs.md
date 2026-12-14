# **ð Observações**  

 jul. 14, 2026

## **Jornada de consideração - discussão 2**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Ana Peres](mailto:ana.peres@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Jornada de consideração - discussão 2](https://calendar.google.com/calendar/event?eid=NGswMDg1bHZqODQ4anVuOTFscWJ2amQ3OGUgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?usp=drive_web&tab=t.bahzkectx23w) 

  
  

### **Resumo**

O grupo definiu a estratégia de jornada de consideração focada no modelo de consultoria financeira assistida.  
  
**Definição da jornada consultiva**  
Estabeleceu-se que a jornada de consideração foca no engajamento sem identificação imediata, priorizando o papel de assessor financeiro. A distinção clara entre consideração e originação garante uma experiência fluida para o usuário.  
  
**Arquitetura conversacional e escalabilidade**  
Definiu-se a implementação de um modelo conversacional dinâmico em vez de formulários estáticos para escalar o atendimento. A arquitetura deve suportar múltiplas jornadas de forma flexível e paralela.  
  
**Capacidades técnicas e prototipagem**  
Identificaram-se as necessidades de identificação progressiva e persistência de dados para viabilizar os novos fluxos. A equipe iniciará o desenvolvimento de um protótipo para testar a viabilidade dos casos reais.

  
  

### **Próximas etapas**

  - \[Ricardo Forcano Garcia\] Mapear Capacidades: Mapear as capacidades da arquitetura necessárias para suportar os cenários das jornadas de consideração discutidas.
  - \[Aurelio Saraiva\] Identificar Componentes: Identificar componentes de plataforma reutilizáveis para a arquitetura com base nos casos de uso apresentados.
  - \[The group\] Definir Fluxo: Definir o fluxo de atuação conjunta entre as jornadas de consideração e originação para garantir fluidez entre os estados.
  - \[Marcos Masuchi\] Atualizar Documento: Produzir a segunda versão do documento de capabilities.
  - \[Aurelio Saraiva, Eduardo Maçan, Thiago\] Aprofundar Capabilities: Aprofundar a discussão sobre os capabilities definidos.
  - \[Marcos Masuchi, Carol, Ricardo Forcano Garcia\] Projetar Experiência: Desenhar a experiência da jornada focando no front end.
  - \[O grupo\] Criar Arquitetura: Elaborar uma primeira versão da estrutura da jornada de consideração.
  - \[O grupo\] Desenvolver Protótipo: Criar um MVP ou protótipo para testar os cenários da nova arquitetura.

  
  

### **Detalhes**

  - **Abertura e Contextualização do Encontro**: O encontro foi iniciado por Marcos Masuchi, que deu as boas-vindas aos participantes e situou o grupo na segunda discussão sobre a "jornada de consideração", baseada em um documento distribuído previamente que resumia a primeira conversa e introduzia simulações de interações ([00:00:02](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.o3fnpthagmcs)). O objetivo central foi realizar uma atualização sobre o progresso e revisar o material, página a página, para alinhar os próximos passos da arquitetura e experiência ([00:03:43](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.m7srq0r1cmt8)).
  - **Definição do Escopo da Jornada de Consideração**: Foi estabelecido que a jornada de consideração ocorre desde a primeira interação ativa do cliente — seja via canal conversacional ou aplicativo — até o momento em que o cliente define a estrutura e confirma o desejo de contratar, ponto a partir do qual se inicia a aplicação de crédito (originação) ([00:06:06](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.fg84l8awrtlh)). O grupo convergiu na ideia de que esta jornada é transversal e "cross-product", focando em necessidades do cliente e bandas de preço em vez de uma oferta específica e imediata ([00:07:16](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.lw2bz6l2yc3k)).
  - **Distinção entre Consideração e Originação**: Foi discutido que, na fase de consideração, interage-se com o cliente com dados mínimos e sem identificação obrigatória, tratando-o como alguém explorando possibilidades, enquanto na originação o cliente já está identificado e o fluxo é estruturado para um produto específico ([00:07:16](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.lw2bz6l2yc3k)). Ricardo Forcano Garcia reforçou que o objetivo da consideração é o engajamento e o acompanhamento nas pesquisas do cliente, diferenciando-se do foco puramente comercial de fechar a contratação da originação ([00:08:28](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.o6vaf1p4t3i)).
  - **Princípios da Experiência de Consumidor**: O posicionamento da Acreditas deve ser de um assessor financeiro, não de um vendedor, utilizando uma abordagem "conversational first", onde o diálogo é priorizado em vez de telas estáticas. Outros princípios definidos incluem a progressividade na coleta de dados, o respeito ao sigilo (adiando a identificação até a confirmação), a persistência da informação entre interações e a oferta de bandas de preço baseadas em dados mínimos ([00:09:59](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.ejsx645un4rv)).
  - **Integração e o Conceito de Assessor Financeiro**: Houve um debate sobre o papel do "assessor" versus "vendedor", com Renato Gonçalves levantando preocupações sobre a delimitação dessa atuação quando o cliente já chega com intenção de compra ([00:13:34](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.44u1miurjic3)). Marcos Masuchi e Ricardo Forcano Garcia esclareceram que, mesmo que o momento de descoberta e compra coincida, a prioridade inicial é acompanhar o cliente em sua pesquisa, sem forçar a originação, mas permitindo a transição caso o cliente decida contratar ([00:15:50](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.9iklztouaaqy)).
  - **O Papel da Identificação e do CPF na Jornada**: Fabio Zveibil e Eduardo Maçan destacaram o CPF como um divisor importante para a originação e uma ferramenta de identificação que facilita a persistência de dados. Apesar disso, o grupo concordou que, na etapa de consideração, o pedido de CPF não deve ser a porta de entrada inicial, pois pode prejudicar o engajamento, devendo ser solicitado de forma natural e progressiva ao longo do processo ([00:20:05](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.9jk0o3ktj4jt)) ([00:23:53](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.ls5bzx50rz83)).
  - **Potencial de Recuperação de Leads**: Marcos Masuchi observou que a nova experiência poderia beneficiar milhões de usuários registrados que nunca foram convertidos ou geraram leads, permitindo um diálogo mais dinâmico com esses clusters de clientes. Vinicius Goromar pontuou que, para esses casos, a falta de identificação pode dificultar a assertividade da oferta, mas o grupo manteve a posição de que o engajamento através de uma abordagem consultiva é a prioridade ([00:26:25](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.hjssw9fkimca)).
  - **Arquitetura e Escalabilidade Conversacional**: Fabio Zveibil argumentou que a solução proposta difere do modelo anterior (landing page + simulador) principalmente pela natureza conversacional dinâmica, que permite escalar o atendimento com agentes inteligentes ([00:27:33](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.ix97h0e4okfu)). Foi ressaltado que o fluxo não deve ser meramente a coleta de dados de um formulário, mas um processo de suporte à decisão do cliente ([00:30:07](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.8q9489rqz5et)).
  - **Análise das Simulações de Casos de Uso**: O grupo revisou os 12 tipos de interações propostas no documento, que abrangem desde o "explorador anônimo" até casos de mudança de garantia, troca de produtos e decisões familiares ([00:31:39](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.neu859u9p2pa)). Ficou claro que a arquitetura deve ser flexível o suficiente para suportar essas diferentes jornadas sem a necessidade de desenhar cada uma delas individualmente ([00:33:47](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.i5ukli5p3b7r)) ([00:50:56](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.ashz6lyx1qdf)).
  - **Estrutura Linear vs. Espiral da Jornada**: Luccas Speranzini questionou se a jornada de consideração é puramente sequencial em relação à originação, propondo que elas podem ocorrer de forma paralela e contínua, com o comportamento do cliente sendo cíclico ([00:37:47](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.us64na6cxcus)). Ricardo Forcano Garcia concordou, sugerindo que, com agentes conversacionais, essa transição pode ser invisível para o cliente, permitindo que ele transite entre os estados sem a percepção de uma quebra de sistema ([00:40:14](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.4esrub1k76e4)).
  - **Benchmarking de Experiência do Usuário**: Fabio Zveibil citou a experiência em lojas da Apple como referência de coleta progressiva e natural de dados, onde tarefas complexas são executadas durante o atendimento sem interromper o fluxo de valor para o cliente ([00:47:49](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.apg495fkhsdn)). Esse exemplo foi usado para ilustrar como a Acreditas pode integrar a coleta de informações, como biometria ou dados adicionais, dentro da conversa de consideração ([00:49:44](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.8ng9z8yyz5w)).
  - **Definição de Capabilities Técnicas**: O grupo definiu os recursos necessários para viabilizar as jornadas, incluindo a identificação progressiva, motores de multiproduto e multigarantia, políticas simplificadas e a persistência de dados ([00:52:17](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.rir6g4hnh0e5)). Ricardo Forcano Garcia reforçou a necessidade de aterrizar esses conceitos em componentes de arquitetura de sistemas e "skills" para os agentes conversacionais ([00:54:48](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.ioh0mf85aet0)).
  - **Encerramento e Próximos Passos**: Marcos Masuchi encerrou a reunião definindo que o próximo passo será a produção de uma segunda versão do documento e o início da construção de um protótipo ou MVP para testar casos reais ([00:56:30](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.5akpw0eh04bt)). Foi acordado que o foco será o desenvolvimento dessa arquitetura nova e a colaboração contínua para refinar as capacidades e a experiência de front-end, mantendo a equipe alinhada sobre a independência da nova estrutura ([00:57:49](https://docs.google.com/document/d/1uoJgO-hx71MHIQmmNiFIBIJ-uqpXxuPwYBJuX0GsMNs/edit?ouid=108913238464406425154#heading=h.beletbbwysuk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_4FpFabrLvmTtv8KO-oIDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 14, 2026

## **Jornada de consideração - discussão 2 - Transcrição**

### **00:00:02**

  

**Marcos Masuchi:** Maçã,

**Eduardo Maçan:** E aí, Mazuk?

**Marcos Masuchi:** tudo bem?

**Eduardo Maçan:** Tudo joia?

**Marcos Masuchi:** Beleza. Fala, Lucas.

**Luccas Speranzini:** E aí, tudo bem?

**Marcos Masuchi:** Tudo bem? O o já voltou.

**Luccas Speranzini:** Certo. Voltou, voltou ontem.

**Marcos Masuchi:** Boa. Deve participar então.

**Luccas Speranzini:** Uhum.

**Vinicius Goromar:** Oi, pessoal.

**Marcos Masuchi:** Tudo bem?

**Vinicius Goromar:** Beleza?

**Marcos Masuchi:** Beleza.

**Vinicius Goromar:** Eh, eu vou ficar com a câmera desligada que eu vou começar a almoçar agora, tá? Mas

**Marcos Masuchi:** Tá bom. Aliás,

**Vinicius Goromar:** estou

**Marcos Masuchi:** p\*\*\*, pedir desculpas aí, cara. o único horário que tinha aqui a agenda de todos. Por que será,

**Vinicius Goromar:** não.

**Marcos Masuchi:** né? Porque na hora do

**Vinicius Goromar:** Tranquilo. Eh, é que eu não, realmente eu não consegui almoçar antes que eu tava com outras coisas.

**Marcos Masuchi:** almoço,

**Eduardo Maçan:** Brombag meeting.

**Marcos Masuchi:** é isso aí. Ô, Gabi, você vai ter que sair mais cedo também,

  
  

### **00:01:16**

  

**Gabriela Marques:** Meninos,

**Marcos Masuchi:** né? Vai ter que sair 1:3.

**Gabriela Marques:** vou me falar lá com a Ox.

**Marcos Masuchi:** Esperar o resto da turma entrar, a gente começa. Oi, Ana.

**Ana Peres:** Boa tarde, pessoal.

**Marcos Masuchi:** Boa tarde. Então, esperando a turma entrar e a gente já começa. Ver se já angelizar o material aqui.

**Renato Gonçalves:** Eí, pessoal, boa tarde.

**Marcos Masuchi:** Fala, Renato.

**Aurelio Saraiva:** Boa tarde,

**Marcos Masuchi:** Laurane, boa

**Aurelio Saraiva:** pessoal.

**Marcos Masuchi:** tarde. Olha o olha ele aí, cara das copas do mundo. Não tá ouvindo? Dar um ping no Ricardo aqui, pessoal. A gente já começa.

**Ricardo Forcano Garcia:** Bom

**Eduardo Maçan:** Bom

**Ricardo Forcano Garcia:** dia.

**Eduardo Maçan:** dia,

**Marcos Masuchi:** Bom dia.

**Thiago Goncalves:** pessoal beleza? Что?

**Marcos Masuchi:** Ouvi.

**Renato Gonçalves:** Sim, sim.

**Marcos Masuchi:** Acho cair. Boa.

**Ricardo Forcano Garcia:** Podemos ver, podemos ver.

**Marcos Masuchi:** Boa. Primeiro, obrigado aí, pessoal, pelo pelo horário. Acho que era era o único horário aqui que eu consegui consegui coordenar a agenda de todo mundo.

  
  

### **00:03:43**

  

**Marcos Masuchi:** Essa é a segunda discussão que a gente que a gente vai ter aqui sobre jornada de consideração. Eu acho que o, se eu não me engano, Sve a primeira que ele que ele tá participando, que a a a primeira a gente fez na nas férias dele. Eh, mas basicamente de da última conversa para essa, o que que a gente a gente evoluiu, né? Então, eu mandei um documento que, basicamente, ele resumia a discussão que a gente teve na primeira na primeira reunião e trazer alguns elementos novos ali sobre simulações de conversas, né, de consideração, mas eh alguns princípios que a gente discutiu que poderiam ser princípios ali para nortear a nossa arquitetura. Esse foi o documento que eu circulei ali no no canal. Eh, e eu trouxe essa essa apresentação já considerando também essa esse documento e acho que um comentário ali que o que o Ricardo fez também na no material junto com com Aurélio ali também, tá? Eh, eu não na na no material aqui, cara, dá dá pra gente fazer um catchup na Acho que você participou de algumas discussões que a gente teve sobre Ah,

**Fabio Zveibil:** Já li, já li o doc ali.

**Marcos Masuchi:** e também ele conecta em algumas discussões que a gente teve já no imperson, inclusive sobre conversa mais fluida.

  
  

### **00:04:59**

  

**Marcos Masuchi:** E nesse material aqui também a gente vai repassar um pouco do que foi discutido na última, tá? Então vai ser um vai ser uma atualização boa para você também, tá? Não sei, Ricardo, se você quer fazer algum comentário. Eh, a minha proposta seria a gente mergulhar aqui no material e a gente vai discutindo página a página e meio que decidindo aqui próximos passos, tá? Acho que esse é o esse é o plano.

**Ricardo Forcano Garcia:** Да. M.

**Marcos Masuchi:** Vamos lá, então. Eh, vocês estão vendo o material, né? Legal. Então, o que a gente tá chamando aqui de etapa de consideração, tá? Então, só retomando é aquela e aqui retomando muito do que a gente discutiu na última. Então, é a fase em que o cliente ele explora as pera, deixa eu colocar para gravar aqui que acabei esquecendo. Eh, beleza. É aquela fase em que o cliente ele explora as possibilidades antes de decidir contratar, né? Então, a gente discutiu sobre isso, né? Então, o ponto de entrada não é necessariamente um produto, ele é uma necessidade. Então, o cliente ele muitas vezes ele dialoga com a gente em função de alguma necessidade que ele tem de crédito.

  
  

### **00:06:06**

  

**Marcos Masuchi:** Então, princípio geral que a gente discutiu é que acreditas, ela se posiciona aqui como um assessor financeiro, não necessariamente nesse momento como um vendedor, tá? Então essa foi uma das frases que a gente discutiu e aí a gente discutiu muito sobre onde começava e onde terminava, né? Essa foi foi um dos pontos que de debate ali. O primeiro ponto, né, que que a gente entendi que a gente convergiu, eh, na ele começa na primeira interação ativa que o cliente tem a gente, seja lá qual for o canal. A gente pode pensar numa interação conversacional, mas também pode ser uma interação via uma uma tela, via aplicativo. Eh, e ali ele vai perguntar, simular, enfim, ele vai clicar. É, esse é o primeiro, é o primeiro momento ali que, que iniciaria essa jornada de consideração. Aonde ela termina? Ela terminaria quando o cliente ele estabelece qual é a estrutura e ele confirma que ele quer contratar, né? Então, a gente não exauriu ainda essa discussão, mas eh é a partir dali e tecnicamente seria a o momento a partir do qual nasceria low on application, tá? Então esse foi um pouco do que a gente discutiu quando para estabelecer o perímetro ali do que é a do que é a jornada.

  
  

### **00:07:16**

  

**Marcos Masuchi:** Ela é transversal, então ela é crosspruto por natureza, então ela pode ser de alto home consignado e seguros, inclusive na mesma exploração. E a gente delimitou bem a diferença entre o que é a consideração e o que é a originação, né? Então no caso da consideração, a a idealmente, né, nós nós estaríamos interagindo com o cliente em função de dados mínimos e muitas vezes a gente não sabe ainda quem é o cliente, né? né? Às vezes não ele não quer se identificar, ao passo que na originação o cliente ele já está identificado, a gente já tem o cadastro completo ali. Essa essa conversa ela é uma conversa mais aberta, interativa, cross product e no caso da originação já é um fluxo estruturado, já tem um foco num produto específico. E por fim, eh, aqui a gente falou muito sobre isso também, né, que é uma discussão que a gente tá tendo em seguros, é muito parecida, seriam bandas de preço, né, e não exatamente o preço determinado já, qual que é a taxa, qual que é o plano de parcelas. Então, esse slide é meio que um resumão do que a gente discutiu no último, tá? Não sei se alguém quer fazer um comentário em cima desse, mas esse é básico, mais pra gente dar uma retomada na discussão.

  
  

### **00:08:28**

  

**Ricardo Forcano Garcia:** Sim, só por complementar eh o que seria o o objetivo no de cada caso na etapa de a jornada de originação. Está claro que o objetivo é fechar a contratação do empréstimo do produto, etcétera. un foco bastante claro a nivel comercial dear contratado produto de considera objetivo es acompañar ao cliente que se debe traducir engallar o cliente engallamento se traducir diferentes coisas en ese mismo momento comen Herías a fes a un empréstimo o que torna de volta 6 meses depois o que inclusive torna de volta máis ter esa presenza da marca de créditas na sua cabea e comenta conra persoa no extremo o objetivo é bastante diferente

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** Vamos. Vamos.

**Marcos Masuchi:** Vamos passar pro próximo. Então, aí basicamente eh o alguns princípios de experiência baseado na discussão que a gente teve, tá? Eh, então o primeiro é que a gente a o posicionamento é como se a gente fosse um assessor e não e não um vendedor, né? É uma é uma é uma parte da jornada onde a gente tá ajudando o cliente a descobrir o que que ele quer de fato, né? a gente falou sobre isso no como quem como como se ele tivesse recebendo um aconselhamento. Aí a gente pode colocar aqui um ângulo de educação financeira, um ângulo de assessoria.

  
  

### **00:09:59**

  

**Marcos Masuchi:** Então tem tem relação com isso. Aqui a gente falou também sobre conversacional first. Então esse esse vai e volta ele pede conversa, não necessariamente telas. o script vale para E ou para humano. Aqui eu tenho só uma qualificação em relação ao que tá escrito, que no fundo a gente pode ter eh colocar uma experiência híbrida entre tela e conversacional, que inclusive é a experiência que a gente mostrou na mon na monthly review de modernização, tá? Então aqui a a forma como isso vai ser mostrado no final, como experiência do cliente como fronte tem várias maneiras e inclusive maneiras de tela que que dá essa dá essa dinâmica de conversacional. Não necessariamente precisa ser um chat só, tá? Só esse esse ponto. A gente falou muito sobre isso também, acho que foi Aurélio quem trouxe esse ponto, né? Que que os dados eles precisam eles precisam ser progressivos. Não necessariamente a gente vai pedir o CPF pro cliente já na largada da interação, né? Aí foi aquele exemplo que eu dei ali da do cliente entrando numa loja, né? O cliente não sai se identificando quando ele entra numa loja. E aqui talvez esse seja um princípio importante pra gente adotar também. Aqui o quarto ponto, o sigilo com relação à identificação.

  
  

### **00:11:08**

  

**Marcos Masuchi:** Então a gente precisa eh ter cautela com relação a isso, né? Então os dados sigilosos eles só vão entrar na conversa com a identidade do cliente confirmada já. Então esse foi um ponto que a gente trouxe também na última, que é um princípio, acho que importante de experiência. Eh, esses cinco, a acho que a descrição aí tá tá meio não tá tão tão boa, mas no fundo é como é que a gente consegue ter bandas mínimas de precificação com dados mínimos. né? Não necessariamente a gente já na largada da interação com o cliente já trazer dados muito precisos ali. Esses dados precisos de oferta, eles vão aparecer muito mais na etapa já de originação, quando tiver já estruturado. Ah, outro ponto, né, que nada se perde, então é uma, a gente precisa buscar uma persistência aqui eh importante, porque pode haver uma troca, né? Esse cliente, como o Ricardo falou agora, ele pode sair, voltar daqui a três semanas, um mês. Então a gente não, é o tipo da informação que a gente não perde, né? A gente precisa ter persistência nessa informação. cross product, eu não vou repetir, a gente já falou sobre isso. E por final, eu acho que são princípios aqui que trazem essa questão da da experiência.

  
  

### **00:12:13**

  

**Marcos Masuchi:** Só só fazer um comentário que eu acabei esquecendo de fazer na na anterior. Eu acho que foi o Renato que levantou um ponto importante na última sobre a experiência que a gente tá construindo de trazer o Leadform para dentro do WhatsApp. Já existe um teste que o time de acquisition está fazendo, que é pegar o nosso leadform e trazer isso pro WhatsApp. Eh, ele ele parcialmente tangencia essa essa discussão, porque no fundo ali o que o time tá fazendo é pegar o step 1 2 e 3 do leador e trazer isso para uma conversa fluida no WhatsApp, utilizando ali LLMs também para apoiar na na conversa. Só que ali é da entrada do cliente até a PQ, então é naquela primeira primeiro domínio ali que hoje é um domínio de acquisition. Eu só tô trazendo esse ponto aqui porque porque é interessante que em algum momento quando a gente for pra parte mais prática do do da discussão aqui que é que é de arquitetura, o domínio de acquisition obviamente é um domínio que vai fazer parte aqui da discussão também,

**Ricardo Forcano Garcia:** de novo,

**Marcos Masuchi:** tá?

**Ricardo Forcano Garcia:** a a principal diferencia ao que de novo é o objetivo no caso de llevar o leitone a canal de WhatsApp o objetivo sigue sendo capturar os dados do cliente para poder eh fechar o processo de originas.

**Marcos Masuchi:** Sim. Yeah.

**Ricardo Forcano Garcia:** Aquí o objetivo no es objetivo é acompañar ao cliente nas pesquisas que o cliente por querer facer para descobrir o que realmente quer, non?

  
  

### **00:13:34**

  

**Ricardo Forcano Garcia:** E un po' diferente nesse sentido.

**Marcos Masuchi:** Perfeito, perfeito, Ricardo. Isso mesmo. Alaí. Tchau.

**Thiago Goncalves:** Ah, acho que a gente até comentou, né, sobre isso que eu acho que é um mix desse do lead com aquele que tá de educação financeira, sei lá. Acho que tem tem um pouco de relação, na minha visão, né, de ser o bancário da o banqueiro da do cliente.

**Eduardo Maçan:** É,

**Thiago Goncalves:** Ч.

**Eduardo Maçan:** acho que a gente chegou, a gente chegou nessa conclusão também na na nas discussões, né, que é uma espécie de consultoria financeira, né? Então,

**Renato Gonçalves:** É, o que eu trazer era isso, cara. Esse ponto número um, assessor não vendedor me incomoda duplamente com todos os meus vieses comerciais. Primeiro, pelo sentido pejorativo da palavra vendedor. Segundo, que a gente fala aqui em consultoria e e como quem aconselha um amigo, acho que a gente também tá exagerando assim, eh eh na minha visão, se o se o cliente, porque se o cliente virar para mim e falar assim: "Olha, eh eu sou correntista do Itaú, personal há muito anos, eu vou Isso é, quer dizer, pode ser que seja isso mesmo. E eu que tô desalinhado aqui,

  
  

### **00:14:43**

  

**Renato Gonçalves:** a gente vai falar para ele, olha, então vá lá no Itaú e pega uma linha de crédito que vai ser mais adequado para você.

**Marcos Masuchi:** M.

**Renato Gonçalves:** É esse tipo de coisa que eu acho que a gente tem que delimitar aqui na hora do que que a gente quer falar, entendeu? Eu entendo que a intenção não é vender,

**Marcos Masuchi:** Ah. Yeah.

**Renato Gonçalves:** fazer ele preencher um lead forme e aprovar o crédito. Isso tá claro para mim. Mas acho que o consultor é mais abrangente, porque vai ter cliente interessado em comprar naquele momento. E o cliente que tá interessado em comprar naquele momento, o que que a gente faz com ele? Acho que tem um pouco disso aqui que é um pouco que tá meio confuso aqui na minha cabeça, tá?

**Marcos Masuchi:** Ah,

**Ricardo Forcano Garcia:** de o que está confuso a semántica do conceito de asesor versus consultor versus vendedor pensar diferentes cosas o lo importante no importante no objetivo objetivo no esar a contratado de un produto, o objetivo es acompañar o cliente nas pesquisas do cliente para descobrir o que quere facer. E iso que iso está claro, non? está claro. Logo ya se a eso vamos asesoraros vender os acompañar podemos llamar como queramos.

**Vinicius Goromar:** Mais uma pergunta um pouco óbvia assim na linha do que o Renato falou.

  
  

### **00:15:50**

  

**Vinicius Goromar:** Eh, aqui eu entendo que a ideia é a gente trazer pessoas que talvez não estejam ali no momento, mas que caso dentro da experiência a gente entenda, poxa, faz sentido, a gente transforma isso e conecta com uma experiência vigente dentro de aquisição, certo?

**Marcos Masuchi:** É que deixa eu passar um pouco da forma como pegando acho que o ponto do ponto do Renato e o seu, Vini, o eu imagino que vamos vamos abstrair aqui da experiência que a gente vai desenhar, tá? Pode ser qualquer experiência. Aqui a gente tá falando do primeiro momento e e eu vou vamos pegar um caso simples em que o cliente ele chegou, trocou meia dúza de palavras com a gente e decidiu o que ele quer. Ele quer naquele momento do da do momento em que ele interagiu com a gente até ele estruturar a o empréstimo, eu acho que é é é o que a gente tá falando aqui. E dentro desse desse desse segmento de interação, eventualmente teve uma venda ali no meio, porque o cliente decidiu, a gente tá conversando com ele, viu que o cliente quer aquele produto, acredita? Tem aquele produto? a gente chegou no no na no ponto ali aonde ele vai passar um CPF pra gente, aquele CPF rodou uma PQ, a gente mandou para ele uma oferta e ele ele comprou o produto.

  
  

### **00:17:04**

  

**Marcos Masuchi:** Então acho que é eu acho que é é da primeira interação até a decisão de fato que ele quer e a estruturação, que é ele ter aquela oferta e escolher que a gente tá falando aqui. Então, é pelo pelo menos até pra gente se alinhar que é assim que eu que eu tô enxergando isso e que não necessariamente é o é só sobrevenda essa essa jornada,

**Vinicius Goromar:** Tá claro,

**Marcos Masuchi:** né?

**Vinicius Goromar:** eu entendi. Eh, e acho que você acabou respondendo, porque às vezes esse momento do da descoberta, entendimento e o momento da compra, ele é exatamente o mesmo, né?

**Marcos Masuchi:** Isso.

**Vinicius Goromar:** E aí aqui o nosso intuito pode ser realmente, cara, vamos só assessorar ou não. Se a gente entende que esse momento chegou da compra,

**Marcos Masuchi:** Perfeito.

**Vinicius Goromar:** etc., a gente eh transforma isso na experiência que a gente tem, alguma coisa nesse sentido. Mas tá claro.

**Ricardo Forcano Garcia:** No, a ver, al final todo está encaminado a procente estamos remarcando que no queremos forzar o cliente directamente a cliente aornada de Inas.

**Marcos Masuchi:** M.

**Ricardo Forcano Garcia:** Porque o cliente pode ser que no primeiro momento não este eh preparado, não este eh listo para eh avanzar porque aínda non sabe que o produto que ela quere enteremos acompañar ese proceso de descuberta e se quero un préstimo quero un empréstimo con garantía sin garantia que tipo de activo, que prazo e qual é o tamaño máximo da parcela, qual a taxa no compar todo esse proceso que que ainda não un proceso de estructurar una oferta para luego contratar a un proceso

  
  

### **00:18:42**

  

**Ricardo Forcano Garcia:** para m de descub una vez que ese proceso conclui e o cliente con ese acompañamento con ese proceso clareza de no eu quero contratar un autoe equity con este prazo con este importe etcétera ent conecta directamente con o processo de eso iso pode acontecer moito rápido ou iso pode llevar eh moitos dependendo clientes

**Marcos Masuchi:** Sim, Sveber e Lucas, qual ouvir vocês aí? Que que vocês vocês acham?

**Fabio Zveibil:** Eu vou primeiro. Eh, cara, eu acho que quando a gente separa as coisas, primeiro que eu acho que as coisas não são tão separadas, as coisas são mais misturadas, mas tudo bem. Isso é, a gente pode desenhar elas separadas, depois a gente vai fazer o que o Vini falou, garantir que no gatilho certo a gente ativa as coisas. assumindo que as coisas estão separadas, para mim isso é é o que a gente sempre discutiu de ter uma landing page completa mais um simulador turbinado com IA. É isso que eu que eu enxergo aqui. A gente sempre falou de que a gente tinha que ter uma landing page que explicava bem o produto e a gente sempre quis ter um simulador. A gente nunca conseguiu ter um simulador. A gente não tinha o simulador do produto aí queria fazer o agnóstico de todos os produtos, não conseguia fazer e a gente teve o slider lá.

  
  

### **00:20:05**

  

**Fabio Zveibil:** Então eu acho que para mim é muito é 90% parecido, tá? do modelo do passado, que era uma landing page completa com simulador, que o cliente pode ter uma noção do valor. Aonde eu acho que a gente tá tentando avançar aqui, que é difícil de construir essa questão da progressividade dos dados ao mesmo tempo que a gente não quer eh pedir o CPF no começo, que para mim isso daqui é ele ele quase não tem intersecção para mim. Esse para mim é o grande desafio que a gente vai ter que atacar, porque se a gente fala dados progressivos nunca CPF, mas nada se perde, eu preciso de uma identificação. E normalmente uma identificação em qualquer tipo de provedor de serviço é ou um e-mail ou um telefone ou um CPF, né? Eu pessoalmente, eu não sei como que a gente pode fazer pesquisa, eu pessoalmente não tenho nenhum problema de dar meu CPF em todos os lugares. Eh, tem muitas pessoas que não gostam disso, tal. Eu já mostro PF lá. Ah, porque já, sei lá, meu CPF já está no mundo. Eh, então eu não vejo isso como uma mega dor que a gente tá atacando como um princípio de que não se pede o CPF no começo, porque isso é uma mega dor pro cliente.

  
  

### **00:21:21**

  

**Fabio Zveibil:** E na verdade, se eu quero persistir dados, porque eu descobri lá no passado que o cliente queria uma coisa, mas ele não quis contratar e a próxima interação que eu tiver com ele, eu quero que ela seja uma continuação da interação da interação anterior, por que não partir do do CPF, tá? Eh, e que na prática o CPF me ajuda muito. Depois eu eu acho tem duas coisas mais legais nesse documento lá que são os 12 tipos de interação que eu tava lendo no começo. Caramba, não tô achando um monte de buraco aqui. Depois eu vi, pô, não tem 12 potenciais jornadas aqui de cliente que cobrem bastante coisa. Achei, achei aquilo bem legal. Eh, e a dúvida lá, principalmente a a principal dúvida da da banda da da banda da oferta, que de novo eu acho que a gente tá problematizando demais da CPF quando é isso que resolve boa parte da banda, tá? Então, opiniões aqui, fora que o conceitual tomo superalinhado, tá?

**Ricardo Forcano Garcia:** Sì,

**Fabio Zveibil:** A gente sempre quis ter uma boa experiência de interação com o cliente antes de

**Ricardo Forcano Garcia:** sim.

**Fabio Zveibil:** tentar fechar um negócio, né?

  
  

### **00:22:28**

  

**Ricardo Forcano Garcia:** Eh, só um segundo, mas porque o o caso que estamos atacando, eu acho que é exactamente o mesmo que v falou nesse avisado que podían ter no passado de landing page,

**Fabio Zveibil:** Então,

**Ricardo Forcano Garcia:** simulador, etc. A solución euo que vira bastante diferente porque una landing page estática, não ten unos campos que rellenar etcétera, ego un simulador que va a ser parte do processo una parte procastante porque pensamos para o fundamental es o engañamento do cliente en un momento en que a tan fácil engallar a cliente porque aa no sabe o que precisa sa algo da créditas, no? Otivo maximizar o engallamento. Eh, para iso o tema de CPF no tanto se pode provocar una maior queda ou non, eh, pedir o primeiro de todo CPF, es que probablemente no morde o punto de vista de engallamento, non? Se o cliente, o primeiro comentario es é preciso R.000 Eh, se a resposta es CPF, não é a melhor forma de engallar o cliente na primeira conversa, non? E a resposta debería ser a que maximizamento. OK, perfecto. Eu entendi 10.000 reais, eh, que está pensando você en algún tipo de de empréstimo, eh, ou você tem un carro ou algo que aude a maximizar o engallamento.

  
  

### **00:23:53**

  

**Ricardo Forcano Garcia:** Ao longo dese proceso, vamos a acabar pedindo o CPF, mas é un poco tirar esse conceito que parte da origina que o primeiro de todo é pedir o CPF, não? Aquí o primero de todo o cliente e para engallar pensamos que un sistema conversacional probamente va funcionar melhor combinado con telas, combinado con un simulador claramente o simulador vai ser parte crítica deste processo, e o simulador também pode ser conversacion, etc.

**Eduardo Maçan:** O meu comentário ia ser só que o CPF é um divisor importante de da jornada ali, porque hoje eh a gente para ter uma pessoa cadastrada, né, o registro de persons, etc., a gente precisa ter um CPF. Eh, hoje a gente já esbarrou em algumas coisas eh quando a gente tava discutindo OPTIN, Optem em outros fóruns ali. Então, assim, acho que é a partir do momento que a gente determinou que alguma coisa é originação, esse é um o pré-requisito é ter um CPF lá pra

**Ricardo Forcano Garcia:** Sì, ma Estamos

**Eduardo Maçan:** gente. Não, não, não, não, mas eu não não tô falando. Eu só tô dizendo é exatamente isso. Tô dizendo que é um ponto de divisão importante.

**Ricardo Forcano Garcia:** falando

**Eduardo Maçan:** Quando a gente tiver falando de originação, aí a gente precisa de CPF.

  
  

### **00:25:13**

  

**Eduardo Maçan:** Antes disso, não, é só para ter que o CPF é um divisor importante desses dois momentos. É isso que eu tava querendo dizer aqui. A gente tá falando antes desse momento, né? Depois a gente pode tratar como originação.

**Marcos Masuchi:** Você quer falar, Vino?

**Ricardo Forcano Garcia:** un poco que muda, no estamos viendo proco. acréditas estamos tratando tratando de procede o cliente no interplo momento dando cliente lo que está buscando Não.

**Vinicius Goromar:** É, eu ia um pouco nessa linha. Mau pode ir.

**Marcos Masuchi:** Não, eu seia trazer um ponto aqui que que eu acho que que traz uma uma discussão também do por que que do por que que esse tema aqui é bem relevante, né? Eu tava estudando por outro motivo, eu tava estudando o material que a que a acho que Vini, você e a Tuan montaram para para monthly de betes de LTV, se eu não me engano, que tem ali a a as descrições de de clientes, né? Então, cara, a gente tem milhões de clientes que são usuários. Eu sei que essa discussão também não é nova, que eu tô trazendo algo que não é novo, mas tem milhões de clientes que são registrados e que nunca foram convertidos, certo?

  
  

### **00:26:25**

  

**Marcos Masuchi:** E e nem geraram leads. Eles vieram, tiveram alguma interação com Acreditas. e foram embora. Então, se a gente tem uma experiência que consegue dialogar com esse cliente de uma maneira muito mais dinâmica, Sve, acho que nesse ponto aí que você e Ricardo debateram agora, eh, é, a gente vai ter uma ferramenta muito mais potente para atuar nesse, nesses milhões de clientes que nem chegam na etapa do lead. Então, acho que aí tem um tem um ganho muito importante para pra gente quando a gente pensa do ponto de vista V de de CRM, né, de abordagem nos diferentes clusteres de clientes.

**Vinicius Goromar:** É, é que assim,

**Fabio Zveibil:** He. M.

**Vinicius Goromar:** o a diferença para hoje é que essas pessoas todas que a gente tem e que estão nesses grupos são pessoas que começaram Yeah. o formulário de alguma forma, qualquer um, e saíram.

**Marcos Masuchi:** Isso. Exact.

**Vinicius Goromar:** E todo o formulário a gente começa pelo pelo CPF e por alguns motivos. Assim, o CPF é a chave única da pessoa, é onde a gente faz eh consulta para garantir alguma oferta, se a pessoa é pré-aprovada ou não. E a gente tá indo muito por esse caminho no sentido de que, cara, queremos ter bases aqui que eu consiga dizer só com o CPF, é uma série de coisas.

  
  

### **00:27:33**

  

**Vinicius Goromar:** E aí o produto que vocês estão propondo é uma coisa bastante distinta d se for uma coisa meramente consultiva. E aí eu acho que é um acordo que a gente precisa ter assim, porque aí acho que os cases dessa base, como fazer, são coisas muito mais fracas quando eu penso do ponto de vista de assertividade, de tudo isso.

**Fabio Zveibil:** E rapidinho, só para Lucas, só para completar um ponto. Lá, concordo, Ricardo, que a solução é muito diferente do que era no passado com uma landing page mais um um simulador, tá? Mas eu acho que a única a única forma de ser diferente com esse conceito aqui, que de novo tô alinhado que eu quero ser consultivo com o cliente, quero tentar achar uma solução para ele antes de já ir para um processo de fechamento que eu peço informações, documentos, acho que a única diferença aqui pro passado é o conversacional. Eu não acho que esse negócio vai funcionar em tela, vai funcionar em eh no app. Eu acho que esse negócio aqui funciona no conversacional. Essa é a única.

**Ricardo Forcano Garcia:** Sì, sì.

**Fabio Zveibil:** E aí eu concordo que a LP page um negócio estático, enquanto uma conversa é um negócio dinâmico, né? Um simulador ele é um negócio estático, enquanto um simulador na conversa é um negócio dinâmico.

  
  

### **00:28:33**

  

**Ricardo Forcano Garcia:** Угуm.

**Fabio Zveibil:** E eu acho que aí vai ser o vai ser o pulo, né? E aí no passado não escalava fazer essa conversa com pessoas, agora ela vai escalar porque ela vai ter agentes misturado com pessoas ou só agentes, dependendo do começo do negócio de avançar.

**Marcos Masuchi:** Vai lá, Lucas. Eh, você tá falando aí, Lucas? Não tá. Vocês estão ouvindo? Eu não tô agora.

**Ricardo Forcano Garcia:** No,

**Marcos Masuchi:** Foi que você tá com a mão levantada aí.

**Ricardo Forcano Garcia:** no te lucas.

**Marcos Masuchi:** Ele saiu.

**Thiago Goncalves:** Enquanto o Lucas tenta falar aí, eu vou antecipando que o meu tem um gancho aí com o do Fábio. Ô Fábio, eu concordo com você em boa parte, que acho que o conversacional traz esse fluxo, mas a gente também já tinha feito alguns testes e tinha um plano ali em acquisition de teul de forme dinâmico, que para mim é parte um pouco desse desse desse processo. me lembra um pouco, se eu não me engano, a gente até fez uns testes, não sei se a Ané se a An tem alguma visão disso no passado, que era a pessoa vai preenchendo alguns dados a partir da da das informações que ela vão colocando ou eu vou alterando o meu leador para ele ser dinâmico, capturando outros dados que pode ser mais relevante dependendo da No. a tendência da pessoa.

  
  

### **00:30:07**

  

**Thiago Goncalves:** Não acho que é o caso aqui, mas isso

**Fabio Zveibil:** Mas ele deforme não é não é assessoria.

**Thiago Goncalves:** já

**Ricardo Forcano Garcia:** ni dinmico, ni conversional en la telone capturar dados colectar

**Thiago Goncalves:** tá tá quanto

**Ricardo Forcano Garcia:** dados de novo. O má importante es concord combinar qual é o objetivo nesta fase a miña avisado, podemos discutir, a miña avisado é no é capturar dados, é engallar o cliente. Tipicamente tem un tradeof, se quere capturar dados e vai caer o engallamento do cliente porque o cliente não quere estar dando dados sen recibir información, quer o contrario, sin dar dados, recibir información, recibir consultoría, asesoramento, etcétera, non? Então, eh, un lead, não queremos criar un, não queremos capturar dados, queremos entender a necesidade de cliente, acompañar no proceso de pesquisa do cliente, engallar fazendo iso no camino, vamos a capturar algunos dados, mas é secundário, não é o principal, não eventualmente se conseguimos engallar o cliente va continuar, va avanar, va clareza de que produto quer contratar, inclusive va estructurar o produto. Então já podemos passar a fazer originação, não?

**Marcos Masuchi:** Boa. Só pra gente acho que progredir no próximo slide aqui, porque ele ele ele eh acho que ilustra algumas dessas discussões, né, de objetivos.

  
  

### **00:31:39**

  

**Marcos Masuchi:** Então, a gente colocou 12 simulações ali de tipos de conversas eh diferentes. Então, assim, eu só vou dar uma lida aqui no geral, né? Mas acho que quem quem conseguiu ler ali o documento realmente tá um negócio bacana ali para entender esses momentos de distintos, né? Então o cliente tem um cliente que ele é o explorador anônimo, então ele não deu dado nenhum pra gente, ele só tá explorando. Então e em algum momento ele pode vir a dar dados, mas nesse momento não. Tem o cliente que vem e volta na estruturação. Então ele veio e estruturou um contrato do jeito que ele queria, mas de repente ele volta e fala: "Cara, não é mais assim que eu quero. Eu quero um prazo maior, um plano melhor". menor, eu quero compor a renda, sei lá, com a minha esposa e ele muda o contrato. Então, de alguma forma, ele chegou até a estruturação, até a boca da originação, mas depois ele volta, ele quer mudar. Tem multiproduto desde a entrada. Então, um cliente aqui ele quer compor produtos, né? Ele tem um carro e ele tem um emprego. De repente ele quer compor um produto de consignado junto com crédito de alto.

  
  

### **00:32:44**

  

**Marcos Masuchi:** Tem cliente que pode mudar a garantia ao longo do caminho, né? ele pede um ticket, eh, que aí aí a gente aí em tese, né, ele direcionaria para autoequity, mas a gente descobre que ele tem uma casa quitada também que pode ser muito mais adequado para ele, para necessidade que ele tem. Então, esse é um caso de uso que uma estrutura dessa flexível, ela ela eh eh propiciaria mais, né? né, um caso de uso nesse nesse sentido que hoje isso deve virar um refluxo, né, na nossa estrutura atual. Eh, decisão conjunta e e pausa. Então, tem uma decisão de família ali, de repente ele pausa e não volta mais, né? E vai, é um, não sei, é um cliente que fica guardado. Eh, roda dois produtos em paralelo. O ponto, acho que a gente trouxe na última também, né? um cliente que tá que tá pesquisando com outros players, eh, explicitamente pesquisando, quer saber preço, eh, simulador de de topo de funil, então, um cliente que ele só quer simular e depois ele vai embora. Eh, enfim, clientes que estão reorganizando dívidas, eh, os clientes que é barrado em um produto, mas ele é legível para outro.

  
  

### **00:33:47**

  

**Marcos Masuchi:** Então, a gente descobre que ele para um produto a nossa política não permite, mas para um outro produto permitiria. Então, uma estrutura, uma essa estrutura de consideração deveria deveria permitir esse caso. Eh, entrou por crédito e ele achou o seguro, que foi um exemplo que a gente deu também. O cliente é um caso específico, né, que ele tá procurando o crédito, mas ao mesmo tempo, na verdade, que ele precisa de um seguro mais barato. Enfim, reconsideração pós proposta. Então, o objetivo aqui era a gente tentar tangibilizar um pouco quais são os casos que é que essa que essa jornada ela ela de alguma forma ela vai ter que permitir. Vai lá, VB, Lucas.

**Fabio Zveibil:** É, então achei isso bem legal porque ele ele captura vários vários tipos de de clientes, porque quando eu tava lendo no começo assim, caramba, mas se e se acontecesse isso? Ah, e se marketing trouesse de um jeito? E se esse cliente entrasse sozinho? E aqui acho que ele talvez a gente consiga achar mais cinco ou talvez dê para juntar dois, não importa aqui se são 12 ou quanto são, mas acho que ele é legal. A minha dúvida aqui é essa discussão que a gente tá tendo é a arquitetura que viabiliza n casos 12 ou é o desenho da jornada de cada uma dessas 12?

  
  

### **00:34:54**

  

**Fabio Zveibil:** Porque são muito diferentes as jornadas, né? Então aquele caso que o Vini tava falando antes lá, o que pode provavelmente é o vai e volta da estruturação e que eu tenho que garantir que eu que eu eu pego o gatilho do momento que o cliente decidiu e já fecho rápido, é um desenho de jornada. enquanto o explorador anônimo ou o simulador de topo de funil é o outro desenho completamente já diferente de jornada. O que que a gente quer fazer aqui? A gente só quer garantir que a arquitetura vai viabilizar ou a gente já quer trabalhar nessas 12

**Ricardo Forcano Garcia:** Eu eu acho que un pouco o objetivo é pensar que

**Fabio Zveibil:** aqui?

**Ricardo Forcano Garcia:** capacidades a gente precisa ter que sean factor com todas estas casísticas, no desistes no desde ahí tratar de definir componentes tecnológicos dentro de arquitectura vamos a precisar luego de nuevo como a ideornada va a ser conversal conversal first al Problemente vamos a vaente conversacional que va a estar interactuando con cliente WhatsApp o sea que Yeah. estar gerenciando esa conversa con o cliente e dependendo da evolu conversa vai ir llamando a esos componentes que precisamos ter dentro da arquitectura para poder atender esas necesidades de cliente. Por exemplo, claramente uno deles va a ser a simulaco, no?

  
  

### **00:36:22**

  

**Ricardo Forcano Garcia:** Enton precisar un componente de simulação que obviamente va llamar con diferentes dados dependendo da casuística, mudando os dados e mudando o activo, etcétera, no? Así un po entender son esos component esos elementos que se repiten un poco, no distintas experiencias para poder traducir iso en componentes plataforma que van a ser principalmente utilizados pelos agentes conversacionales que van a estar llevando a conversa conente un poco avisado, entendendo

**Luccas Speranzini:** Vocês me escutam agora?

**Marcos Masuchi:** S.

**Ricardo Forcano Garcia:** Sì.

**Luccas Speranzini:** Ah, boa. Então, o que eu ia falar da outra vez, acho que na minha cabeça, pelo menos, acho que são eu eu acho que tem dois problemas diferentes, eh, que a gente tá juntando em um é sobre engajamento, o outro é sobre essa esse vai e volta que é pós engajamento, uma vez engajado. E aí, como é que eu continuo fazendo ele estar eh considerando essa proposta? sobre a discussão do engajamento, acho do que vocês estavam falando ali, eu tô super alinhado, assim, a gente eh acho que foi falado assim, a gente sempre tentou fazer e nunca conseguiu. Mas o que tem o que tem me machucado mais aqui conceitualmente é tratar essas duas coisas como sequenciais, uma jornada de consideração que sequencia uma jornada de originação.

  
  

### **00:37:47**

  

**Luccas Speranzini:** Isso para mim, pelo menos, é mais complexo de entender. A minha cabeça, elas são paralelas. A jornada de consideração ela é meio que fala

**Ricardo Forcano Garcia:** No, no,

**Luccas Speranzini:** Ricardo.

**Ricardo Forcano Garcia:** no. Eh, estou escutando, escoitando, desculpe.

**Luccas Speranzini:** Imagina. Não, eu só ia falar porque eu acho que isso vai acontecendo, né? Você inclusive mesmo que seja com objetivos diferentes, acho que são dois objetivos completamente diferentes. O primeiro objetivo é um objetivo de eh engajar, né? O objetivo de não não quero preencher um lead for com o objetivo de estranho, eu quero engajar. O outro objetivo é sim originar. são objetivos diferentes, mas as os funis eles são paralelos. Mesmo depois de uma estruturação de uma proposta, você pode ainda estar numa etapa de consideração. Você o seu behavior ele vai e volta, né? O behavior da pessoa vai e volta. Isso é para mim um funil de consideração que considera, depois desiste. Considera, depois desiste.

  
  

### **00:38:42**

  

**Luccas Speranzini:** Isso é meio que contínuo. O outro e e nesse momento que você tá considerando ou não considerando, você pode estar com uma proposta estruturada ou não estruturada. Então a minha dúvida e olhando principalmente para essas jornadas, tem várias delas que mostram justamente momentos onde essa fronteira ela se encontra, onde você tá já estruturou e aí você volta para uma etapa não considera de não de consideração ou vice-versa. M. Aí eu acho que o problema aqui na minha cabeça é como que essas coisas vão se conviver juntas, né? Que na minha cabeça são paralelas, não sequenciais e aí você torna o problema mais complexo. Se elas fossem sequenciais é simples, né? Você tem um gatilho onde acaba a consideração e depois você estrutura. Eh, mas na minha cabeça ela, a vida não é tão fácil assim, tipo, ela ela não é tão sequencial, ela é mais em parafuso, né? Mais em espiral.

**Ricardo Forcano Garcia:** Sì. Não, eu concordo com con Lucas, mas o tema es o o mundo, no mundo ideal queramos ter una única pensando en tecnología, una única arquitectura paraoo ser o ideal, no porque no estar pasando de un sitio a otro a real que arquitectura que executada é una arquitectura pensada pela origina y que conclus usado é que flexibilizar os componentes de arquitectura para atender tambén as necessidades de consideração no funciona no nos está forzando a dividir o mundo en partes.

  
  

### **00:40:14**

  

**Ricardo Forcano Garcia:** sempre que se divide en dos partes va un problema da mesma forma que na organización de créditivas todo sería fácil porque no tendríamos perímetros trasbordos no má verdis dividir acreditas en vus en fun corporativas fun de negocio porque si no difícil gerenciaro no un poco mesmo idealmente ser una única una plataforma componentes la verdade vamos a precisar dois porque não temos a capacidade de cubrir con nova arquitectura e todo. des ter eh componentes de arquitectura que nos permitan cubrir esta raornada. Es verdade que esa jornada como estamos dividendo de forma artificial o mundo en dois, vai haber casos em que completa a jornada de consideração, entra na jornada de originação e de repente torna de volta a mundo de consideração porque está dudando se o activo é o cargo é o imóvel, não? un poco hipótesis que o mayor porcent de casos una vez que encontraron o produto con prazo e c\*\*\* et una estrutura una oferta que están de acordo con el van a continuar e va ha problemas masor van a poder fechar na parte de originas máis pronto más tarde e ha que atender algunos casos que vamos a ter esa situação de esto significa tornar de volta a de considera tal vez hipótesis que van a ser pocos casos enent medida queo va ser gerenciado por agentes conversacionais no ser tanto problema no mundo das telas un problema grande porque originado en una serie de telas tornando de volta considerado enra Pere.

  
  

### **00:42:06**

  

**Ricardo Forcano Garcia:** de telas e un poco volver loco al cliente porque está mudando un tipo de tela, tipo de tela, el vai volta se torna complexo. Quando você está falando com a gente conversacional inclusive o cliente não tem por percebir que mudou deente. que fora o caso que temos unaente de consideração que diferente queente de ores nos van a dar de cara al cliente que va facilitar ese proceso tambén de en aquellos pocos casos en que requer tornar de volta consider de forma natural para cliente Так.

**Vinicius Goromar:** Eh, aqui acho que ponto assim, continuando o que o Lucas falou e dando um pouco mais de luz assim ao que eu tava pensando. Eh, acho que quando a gente pensa, né, numa coisa um pouco sequencial, e aqui obviamente, né, pode ser uma uma troca bastante silenciosa pro usuário, trocando de um agente para outro, etc., Mas eh pensando em jornada de usuário, muito provavelmente um uma pessoa que vem paraa consideração, obviamente a imensa maioria não vai optar por nenhum produto, seguir nenhuma jornada, nada disso. E acho que a partir do momento que a gente não segue essa pessoa e seguir, eu digo, não tem dado os identificador, alguma coisa desse tipo, eh, a gente não consegue aproveitar essa informação do melhor jeito, assim. E aí aqui eu quis trazer esse ponto justamente pensando na eficiência de, sei lá, usuários que a gente vai ter e usando esse produto versus que a gente vai conseguir depois com aqueles que efetivamente não concluírem um objetivo que a gente tem dentro dele.

  
  

### **00:43:46**

  

**Vinicius Goromar:** assim, eh,

**Marcos Masuchi:** Oh.

**Vinicius Goromar:** vocês acham OK desse ponto de vista a gente não coletar CPF, não fazer nada e e seguir desse jeito que a gente confia que vai ter essa conversão ou a ideia realmente é não perseguir

**Marcos Masuchi:** Posso só fazer um comentário aqui. Eu acho que rapidinho, Ricardo, só o que eu pensei, eu aqui, Vini, eu eu entendi o seu ponto e eu concordo com o seu ponto,

**Vinicius Goromar:** He.

**Marcos Masuchi:** mas eu acho que a gente não precisa ter um dogma de que nunca pediremos nenhuma nenhuma informação, entendeu? Isso não é um, nós não estamos construindo um dogma. O que a gente está dizendo é nós não vamos partir do princípio inverso, que é não partiremos do princípio de que sempre teremos que ter o dado. Eu acho que é isso. Não, nós não vamos

**Ricardo Forcano Garcia:** Sì,

**Marcos Masuchi:** nem

**Ricardo Forcano Garcia:** eh colectar dados é un objetivo secundario, mas é un objetivo.

**Marcos Masuchi:** Exato.

**Ricardo Forcano Garcia:** Objetivo principal es engallar con cliente porque estamos um momento em que o engañamento ainda é muito baixo. como você comentou a maioria van a caer, não van a continuar pela jornada o que queremos atacar, queremos aumentar o número de clientes que continu no proceso que acaban entrando naornada de originado ese objetivo como a través de engallamento, como a través de crear una conversa que sea útil para cliente, que se relevante a información que estamos dando ettivo principal no Sì.

  
  

### **00:45:06**

  

**Ricardo Forcano Garcia:** queén un objetivo secundario que es ir colectando dados do cliente másor noctivo principal en caso do conflicto voy a priorizar objetivo principal en caso de oportunid a tratar de colectar dados también como objetivo secundario un equilibrio que es queemos que definir en damos esa referencia esa base de conocimiento es skills aentes para gerenciar la conversa No.

**Aurelio Saraiva:** Eh, complementar um ponto aqui só que eh o, por exemplo, esse ponto ele vai e volta na jornada de originação paraa jornada de etapa de consideração e vice vai e volta, tá? Não necessariamente, tá? A gente precisa voltar paraa etapa de consideração, tá? Eu acredito na maioria dos casos, tá? Porque uma vez que a pessoa entra na jornada de de contratação, a gente tem flexibilidade ali, né, do cliente trocar a renda, incluir o novo participante, trocar a garantia, trocar uma série de informações durante a jornada, ele vai e volta dentro dela, tá? O ponto é que para ela começar eu preciso de um mínimo de informação, um mínimo de dado. Por quê? Porque eu preciso, é uma originação já, tá? Então é por que que a gente tá criando essa jornada de essa etapa de consideração?

  
  

### **00:46:22**

  

**Aurelio Saraiva:** Porque eu preciso que o cliente trabalhe com várias possibilidades de de oferta, de estruturação, só que ele não quer dar todos os dados. Eu não consigo gerar uma originação, não consigo bater os motores, eu não consigo seguir com uma série de de regras que a gente tem aqui, tá? Então não necessariamente a gente precisa voltar paraa etapa de consideração, tá? Se o cliente não gostou da proposta, se eu quiser incluir mais alguma informação, tá?

**Ricardo Forcano Garcia:** Si, ese é un poco o pressure testing que estamos facendo da arquitectura de Oriensal precisamente

**Aurelio Saraiva:** Sim.

**Ricardo Forcano Garcia:** non é un pouco rao e agora mesmo o que temos é o lead formar os dados e poder entrar no processo de ord está optimizado para capturar os dados e poder comear pero optimizado enanto a taxa de conversão porque a melhor maneira de convertir o cliente estar pendo dado tras dado tras dado tras dado no forma un poco o que queremos explorar pode haver outra maneira diferente de maximizar a conversão para a entrada ya no proceso de orientação que en lugar de estar pedindo dado tras dado tras dado e comeamos a falar con cliente neces tipo de producto tipo de tasa etì traer más clientes que eventualmente van a dar entrar en la parte de origino. Вот.

  
  

### **00:47:49**

  

**Ricardo Forcano Garcia:** M.

**Fabio Zveibil:** É, talvez a gente meio que polarizou a discussão aqui que é obrigatoriamente sequencial, mas acho que o mundo ideal é ir pedindo os dados pro cliente ao longo do tempo sem ele perceber. que acho que mata um pouco da da do ponto do Lucas lá, de putz, eu eu passei uma fronteira e a partir daqui que eu só coleto dados e se ele mudar de ideia tem que voltar. Acho que poderia ser eh um negócio dinâmico. Vou dar um exemplo, cara. Eu fui na loja da Apple trocar um celular na semana passada e é surreal como o cara fez o processo que você nem percebeu que o cara fez 25 tarefas enquanto ele tava conversando com você sobre eh o não sei o que ali. E aí no meio do processo, p\*\*\*\*, primeiro tem umas coisas chatas, né? Tem que escanear um Qcode para fazer a migração de dados. tem que garantir que o backup tá atualizado. Em algum momento o cara avisou: "Ó, daqui a pouco vai chegar aquela frase chata, hein? Você lembra da sua senha do iCloud? Ninguém lembra da do iCloud. O cara avisou e aí você já tá pensando enquanto você tá fazendo outra, de repente chegou, você botou a senha do iCloud.

  
  

### **00:48:48**

  

**Fabio Zveibil:** Foi um processo tão simples, que você não percebeu que você fez 10 tarefas enquanto você tava fazendo o processo. E eu acho que é isso que a gente deveria eh almejar, né? Porque na etapa de consideração, qual qual que eu vou pegar, qual versão que, no caso, meu meu pai, qual versão que ele vai pegar, eh, se vai precisar de acessório, não vai precisar de acessório, se vai querer o seguro, não vai querer o seguro. No meio do processo, o cara coletou tudo e que precisava em algum momento fal assim, ó, só falta você botar sua senha da iCloud e aí de repente ela aparece como uma maquininha de cartão. Você vai pagar no débito ou no crédito. Caramba, você fica assim, que ninja esse cara, como é que ele fez isso? Entendeu? Essa é a experiência.

**Ricardo Forcano Garcia:** Exato.

**Marcos Masuchi:** É.

**Fabio Zveibil:** É incrível.

**Marcos Masuchi:** E agora se você entrar

**Fabio Zveibil:** E ele coletou dados no

**Ricardo Forcano Garcia:** Exato. Objetivo ideal,

**Fabio Zveibil:** processo.

**Ricardo Forcano Garcia:** no beber no processo de engallamento e de acompañar o cliente na pesquisa. en beber a cocta de for natural para que o cliente de

  
  

### **00:49:44**

  

**Fabio Zveibil:** Isso. Porque aí no final a nossa originação que a gente tá quebrando um processo que muda de plataforma,

**Ricardo Forcano Garcia:** dar

**Fabio Zveibil:** muda de arquitetura, é uma biometria e um comprovante de e o e o documento de identidade, porque o resto já foi feito de forma simples ao longo do do que a gente tá chamando aqui da jornada de de consideração,

**Marcos Masuchi:** Sim.

**Fabio Zveibil:** né?

**Marcos Masuchi:** Aleluia.

**Ricardo Forcano Garcia:** la ver tampoco En realidade tampoco vamos a mudar de plataforma porque o que vamos a facer es desenvolver componentes novos e probemente vamos a teresendo llamados a componentes de estos novos de considera e os de la parte de originado no va una quebra tan grande

**Fabio Zveibil:** É, é. Então, mas é que na outra conversa teve um negócio de eh só em algum momento a gente entra na fábrica, na fabricação do do crédito e para mim,

**Ricardo Forcano Garcia:** Não.

**Fabio Zveibil:** eu volto no ponto do Lucas lá, cara, não tem uma fronteira tão clara, o negócio meio que se mistura, mistura por bem. Nesse caso, eu já sabia qual que o produto que eu queria, só precisava fechar, fazer o trâmite. E no outro você acha que tá tudo bem, mas no final o cliente fala assim: "p\*\*\*, não veja bem, acho que não, não, não sei se eu quero".

  
  

### **00:50:56**

  

**Fabio Zveibil:** E aí volta e na verdade as coisas meio que se, né, se misturam, né, um blur ali, é paralelo.

**Ricardo Forcano Garcia:** noticia con losentes fácil gerenciar iso No, porque no backen precisamos ter os componentes e vamos a ter componentes que temos, no? como proposals, etcétera, e componentes novos de simulação e o que precisamos facer para consideração está claro e logo no fronto, dois, tres diferentes no vamos a poder mudar más fácilmente de un sitio a otro no va estar tan quebrada aornada inclusive o aente na parte de orina tambén vaendid refluxo no va ser lineal como ser o proceso agora mesmo No.

**Marcos Masuchi:** Boa, pessoal. Deixa, deixa eu só continuar aqui para, pra gente fechar que nós, nós já estouramos o tempo, mas acho que mais três minutinhos dá pra gente terminar. Eu, qual que era o último, acho que a última informação aqui eram quais são os capabilities, né? Acho que uma primeira versão de capabilities eh comuns que de alguma forma eles suportam aqueles 12 eh casuísticas que a gente trouxe ali, tá? que acho que responde a tua pergunta, que o Ricardo também já comentou que nós não vamos aqui desenhar jornada a jornada, na verdade nós vamos construir os capabilits que a que suportam n diferentes jornadas aqui, tá?

  
  

### **00:52:17**

  

**Marcos Masuchi:** E aí nessa primeira lista o que que que a gente trouxe nesse material? Então, primeiro, né, eh um capability de identificação progressiva do cliente, né? Você não deu a senha do iCloud quando você entrou na loja. Provavelmente você tradea embora se te pedissem a senha do iCloud quando você entrou na loja. Isso foi durante o processo, eh, o motor multiproduto e multigarantia. Então isso é importante também para suportar esses vai vai voltas de necessidade de produto mais garantia. políticas simplificadas paralelas que vão dar essas bandas diferentes de preço, de condições, eh, memória de de retorno, né, justamente para tratar esse returning, esse lead novo que conecta com que com esse ponto que a gente discutiu aqui sobre em que momento que a gente vai pedir dado para poder voltar e fazer o tracking do cliente. é guard raos de expectativa e sigilo que tem relação com que momento que a gente vai pedir o dado do cliente, qual informação a gente pode compartilhar com ele. Precificação em bandas, eh, com custo baixo, né? Porque senão se a gente vai consultar birô a todo instante, o custo vai ser proibitivo. Eh, um estado persistente, mas ao mesmo tempo mutável, que a gente persiste os dados, mas que é mutável, que pode ter se vai e volta.

  
  

### **00:53:29**

  

**Marcos Masuchi:** A gente já falou bastante sobre isso, conversacional. Eh, esse handoff limpo significa, você vai ter uma consideração do cliente, mas ao mesmo tempo você pode ter n ofertas ali. E no final, é o que a gente falou, né? Eh, a discussão que a gente teve inicial aqui, é uma é uma é uma jornada orientada a descobrir o problema do cliente e não necessariamente é a fechar a proposta naquele instante ali, tá? Então, qual que era o objetivo? Aquela trazer um pouco desses capabilities. E aí, o que eu eu o que que eu penso de de aí, Ricardo, pode fazer o fechamento aí, mas o que eu pensei de próximos passos é a gente começar a funilar um pouco mais.

**Ricardo Forcano Garcia:** Não,

**Marcos Masuchi:** Yeah.

**Ricardo Forcano Garcia:** Pero un segundo sobre este punto porque eh para isto que vos

**Marcos Masuchi:** Vai lá, vai lá.

**Ricardo Forcano Garcia:** comentou eh para mim son conceitos, no? Por exemplo, conversacional multicanal é un conceito, não é una capability concreta, não? E então no se estos conceitos deberíamos aterrizar. Eu entendo que temos bicicamente duas cosas, una skills pelo aente, no skills que o aente va precisar ter dois componentes de arquitectura de sistemas por exemplo para o motor multiproducto e multigarantia entendo que de facto estamos falando essa capacidade de simulação, não?

  
  

### **00:54:48**

  

**Ricardo Forcano Garcia:** como puedo simular con diferentes productos, diferentes garantías e no siificas tambén debería estar incluida, pero un caso claro, vamos a precisar un componente dentro de arquitectura que va a gerenciar a simula de diferentes escenarios con cliente de de garantía, de importe, de prazo, etcétera. es un componente a desenvolver cosa un skill que oyente va precisar ter para gerenciar bien a conversar no como poda idea de que a identificação é progressiva, você não precisa pedir o CPF no primeiro momento, mas como objetivo secundário, como comentou o Fábio, vamos a tratar de ir colectando de forma natural, não intrusiva, não? o no as políticas simplificadas ser parteo tambén un skill no lo no igual estoy simplificando un momento estoy viendo capabilities algunas de van a ser componentes de arquitectura de sistemas otras van a ser skills peloente y sobre esas dos cosas vamos a ter unente que va consultar o skill o lamar a componente dependendo do estado da comers en cada momento sería iso non e simplificando moito. Tratar de concretar estas conceitos que temos aquí en qué skills precisamos desenvolver peloente, qué componentes precisamos desenvolver para la arquitectura por ir aterrizando un poco. No.

**Marcos Masuchi:** Sim, eu só fiquei com uma dúvida aqui para pra gente discutindo também sobre a a então no fundo o que você o que você diz sobre camada de experiência é uma camada de experiência conversacional, por exemplo, pra gente simplificar no WhatsApp, onde o cliente ele vai dialogar com a gente.

  
  

### **00:56:30**

  

**Marcos Masuchi:** É

**Ricardo Forcano Garcia:** Ver un poco igualando conversal first luego veremos si

**Marcos Masuchi:** isso.

**Ricardo Forcano Garcia:** es en WhatsApp en una landing page en un aplicativo de considera queeduc financera considerado cliente igual canal no importante capacid conversa adecuada Não.

**Marcos Masuchi:** Certo. Beleza. Acho que é isso. Então, eh, vamos, acho que a gente vai discutindo em cima desse, desse desse desse documento. Então eu vou eu vou produzir uma versão dois e aí Aurélio Maçã puxar vocês, eu acho que para aprofundar um pouco mais nessa discussão dos e o Thiago também dos capabilities. Eh,

**Ricardo Forcano Garcia:** Tamb Lucas no aterrizamos avisar negocio do cliente

**Marcos Masuchi:** sim. É, eu vou puxar Carol também, ô Ricardo, pra gente falar um pouco da experiência, a gente tentar em paralelo desenhar um pouco dessa experiência mais pensando no front. Eu eu compreendo o que você quis dizer com independência com relação a isso, mas eu acho importante a gente também evoluir nesse

**Ricardo Forcano Garcia:** un poem varias conversas conceptualmente mais ou menos temos uma

**Marcos Masuchi:** lado.

**Ricardo Forcano Garcia:** avisado e eu acho que agora o mellor é tratar de aterrizar se a palabra

**Marcos Masuchi:** Sim,

**Ricardo Forcano Garcia:** correcta no portugués aterrizar aterrizar ya en una

  
  

### **00:57:49**

  

**Marcos Masuchi:** sim.

**Ricardo Forcano Garcia:** arquitectura porqueo nos va audar a entender son los problemas de arquitectura, no? una arquitectura de componentes novos que desenvolver desde ineríes que tenemos que criar paraentes oente varios agentes que podamos precisar no aterrizar en una primera versão de arquitectura de jornada de consideração e podemos ir literando e seguro que temos que mudar coisas e tal vez arquitectura se tr pero para estamos sempre un plano conceptual

**Marcos Masuchi:** fechado. É isso então, pessoal. Obrigado. Vamos interagindo lá. M.

**Ricardo Forcano Garcia:** Solo para cesar o que o que é importante es garantir que que todos combinamos, no todos estamos de acordo enerquitectura nova, no en lugar de tratar de modificar o flexibilizar arquitectura que temos na parte de no combinamos, non? Si alguien no claro fale agora o cal para sempre como se dice estamos combinados agora vamos a facer una primeira versão de arquitectura e vamos a comenzar a tambén eu que un caso para tratar de ser no proceso no lugar de estar discutindo slides vamos a un MVP no un prototipo queemos testar con casos un caso interesante para iso Marcos.

**Marcos Masuchi:** Combinado. Fechado. Beleza.

**Ricardo Forcano Garcia:** Perfeito.

**Marcos Masuchi:** Isso aí. Valeu, pessoal.

**Eduardo Maçan:** Valeu,

**Marcos Masuchi:** Tchau.

**Ricardo Forcano Garcia:** Ciao.

**Luccas Speranzini:** Valeu,

  
  

### **A transcrição foi encerrada após 00:59:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
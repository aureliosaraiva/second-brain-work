# **ð Observações**  

 ago. 4, 2026

## **Pressure Test**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [Pressure Test](https://calendar.google.com/calendar/event?eid=NTJtN2RwazM3M3RiZmE2M2lidjZkM2VmbGsgbWFyY2Vsby5yb2RyaWd1ZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?usp=drive_web&tab=t.tqevg6ouzfhc) 

  
  

### **Resumo**

O grupo debateu a reestruturação dos orquestradores e validou o tratamento de refluxos como funcionalidade essencial.  
  
**Orquestrador e políticas atuais**  
Discussões sobre a complexidade da migração do orquestrador destacaram a necessidade de isenções imediatas. Políticas de crédito carecem de comunicação sistêmica, exigindo análise manual para múltiplas propostas simultâneas.  
  
**Priorização e desenvolvimento técnico**  
Equipes alinharam o uso de Test Driven Development para evoluir casos de uso. A alteração de propostas foi priorizada como cenário inicial devido à menor complexidade.  
  
**Gestão de refluxos operacionais**  
Consenso estabelecido para tratar refluxos como funcionalidades legítimas, não como falhas. A responsabilidade pelas regras de negócio foi atribuída à área de Produto.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Discutir atualizações: Levar os pontos discutidos sobre o mapeamento de refluxos para a conversa com o Ricardo.
  - \[Eduardo Maçan\] Consultar histórico: Entrar em contato com Lucas e Igor para verificar a existência de trabalhos anteriores sobre esteira e orquestração.

  
  

### **Detalhes**

  - **Limitações do Orquestrador Atual**: Aurelio Saraiva argumenta que o orquestrador atual não lida adequadamente com mudanças de produto e que forçar essas alterações não funciona, sendo um processo complexo que, segundo o ponto de vista de Aurelio Saraiva, exigiria migrar toda a estrutura para um novo sistema, o que levaria de dois a três anos. Eduardo Maçan sugere a possibilidade de unificar as esteiras em um fluxo genérico no futuro para permitir um único orquestrador, enquanto Ronaldo Dias e Marcelo Rodrigues (Marcelinho) discutem a viabilidade de implementar isenções de etapas específicas como uma alternativa imediata e factível dentro da estrutura atual.
  - **Composição de Empréstimos em Paralelo**: Eduardo Maçan levanta a possibilidade de permitir que clientes iniciem dois produtos de financiamento simultaneamente, como um para carro e outro para casa. Ronaldo Dias expressa cautela, observando que essa situação é complexa, pois impacta significativamente a renda do cliente e exige políticas robustas, sendo viável apenas para um público com renda muito alta e ativos de menor valor para manter o controle da proporção entre empréstimo e valor do ativo, conhecido como LTV ([00:01:38](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.wc9plac3ysv1)).
  - **Políticas de Crédito e Fluxos de Controle**: Aurelio Saraiva destaca que as políticas atuais não se comunicam entre si, o que dificulta a análise correta quando um cliente possui múltiplas operações em aberto. Ronaldo Dias explica que existem travas nos sistemas, onde o produto de Home Equity e o novo Auto, assim como o antigo, possuem políticas de contrato que detectam propostas rodando em outros produtos, derivando o processo para uma análise manual pela equipe quando necessário ([00:01:38](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.wc9plac3ysv1)).
  - **Implementação do Pressure Test**: Sobre a utilização do pressure test (teste de estresse), Ronaldo Dias esclarece que ele funciona como uma "caixa preta" que demanda a conexão de todos os componentes do orquestrador. Para equilibrar a entrega de valor com a evolução técnica, Ronaldo Dias e Eduardo Maçan concordam que o orquestrador e os casos de uso devem evoluir em conjunto, sugerindo o uso do sistema para Test-Driven Development (TDD) à medida que os fluxos são definidos, em vez de tentar especificação completa de todos os comportamentos antes de iniciar ([00:03:29](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.gorej91v4yef)) ([00:06:43](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.4cl0spyr8g1)).
  - **Priorização de Casos de Uso**: O grupo discute a priorização de cenários para desenvolvimento. Ronaldo Dias e Marcelo Rodrigues (Marcelinho) analisam que a troca de garantia gera muitos refluxos e efeitos colaterais, como a necessidade de refazer vistorias e análises de crédito. Em contraste, a alteração de proposta, que envolve apenas mudanças de valor e prazo, é considerada menos complexa e um caso de uso mais realista para implementar inicialmente, embora o volume de ocorrências ainda não esteja quantificado ([00:04:47](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.i0ep7lq7bxiz)).
  - **Responsabilidade na Definição de Regras de Refluxo**: Aurelio Saraiva, Ronaldo Dias e Eduardo Maçan debatem quem deve definir as regras para os refluxos (reprocessamento de etapas). Aurelio Saraiva enfatiza que a responsabilidade é da área de Produto, pois a engenharia não possui os requisitos de negócio para adivinhar como o sistema deve reagir. Eduardo Maçan menciona ter tentado buscar estudos anteriores sobre esses comportamentos, mas a equipe conclui que não existe uma lista documentada abrangente dessas consequências ([00:06:43](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.4cl0spyr8g1)) ([00:09:44](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.n0immvvegygv)).
  - **Mapeamento de Cenários e Dados Existentes**: Ronaldo Dias explica que, atualmente, as decisões são tratadas de forma assistida, onde pontos como a alteração de dados (por exemplo, tornar-se uma pessoa exposta politicamente, conhecida como PEP, ou mudanças de estado civil) exigem análise de risco e não possuem um mapeamento automatizado de consequências ainda programado. Eduardo Maçan se compromete a verificar com colegas como Decker, Lucas e Igor se existem trabalhos anteriores que possam auxiliar nesse mapeamento ([00:08:38](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.zbehx38pf0mb)).
  - **Mudança de Perspectiva sobre Refluxos**: Marcelo Rodrigues (Marcelinho) comenta inicialmente que refluxos devem ser evitados por representarem retrabalho. Aurelio Saraiva rebate, propondo uma mudança de mentalidade: tratar os refluxos não como bugs ou falhas operacionais, mas como uma funcionalidade (feature) legítima do produto. Ronaldo Dias concorda, observando que, dado que informações críticas são descobertas ao longo da esteira, suportar essas mudanças de fluxo de forma intencional otimiza a experiência do cliente ([00:10:43](https://docs.google.com/document/d/17U43ce3h8ZXN4tn7iqWh_jtAbldTkSC4JkSRBV3F3mw/edit?ouid=108913238464406425154#heading=h.3vofyqp5lkya)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=3ENgsYqoQsfDMvemIbUMDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 4, 2026

## **Pressure Test - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** e o orquestrador vai se virar e vai trocar ali. Cara, isso não funciona não. A arura não funciona e não trabalha com isso, né? E eu vejo que a gente tá sempre com muito medo de falar que a verdade sabe do que cara do assim, cara, isso não funciona, não é não vai voltar pro pro o orquestrador não sabe se virar com isso. Mudança de produto, cara, é começa sobre zero, né?

**Ronaldo Dias:** Acho que dá pra gente explorar são isenções, né?

**Aurelio Saraiva:** É,

**Ronaldo Dias:** Então,

**Aurelio Saraiva:** injeções,

**Ronaldo Dias:** dado que eu já tenho uma promoção,

**Aurelio Saraiva:** claro.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** eu exento de alguns steps. Acho que isso é bem é bem factível da gente implementar, né? Mas de fato é é um workflow diferente, né? Mas o que eu ia trazer talvez para você,

**Eduardo Maçan:** Mas por enquanto,

**Ronaldo Dias:** o que a gente pensou aqui é em explorar em usas.

**Eduardo Maçan:** né?

**Marcelo Rodrigues (Marcelinho):** Não, mas mesmo no definitivo, maçã é diferente,

**Eduardo Maçan:** Não,

**Marcelo Rodrigues (Marcelinho):** é

**Eduardo Maçan:** mas eu dig assim,

  
  

### **00:00:49**

  

**Marcelo Rodrigues (Marcelinho):** considerado.

**Eduardo Maçan:** se no futuro a gente conseguir unificar as duas esteiras,

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** tipo, falar assim, vamos ter um fluxo genérico suficiente,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Eduardo Maçan:** que é o ponto da gente ter um orquestrador só.

**Aurelio Saraiva:** Mas, mas isso é, a gente tá falando que eu teria primeiro que migrar todo estrutura de alta para um novo sistema mesmo e separado,

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** sabe, Marcel? Eh, para depois a gente olhar a similaridade e entender como é que a gente unifica.

**Eduardo Maçan:** não, pois é, pois é.

**Aurelio Saraiva:** Só que a gente tá falando de um negócio daqui a 2, tr anos. Então, é,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Aurelio Saraiva:** é, cara, é complexo, não é tão simples migrar a cheira de homem.

**Eduardo Maçan:** É, também assim, eu acho que é, vamos lá, eh, qual que é o o número de de situações em que isso em que isso é necessário,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** Acum

**Eduardo Maçan:** né? Eu acho que a única que eu penso que é que seja mais necessário é uma composição.

  
  

### **00:01:38**

  

**Eduardo Maçan:** De repente a gente fazer uma eh falar, você pode pegar 10.000 com o seu carro e mais 100.000 com a sua casa e aí vai iniciar dois produtos em paralelo, dois lápis em paralelo. é a partir da da consideração ali de montar um plano na

**Ronaldo Dias:** Mas é complexo que ainda assim acho que tem um n restrito que renda começa a limitar muito,

**Eduardo Maçan:** consideração.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Isso. O comprometimento de

**Ronaldo Dias:** A pessoa rodar com dois financiamentos ao mesmo tempo costuma impactar bastante a renda dela.

**Marcelo Rodrigues (Marcelinho):** renda.

**Ronaldo Dias:** Então teria que ser um público com renda bem alta e talvez com um asset mais barato, né, para poder ter conseguir compor o controle TV,

**Aurelio Saraiva:** É, é fora que fora que as políticas as políticas não se conversam, sabe?

**Ronaldo Dias:** né?

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** Eh, tipo, as políticas não sabe que tá rodando uma outra proposta similar, né? Ou seja, quando a gente faz análise compromete compromete de renda, né? Ele faz análise em cima, considerando que ele tem uma única operação em aberto, né? Eh, o impacto é bem alto, né?

  
  

### **00:02:35**

  

**Aurelio Saraiva:** Então, assim,

**Marcelo Rodrigues (Marcelinho):** E funding, imagina funding,

**Aurelio Saraiva:** eh,

**Ronaldo Dias:** Não,

**Marcelo Rodrigues (Marcelinho):** como é que você faz uma liquidação no no Como é que você faz com funding?

**Aurelio Saraiva:** não, não,

**Ronaldo Dias:** mas acho que dois contratos diferentes.

**Aurelio Saraiva:** aí nesse caso aí é dois produtos disparados separados, né?

**Ronaldo Dias:** né?

**Aurelio Saraiva:** Mas é mais é a análise seguindo em paralelo com dois produtos diferentes, sabe?

**Ronaldo Dias:** Eh, hoje a gente tem trava,

**Aurelio Saraiva:** Os nossos estos nossa conversam.

**Ronaldo Dias:** hoje a gente tem trava em política que verifica se tem operações rodando, se tem,

**Eduardo Maçan:** Так.

**Ronaldo Dias:** ele deriva para uma análise manual. Oh. Essa hoje é o caminho que a gente tem. Então em home isso roda na C análise de crédito.

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** Encontrou proposta rodando em outro produto da Greyzone. E no nosso caso aqui no novo Auto Act, eu imagino que no antigo deve ser igual, é na política de contrato. Política de contrato vê eh operação rodando em mais de um produto e derruba para pra mesa analisar, tá?

**Eduardo Maçan:** Tá, a gente estava tendo uma discussão super rica aqui. que eu só eu fui ver que o Jemini não tava na no metade

  
  

### **00:03:29**

  

**Ronaldo Dias:** Obrigado. Так.

**Eduardo Maçan:** dela no da da fala do Aurélio ali sobre a a separação de Ah, tá, tá bom. Então, assim, dito isso, né, eh, para autos, eh, que a gente vai fazer então pra gente de repente ter uma eh uma proposta de quando a gente testa os esses principais refluxos usando pressure test? que todo mundo quer quer

**Ronaldo Dias:** Eh, a minha sugestão, tá,

**Eduardo Maçan:** saber.

**Ronaldo Dias:** Mação, porque assim, o PR test é caixa preta, então a gente precisa implementar o orquestrador para ele funcionar dessa forma para poder fazer o teste, né? precisa ter todos os componentes ligados. pensando em a gente balancear a nossa necessidade de entregar valor com a evolução aqui do do orquestrador, eu acredito que as coisas têm que andar um pouco em conjunto. Então, por exemplo, a gente agora tem edição de suporte a edição de endereço, ela tá no ponto restrito, não gera refluxo, mas dado que a gente queira expandir isso para poder trocar a qualquer momento, aí o pressury test e o orquestrador faz todo sentido a gente evolui para esse. Por isso que esse eram do dos nossos uses propostos ali. A gente acabou de sair da discussão da alteração da proposta. Eu acho que esse já poderia ser na sequência.

  
  

### **00:04:47**

  

**Ronaldo Dias:** É um outro caso que a gente

**Eduardo Maçan:** Então,

**Ronaldo Dias:** estressa.

**Eduardo Maçan:** alteração da proposta foi a conversa com a Eactor que você estava mencionando.

**Ronaldo Dias:** Sim, mas também tem pro

**Eduardo Maçan:** E aí essa alteração de proposta,

**Ronaldo Dias:** site.

**Eduardo Maçan:** eu acho que já é um é um o case que eu coloquei é mais extremo de você de repente mudar de um produto para outro produto, mas acho que a alteração de proposta é eu acho que é um case muito mais real

**Ronaldo Dias:** Eh, médio. Eu não sei a frequência que vai acontecer, que por enquanto a gente não tem, tá? Não tenho número para para balizar esse. Eu imagino que é comum acontecer, tá? Mas a gente não tem número para evidenciar.

**Marcelo Rodrigues (Marcelinho):** o de de

**Ronaldo Dias:** O o da proposta, na verdade,

**Marcelo Rodrigues (Marcelinho):** proposta.

**Ronaldo Dias:** o de proposta a gente tá trocando só valor e prazo, tá? Não é uma adição mega,

**Marcelo Rodrigues (Marcelinho):** Então, mas para AI pode ser que sim.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** É que eles vão inverter o fluxo lá em AI, né? Eles vão pedir acho que por último e tal,

**Ronaldo Dias:** Aham.

**Eduardo Maçan:** Так.

**Marcelo Rodrigues (Marcelinho):** mas eles já sabem que quando tá num conversacional ali tem alteração de proposta no fim.

  
  

### **00:05:40**

  

**Marcelo Rodrigues (Marcelinho):** A pessoa sempre quer trocar.

**Ronaldo Dias:** Pode ter a qualquer momento, né?

**Marcelo Rodrigues (Marcelinho):** É um alto índice, na verdade, quando chega. Por isso que eles até falaram de inverter isso, só confirmar no final, ao invés de confirmar no início, que nem a gente faz no web.

**Ronaldo Dias:** Eh, então assim, o de proposta ele é um case que, na verdade, ele gera menos side effects. Yes. no geral do que até o da garantia que a gente tava discutindo do endereço, por exemplo, ou do trocar garantia. Trocar garantia estriga muito mais refluxos do que trocar proposta. Eh, a proposta basicamente você precisa rodar política de contrato de novo e ela pode derivar pra mesa. Em resumo, é isso. Se foi pós esse momento, aí você tem que cancelar contrato e tem algumas outras coisas e volta de novo para essas etapas. trocar garantia, aí a gente sai, mexe de novo em isenção de vistoria, eventualmente vistoria, análise da mesa, roda a análise de crédito de novo, muda a proposta, muda o faz um reboliço na operação toda. Então é um us case que estressa muito os elementos, tá?

**Aurelio Saraiva:** O que é que

**Ronaldo Dias:** quando você troca o veículo.

**Eduardo Maçan:** Ja.

  
  

### **00:06:43**

  

**Ronaldo Dias:** Então, a gente tá tentando, minha opinião, é priorizar esses cenários baseado no que a gente tá evoluindo, porque senão eu vou evoluir o orquestrador e não vou pôr em uso imediatamente o que eu tô evoluindo. E dado que a gente tem um desafio grande,

**Eduardo Maçan:** Eu

**Ronaldo Dias:** o capacity limitado, eu queria o o melhor dos mundos é poder fazer essas coisas andarem em conjunto, tá? Então eu não faria, tipo, vou resolver toda a orquestração com todos os usas possíveis sem eu conseguir pôr em uso toda essa orquestração que eu tô desperdiçando a locação,

**Eduardo Maçan:** concordo.

**Ronaldo Dias:** sabe?

**Aurelio Saraiva:** É o que vai falhar o resultado também, né? Porque a hora que eu colocar realmente profissão,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** eh, não seamente falou bem diferente,

**Ronaldo Dias:** pode ser que eu descobri algo diferente,

**Aurelio Saraiva:** na verdade.

**Ronaldo Dias:** né?

**Eduardo Maçan:** É, é o que eu tava comentando da gente usar ele para fazer TDD, né? a gente, mas eh eu concordo que desenhar todos o a gente não tem especificação completa de todos os comportamentos ainda. E aí isso joga para aquela pergunta que o Mazuk tava insistindo pra gente levar ali quando que a gente, tipo, cadê a lista de de refluxos pra gente garantir que pelo menos os os principais, aqueles mapeados a gente eh vai conseguir cobrir?

  
  

### **00:07:56**

  

**Eduardo Maçan:** quando que a gente vai ter o o pressure test funcionando para para aqueles refluxos, pra gente poder dar uma data eh final para esse quarto bloquinho ali

**Aurelio Saraiva:** Ah, devolve,

**Ronaldo Dias:** Tá,

**Aurelio Saraiva:** devolve isso pro pro Maçu.

**Eduardo Maçan:** da

**Aurelio Saraiva:** Fala assim, ó, cara, produto tem que trazer. Se o produto,

**Ronaldo Dias:** produto tem que trazer meus fluxos,

**Aurelio Saraiva:** se produto,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** se,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Aurelio Saraiva:** se o produto não trouxer o refluxo,

**Ronaldo Dias:** Não é engenharia eu que tenho quear.

**Aurelio Saraiva:** cara, não tem como engenharia adivinhar.

**Eduardo Maçan:** então.

**Aurelio Saraiva:** Hã,

**Eduardo Maçan:** Pois é,

**Aurelio Saraiva:** assim, eh,

**Eduardo Maçan:** mas é não,

**Aurelio Saraiva:** cara, delega a responsabilidade aí,

**Eduardo Maçan:** eu sei, mas eu já eu falei isso para ele também e falei:

**Aurelio Saraiva:** cara.

**Eduardo Maçan:** "Ó, eh, ele falou: "Esse a gente já fez esse tipo de estudo?" É aí que eu vim perguntar, a gente já fez, a gente já tem isso, vocês

  
  

### **00:08:38**

  

**Ronaldo Dias:** só para decisões assistidas,

**Eduardo Maçan:** viram?

**Ronaldo Dias:** tá? Eh, tanto que o que a gente tava discutindo de veículo foi o que deveria acontecer quando muda o veículo, o que tem que acontecer quando muda operação, a gente tá discutindo agora entre a gente ali na nas discussões. Envolve risco, envolve uma série de coisas, design, porque dependendo do caminho que a gente escolhe de fallback, eh, muda um pouco a experiência do cliente. Então, Eh, são pontos estão sendo discutidos agora, tá? Então, acredito que não tem. Tempa decisão assistida. Tá

**Eduardo Maçan:** Tá, tá bom. Eh,

**Ronaldo Dias:** maçando.

**Eduardo Maçan:** eu não quero gastar mais do que meia hora que a gente alocou aqui. Eh, vou ver como é que de repente eu trago essa eh essa atualização e esses pontos ali na na discussão com com o Ricardo e depois eu volto com Mazuk também para Mas eu acho que vale. Eu mandei pro Decker, eh, vou mandar pro Lucas também e pro Igor, que tava lá na época, para ver se se existia algum algum trabalho feito no passado que que pudesse apoiar a gente nisso. Senão aí é o negócio é exatamente que o Aurélio falou,

**Ronaldo Dias:** Tá.

  
  

### **00:09:44**

  

**Eduardo Maçan:** cara. Produto tem que me

**Ronaldo Dias:** É o que tem, maçã,

**Eduardo Maçan:** dizer.

**Ronaldo Dias:** para dizer que não tem nada, tá? Eh, quando a gente falou de priorização da iniciativa de edição de dados, eu fiz um mapeamento de tudo que existe hoje de preenchimento de dados na esteira que poderia ser editado. Isso existe, mas não existe a consequência de editar. Vamos se eu não mapei, tá? Mas o

**Eduardo Maçan:** Consequência digita que você significa, que você quer dizer,

**Ronaldo Dias:** a

**Eduardo Maçan:** significa a o que que a gente deveria programar o orquestrador para fazer quando o usuário fizesse tal

**Ronaldo Dias:** Exato,

**Eduardo Maçan:** coisa.

**Ronaldo Dias:** exato. Por exemplo, troquei eh informei que eu sou PEP, falei que não era, virei PEP. Eu sou politicamente exposta. Que que que que precisa rodar depois disso? Dependendo do ponto que eu tô, eu envolve risco. A gente tem que conversar com risco, entender. Não sei nem se pode acontecer, tá? Mas se isso muda em algum ponto texteiro ali, a gente descobriu que a pessoa é

**Eduardo Maçan:** É, não é,

**Ronaldo Dias:** PEP.

**Eduardo Maçan:** não é você que tava falando que a pessoa diz no em home, ela chega no final fala: "Ah, tem uma coisa, sou casado".

  
  

### **00:10:43**

  

**Ronaldo Dias:** Sou casado. Exato. E às vezes acontece de do cuge.

**Eduardo Maçan:** Vai

**Ronaldo Dias:** A pessoa queria assinar, fazer todo o processo sem avisar o cônjuge. Já era drop porque não, eu quero fazer o empréstimo,

**Eduardo Maçan:** Да.

**Ronaldo Dias:** mas eu não quero que minha esposa saiba, sabe? É

**Marcelo Rodrigues (Marcelinho):** É, e tem inclusive até a minha leitura sobre isso é que refluxo é caso de exceção. A gente deveria evitar o máximo porque é um retrabalho.

**Ronaldo Dias:** isso.

**Marcelo Rodrigues (Marcelinho):** Então, se a gente tiver um início de esteira que tem ali pegando na mão do usuário, a gente tem uma queda de refluxo. Refluxo é secundário, não é um fluxo principal, né, que a gente precisaria se

**Aurelio Saraiva:** É, mas a isso a gente tá querendo mudar,

**Marcelo Rodrigues (Marcelinho):** preocupar.

**Aurelio Saraiva:** tá, Marcelinha? Assim, eh, a gente tá mudando o discurso do problema do refluxo como um problema operacional, um problema de secundário, tá? para que ele seja, cara,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** ele é parte do produto nosso.

  
  

### **00:11:31**

  

**Aurelio Saraiva:** A gente deveria suportar o GFuxo e e a gente deveria aceitar ele eh eh como feature, né, e não como um problema da nossa experiência ou um problema do do workflow, tá?

**Marcelo Rodrigues (Marcelinho):** Tipo a mudança do usuário,

**Aurelio Saraiva:** Então eh é isso,

**Marcelo Rodrigues (Marcelinho):** né? uma mudança do pediato.

**Aurelio Saraiva:** sabe? Então assim, a gente sabe que o refluxo ele vai acontecer em qualquer em várias situações, sabe? Eh, só que a gente sempre tem uma pegada de até então, né, de que, cara, refluxo é um bug do esteira, só que não, a gente não quer tratar isso como, cara, não é um bug, é uma fit, cara. Eu preciso suportar ali porque o cliente tem muita de ideia, o cliente coloca outros dados, né? E e a gente precisa padronizar isso, né? E não ser tão linear,

**Ronaldo Dias:** a é a gente posterga algumas checagens,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** a gente faz isso de forma intencional até por uma otimização, né? Então, sei lá, eu vou ter certeza do débito do veículo lá do IQ eventualmente no fim da esteira. Eh, o exemplo do cônjuge ali que eu falei,

**Aurelio Saraiva:** M.

**Ronaldo Dias:** a gente descobre um cônjuge mais avançado na esteira, porque é na hora que a gente perde uma certidão de nascimento pra pessoa e aí ela não tem mais ela entrega de casamento. Ou a gente vê na matrícula, na hora que a pessoa manda matrícula, falou: "Ô, tem uma outra pessoa aqui na na matrícula. Quem é essa pessoa? É minha esposa." Aí você descobre um como já acontece. Então, eh, acho que é inerente do produto. A gente tem que tratar com feature mesmo.

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Ronaldo Dias:** Mas boa, gente,

**Aurelio Saraiva:** Fechou, gente. Preciso ir almoçar.

**Ronaldo Dias:** também.

**Eduardo Maçan:** M.

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver pessoal.

**Ronaldo Dias:** Valeu. Falou.

**Aurelio Saraiva:** Так.

**Ronaldo Dias:** M.

  
  

### **A transcrição foi encerrada após 00:13:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
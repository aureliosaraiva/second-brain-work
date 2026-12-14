# **ð Observações**  

 set. 21, 2026

## **Estrutura Rentals**

convidado [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Estrutura Rentals](https://calendar.google.com/calendar/event?eid=NjBmNm84bXY1dWl1dThqdnZzMmszNHV1c2ogdGh5YWdvLm5lbWV0aEBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?usp=drive_web&tab=t.1jxzf0duxdt3) 

  
  

### **Resumo**

Revisão do fluxo de locação com planejamento para nova esteira via orquestrador e expansão de contratos  
  
**Fluxo de Originação e Análise**  
Apresentação do escopo de locação detalhando a captação de leads e a análise de perfil com consulta a bases de dados.  
  
**Volume de Contratos e Arquitetura**  
Discussão sobre o volume mensal de 200 a 300 contratos e identificação das necessidades de ajustes na arquitetura da plataforma.  
  
**Proposta de Nova Esteira**  
Proposta de construção de esteira do zero utilizando orquestrador central para suportar fluxos maleáveis para diferentes parceiros.

  
  

### **Decisões**

## **Alinhada**

  - **Construção de esteira via orquestrador** Ficou acordado estruturar a nova esteira de originação utilizando um orquestrador para desenhar o fluxo ideal de negócios em vez de aplicar remendos.
  - **Flexibilização de fluxos para parceiros** Foi acordado que o orquestrador permitirá controlar fluxos maleáveis para que diferentes parceiros escolham sua forma de integração.

  
  

### **Próximas etapas**

  - \[Thyago Ranzula Nemeth\] Desenhar fluxo ideal: Mapear o processo de negócio em BPMN visando a escalabilidade e a integração com novas imobiliárias. Definir as etapas flexíveis de originação para atender diferentes requisitos de parceiros.
  - \[Thyago Ranzula Nemeth\] Estudar orquestrador: Investigar a implementação de esteiras utilizando o orquestrador para integrar os componentes de plataforma. Estruturar a nova jornada baseada na visão de negócio definida.
  - \[Aurelio Saraiva\] Indicar contatos: Orientar sobre os pontos de contato responsáveis pelo orquestrador para viabilizar a implementação técnica.

  
  

### **Detalhes**

  - **Início do Fluxo de Originação e Parcerias**: A pessoa participante Thyago Ranzula Nemeth apresentou o escopo inicial das integrações e o fluxo de originação de locação (Rentals), que se inicia com a imobiliária gerando os dados dos proponentes ([00:03:41](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.yiaat3kcbz38)). A pessoa participante Aurelio Saraiva solicitou uma visão em alto nível da jornada completa do cliente antes de entrar nos sistemas ([00:01:05](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.4823068uvwic)). Thyago Ranzula Nemeth explicou que a captação de leads não é feita por uma equipe especializada, ocorrendo de duas formas: diretamente pelo parceiro via interface de programação de aplicações (API) ou através de um formulário preenchido no portal do parceiro ([00:03:41](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.yiaat3kcbz38)).
  - **Análise de Perfil e Potencial de Locação**: Após a recepção dos dados, realiza-se a análise de perfil de todos os proponentes, consultando bases como Serpro, Serasa e BVS para presunção de renda ([00:05:23](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.3diz4gcplq6)). A pessoa participante Thyago Ranzula Nemeth esclareceu que os resultados possíveis são aprovado, rejeitado ou zona cinzenta, sendo que esta última não representa rejeição de crédito, mas sim a soma das rendas dos proponentes para calcular o potencial de locação ([00:06:26](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.gdw9m0f2fcyp)). O consenso estabelecido é que um lead só é integralmente rejeitado se todos os proponentes forem rejeitados; caso pelo menos um seja aprovado, o processo avança para a fase de pré-aprovação ([00:07:24](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.v27kdolh5hjs)).
  - **Análise de Renda, Envio de Documentos e Seleção de Planos**: Na etapa pré-aprovada, os comprovantes de renda são solicitados por meio da tela do portal do parceiro e analisados por uma equipe específica. A pessoa participante Thyago Ranzula Nemeth mencionou que o portal atual de apoio possui limitações críticas de segurança, pois possui autenticação via OpenID Connect mas carece de autorização granular, permitindo que qualquer pessoa com login ativo na Acreditas acesse a página ([00:08:43](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.po3ld2ldeouy)) ([00:11:08](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.1a6jt42wai30)). Adicionalmente, ocorre a etapa obrigatória de seleção de plano, onde a imobiliária escolhe o tipo de plano padrão ou especializado aplicável ao contrato do cliente ([00:11:08](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.1a6jt42wai30)).
  - **Análise Antifraude, Biometria e Validação de Tribunais de Justiça**: Na fase antifraude, duas verificações ocorrem em paralelo: a biometria do cliente e a consulta aos tribunais de justiça ([00:12:18](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.lf11jkesav1o)). A pessoa participante Thyago Ranzula Nemeth detalhou que a biometria é acionada via Crivo e Serasa, enviando um link por WhatsApp e um código por mensagem curta para o cliente realizar o processo no sistema Recupera ([00:13:38](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.g9sjql8fvb37)). Simultaneamente, os tribunais de justiça são consultados; se houver processos relevantes como histórico de despejo, o caso é direcionado para análise manual da mesa de formalização, enquanto rejeições na biometria ocorrem estritamente por suspeita de fraude ([00:14:53](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.qlynlw6p9oqt)).
  - **Assinatura de Contrato e Gestão de Cobrança**: A assinatura do contrato é realizada temporariamente por meio de um modelo integrado via Make e ferramentas de automação, aguardando o recebimento de webhooks de confirmação. A pessoa participante Thyago Ranzula Nemeth explicou que o processo de cobrança e repasse funciona de forma similar a um seguro, onde a imobiliária pode solicitar o desembolso caso o inquilino inadimpla, permitindo que a equipe de cobrança do Recupera execute a cobrança do cliente acrescida de juros e multas ([00:19:05](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.agru7za8h30e)).
  - **Volume de Contratos e Visão Geral da Jornada**: A pessoa participante Thyago Ranzula Nemeth informou que o volume de contratos finalizados no último mês ficou entre 200 e 300, tendo sofrido queda devido a alterações em parceria anterior, com expectativa de atingir de 500 a 700 contratos mensais com a nova parceria com a Lado Bom. A pessoa participante Aurelio Saraiva concluiu que o contato direto com o cliente ocorre apenas na biometria e assinatura durante a originação, e integralmente na fase de cobrança, sendo o restante da jornada intermediado pela imobiliária ([00:22:06](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.1rfirf666flx)).
  - **Ajustes Necessários na Arquitetura da Plataforma**: A pessoa participante Aurelio Saraiva analisou os componentes necessários para suportar Rentals em outras plataformas, apontando que o gerenciamento de ativos exigirá uma nova chave de duplicação por ausência de matrícula, a biometria utilizará a mesma página com senha de uso único, e a cobrança deverá ser tratada via serviços e operações em vez do módulo restrito de coleções ([00:23:17](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.5x8j0fvdddzb)). Aurelio Saraiva determinou que a parte de contratos será o componente que exigirá maior volume de alterações estruturais para suportar o fluxo ([00:25:24](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.921hs6umw2md)).
  - **Proposta de Construção de uma Nova Esteira com Orquestrador**: A pessoa participante Aurelio Saraiva argumentou contra a aplicação de remendos no fluxo atual e propôs a construção de uma esteira do zero utilizando um orquestrador central para gerenciar os componentes de localização e pessoas ([00:26:27](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.o2u716r3me6f)). A pessoa participante Thyago Ranzula Nemeth questionou sobre diretrizes de documentação, ao que Aurelio Saraiva respondeu que a modelagem deve focar inicialmente no nível de negócio e no fluxo ideal para otimizar a escala, antes de detalhar os componentes técnicos de plataforma ([00:27:17](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.y1r5lo4z9vi4)).
  - **Flexibilidade de Fluxos para Diferentes Parceiros**: A pessoa participante Thyago Ranzula Nemeth levantou a necessidade de suportar fluxos maleáveis para atender diferentes parceiros, como a central de imobiliárias Lado Bom e a imobiliária direta Vila Rica, que possuem jornadas distintas ([00:28:13](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.szd118w5nnn9)). A pessoa participante Aurelio Saraiva confirmou que o orquestrador pode gerenciar essa flexibilidade, permitindo ditar a ordem dinâmica das etapas de biometria, documentoscopia e análise antifraude conforme a escolha acordada com o parceiro no início da integração ([00:29:07](https://docs.google.com/document/d/170FhlfSrZpxYj5SXfgoQUYVJ5mPKQJJGR4zVjmtcPXs/edit?ouid=108913238464406425154#heading=h.xkvxina484be)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=pLZaeUSAo7CSMz8-ZjsxDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 21, 2026

## **Estrutura Rentals - Transcrição**

### **00:00:01**

  

**Thyago Ranzula Nemeth:** Bora lá aproveitar esses 30 minutinhos. Bom,

**Aurelio Saraiva:** О.

**Thyago Ranzula Nemeth:** basicamente o que que eu puxei aqui foi o que que eu sei que a que que o Ventos utiliza, que o Ventos faz, mas que eu sei que tem um um produto interno aqui, uma uma PI de plataforma interna aqui, a gente não usa devido algumas circunstâncias, né?

**Aurelio Saraiva:** Угу.

**Thyago Ranzula Nemeth:** A primeira seria é a questão do cart experience. Então, a gente tem integração com quat experience, quer dizer, a gente precisa ter uma integração com quat experience que hoje não tem. Eh, isso não é uma dependência de crialáp nem nada, mas a gente tá tentando migrar para lá, só que tá bem devagarzinho por causa de umas demandas de motores lá que tá bem difícil com eles. Mas esse seria o primeiro aí que a gente já até começou, né? Mas tá bem devagarzinho. Eh, e essa primeira coisa que a gente faz, né, análise de crédito, é todos esses pontos.

  
  

### **00:01:05**

  

**Thyago Ranzula Nemeth:** Eu soube também que tem um produto cross de análise de crédito, não sei se você sabe de algo do tipo. Eh, mas a gente também faz eh faz essa parte de a pessoa mandar documento pra gente poder analisar a renda.

**Aurelio Saraiva:** M.

**Thyago Ranzula Nemeth:** Eh, e aí meio que a gente fecha essa parte aí de análise de perfil, análise do lead aí e análise de crédito.

**Aurelio Saraiva:** Tá. O, eh, eu queria um pouquinho um pouco mais mais um pouco mais alto nível assim, sabe?

**Thyago Ranzula Nemeth:** Tá,

**Aurelio Saraiva:** Eh, queria ver como é que funciona a vestir assim primeiro como é que eh como que da onde que vem o cliente de rent,

**Thyago Ranzula Nemeth:** tá bom.

**Aurelio Saraiva:** sabe?

**Thyago Ranzula Nemeth:** Tá.

**Aurelio Saraiva:** Que que o que que acontece quando alguém quer a um lead ou coisas assim?

**Thyago Ranzula Nemeth:** Tá.

**Aurelio Saraiva:** E aí por por onde que isso passa até fechar, sabe? Mas não em termos de sistema. Eu quero saber do tipo, cara,

**Thyago Ranzula Nemeth:** Entendi.

**Aurelio Saraiva:** eh, cliente tem que mandar documento, como que ele manda documento?

  
  

### **00:02:06**

  

**Thyago Ranzula Nemeth:** Entendi.

**Aurelio Saraiva:** Cliente tem que assinar contrato, como que ele assina?

**Thyago Ranzula Nemeth:** Entendi.

**Aurelio Saraiva:** Cliente tem que fazer biometria, como que ele faz, né? Tem uma jornada, tem uma, sabe? Eh, queria um pouquinho mais alto nível assim para entender a jornada completa, né?

**Thyago Ranzula Nemeth:** Tá bom.

**Aurelio Saraiva:** Até antes mesmo de entrar em sistema, né? Que eu acho que depois a gente encaixa as coisas,

**Thyago Ranzula Nemeth:** Não.

**Aurelio Saraiva:** né?

**Thyago Ranzula Nemeth:** Perfeito. Vou falando então o seguinte.

**Aurelio Saraiva:** Você você consegue

**Thyago Ranzula Nemeth:** Primeiramente a gente recebe os clientes,

**Aurelio Saraiva:** desenhar?

**Thyago Ranzula Nemeth:** tá? Calma aí. Vou vou vou criar um, vou falar um

**Aurelio Saraiva:** Parece ser o Mircal, né?

**Thyago Ranzula Nemeth:** calma aí só um segundo. Meu desceu para acabar a bateria. Ah. Yeah.

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** Pilar aqui, tá? Vou ter que só vou entrar porque eu esqueci de habilitar compartil de tela aqui quando ficando tá já volto.

  
  

### **00:03:41**

  

**Aurelio Saraiva:** Ah,

**Thyago Ranzula Nemeth:** Só um segundo.

**Thyago Ranzula Nemeth:** Opa, já tá aqui agora. Consegue ver?

**Aurelio Saraiva:** Sì. Mhm.

**Thyago Ranzula Nemeth:** Bom, eh, o início do fluxo começa por onde? Começa pela imobiliária, tá? Então, a imobiliária que vai gerar vai gerar o nosso link, tá? de cin então. Meu Deus do céu. Opa, faz, eu acho que faz tempo que eu não uso daqui. O lob é o dados dos proponentes. Vamos chamar proponente, tá? Depois disso, quais são os processos que acontecem? Eh, não, a gente não tem, a gente nós mesmos fazemos a originação de lei, então não tem uma equipe especializada para isso, tá bom?

**Aurelio Saraiva:** Tá, isso não chega VIP e não chega a um formulário. Você sabe isso como?

**Thyago Ranzula Nemeth:** É, a gente recebe vi um farm que a gente mesmo criou na no lá no portal e eh lá no portal do parceiro.

**Aurelio Saraiva:** Ah, tá. Então havia um portal interno nosso que a pessoa a imobiliária preenche os dados, né?

  
  

### **00:05:23**

  

**Thyago Ranzula Nemeth:** Isso hoje é assim e antigamente era via parceiro e também vai começar a

**Aurelio Saraiva:** Uhum.

**Thyago Ranzula Nemeth:** vir em em um parceiro. Então tem dois jeitos de chegar. Tem via diretamente do parceiro via API e tem como criar o nosso pelo portal do parceiro. São esses dois jeitos,

**Aurelio Saraiva:** Ok.

**Thyago Ranzula Nemeth:** tá bom? Chegou aqui, ele vai fazer o quê? Análise de perfil. Todos os é todos o todos o os todos os proponentes. Só que o que que tem aqui dentro? É importante eu colocar aqui que fica eh fica entendendo que não é só a parte da renda. Que que a gente que que a gente consulta aqui? A gente consulta Serpro, eh a gente consulta Serasa, a gente consulta que mais?

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** BVE. É isso, a BVS, né? Não sei se a BVS hoje, mas a gente consulta a renda, né? Para fazer eh a presunção da renda.

  
  

### **00:06:26**

  

**Thyago Ranzula Nemeth:** Então é isso que a gente faz aqui dentro aqui para consultar. Dito isso, a gente tem o resultado ali da pessoa, se ela é aprovada,

**Aurelio Saraiva:** Угу.

**Thyago Ranzula Nemeth:** rejeitada ou gray on. Um mono importante aqui é que a gente não rejeita eh eh a a gray zone dessa parte aqui não é uma gray zone que a gente considera como grayzone de crédito. Por quê? Como tão como é mais como é é mais é mais de um é mais de um proponente, a gente tem que somar as sendas depois. para ver qual que é o que a gente chama de potencial de locação, que é o percentual baseado nas somas nas eh baseado nas somas das cendas. Com isso, a gente fala, ó, essa pessoa vai poder alugar até tanto, a pessoa vai poder vai alugar até X ou Y. Eh, mas como a gente sabe que virus não são tão confiáveis, né? Às vezes a gente ganha 10.000 1 e o BR fala fala que a gente ganha seis.

  
  

### **00:07:24**

  

**Thyago Ranzula Nemeth:** A gente pode habilitar a gente de a pessoa falar: "Ó, eh, eu quero pegar mais, eu quero pegar um novo com valor maior". Aí não, a gente manda ele lá paraa análise da renda, né? De de análise de renda. Então aqui são todas as componentes e aqui tem um umas tem três tem três possibilidades, né? Então, o primeiro é acabou a vida, ele foi ele foi rejeitado. Só que o ponto importante, tá?

**Aurelio Saraiva:** Mhm.

**Thyago Ranzula Nemeth:** Não é porque a gente rejeitou uma pessoa que o leite inteiro vai ser rejeitado. Então aqui ele só vai ser rejeitado mesmo se todos forem rejeitados.

**Aurelio Saraiva:** Так.

**Thyago Ranzula Nemeth:** Mas se ao menos uma pessoa for aprovada, ela tem um potencial mínimo ali de tentar alugar o módulo. Então agora são duas fases aqui na aqui paraa frente. Eh, jogar para cá aprovado. Vou chamar de pré-aprovado, tá? Para ficar mais fácil. Então da da é das duas uma, né?

  
  

### **00:08:43**

  

**Thyago Ranzula Nemeth:** Ou ele vai ser das três ou uma, né? O provado Gone ou todos são rejeitados. Até colocar um aqui que é melhor. Aqui é zone. Beleza. Então a gente chegou aqui nessa parte. Eu vou focar na gordina agora porque aqui o que que acontece? A gente vai pegar, a gente vai pedir o quê? a senda das pessoas via a própria tela do é do portal do

**Aurelio Saraiva:** Угу.

**Thyago Ranzula Nemeth:** parceiro docs de comprovar. Inisso a gente manda pro pessoal fazer análise, né? Então a gente a gente apresenta isso num portal que que eu quero matar um dia, tá? Aé chama se chama apoio, que é uma tristeza lá. Eu tenho até medo dele lá de como funciona,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** porque a gente nem tem o controle de a gente tem a gente tem a a a autenticação via OCD, ó, é ODC, desculpa, não é, eu nunca lembro meu nome.

  
  

### **00:10:07**

  

**Thyago Ranzula Nemeth:** Eh, a gente tem autenticação com isso, só que a gente não tem eh autorização, ou seja, qualquer um que tenha login da Acreditas eh ativo consegue acessar aquela página. E como gente não conseguiu dar prioridade para isso, eh,

**Aurelio Saraiva:** Esse esse doc,

**Thyago Ranzula Nemeth:** e aqui que

**Aurelio Saraiva:** esse doc de comprovante, ele é ele é solicitado como a gente liga pro cliente.

**Thyago Ranzula Nemeth:** não não na tela mesmo.

**Aurelio Saraiva:** Ah, tá. Mas na tela, tá?

**Thyago Ranzula Nemeth:** Na tela lá do portal do parceiro a gente tem um abl.

**Aurelio Saraiva:** Ah, tá. Mas ela não falta o parceiro, é o parceiro que manda os documentos, não é o cliente,

**Thyago Ranzula Nemeth:** Isso, isso, isso. Ah,

**Aurelio Saraiva:** tá?

**Thyago Ranzula Nemeth:** aí e aí um ponto interessante. Nesse caso, a gente realmente solicita pela imobiliária, mas quando chegar na biometria, não. Na biometria é direta com cliente.

**Aurelio Saraiva:** Tá, entendi.

**Thyago Ranzula Nemeth:** E aqui mesma coisa, a gente vai ter um uma um uma decisão que vai decidir se ele vai ser rejeitado ou se vai se ele vai ser aprovado.

  
  

### **00:11:08**

  

**Thyago Ranzula Nemeth:** Isso, isso, isso baseado simplesmente em renda ou em renda, né? Tem umas situações onde o pessoal de análise de renda pode pegar alguma coisa de fraude e eles mesmos poderem rejeitar, mas aí é uma ação manual, não é algo não é algo automático. OK? Ele foi pré-aprovado. Qual que é o próximo passo aqui? Eh, existe uma etapa ali, eh, uma etapa que é obrigatória, mas não é não tem uma decisão de rejeição, algo que a gente chama de seleção de plano, mas é bom informar aqui, né, que ele seleciona qual tipo de plano ele vai querer pro, como fala, por eh pro contrato dele, né? Mas é só uma seleçãozinha, não tem nada de Ah, ele passevado, rejeitado. Por que que por que que é é que isso é que isso é é importante? Porque dependendo eh dependendo da imobiliária, ele tem certos planos que a imobiliária consegue fornecer ao cliente. Então meio que a gente tem um conjunto de planos padrões, mas tem mas tem uns planos mais especializados por cada imobiliária.

  
  

### **00:12:18**

  

**Thyago Ranzula Nemeth:** Eh, e aí esse plano mais eh interessante de certa forma pode aparecer pro cliente, quer dizer, paraa imobiliária por causa daquele cliente, né? É uma segrinha, uma mais aí,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** mas não tem nada demais. E aí chegamos na parte de antifraude. Colocar bem grandão aqui. Aí depois eu divido. Vou chamar de antifraudde porque que ele faz ele faz várias coisas em seguida. Aí não voltou. Eh, que que ele faz? Primeiramente, ele faz duas coisas em paralelo, tá? E nem e isso nem afeta a decisão em si. que é só duas coisas para ela para adiantar uma outra parte eh em seguida que é a parte mais certinha que é TJ que a gente faz análise de de é de tribunal de justiça. Então a primeira coisa que a gente faz aqui é a famosa bimetria. Mas o que que essa bometria tem de diferente do que a gente tem aqui na Creditus?

  
  

### **00:13:38**

  

**Thyago Ranzula Nemeth:** A gente tava conversando com o pessoal lá de Trust, né? E eles explicaram que hoje a gente tem um fluxo que é o acho que é o OTP, se eu não me engano, que realiza a abometria e a documentação e é isso que a gente precisa hoje. Hoje o nosso processo faz duas coisas ao mesmo tempo dentro do sistema do recupera que o cliente acessa.

**Aurelio Saraiva:** M.

**Thyago Ranzula Nemeth:** Então o que então o que que vai acontecer no no na na vida real ali? A gente chama o Crivo, o Crivo chama o Seraza,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** o Cerasa retorna com um link e um e um código. Isso. A gente manda o link eh pro WhatsApp da pessoa e o código ela recebe via SMS, se eu não estou enganado. Eh, e aí ela faz o processo de biometria no próprio sistema do recupero. Tá tudo certo?

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** Eh, e enquanto isso, o que que tá acontecendo ao mesmo tempo, só que não vai ser decidido nada agora e a gente tá consultando os TJs como texos, como são muitos, muitas consultas de virus de processo do TJ Demora, a gente conseguiu, a gente fez um esquema onde o quê?

  
  

### **00:14:53**

  

**Thyago Ranzula Nemeth:** Eh, o crio consulta os TJ e procura processos de de tipos X lá. Tem vários tipos lá que são importantes,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** tem outros que não são e a gente desconsidera. Se a pessoa não tiver nenhum TJ, cara, na hora que ele chegar e tentar validar a questão do TJ depois de fazer a biometria, cara, ele vai ser provado direto. Mas se ele tiver, a gente aguarda a biometria finalizar. Ou seja, eh, eu vou vazer o desenho aqui ainda. Ou seja, a biometria termina, deu certo a a biometria, a gente chega no TJ e valida se eh tem TJ ativa ali para fazer análise e algo do tipo. Eh, tá bom, já vai, vai lá. Eh, e aí, se não tiver nenhum aprovado, se tiver algum TJ com problema,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** se porque a gente não rejeita direto aqui no TJ, tá? a gente passa pela mesa. Então, se tiver algum TJ relevante, a gente avisa o pessoal de formalização via PF.

  
  

### **00:15:58**

  

**Thyago Ranzula Nemeth:** Então, o que que acontece aqui é eh eu tenho uma decisão aqui, né, da biometria e aí tem uma situação que vai ser rejeitadas aqui é um rejeitado rejeitar todos, tá? por causa de de fraude, porque o único único jeito da pessoa ser rejeitado da endometria é por causa de fraude. Então, eh ter a opção dele ser rejeitado, tem pendência, só que pendência ela volta ao ao padrão. Então eu vou colocar, vou colocar aqui pendo, pro fluxo novamente de vazia a a biometria e nada mais é do que uma retentativa. O processo não conseguiu identificar que é uma fraude ou se é autêntico.

**Aurelio Saraiva:** Ah.

**Thyago Ranzula Nemeth:** Então aqui é pendência até colocar aqui um uma setinha, colocar assim. Beleza? E claro, ele foi aprovado. Se ele foi aprovado, chega aqui, verifica se eh se dos CJs que foi consultados anteriormente se tem, né? Então, vecj, OK? Ã, depois disso a gente tem o quê? Eh, ah, é, ele vai verificar se tem relevante ou não.

  
  

### **00:17:40**

  

**Thyago Ranzula Nemeth:** E aí formalização vai analisar. Então, aqui são primeiro uma decisão é que é se ele vai ser aprovado ou se ele vai paraa mesa lá de informalização. Então, eh, vou jogar um para cá. E aqui é o LD aprovado. Só é aprovado. Pronto para contrato. E aqui é análise anual de TJ. Aqui ele pode muito bem voltar para cá, né? Ele pode vir direto aqui para direto para cá ou ele pode muito bem ser avaliado que tem um problema de despejo. Ele já foi despejado, por exemplo, que gosta muito de usar isso com exemplo e ser diretamente rejeitado. E aí sim a gente tem o quê? o contrato, então a assinatura do contrato e esse é o fluxo de originação, tá?

**Aurelio Saraiva:** Uhum. O contrato.

**Thyago Ranzula Nemeth:** Aí eh,

**Aurelio Saraiva:** Como é? Como que o cliente tá ass contrato?

**Thyago Ranzula Nemeth:** via click a gente tem um um template, né?

**Aurelio Saraiva:** Uhum.

  
  

### **00:19:05**

  

**Thyago Ranzula Nemeth:** Na verdade, isso tá sendo via FT, via, que a gente não deu tempo de puxar pro uma integração mais eh confiável, né, coisa do tipo. Então, a gente tá estudando via make, via template e aí eles mandam, assinam, a gente recebe o web rooket que foi assinado,

**Aurelio Saraiva:** Ah, entendi.

**Thyago Ranzula Nemeth:** tá? Depois disso aí acabou a ordinação. Uma outra parte aqui é a parte de cleanups, que é a cobrança. A gente faz cobrança aqui também. Eh, e assim,

**Aurelio Saraiva:** A a gente a gente que manda o boleto pro cliente paga.

**Thyago Ranzula Nemeth:** ã, não é o recupera,

**Aurelio Saraiva:** Sim,

**Thyago Ranzula Nemeth:** mas quem faz é nosso.

**Aurelio Saraiva:** mas o boleto é nosso. Uhum.

**Thyago Ranzula Nemeth:** Ó,

**Aurelio Saraiva:** O recupera,

**Thyago Ranzula Nemeth:** o o que o que o que diz e não meu recupera do

**Aurelio Saraiva:** o recupera é o mesmo que a gente acreditas ou é outro? Ah, tá.

**Thyago Ranzula Nemeth:** da Isso é o pessoal que o pessoal de cola hora eu tô na

  
  

### **00:19:54**

  

**Aurelio Saraiva:** Então é o mesmo ali já.

**Thyago Ranzula Nemeth:** reunião com recupera com o pessoal de collections.

**Aurelio Saraiva:** Aham.

**Thyago Ranzula Nemeth:** Tá aí o só só para dar um overview que é o qu a única coisa lá na na segunda parte que é clean é que é o que acontece aqui. Aqui eu vou deixar só um cuidadinho aqui. Eh, existe um processo onde a gente avalia se a gente vai dar desembolso pra imobiliária, que a imobiliária recebe desembolso para pagar o inclino, né? Eh, análise de claim. Vou, eu vou chamar sim, tá? Se sim, aí sim a gente manda é recupera, vou recuperar para cobrar daqui em diante a gente só fica criando depois um pulling para consultar se a cobrança foi feita, se o acordo foi criado e o pagamento foi realizado. Yeah. Dali para frente é quem cuida é tudo, é tudo, é o recupera. E aí meio que acaba aqui, tá?

**Aurelio Saraiva:** Uhum.

**Thyago Ranzula Nemeth:** E aí acho que é isso.

  
  

### **00:21:08**

  

**Aurelio Saraiva:** C. Só só um pouquinho aí de novo.

**Thyago Ranzula Nemeth:** Escrever direito.

**Aurelio Saraiva:** Tá. A gente não desembolsa nada depois que ass contrato não,

**Thyago Ranzula Nemeth:** Hum. Não, só se for a gente,

**Aurelio Saraiva:** né?

**Thyago Ranzula Nemeth:** se a gente for acionado para é tipo assim, a imobiliária avisa, gente, ó, o inquilino do o inclino é do contato X. Eh, é, não é, é, não pagou o imóvel, ele faz é o desembolso. Aí a gente analisa, vê se o contrato tá certo, vê se, né, tem que validar se tá tudo certinho. Deu certo, a gente manda, recupera e já solicita o desembolso pro pessoal de quem não

**Aurelio Saraiva:** Ah, tá. Aí a gente paga imobiliária e aí como é que a gente cobra do cliente

**Thyago Ranzula Nemeth:** isso via o próprio

**Aurelio Saraiva:** depois?

**Thyago Ranzula Nemeth:** recupera isso.

**Aurelio Saraiva:** Aí lá vai somando esses valores adicionais, vai ser cobrado também,

**Thyago Ranzula Nemeth:** Juros, mul tudo mais.

**Aurelio Saraiva:** tá? Eh, ou seja, eh, a gente só é o intermediário aqui para de seguro, então, como se fosse um seguro aí de redes.

  
  

### **00:22:06**

  

**Thyago Ranzula Nemeth:** Tipo esse esse

**Aurelio Saraiva:** Qual que é o volume que aí hoje?

**Thyago Ranzula Nemeth:** ã de contrato ou de análises?

**Aurelio Saraiva:** Não, de contratos finalizados, né?

**Thyago Ranzula Nemeth:** Por enquanto, no último mês que a gente tava vendo, tava volta de entre 200 e 300. Cai, caiu bastante depois que deu esse ferramenta da parceria com el fiz, mas a ideia é que com a nova parceria com a lado bom e somente para 500 a 700,

**Aurelio Saraiva:** Uhum.

**Thyago Ranzula Nemeth:** tá?

**Aurelio Saraiva:** Tá.

**Thyago Ranzula Nemeth:** Você quer que eu compartilhe isso com você?

**Aurelio Saraiva:** Sim, sim, sim. Por favor.

**Thyago Ranzula Nemeth:** Vou mandar aqui o link aqui, mas eu vou logar também e deixar só comigo. Mas é isso, esse é o esse é o a visão má aí do fluxo de de rank como um todo.

**Aurelio Saraiva:** Tá? Então, na verdade, o o único contato com o cliente e basicamente é só com a assinatura do contrato e biometria.

**Thyago Ranzula Nemeth:** É basicamente

**Aurelio Saraiva:** Primeiro na etapa de jordinação, né? Depois da da etapa de cobrança é 100% com cliente, né?

  
  

### **00:23:17**

  

**Aurelio Saraiva:** Ou seja, ninguém mais tem um intermediário que com acredito com a imobiliário,

**Thyago Ranzula Nemeth:** é não,

**Aurelio Saraiva:** né?

**Thyago Ranzula Nemeth:** isso mesmo.

**Aurelio Saraiva:** Tá OK.

**Thyago Ranzula Nemeth:** Beleza.

**Aurelio Saraiva:** Não, beleza. Eu acho que isso dá um boa uma boa noção aí de que que a gente precisa fazer de de ajustes aí, né, para para suportar suportar Rentalsno nos outros componentes de plataformas.

**Thyago Ranzula Nemeth:** Sim,

**Aurelio Saraiva:** Aqui é parece que tá OK,

**Thyago Ranzula Nemeth:** sim,

**Aurelio Saraiva:** né? Asset para mim tá OK também. Eh,

**Thyago Ranzula Nemeth:** verdade.

**Aurelio Saraiva:** exceto que asset a gente não tem a matrícula, então a gente tem que ver outra chave de duplicação, né?

**Thyago Ranzula Nemeth:** Sim. Так.

**Aurelio Saraiva:** Eh, Eh, biometria é a mesma página que a gente tem hoje, né, com ATP.

**Thyago Ranzula Nemeth:** Isso é

**Aurelio Saraiva:** Documento acaba vai pela imobiliária, né, então não é um algo que passa pelo pelo componente trust, né? A gente faz análise de análise de de fraude desses documentos também.

**Thyago Ranzula Nemeth:** então hoje hoje a gente mesmo não, a gente faz essa análise via ser que louco.

  
  

### **00:24:25**

  

**Aurelio Saraiva:** Ah, tá. Não, mas mas mas é feito, né? Então, né?

**Thyago Ranzula Nemeth:** É feito.

**Aurelio Saraiva:** Ah, tá. Não, beleza. Lá também documentoscopia também é feito viacer também, só que vai automático, né? Eh,

**Thyago Ranzula Nemeth:** Isso e é tem que

**Aurelio Saraiva:** aí as políticas tem que ser movidas, né?

**Thyago Ranzula Nemeth:** ser adaptadas mesmo.

**Aurelio Saraiva:** Sim. E aí depois a parte de suportar em London a cobrança desses desses clientes aí, né?

**Thyago Ranzula Nemeth:** Collections, né?

**Aurelio Saraiva:** É, não, não via collection, né? via eh via party de service em FOPS, né? Porque collection é collection e cuida somente de cliente na

**Thyago Ranzula Nemeth:** Cobrança. Ah, tá.

**Aurelio Saraiva:** plant é que é que tá ali por causa que é tá dentro do recupere e

**Thyago Ranzula Nemeth:** Ah, entendi.

**Aurelio Saraiva:** recupera tá praticamente só para cliente na de plante, né? Eh,

**Thyago Ranzula Nemeth:** Desculpa.

**Aurelio Saraiva:** e aí é tá o puxadinho ali para para Rentals,pelo jeito, né?

**Thyago Ranzula Nemeth:** Tá, com certeza.

**Aurelio Saraiva:** Então por isso que tá em collection, né?

  
  

### **00:25:24**

  

**Aurelio Saraiva:** Teoricamente não deveria estar em Colos, né? Colleg só deveria tá ali se se o cliente atrasar o pagamento, né?

**Thyago Ranzula Nemeth:** Isso aí a parte o clean up aqui dessa parte

**Aurelio Saraiva:** Uhum. E e aí esse contrato a gente também não cede porque a gente não desembolsa, né? Não tem que fazer nada, né? É só um contrato que tá com a gente também.

**Thyago Ranzula Nemeth:** é isso.

**Aurelio Saraiva:** Tá, entendi. É, eu acho que é a parte que mais vai sofrer alterações aí é é contract pra gente suportar lá.

**Thyago Ranzula Nemeth:** É,

**Aurelio Saraiva:** Claro,

**Thyago Ranzula Nemeth:** possivelmente,

**Aurelio Saraiva:** serve service suportaria também, mas eu acho que eh como primeira etapa contract é o que mais vai pegar aí.

**Thyago Ranzula Nemeth:** tá? Eh, então eu posso assim, se eu fosse para falar, ó, Thago, você pode começar a pensar aí numa integração com AP e tal, qual seria contract ou não seria?

**Aurelio Saraiva:** É, seria contrax, né? Mas assim, eu acho que é é um pouco mais é um pouco mais alto nível de que eh assim, tem que entrar um pouco mais no detalhe, tá?

  
  

### **00:26:27**

  

**Aurelio Saraiva:** Porque assim,

**Thyago Ranzula Nemeth:** Tá,

**Aurelio Saraiva:** o idealmente a gente tem o orquestrador aqui, tá?

**Thyago Ranzula Nemeth:** tá.

**Aurelio Saraiva:** Eh, a gente teria que configurar o o fluxo no orquestrador e os componentes em si. Então não é não é fazer uma chamada de PI, eu diria que é reconstruir uma esteira do zero, tá?

**Thyago Ranzula Nemeth:** Tá bom.

**Aurelio Saraiva:** Tá? Então assim, como que seria assim, olhando para hoje, né? Eh, o que que você precisa fazer, tá? Eh, se você tiver essa oportunidade assim de construir uma esteira do zero, tá? E aí, tá? O que que a gente precisa fazer para para isso? Tá aí a gente tem o castrador, a gente tem Lication, tem as person, né? Tem que colocar todo mundo aí no na na no jogo, né? Aí depois a gente fatia, né? Mas eu acho que tem que ter essa visão primeiro, né? Porque senão a gente vai pegar assim:

**Thyago Ranzula Nemeth:** Tá.

**Aurelio Saraiva:** "Ah, não, deixa eu pegar eh aqui perd, deixa substituir aqui no fluxo atual.

  
  

### **00:27:17**

  

**Thyago Ranzula Nemeth:** É, vai,

**Aurelio Saraiva:** Aí deixa substituir no final eu eh a gente só fez um monte de remendo, né?

**Thyago Ranzula Nemeth:** entendi. E, e o que você sabe se tem alguma documentação de orientação a como a gente cria esses fluxos, esse essa essa esteira nova ou não? A gente tem que basear,

**Aurelio Saraiva:** Então ela assim, ela é mais a nível de, eu diria que é mais um pouco mais a nível de negócio que depois a gente desce para componente, tá?

**Thyago Ranzula Nemeth:** tá bom?

**Aurelio Saraiva:** Então é eh não só técnico, tá? Mas eu acho que dá oportunidade pro negócio. Cara, se tivesse que otimizar esse negócio aqui para escalar, qual que é o fluxo ideal que a gente deveria ter dentro do da esteira? Aí depois a gente vai quebrando para componente plataforma, né?

**Thyago Ranzula Nemeth:** Tá, tá. Então eu preciso eh englobar outras pessoas aqui de ventor sobre essa discussão pessoal de negócio ou ou não é só entre gente

**Aurelio Saraiva:** Uhum.

**Thyago Ranzula Nemeth:** mesmo,

**Aurelio Saraiva:** É, eu acho que o PM aí o PM ele aciona o negócio se precisar, sabe?

  
  

### **00:28:13**

  

**Thyago Ranzula Nemeth:** tá? É,

**Aurelio Saraiva:** Aí cabe ele assim,

**Thyago Ranzula Nemeth:** é hoje mesmo a gente tá

**Aurelio Saraiva:** não não trabalho muito muito muito extenso, tá? Mas eu acho que vale uma uma pequena reflexão aqui, tá?

**Thyago Ranzula Nemeth:** hum.

**Aurelio Saraiva:** Eh, e não significa que a gente vai reescrever do zero tudo, tá? Significa que a gente, beleza, qual que seria o nosso o nosso norte aqui, né? E aí a gente fatia depois a a execução, né?

**Thyago Ranzula Nemeth:** Entendi. É porque um dos pontos que a gente já comentou é, cara, hoje a gente tá atendendo, hoje a gente vai começar a atender a lado bom, que é um hub de imobiliárias,

**Aurelio Saraiva:** Угуm.

**Thyago Ranzula Nemeth:** e vai começar a atender também a Vila Rica, que é uma imobiliária direta. Então, a própria imobiliária vai consultar diretamente as nossas APIs. E a gente acabou para pensar o quê, cara? tem imobiliário que simplesmente faz um processo X em vez do Y, que é diferente do do nosso fluxo. Eh, e aí a gente pensou, cara, será que não faz de ter um fluxo eh maleável?

  
  

### **00:29:07**

  

**Thyago Ranzula Nemeth:** O que que eu quer dizer como maleável? Pô, eu sei que para eu ter um contrato até preciso fazer análise de perfil, preciso ter análise de anti fraude, eu preciso que a pessoa selecione o plano e tudo mais, certo? Por que que eu não consigo? Existe a possibilidade de eu tentar colocar o negócio, eh, deixar paraa imobiliária escolher imobiliária, um parceiro escolher como que ela quer se integrar e qual o fluxo que ela quer fazer?

**Aurelio Saraiva:** Eh, cara, eh, ela tomar essa decisão, eu acho que ela acordos no começo, dá para dá para justificar isso aí, tá? Aí a gente tem o orquestrador, o orquestrador que vai digitar o fluxo. Ah, não, agora eu faço biometria, não, agora eu faço documentopia, agora eu faço análise de fraude. Dá para controlar o fluxo.

**Thyago Ranzula Nemeth:** อ Ah,

**Aurelio Saraiva:** em si,

**Thyago Ranzula Nemeth:** legal,

**Aurelio Saraiva:** tá?

**Thyago Ranzula Nemeth:** legal. Isso é importante, tá?

**Aurelio Saraiva:** Então, eh, então assim, por exemplo, no desenho, né, que você for fazer, vale pensar no no workflow do BPM, né, BPMN ali, né, desenhar as caixinha, qual que seria o focusal ali, né?

  
  

### **00:30:14**

  

**Aurelio Saraiva:** Não precisa entrar tanto no detalhe, sabe? Chama IPA e XPTO, não precisa, né? Não, eu tenho que validar o documento, tenho que coletar o documento, coisas assim,

**Thyago Ranzula Nemeth:** Isso,

**Aurelio Saraiva:** né?

**Thyago Ranzula Nemeth:** isso. Não. Beleza. Eh, então eu vou, é porque assim, eu eu acho bem sério que a gente não vai ter tanta mudança, tá? Porque a gente já reviu recentemente o flux.

**Aurelio Saraiva:** Ага.

**Thyago Ranzula Nemeth:** Eh, o que que a gente tá, o que que a gente eh fez é melhorar talvez ali o crio, estamos melhorando também o nosso processo de de é de potencial, eh, e tudo mais. Então, eu acho que já posso começar a entender como que a gente eh implementa esse processo dentro do, entendeu? Acho que eu posso já ir atrás disso, tá?

**Aurelio Saraiva:** Não, tranquilo. Fechou. Aí eu vou te passando ali que você tem que conversar com sobre fechador ali.

**Thyago Ranzula Nemeth:** Feale obrigado. Aurelio.

**Aurelio Saraiva:** Fechou. Valeu, Tiago.

  
  

### **A transcrição foi encerrada após 00:31:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
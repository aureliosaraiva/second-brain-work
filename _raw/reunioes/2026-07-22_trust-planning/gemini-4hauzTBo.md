# **ð Observações**  

 jul. 22, 2026

## **\[Trust\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA3MjJUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1glrkEJAanVr4smIrGu4DeoHg0R4Lvt4DvJp4hauzTBo/edit?usp=drive_web&tab=t.vy8p4u5473m2) 

  
  

### **Resumo**

Reunião abordou atualizações de desenvolvimento e planejamento do evento Racatom com foco estratégico em melhorias operacionais.  
  
**Desenvolvimento e Planejamento Racatom**  
Pull requests para o projeto FL foram abertos visando acelerar o desenvolvimento. A equipe confirmou a apresentação no evento Racatom com alocação de tempo para ajustes finais.  
  
**Backoffice e Políticas Biométricas**  
Prioridades foram ajustadas para o cálculo de renda e integração de biometria e documentoscopia. O time decidiu automatizar fluxos de análise manual para casos de zona cinzenta.  
  
**Infraestrutura e Futuras Integrações**  
A equipe planeja integrar a tecnologia Único em todas as jornadas de clientes e descontinuar o Trust Apps. Uma solução de identificação de dispositivos visa mitigar vulnerabilidades em cartões.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Verificar priorização biometria: Verificar a priorização da integração de biometria com o time de risco para alinhar o cronograma de desenvolvimento dos endpoints de consulta.
  - \[O grupo\] Implementar OCR: Integrar a solução de OCR, realizar testes de persistência de dados e disponibilizar o endpoint de extração para documentos.
  - \[Guilherme Malinski\] Verificar backlog anexo: Validar com Mateus Alcou se a funcionalidade de anexo de documentos no backoffice para consultores já consta no backlog.
  - \[O grupo\] Agendar reunião biometria: Agendar uma reunião com o time de orquestração e Aurélio para definir a solução técnica da biometria via link e planejar a descontinuação do Trust Apps.
  - \[Guilherme Malinski\] Alinhar Padrões: Agendar uma reunião com as outras equipes para explicar a arquitetura e definir padrões de execução. O objetivo é alinhar a compreensão sobre o projeto e minimizar o receio de mudança.
  - \[Guilherme Malinski\] Validar Dispositivo: Validar com a diretoria a implementação da solução de dispositivo para validar a identidade do cliente em produtos de cartão. Essa iniciativa visa garantir maior segurança e facilitar etapas da esteira.
  - \[Guilherme Malinski\] Avaliar Isenção: Consultar o setor jurídico e de compliance para avaliar a viabilidade de isenção de envio de documentos de identidade. A proposta baseia-se na identificação via biometria e tem como meta aumentar a conversão de leads.

  
  

### **Detalhes**

  - **Atualizações de Desenvolvimento e PRs**: Gustavo Akira Uekita relata a abertura de dois \*Pull Requests\* para resolver um erro de status em processos de desenvolvimento e para atualizar o projeto da FL, mencionando que as atividades estão avançando rapidamente.
  - **Planejamento do Evento Racatom**: Erika Miwa Takahama e Thiago Lobo Da Silva discutem a participação no evento Racatom, confirmando que a solução atual será apresentada conforme o estado de desenvolvimento, com um período de quatro horas reservado para ajustes e finalização da proposta.
  - **Integração Social e Cultura da Equipe**: Os participantes compartilham um momento de descontração conversando sobre datas de aniversário, signos do zodíaco e preferências por desenhos animados e animes, como Cavaleiros do Zodíaco e Dragon Ball, fortalecendo a conexão interpessoal do grupo.
  - **Visão Geral das Atividades de Backoffice**: Guilherme Malinski apresenta o status das tarefas em curso, destacando que Thiago Lobo Da Silva está trabalhando na separação dos motivos de pendência de renda no backoffice, enquanto Luiz Morais está focado no cálculo de renda mínima para analistas, tendo pausado temporariamente a criação das telas "certa" para atender a essa prioridade.
  - **Priorização de Políticas de Biometria e Documentoscopia**: Guilherme Malinski informa ter solicitado ao time de risco a priorização da implementação das políticas de biometria e documentoscopia. O objetivo é disponibilizar os pontos de extremidade de consulta de resultados em motores, seguindo o padrão já utilizado para renda e residência, com previsão de que essa definição ocorra até meados da semana.
  - **Implementação de OCR**: Guilherme Malinski confirma que o time de fraude aprovou a implementação de uma solução de OCR (Reconhecimento Óptico de Caracteres). A equipe planeja integrar essa funcionalidade para extrair dados de documentos, prevendo que a tarefa terá baixa complexidade técnica.
  - **Automação de Backoffice e Fluxos de Greyzone**: Guilherme Malinski propõe a criação de fluxos de trabalho no backoffice para tratar resultados de "greyzone" em biometria e documentoscopia. A ideia é gerar automaticamente uma tarefa para que uma pessoa analista possa revisar o caso, permitindo intervenção humana quando necessário e auxiliando na investigação de falhas.
  - **Redundância da SDK de Biometria**: Guilherme Malinski discute a necessidade de adicionar a \*Software Development Kit\* (SDK) da Único em todas as jornadas, como recuperação de conta e \*top up\*. A estratégia visa garantir a continuidade dos fluxos de clientes caso o fornecedor Serasa apresente indisponibilidade.
  - **Integração de Documentos via Consultor e WhatsApp**: O grupo debate a possibilidade de permitir que consultores solicitem e coletem documentos de identidade dos clientes via WhatsApp. Luiz Morais e Guilherme Malinski avaliam se o processo deve ser manual ou automatizado via Twilio, com a possibilidade de utilizar um agente inteligente, embora o custo de implementação e a divisão de responsabilidades entre as áreas de Produto e Plataforma ainda exijam alinhamento.
  - **Descontinuação do Trust Apps e Migração de Biometria**: Luiz Morais e Guilherme Malinski abordam a necessidade de descontinuar o \*Trust Apps\* e migrar a funcionalidade de biometria via link para a nova arquitetura (CJ Widget). O grupo conclui que, apesar de o esforço técnico ser manejável, é necessário realizar uma reunião com o time de orquestração para definir os padrões arquiteturais e evitar retrabalho.
  - **Apoio ao Time de Fraude**: Gustavo Akira Uekita menciona que está auxiliando o time de fraude na coleta de exemplos para testes de \*driver\* da CAF, destacando que esse suporte é fundamental para garantir o funcionamento das políticas de documentoscopia.
  - **Implementação de Solução de Device**: Guilherme Malinski apresenta uma proposta para implementar uma solução de identificação de dispositivo (\*device fingerprinting\*) para mitigar vulnerabilidades em produtos de cartão. Essa solução permitiria validar a autenticidade do usuário de forma mais robusta, possivelmente eliminando a necessidade de nova biometria em fluxos de "retorno" ou solicitações subsequentes, como \*top up\*.
  - **Potencial Futuro de Isenção de Documentos**: Guilherme Malinski discute uma iniciativa futura de isenção de envio de documentos de identidade, baseada na validação biométrica já presente nas bases da Único e Serasa. Embora a solução prometa aumentar significativamente a conversão ao reduzir o atrito na esteira, o projeto depende de aprovações de conformidade e de instâncias superiores, sendo prevista uma análise mais detalhada apenas para o quarto trimestre.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Gxu5YjfvpvQ1yGs5-B1WDxITOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 22, 2026

## **\[Trust\] Planning - Transcrição**

### **00:00:18**

  

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Beleza. Nossa, eu abri os eu abri dois PRs hoje.

**Luiz Morais:** E aí, pessoal?

**Gustavo Akira Uekita:** Tranquilo.

**Luiz Morais:** Vocês estão me ouvindo?

**Gustavo Akira Uekita:** Agora sim.

**Luiz Morais:** Someu a tela aqui para mim.

**Gustavo Akira Uekita:** Aí hoje eu identifiquei um bug lá em Ah, certo? Nossa, que que a gente não tava, a gente tava colocando como rejeitado quando tava em progress, aí eu já resolvi isso. Já tá um PR aberto. Abriu outro PR também da da FL. E já tá indo tudo muito rápido, na verdade. esperar o pessoal chegar, né? Pessoal tá me atrasando, né?

**Thiago Lobo Da Silva:** esses dias, né?

**Gustavo Akira Uekita:** Qu é isso?

**Thiago Lobo Da Silva:** Tem feito calor esses dias, né?

**Gustavo Akira Uekita:** É verdade.

**Thiago Lobo Da Silva:** No inverno,

**Gustavo Akira Uekita:** Nossa Senhora.

**Thiago Lobo Da Silva:** coisa boa, hein? Coisa boa não tão boa, na verdade, na vida.

**Gustavo Akira Uekita:** Isso é verdade.

  
  

### **00:05:15**

  

**Gustavo Akira Uekita:** Sério? Car, essa planinha aqui é

**Erika Miwa Takahama:** Boa tarde.

**Gustavo Akira Uekita:** boa tarde, Érica.

**Thiago Lobo Da Silva:** Boa tarde,

**Erika Miwa Takahama:** Cadê o povo?

**Gustavo Akira Uekita:** O o Luiz tava aqui agora a pouco, aí ele teve que sair porque a tela ficou preta.

**Erika Miwa Takahama:** Muito bom.

**Gustavo Akira Uekita:** Aí aí daqui a pouco ele tá voltando.

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** O Henrique, uma boa pergunta.

**Erika Miwa Takahama:** Pensei que eu ia tá atrasada.

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** Yeah.

**Gustavo Akira Uekita:** Não, tá no, tá

**Erika Miwa Takahama:** Tá,

**Gustavo Akira Uekita:** tranquilo.

**Erika Miwa Takahama:** que tá rolando o refinamento, mas acho que o o Gui e o Henrique não participaria de

**Gustavo Akira Uekita:** Hum.

**Erika Miwa Takahama:** lá.

**Gustavo Akira Uekita:** Não sei. Pode ser que eles estejam presos numa reunião

**Erika Miwa Takahama:** Ah, eles têm um one a one,

**Gustavo Akira Uekita:** anterior.

**Erika Miwa Takahama:** os dois. Pode ser que seja isso.

**Gustavo Akira Uekita:** Quem nunca perdeu perdeu o horário durante um ano a um normal da

  
  

### **00:06:32**

  

**Erika Miwa Takahama:** Normal. É isso.

**Gustavo Akira Uekita:** vida.

**Erika Miwa Takahama:** Ati. Eh, amanhã é o negócio lá do Racatom, né? Você precisa de ajuda de alguma coisa antes do de amanhã?

**Thiago Lobo Da Silva:** Eh, tive tanto tempo também para fazer 100% lá, mas vou apresentar o que tem lá, que tem a proposta é essa também, né?

**Erika Miwa Takahama:** É, eu vi que eles deixaram um período de 4 horas, né?

**Thiago Lobo Da Silva:** É,

**Erika Miwa Takahama:** Aí eu não sei se para pensar junto a solução com que que vai ser

**Thiago Lobo Da Silva:** então,

**Erika Miwa Takahama:** lá.

**Thiago Lobo Da Silva:** exatamente. Tô de boa. É,

**Erika Miwa Takahama:** Beleza.

**Thiago Lobo Da Silva:** se fala melhor.

**Henrique Luiz Sousa:** E aí, pessoal?

**Thiago Lobo Da Silva:** E

**Gustavo Akira Uekita:** Tá lá

**Thiago Lobo Da Silva:** aí

**Gustavo Akira Uekita:** dentro. Ô Luiz, ele tava aqui, só que aí a tela dele ficou preta e ele daqui a pouquinho tá

**Thiago Lobo Da Silva:** eu vou sair

**Henrique Luiz Sousa:** caiu.

**Gustavo Akira Uekita:** voltando. Problemas técnicos.

  
  

### **00:07:35**

  

**Gustavo Akira Uekita:** Problemas técnicos.

**Henrique Luiz Sousa:** Faz parte.

**Guilherme Malinski:** Opa, voltei. E aí, galera, beleza?

**Henrique Luiz Sousa:** E

**Guilherme Malinski:** Como que vocês estão? Só de boa ou não?

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** aí?

**Guilherme Malinski:** Então, tá bom. esperar o Luiz voltar e nós já comece.

**Henrique Luiz Sousa:** Eu tava vendo os aniversários aqui,

**Guilherme Malinski:** Então,

**Henrique Luiz Sousa:** ô, o Thiago e eu fazemos no mesmo dia, né? O maçã e o Tem mais um outro, mais uma, mais uma outra pessoa que faz dois dias antes da gente também.

**Gustavo Akira Uekita:** Caraca,

**Guilherme Malinski:** ô louco, tudo no mesmo mês, pô.

**Henrique Luiz Sousa:** É, cadê?

**Erika Miwa Takahama:** Parabéns. Atrasado,

**Gustavo Akira Uekita:** tudo junto?

**Henrique Luiz Sousa:** Deixa eu

**Erika Miwa Takahama:** né? Eu tava de férias quando vocês fizeram o aniversário.

**Henrique Luiz Sousa:** obrigado.

**Thiago Lobo Da Silva:** Obrigada.

**Guilherme Malinski:** Eu

**Erika Miwa Takahama:** Vocês

**Henrique Luiz Sousa:** O Maçã e o Leandro Toca fazem dia 16,

**Erika Miwa Takahama:** são

  
  

### **00:08:29**

  

**Henrique Luiz Sousa:** aí a gente dia 18.

**Erika Miwa Takahama:** Vocês são de que signo? Cân. Câncer, não é câncer,

**Henrique Luiz Sousa:** É

**Erika Miwa Takahama:** ó.

**Henrique Luiz Sousa:** câncer.

**Thiago Lobo Da Silva:** Ага.

**Erika Miwa Takahama:** Acertei.

**Guilherme Malinski:** não sei qual que é o meu n em fevereiro. Qual que é o meu? Alguém sabe? Deixa eu pesquisar aqui.

**Erika Miwa Takahama:** Quando?

**Henrique Luiz Sousa:** Olha,

**Erika Miwa Takahama:** Dia fevereiro.

**Gustavo Akira Uekita:** Depende do dia de fevereiro.

**Guilherme Malinski:** Cinco.

**Erika Miwa Takahama:** Cinco. Acho que é aquários.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Qu?

**Henrique Luiz Sousa:** pessoal, tá

**Guilherme Malinski:** Ó, eu nasci no mesmo dia do Cristiano Ronaldo e do Neymar.

**Erika Miwa Takahama:** É Por quê?

**Guilherme Malinski:** Que isso,

**Gustavo Akira Uekita:** Que

**Guilherme Malinski:** hein? A diferença é que eu jogo muita bola,

**Gustavo Akira Uekita:** isso?

**Guilherme Malinski:** né? Eu jogo mais bola que os dois, né? Só não, só machuquei o joelho aqui, não deu tempo de mostrar tudo.

  
  

### **00:09:09**

  

**Henrique Luiz Sousa:** Pô,

**Guilherme Malinski:** Mas você é louco.

**Henrique Luiz Sousa:** vou marcar um jogo então um dia para para nós ver essa habilidade aí.

**Guilherme Malinski:** Eu esquentava o banco desde os dos 5 anos da de de idade. Não jogo nada. Nunca joguei bola.

**Henrique Luiz Sousa:** A sua mãe faz 4 de fevereiro, Érica. É isso que você falou.

**Erika Miwa Takahama:** É só por isso que eu sei que é Aquário.

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo Da Silva:** E você é faz

**Erika Miwa Takahama:** Eu faço 19 de janeiro,

**Henrique Luiz Sousa:** eh.

**Erika Miwa Takahama:** sou capricorniana.

**Guilherme Malinski:** Ah,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** minha irmã faz 18 de janeiro.

**Erika Miwa Takahama:** Aí, ó,

**Guilherme Malinski:** Minha irmã 18 de janeiro.

**Erika Miwa Takahama:** melhor signo.

**Henrique Luiz Sousa:** Dizem que é mão fechada,

**Guilherme Malinski:** Mas eu não entendo nada de si.

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** É, é, todo mundo fala muitas coisas ruins sobre Capricórnio.

**Guilherme Malinski:** Que que é que é mão

**Erika Miwa Takahama:** Já me acostumei, tá tudo bem,

**Guilherme Malinski:** fechada?

  
  

### **00:09:49**

  

**Henrique Luiz Sousa:** A minha a minha esposa também é Capricórnio.

**Gustavo Akira Uekita:** Ai,

**Erika Miwa Takahama:** mas tá certo.

**Gustavo Akira Uekita:** pão duro aquela.

**Erika Miwa Takahama:** Eh, muito pandu. Pensou só em dinheiro.

**Guilherme Malinski:** Ah,

**Gustavo Akira Uekita:** Aham. Mão fechada.

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** Nossa, imagina de escorpião. Então, a gente é conhecido por ser

**Guilherme Malinski:** Eh,

**Gustavo Akira Uekita:** vingativo.

**Thiago Lobo Da Silva:** Quando que é escorpião que você faz

**Erika Miwa Takahama:** nossa,

**Gustavo Akira Uekita:** Eu sou de 11 de

**Thiago Lobo Da Silva:** isso?

**Gustavo Akira Uekita:** novembro.

**Erika Miwa Takahama:** pior que eu sou eh signo eh Capricórnio, meu ascendente é escorpião. Então eu tenho os dois ruim.

**Gustavo Akira Uekita:** Eu

**Thiago Lobo Da Silva:** Nossa, eu não lembro. Um dia eu fiz isso daí, eu não lembro asente,

**Gustavo Akira Uekita:** também não lembro mais não.

**Thiago Lobo Da Silva:** fiquei curioso, fiquei curioso

**Guilherme Malinski:** Eu não sei se eu tenho muito a ver com o

**Thiago Lobo Da Silva:** agora.

  
  

### **00:10:31**

  

**Guilherme Malinski:** meu de aquário aqui não, hein? Tô dando uma lida aqui, sei lá, hein. Acho que não sou aquariana não, mano. Ó,

**Erika Miwa Takahama:** Faz mapa astral, Gui. Aí depois você descobre para ver se porque tem essas coisas.

**Guilherme Malinski:** fazer o quê?

**Erika Miwa Takahama:** Mapa astral você tem que pesquisar,

**Guilherme Malinski:** Que que é isso?

**Erika Miwa Takahama:** tipo, eh, a partir do seu dia de nascimento e hora eh todos os signos eh por planeta, né? Então, seu Sol, seu Vênus, seu, enfim, tudo assim. E aí cada um representa alguma coisa. Aí o ascendente geralmente é o que as pessoas eh acham de você, tipo, observem você. Tem tudo um negócio aí louco.

**Guilherme Malinski:** Tem nossa, eu nunca ouvi falar isso na minha vida, mano.

**Thiago Lobo Da Silva:** Так.

**Guilherme Malinski:** Você é louco. Bora aí.

**Gustavo Akira Uekita:** Bora.

**Guilherme Malinski:** E o seu, Luiz,

**Henrique Luiz Sousa:** Bora.

**Guilherme Malinski:** você faz aniversário quando?

**Luiz Morais:** novembro 28 próximo do Aquira,

  
  

### **00:11:29**

  

**Guilherme Malinski:** Novembro é o

**Luiz Morais:** mas lá no final.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** quê?

**Gustavo Akira Uekita:** caraca, 28 de novembro já é,

**Luiz Morais:** Eu tô muito ligado.

**Gustavo Akira Uekita:** Será que já é sagitariano?

**Erika Miwa Takahama:** Eu acho que é Sagitário, talvez.

**Gustavo Akira Uekita:** Já é sagitariano, eu acho.

**Luiz Morais:** Acho que deve ser,

**Gustavo Akira Uekita:** Depois do dia 20,

**Henrique Luiz Sousa:** É, eu acho que é depois de escorpião.

**Luiz Morais:** se eu não me engano,

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** É o próximo.

**Gustavo Akira Uekita:** Ah, não é sagitariano,

**Luiz Morais:** é,

**Gustavo Akira Uekita:** então.

**Guilherme Malinski:** Nossa, o o cavaleiro do zodíaco do Sagitário era da hora,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** hein, mano. Nossa senhora, ele era muito da hora, mano.

**Luiz Morais:** eu acompanhava muito cavaleiro dos rodicas. Eu acompanhava

**Guilherme Malinski:** Nossa, esse era da hora, mano. Eu gostava,

**Luiz Morais:** muito.

**Gustavo Akira Uekita:** Bom.

**Guilherme Malinski:** era mais da hora que eu gostava dos dos cavalheiro lá, mano.

  
  

### **00:11:57**

  

**Guilherme Malinski:** Nossa, ele era da hora. Yeah.

**Luiz Morais:** É.

**Henrique Luiz Sousa:** E minha mãe não deixava assistir.

**Luiz Morais:** Ah,

**Guilherme Malinski:** Não deixava,

**Luiz Morais:** tem a novela na

**Henrique Luiz Sousa:** Exatamente.

**Guilherme Malinski:** mano.

**Henrique Luiz Sousa:** Tinha sempre novela passando.

**Luiz Morais:** hora.

**Guilherme Malinski:** Nossa, mano. O meu tio tem os 12 de com armadura de ouro de antigamente que vendia. Você monta eles tudo assim bonitinho. Eles são tudo articulado,

**Luiz Morais:** Oh,

**Guilherme Malinski:** mano. Põe os dedos, mexe. É muito louco.

**Luiz Morais:** é a minha época da escola,

**Guilherme Malinski:** Hoje um desses eu tava pesquisando.

**Luiz Morais:** cara. Isso aí. Так.

**Guilherme Malinski:** É, então, e ele pagava barato assim na época. Ele falava para mim assim, mas hoje é, tipo, você pesquisa um desse, é 5.000, cara, o fechadão dele com tudo, as armaduras bonitinho. E ele tem os 12. Ele me deu de aquário, só que eu era pequeno,

**Gustavo Akira Uekita:** Угуm.

  
  

### **00:12:34**

  

**Guilherme Malinski:** eu perdi, né? Perdi todas as pecinhas, mas ele tem tinha uns 12 lá. Muito bonito

**Luiz Morais:** quisesse ser popular na escola,

**Guilherme Malinski:** eles.

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** aprendesse sobre isso, o que era que tava acontecendo, que aí não

**Guilherme Malinski:** Nossa,

**Luiz Morais:** faltava

**Guilherme Malinski:** na época, mano, ele comprava os DVD para nós assistir o anime porque não tinha como ver online,

**Henrique Luiz Sousa:** é

**Guilherme Malinski:** né? Ele ia lá na no camelô, comprava de cada episódio.

**Luiz Morais:** essa época também.

**Henrique Luiz Sousa:** hum.

**Guilherme Malinski:** Nossa, era da

**Henrique Luiz Sousa:** Na minha época passava na TV,

**Guilherme Malinski:** hora.

**Henrique Luiz Sousa:** passava na cultura, se eu não me engano, tinha tinha um canal que passava, mas conflitava o horário.

**Erika Miwa Takahama:** Acho que era Band.

**Henrique Luiz Sousa:** É, Band.

**Erika Miwa Takahama:** Eu acho que era Band.

**Henrique Luiz Sousa:** É.

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** Eh, eu eu sei que passava e conflitava com o horário de alguma novela,

**Luiz Morais:** Band kids. Era Band

**Henrique Luiz Sousa:** aí eu não podia, eu não assistia.

  
  

### **00:13:11**

  

**Luiz Morais:** Kids.

**Henrique Luiz Sousa:** Aí depois eu cresci e falei: "Ah, putz, agora não vou mais recuperar esse conteúdo, não. Deixei para lá". Aí fui assistir Dragon Ball inteiro.

**Luiz Morais:** Aí ganhava até de Power Rangers,

**Guilherme Malinski:** Dragon Ball assisti muito. Nossa,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** assisti para c\*\*\*\*\*\* também na TV.

**Henrique Luiz Sousa:** Eh

**Luiz Morais:** cara. Todo dia na hora do recreio.

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** Top. Bora então, galera. Só pra gente se organizar, então, eh, no momento aqui as que a gente tá tocando tá em amarelo aqui, tá? Eu tô só ajustando essa parte de baixo aqui,

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** que é o que eu vou tá fazendo um discovery aqui. Mas a gente tá tocando essa solução adicional de documentoscopia da certa ali com a Kira, tocando a parte do orquestrador e todo o backend da solução. Ele apresentou pra gente essa semana. O Thaago, ele tá tocando ali no backoffice a parte de renda confirmada. e a separação dos motivos de pendência dentro do select ali de renda.

  
  

### **00:14:08**

  

**Guilherme Malinski:** Então ele vai separar o que é renda fixa e o que é renda variável dos motivos todos que vão estar listados lá. E o Luiz tá tocando aqui a o cálculo que vai disponibilizar a renda mínima para aquela operação dentro do backoffice também paraa visualização dos analistas, tá? E aí o o Luiz tava tocando antes essa daqui da criação das telas certa, ele bloqueou para poder olhar para essa de renda mínima. Então eu joguei ele aqui paraa frente prevendo mais ou menos finalizar aqui no começo da essa semana ou começo da próxima semana o de renda mínima para ele poder voltar a olhar pro spike ali das telas que é o que ele já tava puxando. Beleza? Finalizando essas tarefas, galera, eu já fiz a requisição ali para separar as políticas de biometria e documentoscopia pro time de risco. Eles vão ter, eles tiveram agenda ontem, se eu não me engano, para poder fazer a priorização.

**Thiago Lobo Da Silva:** Yeah.

**Guilherme Malinski:** aqui de qual que vai ser o chamado que vai entrar primeiro, né? Se vai ser documentoscopia e biometria junto. Eu sei que o Fernando ia falar da documentoscopia vir primeiro, só que eu vou ver quando que o da biometria vai entrar, só pra gente poder se organizar em quando que a gente vai puxar do nosso lado aqui, pra gente começar a disponibilizar os end points de consulta do resultado lá em motores, que é o que a gente fez lá com renda e residência, quase a mesma tarefa.

  
  

### **00:15:25**

  

**Guilherme Malinski:** Eh, eu deixei ele aqui na quarta semana, considerando que vai tá tudo pronto, mas eu não sei se vai tá, tá? Porque até eles puxarem, separarem lá, talvez até meio da semana paraa frente ali que eles vão eh liberar aqui pra gente utilizar, tá? Finalizando aqui, a gente consegue também já puxar para implementar o OCR, tá? A gente teve OK lá do time de fraude para poder implementar e chamar a solução de OCR. Aqui eu entendo que talvez não deva ser muito complexo aqui pra gente fazer, tá? Esse daqui do OCR, mas é uma tarefa que a gente também já pode chamar e testar ali para ver como que tá salvando os dados, pra gente ver, pra gente disponibilizar esse end point para acionar aqui a extração dos dados daquele documento, tá? Uma vez que separa as políticas aqui de biometria e documentoscopia, cara, eu vou tentar arrumar aqui três paralela, ó. Vou deixar assim, ó. Uma vez que a gente consegue separar essas políticas e ter o domínio das informações aqui dentro de Trush, ô caramba. A gente pode fazer o backoffice aqui de documentoscopia e de biometria, que a gente ainda não fez, consultando resultados de greyzone e caso der um grayzone, ele gerar uma tarefa lá dentro do backoffice para analista tomar uma decisão na mesa dessas informações aqui, tá?

  
  

### **00:16:48**

  

**Guilherme Malinski:** Biometria, a gente vai tentar automatizar o máximo a partir do retorno da política, porque a gente já consegue tomar essas decisões de pedir uma nova pro cliente de acordo com alguns retornos que a gente tem em fraude. Se por algum motivo, sei lá, a gente pegou a face daquele cliente, caiu num fonte indisponível porque a Serasa caiu, a único caiu, qualquer coisa que acontecer, vai ter lá já a tarefinha pro analista poder olhar. E se ele puder e quiser tomar uma decisão, ele vai poder analisar. Isso fica até melhor pra gente poder identificar problemas caso a gente não esteja enxergando alguma coisa com biometria, tá? Se gerou uma tarefa de biometria, alguma coisa aconteceu pra gente poder investigar, tá? Então essa tarefa aqui já libera quando a gente separa as políticas ali de biometria e documentoscopia. Aí a gente tem aqui essa outra que eu tinha previsto aqui para essa mesma semana aqui, que é adicional SD cada único em todas as jornadas ali, tá? A gente tem recuperação de conta e top também. E aí essa necessidade ela veio, mas pensando em naquela, não é protesto, como que é o nome? aão judicial lá, sei lá, que a Serasa fez sobre que a único fez sobre a Serasa tá pegando informação deles.

  
  

### **00:17:58**

  

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** lá. E, enfim, se alguma coisa acontecer mais paraa frente, a gente já tá com todos os nossos fluxos onde ocorre a biometria, com o suporte ali para ter a biometria da Ô também, tá? Então, se a cerasa sair ali por algum motivo, for suspensa por algum momento, a gente consegue utilizar a Único, sem impactar o fluxo dos nossos clientes ali que estão passando na jornada. Puxando esse decada único de top, de top e recuperação de conta, a gente consegue também, aproveitando essa essa mesma tarefa, só que eu tô colocando separado aqui, que são duas coisas diferentes, atualizar a SDK unificada ali no app também que a gente já vai estar mexendo no app e a gente já aproveita esse bolo e já olha aqui para SDK unificada que tá lá pra gente fazer também. Beleza? Aí tem esse aqui que ele tá nebuloso aqui para mim ainda porque a gente não tá falando de consultor por enquanto, mas ele vai vir alguma coisa aqui pra gente, eu entendo, tá? Que é pensando no cenário aonde tem um um consultor falando com o cliente diretamente lá pelo WhatsApp e esse cliente vai precisar fazer a biometria, que daí seria via link, que daí o time de orquestração que teria que criar a integração para disponibilizar esse link no WhatsApp.

  
  

### **00:19:11**

  

**Guilherme Malinski:** Ele teria que pegar o documento de identidade do cliente, a renda, residência, ou anexá-la no backoffice pro backoffice chamar a validação desses documentos ou a gente, sei lá, disponibilizar um link lá também, como a gente fez com biometria, alguma coisa vai ter que ter para coletar esses documentos ali do cliente, tá? Fala aí, Luiz.

**Luiz Morais:** Parece que Mateus Alcou já tava com isso no radar para fazer

**Guilherme Malinski:** do backoffice de de anexo de documento pro consultor anexar um

**Luiz Morais:** isso e anexar documentos.

**Guilherme Malinski:** documento.

**Luiz Morais:** É bom ver com ele se ele já tá no backlog deles lá, porque isso aí é compartilhado,

**Guilherme Malinski:** Eu acho que eu acho que

**Luiz Morais:** seria outra coisa que pode ser compartilhado também.

**Guilherme Malinski:** esse do anexo é um outro lá que é para vai ter uma abinha de anexo lá no backoffice que o analista vai poder anexar os documentos que comprovam aquela análise lá do cliente.

**Luiz Morais:** Hum.

**Guilherme Malinski:** Eu só não sei se ele vai usar para tudo lá. Aí é um um bom ponto, Luiz, para eu ver lá com eles.

**Luiz Morais:** É, é muita coisa lá é compartilhada.

**Guilherme Malinski:** Você sabe se vai permitir

  
  

### **00:20:08**

  

**Erika Miwa Takahama:** Eu acho que é isso mesmo que você comentou, tá? Naquela aba lá que fica na decisões assistidas.

**Guilherme Malinski:** identidade.

**Erika Miwa Takahama:** Eh, essa mesma aba, ela existe na persons, lá na base de cliente, só que não tem a funcionalidade de adicionar documentos.

**Guilherme Malinski:** É qualquer coisa,

**Erika Miwa Takahama:** E aí,

**Guilherme Malinski:** né? Tipo,

**Erika Miwa Takahama:** eh,

**Guilherme Malinski:** Ah, tá, tá, tá, entendi.

**Erika Miwa Takahama:** é,

**Guilherme Malinski:** Lá em Persa não dá para anexar. Entendi.

**Erika Miwa Takahama:** não dá,

**Guilherme Malinski:** Tá.

**Erika Miwa Takahama:** vai ser só decisões estidas que que a gente vai trazer.

**Guilherme Malinski:** Você sabe se vai ser para tudo até para documento de identidade? Se eu quiser enviar

**Luiz Morais:** Sì.

**Erika Miwa Takahama:** Tecnicamente pode,

**Guilherme Malinski:** algum

**Erika Miwa Takahama:** porque não tem nenhum bloqueio de qual tipo de documento você tá subindo. Só que toda todo anexo que você sobe lá, ele vai tá atrelado à aquela tarefa.

**Guilherme Malinski:** a tarefa

**Erika Miwa Takahama:** Então,

**Luiz Morais:** a tarefa.

**Erika Miwa Takahama:** tipo,

  
  

### **00:20:49**

  

**Luiz Morais:** É

**Erika Miwa Takahama:** o grupo, o grupo,

**Luiz Morais:** isso.

**Erika Miwa Takahama:** eh, eu esqueci como que era, tava a regra, mas o grupo vai ficar meio que a qual é a tarefa. Então, acho que é o grupo, se for numa tarefa de identidade,

**Gustavo Akira Uekita:** Так.

**Erika Miwa Takahama:** por exemplo, seria documento de

**Gustavo Akira Uekita:** Ja.

**Erika Miwa Takahama:** identidade.

**Luiz Morais:** Isso.

**Guilherme Malinski:** É,

**Luiz Morais:** E normalmente a gente fazendo isso lá já aparece para outros eh para para vistoria e pros outros

**Guilherme Malinski:** entendi. Entendi.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** O que talvez teria que fazer era criar uma tarefa pro consultor coletar esse documento,

**Luiz Morais:** também.

**Guilherme Malinski:** né, na na etapa do consultor. E aí,

**Erika Miwa Takahama:** é,

**Guilherme Malinski:** isso eu já replicareia a lógica.

**Erika Miwa Takahama:** mas é que é que o consultor a gente tá começando agora, né,

**Guilherme Malinski:** Isso é isso.

**Erika Miwa Takahama:** a fazer com a a tarefa do F.

**Guilherme Malinski:** É que nem é é que nem começou.

**Luiz Morais:** É,

**Erika Miwa Takahama:** M.

**Luiz Morais:** para aparecer lá precisa criar a tarefa.

  
  

### **00:21:27**

  

**Guilherme Malinski:** É que hoje não tem, entendeu, pro consultor, é o que a Érica falou. Acho que a gente vai começar agora a fazer ainda pro consultor. Só tem a dar formalização, validar um documento que já chegou, vai ter que ter uma tarefa pro consultor coletar esse documento. E aí existem várias formas, né, isso acontecer também.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Pode pegar no WhatsApp na mão, um agente de a integrado com a tua entender o documento e mandar pra gente aqui também. Vai ter que ter alguma coisa nesse sentido aí. Mas boa, esse daí é o que tá mais sem sem eu saber o que que tem que fazer aqui por enquanto, se vai ter esforço pro nosso lado, mas eu previ ele aqui, tá?

**Luiz Morais:** A gente poderia fazer tanto o manual pro consultor interagir quanto uma tarefa automática, gerar o link, mandar via toelho e a pessoa quando mandar o documento, tentar pegar o o documento da da conversa,

**Guilherme Malinski:** Como que é? Fala de novo esse tatuilho

**Luiz Morais:** fazer automaticamente também,

**Guilherme Malinski:** aí.

**Luiz Morais:** que o o orquestrador por trás ele que gera as tesques. Aí a partir do parâmetro, algum tipo de gatilho, eh vai gerar a tarefa pro consultor.

  
  

### **00:22:28**

  

**Luiz Morais:** Eh, da mesma forma que pode gerar tarefa para o consultor, a gente pode, essa tarefa acionar o envio do link via toelho pra pessoa, a uma mensagem pedindo para ele anexar o documento e tudo. Quando ele anexar o documento, a gente pegar e automatizar isso. Seria um custo maior.

**Erika Miwa Takahama:** Mas não Pistol.

**Luiz Morais:** teria um custo maior,

**Guilherme Malinski:** Isso fora das Isso daí fora do

**Luiz Morais:** mas teria um valor maior também. Aí tem que

**Guilherme Malinski:** do da das telas.

**Luiz Morais:** medir separado,

**Guilherme Malinski:** de documentoscopia, pensando em documento de

**Luiz Morais:** separado. Eh, falando da questão de anexar esse documento aí no VCOPS,

**Guilherme Malinski:** identidade.

**Luiz Morais:** em vez do consultor interagir manualmente, a gente mandar o link com a mensagem pedindo pra pessoa anexar. Quando a pessoa anexar, faz a ingestão, faz upload, faz tudo, entendeu? Ou seja,

**Guilherme Malinski:** O link que você tá falando é da nossa experiência.

**Luiz Morais:** uma forma de automatizar. Isso. Ou seja, uma forma de automatizar isso

**Guilherme Malinski:** A gente não perde fazendo isso porque teoricamente documentos

**Luiz Morais:** daí.

  
  

### **00:23:26**

  

**Guilherme Malinski:** eh é que documentoscopia só auto que ia se beneficiar desse link por enquanto, né? E aí, tipo, se a gente cria um link para cada experiência, não vai ficar ruim pro cliente receber

**Luiz Morais:** Não, não seria um link, seria pedir,

**Guilherme Malinski:** várias?

**Luiz Morais:** mandar mensagem pro WhatsApp dele e pegar na no próprio retorno do WhatsApp, fazer integração virtuelido mesmo, entendeu?

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Esse aí é difícil, hein?

**Luiz Morais:** E aí automatizaria essa essa questão, né? tem um tem um custo maior,

**Guilherme Malinski:** Ja.

**Luiz Morais:** mas tem entrega,

**Guilherme Malinski:** que você tava falando de mandar o link.

**Luiz Morais:** entrega mais valor também,

**Guilherme Malinski:** É que você tá falando mandar o

**Luiz Morais:** não manda uma mensagem, não. Uma mensagem, por exemplo,

**Guilherme Malinski:** link.

**Luiz Morais:** envie o documento X, ele enviar, aí recebe, anexa no backoffice aí de forma automática sem de intervenção humana.

**Erika Miwa Takahama:** Será que esse caminho facilitaria pra gente ter um agente perguntando pro cliente e por mensagem para pedir documento e já enviar?

**Luiz Morais:** teria vantagens de o agente interpretar possíveis gargalos durante o pedido. A pessoa pode não mandar diretamente o o arquivo e sim responder uma mensagem ou agente interpretar a partir daí o agente eh mandar outra resposta com a instrução, né?

  
  

### **00:24:41**

  

**Luiz Morais:** a pessoa pode ter ter dúvidas antes, teria essas vantagens, porém o custo seria maior porque a gente teria talvez o o a alguma PI interna aí de para interpretar essa mensagem para poder conversar com LLM, teria um custo maior, óbvio, teria um poder maior,

**Erika Miwa Takahama:** Так.

**Luiz Morais:** né, de inclusive superar possíveis eh dificuldades, possíveis desafios que o usuário tivesse, porque o agente ele interpretar coisas não pensadas. Mas teria esse custo

**Henrique Luiz Sousa:** Eh, com relação à sua pergunta,

**Erika Miwa Takahama:** Uhum.

**Luiz Morais:** maior

**Henrique Luiz Sousa:** Érica, só para tentar dar uma complementada. Acho que uma vez que a gente tem esse recurso implementado, né, eh o a gente pode usar,

**Luiz Morais:** aí. Boa,

**Henrique Luiz Sousa:** né, ele vai poder disparar sim esse envio de link e vai poder gerenciar,

**Erika Miwa Takahama:** É,

**Luiz Morais:** boa.

**Erika Miwa Takahama:** pensei isso.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** Eh, aí só talvez a gente precise entender um pouco melhor como que nós como creditas queremos chegar, queremos avançar para isso. que na última conversa que nós tivemos com o Aurélio falando de futuro da das da futuro das aplicações e e utilizar communication também, o Aurélio sinalizou que eh o time de plataforma deve fornecer o link,

  
  

### **00:26:00**

  

**Gustavo Akira Uekita:** Ne.

**Henrique Luiz Sousa:** mas a comunicação com o cliente deve ser gerenciada pelo produto, né? Então, a gente pode ter o link de de capturar documento, mas na verdade de capturar documento, sei lá, uma documentoscopia via link ou alguma outra coisa assim, mas seria o produto quem iria cuidar ali dessa comunicação com o cliente, de pedir o documento e de fazer o upload em documents, né? Uma vez que tá com upload feito em documents,

**Guilherme Malinski:** a gente a

**Henrique Luiz Sousa:** a gente consegue analisar qualquer documento.

**Erika Miwa Takahama:** Tá.

**Henrique Luiz Sousa:** Para

**Guilherme Malinski:** gente não pode invadir muito esse espaço dele. Será? Porque esse da tuil eu conheço bem lá o fluxo por conta de seguros.

**Henrique Luiz Sousa:** aqui.

**Guilherme Malinski:** Existe um template que você dispara no WhatsApp que ele já vem no formato que espera um upload de documento. E aí,

**Luiz Morais:** É, não precisaria do do link,

**Guilherme Malinski:** esse esse é a

**Luiz Morais:** não seria uma uma ingestão via,

**Guilherme Malinski:** gente

**Luiz Morais:** pode ser via próprio WhatsApp também, dessa forma aí.

**Guilherme Malinski:** Yeah.

**Gustavo Akira Uekita:** Mas mas aí a gente saberia qual o tipo Изду. comendo que ele tá mandando, por exemplo,

  
  

### **00:27:00**

  

**Guilherme Malinski:** Não, tipo, a gente

**Luiz Morais:** Aí seria só upload, né?

**Gustavo Akira Uekita:** RG.

**Luiz Morais:** Vio absur seria upload. A partir daí teria que encaminhar para algum lugar e aí pode até entrar no fluxo,

**Guilherme Malinski:** poderia.

**Luiz Morais:** por exemplo, de documentoscopia manager. Isso aí seria só mais um canal de ingestão.

**Gustavo Akira Uekita:** Eh, é que assim, eh, pensando em documentoscopia manager, né? Quando a gente tá em documentoscopia manager, a gente já tá falando de um de um documento que já foi identificado pelo menos o que quer,

**Luiz Morais:** Não.

**Gustavo Akira Uekita:** tá? A gente não manda para documentos copia manager documentos que a gente não sabe o que é, tipo, se ele é um RG ou se ele é um CNH, se ele é um e

**Guilherme Malinski:** Não, calma aí. Aí uma dúvida.

**Gustavo Akira Uekita:** e não tô falando de

**Guilherme Malinski:** Isso você tá falando para ser asa também ou para certa

**Gustavo Akira Uekita:** Serasi, certo?

**Guilherme Malinski:** só?

**Gustavo Akira Uekita:** A gente manda para eles o se é RG, se é CNH, etc. a gente sempre manda qual é o tipo de documento.

**Guilherme Malinski:** Mas como que a gente faz isso para Serasa?

  
  

### **00:27:49**

  

**Guilherme Malinski:** Hoje a gente tem um um validador da própria

**Gustavo Akira Uekita:** Eh, sim, porque é o SDK,

**Guilherme Malinski:** Serasa.

**Gustavo Akira Uekita:** o SDK da própria Será e a SDK da certa também vai fazer essa parte que é a parte de

**Luiz Morais:** Так.

**Guilherme Malinski:** Ah, tá bom. Então, a gente não vai precisar falar,

**Gustavo Akira Uekita:** identificação.

**Guilherme Malinski:** fazer aquilo lá que a gente tinha conversado de pedir pro cliente falar qual que é o documento que ele vai

**Gustavo Akira Uekita:** Não,

**Guilherme Malinski:** enviar,

**Gustavo Akira Uekita:** eu vi lá que a gente pode colocar o N e ele identifica a partir disso.

**Guilherme Malinski:** tá bom? Beleza. Tá.

**Gustavo Akira Uekita:** Mas pensando em fluxo, tipo, WhatsApp, fica meio fica diferente, né?

**Guilherme Malinski:** É, vai ficar

**Gustavo Akira Uekita:** A gente teria que porque a gente não teria identificação nesse nessa parte, a gente teria que fazer identificação à

**Guilherme Malinski:** diferente.

**Gustavo Akira Uekita:** parte.

**Erika Miwa Takahama:** Mas não teria como na própria conversa, por exemplo, ter um agente ali que vai por parte, né, vai pedir, ah, beleza, agora a gente precisa do seu documento de identidade. Aí teria essa identificação e aí ele manda o documento e aí vai.

  
  

### **00:28:41**

  

**Erika Miwa Takahama:** Não, não

**Guilherme Malinski:** É, o problema é quando pega o documento.

**Henrique Luiz Sousa:** Mas eh é que a gente não eh a gente não consegue saber se o documento é o mesmo que ele mandou,

**Erika Miwa Takahama:** funciona.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Isso é isso

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** aí.

**Henrique Luiz Sousa:** Aí teria que pagar uma documentoscopia para validar se se

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Dá para ver isso.

**Henrique Luiz Sousa:** é mas vai ser um caminho.

**Guilherme Malinski:** Porque,

**Erika Miwa Takahama:** Entendi.

**Guilherme Malinski:** tipo assim,

**Henrique Luiz Sousa:** Pode ser um caminho, né?

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** e aí uma dúvida a aí, Henrique, a gente pode entrar nesse escopo de tu com WhatsApp aí?

**Henrique Luiz Sousa:** Então,

**Guilherme Malinski:** Não,

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** aí eu aí é o que a gente precisa puxar conversas. Acho que é um recurso bem interessante, mas tem que entender se se faz sentido, porque quando você tá no fluxo de um produto, esse produto já tem uma um número de WhatsApp lá, um canal determinado que ele tá conversando com o cliente. Para que a gente consiga conversar nesse mesmo número, precisa ter um tem algum identificador, alguma coisa que o produto tem que passar para nós para conseguir seguir com isso, né?

  
  

### **00:29:36**

  

**Henrique Luiz Sousa:** E aí cai naquele cenário que o Aurélio falou que a que a comunicação deveria ser gerenciada pelo produto e não pela plataforma,

**Guilherme Malinski:** Entendi. Aqui a gente deveria fornecer só os recursos para que o produto fizesse ou a comunicação ou o

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** agente para coletar lá o documento.

**Henrique Luiz Sousa:** Isto é.

**Guilherme Malinski:** Entendi. Tá bom.

**Henrique Luiz Sousa:** E aí, talvez eé ou algum algum outro time vai entrar nessa automatização, mas ele vai tá trabalhando trabalhando no nesse fluxo junto com o produto ali, com com a BU, né, para para automatizar, para trazer um agente na jogada.

**Guilherme Malinski:** Boa. Beleza. Tá bom. Boa. Aí, só para seguir aqui, acho que a gente já até passou do Não, não passou não. Aqui a gente tem uma tarefa que é essa biometria via, um fluxo. Esse aqui eu não lembro direito. Eu lembro que o que o Luiz que apresentou, mas eu não lembro muito bem o que que ia ter que fazer aqui. Você lembra, Luiz?

**Luiz Morais:** Eh,

**Guilherme Malinski:** Valeu,

  
  

### **00:30:50**

  

**Luiz Morais:** a gente precisa definir a solução paraa biometria via quando

**Guilherme Malinski:** Да.

**Luiz Morais:** for desusado a atual. A atual ela usa o pó de antigo e a nova eh a gente até até fez uma proposta lá para orquestração, o pessoal pediu um tempo porque disse que a área podia mudar. É, mas isso é uma decisão eh que vai ser uma dependência de sorrir. Mas a demanda em si seria eu encararia como desusar o é desusar mesmo o trust apps antigo que a gente já faz tudo de uma vez só.

**Henrique Luiz Sousa:** Cara,

**Guilherme Malinski:** E aí é olhar pro mono widgets lá.

**Henrique Luiz Sousa:** gente,

**Guilherme Malinski:** Isso, né?

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** eh,

**Luiz Morais:** Ao desusar você já faz tudo isso aí.

**Henrique Luiz Sousa:** a gente só vai conseguir, eh,

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** descontinuar ele se,

**Luiz Morais:** continuar.

**Henrique Luiz Sousa:** se a gente fizer a migração do do envio via link paraa estrutura nova.

**Luiz Morais:** Isso, isso.

**Henrique Luiz Sousa:** Então tem que ter um, porque hoje formalização usa, por mais que ah o envio de biometria via

**Luiz Morais:** Ja.

**Henrique Luiz Sousa:** link, a biometria via link em si seja pouco usada, né, ainda tem quem usa até através do backoffice.

  
  

### **00:32:05**

  

**Henrique Luiz Sousa:** Então, o que a gente consegue fazer mais rápido é apontar ah o Trust Apps pro CJ Widget, né, pra gente usar o componente lá e a gente elimina a manutenção de componentes nos dois lugares.

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** Agora para mudar, para migrar o link, aí depende de outras conversas que eu eu vejo que não tá no momento do pessoal lá para pensar nisso.

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** О.

**Luiz Morais:** A gente até já mapeou um pouco o esforço, então é é bastante esforço. Tem algumas opções de caminhos, mas todas exige eh alterações, alguns inversores. Agora, isso daí faz parte de descontinuar o Trust Apps. Eh, por exemplo, não tem como descontinuar o Trust Apps sem resolver essa biometria via Linux, entendeu?

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Aí, pode encarar como simplesmente resolver a biometria vl, mas ao resolver automaticamente você não tem mais motivo para manter o trust apps, né? uma forma seria eh encarar como descontinuação e a biometria via Link ser uma das coisas que tá dentro do guarda-chuva entre o a mudança de contrato do da das Bus, a forma que elas importam nossos MFS,

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** tudo tá linkado.

**Henrique Luiz Sousa:** Isso aí tá mais para agosto.

  
  

### **00:33:27**

  

**Henrique Luiz Sousa:** O que a gente pode fazer, eh, quando ela tiver mais perto de ser desenvolvida, puxar uma nova agenda com o pessoal lá de de orquestração. Deixa trazer o Aurélio também para entender a visão que ele tem disso. E a gente determina fechar uma solução. Ah, não tem problema a gente desenvolver essa solução, fazer iners lá, né? O que a gente precisa,

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** na verdade, é determinar como que vai

**Luiz Morais:** eu acho que o pessoal tá com receio assim meio desnecessário,

**Henrique Luiz Sousa:** ser.

**Luiz Morais:** entrando numa reunião, Aurélio falando tem que ou alguém falando tem que fazer, o pessoal provavelmente vai achar um caminho mais simples. Há um caminho simples que é simplesmente colocar um shell lá no custom web, o caminho simples. Eles estão com receio de isso mudar, mas eu acho que a gente se mudasse depois o não seria um retrabalho grande,

**Henrique Luiz Sousa:** É,

**Luiz Morais:** coisa pequena.

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** e nós poderíamos fazer esse shell e se for mudar a gente muda também, né?

**Luiz Morais:** a gente mesmo muda.

**Henrique Luiz Sousa:** Não tem problema, né?

**Luiz Morais:** O esforço é pequeno.

**Henrique Luiz Sousa:** A gente atualiza.

  
  

### **00:34:32**

  

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** É mais porque eles não estão com tempo de pensar e aí eles estão simplesmente querendo adiar porque eles nem

**Henrique Luiz Sousa:** Exatamente. É.

**Luiz Morais:** entenderam direito o que é isso. Um cal a gente sentando, explicando direito.

**Guilherme Malinski:** Entendi não,

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** hein?

**Luiz Morais:** É por isso a gente explicando direito, eu acho que eles fazem não. Então tudo bem, vocês assumem aí o esforço que é tudo OK.

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** O que que teria dispor do lado deles aqui

**Gustavo Akira Uekita:** mas definir padrão, né?

**Guilherme Malinski:** paraometria?

**Luiz Morais:** É padrão,

**Gustavo Akira Uekita:** às vezes tem que definir o padrão de execução de como a gente vai

**Luiz Morais:** padrão arquitetural. O problema mais ele isso.

**Gustavo Akira Uekita:** fazer.

**Luiz Morais:** Padrão

**Gustavo Akira Uekita:** Eh, porque o repositório e os padrões são deles,

**Luiz Morais:** arquitetural.

**Gustavo Akira Uekita:** né? Quem é mais dono da repositória é eles. A gente a gente faz parte sim do repositório, né? A gente faz os widgets, mas na parte de web é mais eles em si definir padrões.

  
  

### **00:35:17**

  

**Gustavo Akira Uekita:** Tanto que eles definiram padrões de wid também.

**Luiz Morais:** Como não está definido, isso pode acabar se tornando um work round e depois tenha que ajustar para alinhar o padrão arquitetural.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** É só esse o receio deles. O custo não é nada grande.

**Guilherme Malinski:** O maior desenvolvimento é do nosso lado, que é para A,

**Luiz Morais:** A gente pode assumir, a gente poderia assumir isso aí,

**Guilherme Malinski:** eh,

**Luiz Morais:** o custo alguns PRs 1 do TR.

**Guilherme Malinski:** tá, tá, beleza. Eu vou puxar essas conversas aqui também, só para ver lá o momento que eles estão também lá para depois, né, mais paraa frente, mas só para mim até começar a entender mais esse fluxo aqui, tá? E nesse do link aqui tem aá que a gente precisa avisar também para Autofim home para em algum momento eles busc buscarem esse link aqui dentro e eles ficarem responsável pela comunicação com o cliente, que é o que o Henrique falou, né,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** que hoje a gente disponibiliza o link e também comunica lá com o cliente, né, mas em algum momento essa responsabilidade vai ser do produto, então não

**Luiz Morais:** Isso.

**Guilherme Malinski:** nossa.

  
  

### **00:36:14**

  

**Luiz Morais:** Como nós já temos experiência no novo monorr, nós também poderíamos fazer o que e eles acompanharem,

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** entendeu?

**Gustavo Akira Uekita:** É que nesse caso eles eles realmente precisariam fazer mudança do lado deles, né? por causa que eles que teriam que enviar o link que a gente tá evoluando

**Guilherme Malinski:** E eles que vão ter que usar ilhas

**Luiz Morais:** Ah, na questão do link, sim.

**Gustavo Akira Uekita:** agora.

**Guilherme Malinski:** lá.

**Luiz Morais:** na questão de importar o MFE novo, eh, a gente poderia, a questão do link, sim, porque

**Gustavo Akira Uekita:** Isso já é questão mais deles, né? Eles teriam que fazer o tenant ID deles. E não sei se eles já estão na Iris ou não,

**Luiz Morais:** eh

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** Mas a gente pode manter como tá,

**Gustavo Akira Uekita:** Então é sim,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** por enquanto sim,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** que eh eu não vejo problemas e a

**Luiz Morais:** é, são coisas separadas, são coisas diferentes,

**Gustavo Akira Uekita:** gente

**Henrique Luiz Sousa:** Mum.

**Luiz Morais:** porque o link é uma coisa,

**Henrique Luiz Sousa:** É,

  
  

### **00:36:56**

  

**Luiz Morais:** o o serviço que recebe o link é outra.

**Henrique Luiz Sousa:** é.

**Gustavo Akira Uekita:** exato. Tanto que na verdade se a gente for mudar, né, tipo assim,

**Henrique Luiz Sousa:** Оба.

**Gustavo Akira Uekita:** se a gente mudar antes deles fazerem essa mudança, a gente vai ter que mudar o link. Na verdade, a gente vai ser obrigado a mudar o link que a gente disponibiliza lá em Trust

**Luiz Morais:** É, é, é. A menos que a gente use o mesmo domínio,

**Gustavo Akira Uekita:** por eh aí a conversa fica bem mais

**Luiz Morais:** só que aí a a o a virada de chave não seria é seria mais

**Gustavo Akira Uekita:** difícil.

**Luiz Morais:** chato, mais trabalhou,

**Gustavo Akira Uekita:** É, seria mais

**Luiz Morais:** seria melhor um domínio novo mesmo,

**Gustavo Akira Uekita:** trabalhoso.

**Luiz Morais:** depois eles mudam. Agora acho que mudar o domínio, não sei se seria algo tão gostoso,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ah, não, não é custoso.

**Luiz Morais:** que conversar com

**Gustavo Akira Uekita:** É só uma questão de eh para pra gente, tipo assim, pra gente disponibilizar o link em biometria e documentoscopia,

**Luiz Morais:** ele.

  
  

### **00:37:37**

  

**Gustavo Akira Uekita:** se precisar no futuro, a gente meio que já devolve isso no post que eles fazem para criar biometria. Então a gente só teria que mudar essa URL do post e falar para eles pegarem URL diretamente do post. Já era.

**Luiz Morais:** Pega dinamicamente.

**Gustavo Akira Uekita:** Exato. Aí eles não teriam que na verdade é igual

**Luiz Morais:** Não é nada muito custoso, cara.

**Gustavo Akira Uekita:** alto.

**Luiz Morais:** É mais assim o medo da mudança mesmo, né?

**Gustavo Akira Uekita:** Ah sim.

**Luiz Morais:** Todo mundo sentando,

**Gustavo Akira Uekita:** Também envolve outros times.

**Luiz Morais:** entendendo, mais rápido.

**Gustavo Akira Uekita:** Também envolve outros times. Tem muitas conversas. Então é bem mais,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** é mais custoso conversar com os outros times, definir um padrão do que exato.

**Luiz Morais:** entender é mais custoso do que fazer isso daí também.

**Gustavo Akira Uekita:** Do que realmente fazer fazer é bem bem rápido.

**Luiz Morais:** Convencer todo mundo mais fácil.

**Gustavo Akira Uekita:** Ah, pessoal, eu eu tô ajudando o time de fraude também em relação a algumas coisas em tipo pegar os exemplos da CAF para ele, se fazer a questão de pegar exemplos para eles testarem driver também, mas isso tá dentro das atividades, tá?

  
  

### **00:38:39**

  

**Gustavo Akira Uekita:** Mas é só para falar que eu tô fazendo que é importante que isso tá relacionado diretamente à política, né? E também não tem como entregar sem ter a política pronta, né? a gente pode entregar, mas isso não vai entrar em uso, né? Por exemplo, segundo fornecedor de documentoscopia, a gente não vai deixar no ar até a política estar pronta.

**Henrique Luiz Sousa:** Okay.

**Guilherme Malinski:** Boa. Eh, beleza. Aí aqui mais pro fim é o que eu comentei, tem essas essas indefinições que vão a gente vai ver o que que vai fazer ainda. Só que tem uma aqui que pelo que eu falei com o Vitinho, parece que vai vir, que é a solução de device, tá? Principalmente para cartão, tá? O quando veio, acho que é alguma consultoria eh veio fazer uma análise aqui, né, do nosso produto de cartão e para identificar vulnerabilidade, essas coisas ali, e eles apontaram a solução do device, que hoje ela não existe ali, principalmente pro produto do cartão, né, para validar se é aquele cliente mesmo que tá solicitando abrir um cartão, se ele quer pedir aquele cartão, se é ele que tá fazendo a gestão. E isso a gente não tem hoje, né, para validar essas informações ali.

  
  

### **00:39:49**

  

**Guilherme Malinski:** E foi um apontamento forte ali que daí o Vitin vai validar lá ainda com o diretor dele se a gente deve implementar essa solução dentro de casa e que outros outros concorrentes já t, né, essa solução de device lá para para validar se é o cliente mesmo. Isso aqui ajuda em vários processos da esteira, né? Não somente ali para poder garantir que o cliente é ele mesmo eh participando daquela operação, mas até para facilitar alguns produtos, né? Então, lá em Top, por exemplo, se a gente tem a solução de device, eu não precisaria nem pedir uma nova biometria pro cliente. Se eu sei que a o device que ele entrou para fazer o firstil é o mesmo que ele tá pedindo um topup e a gente pode se abster de ter aquela biometria sendo realizada novamente lá em Top quando ele quer pedir um um pouquinho mais de dinheiro. Antecipação salarial é outro produto que isso pode acontecer, que também tem a biometria pedindo novamente, entre outros cenários da nossa esteira, né? Então já traz mais até facilidade ali na esteira do cliente quando a gente vê que é ele mesmo. Tem as jornadas lá que são importantes também que são as jornadas de é returning que eles chamam, né? O cliente entrou, não terminou e ele volta aqui na nossa esteira, ele vai continuar de onde ele parou.

  
  

### **00:41:00**

  

**Guilherme Malinski:** Com isso, se a gente sabe que é ele mesmo que tá voltando, se a gente já tem uma biometria, uma documentoscopia, não preciso pedir de novo lá pro cliente fazer após um período, né? Então, enfim, acho que todo mundo já sabe do grande benefício, mas eu tô vendo aqui só o o quão prioritário esse tema vai vir aqui pra gente. Por isso que ele tá em amarelinho aqui como goen, porque ele quase tá, né? Eu tô só fazendo as definições lá com o time de risco para ver quando que entra. Belê, acho que é só tudo isso,

**Luiz Morais:** Beleza.

**Guilherme Malinski:** galera, aqui que tá planejada. Vocês estão confortáveis aí com os temas aqui? Vocês têm alguma sugestão, alguma coisa, ponto de preocupação aí? Mas acho que na minha visão tá tudo muito legal aqui. Tá

**Luiz Morais:** Essa essa do device é para saber se o aparelho dele, né?

**Guilherme Malinski:** isso,

**Luiz Morais:** Vamos para saber se é ele.

**Guilherme Malinski:** isso, isso.

**Luiz Morais:** Para saber se é ele e a biometria,

**Guilherme Malinski:** Esse é o aparelho dele.

**Luiz Morais:** mas alguém pode pegar o aparelho dele.

**Henrique Luiz Sousa:** Так.

  
  

### **00:41:50**

  

**Guilherme Malinski:** É, só que daí é um é um outro ris.

**Luiz Morais:** Existe formas.

**Guilherme Malinski:** Exatamente. É, você tem um ponto,

**Luiz Morais:** Isso.

**Guilherme Malinski:** é que se o device é dele,

**Luiz Morais:** Existe algumas formas.

**Guilherme Malinski:** é que, por exemplo, assim,

**Luiz Morais:** Uhum.

**Guilherme Malinski:** né? Vamos lá. Ele fez uma biometria no FLAN com aquele device,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** tá? Ele passou na biometria e na documentoscopia. No top, se ele vai pedir um top daquele mesmo dispositivo, a gente tem quase o aí o Vitinho que levantou o número, acho que é 98% de de chance de ter o cara mesmo pedindo, né? e não outra pessoa.

**Luiz Morais:** tá naquele dispositivo, né?

**Guilherme Malinski:** Isso,

**Luiz Morais:** É, tem várias formas. A mais simples é salvar uma chave na na Kistóri,

**Guilherme Malinski:** exatamente.

**Luiz Morais:** que é onde fica as senhas do cara. E aí através dessa chave a gente sempre vai comparando se foi a mesma que ele fez a biometria, se, né? Deixa eu pegar as

**Gustavo Akira Uekita:** Sì.

  
  

### **00:42:27**

  

**Guilherme Malinski:** Essa solução achei muito legal, cara.

**Henrique Luiz Sousa:** Tem e tem detalhes,

**Guilherme Malinski:** Achei ela muito da

**Luiz Morais:** coisas

**Henrique Luiz Sousa:** né,

**Guilherme Malinski:** hora.

**Henrique Luiz Sousa:** que não é só o device, ele olha a localização também. Então,

**Luiz Morais:** localização.

**Henrique Luiz Sousa:** é o o mesmo device na mesma localização ou tá na casa do vizinho.

**Luiz Morais:** A isso,

**Henrique Luiz Sousa:** Então, eh e aí eh o device é só uma parte da solução do de do score

**Luiz Morais:** perfeito.

**Henrique Luiz Sousa:** de usuário, que é algo que o Aurélio trouxe no passado.

**Luiz Morais:** Ordas no

**Henrique Luiz Sousa:** Eh, e esse score de usuário vai levar em consideração vários comportamentos,

**Luiz Morais:** árvor.

**Henrique Luiz Sousa:** né? além do dispositivo, localização, eh, horário, entre outras coisas ali que o usuário tá tá acessando para garantir que não tenha fraude, né, para tentar mitigar o máximo. E aí é o family fraude que eles falam, né, que é o acho que vai que é o o mais comum ali, mas que ainda tem solução para você conseguir identificar.

**Guilherme Malinski:** Boa. E aí tem um outro aqui, mas esse aqui pelo que eu vi com Vitinho vai ficar mais para frente que é a partir da base que a Será e a Único tem e de uma biometria que a gente conseguiu identificar que eles têm lá,

  
  

### **00:43:38**

  

**Luiz Morais:** Tudo daí é

**Guilherme Malinski:** a gente pode reaproveitar a documentoscopia que já tá vinculado aquele cliente.

**Luiz Morais:** fácil.

**Guilherme Malinski:** Então, quando ele faz a biometria, a gente já consegue identificar se ele tem um documento de identidade válido lá na base a partir da biometria. Isso daqui a gente pensa em isenção de documentos de identidade que nunca foi falado em autoequity, autofim, nenhuma tristeira. Isso daqui é muito chamativo. Isso aqui é muito legal. Só que esse daqui pode falar,

**Luiz Morais:** Isso daí pode melhorar a conversão bastante,

**Guilherme Malinski:** Luiz. Exato. Isso.

**Luiz Morais:** né?

**Guilherme Malinski:** Porque hoje até tem um número muito legal que eu olhava lá paraa alta, eu consigo trazer ele aqui. Na esteira de autoequity, quanto menor, ou seja, quanto, calma aí, ia falar menor e maior, mas quanto maior o número de isenção de documentos que a gente tem, ou seja, renda, residência, eh, vistoria, que é um documento lá em Autorquet,

**Luiz Morais:** Maior aprovação.

**Guilherme Malinski:** maior é a conversão daquele lead,

**Luiz Morais:** Ja.

**Guilherme Malinski:** porque tá mais rápido. A compra por impulso grita muito alto lá em crédito, né?

  
  

### **00:44:32**

  

**Guilherme Malinski:** cliente tá indo na esteira, a esteira tá muito rápida, não travou nada, naquele momento ele tá querendo solicitar, assinou o contrato, ele vai ter o crédito dele lá e ele vai pagando aos poucos, sabe? Então isso daí é uma forma da gente facilitar a compra pro cliente daquele crédito ali, né, da do da compra por impulso ali, que é o que acontece muito ali no no nas esteiras de crédito, né? Mas é essa daqui é muito legal. E de documentoscopia, cara, documento documento de identidade, ele é meio chatinho de enviar quando você vai tirar a foto na hora. Yeah. demora um pouquinho mais de tempo. Só de fazer a biometria e a esteira ficar mais rápida, cara, é uma uma coisa muito boa assim no geral, né? Então, e o produto seria total domínio nosso, né? Não é igual renda e residência lá que a gente tem que passar por outra política que já não é domínio nosso. Esse daqui seria totalmente nosso aqui o desenvolvimento. Então, esse daqui é bem legal. Só que eu validei lá, né, antes de começar a falar sobre como eu tenho que ver com legal compliance, com um monte de diretor aí da empresa para ver se eles aprovam essa solução, se ela pode trazer algum risco ou não. Então esse daqui vai demorar um pouquinho mais, talvez em Q4 ali ele entre, tá? Mas eu já comecei a falar lá com o Vitin para ele me ajudar nesses essa galera aqui pode apoiar aqui para ver se pode entrar esse tema ou não. Mas esse produto existe na Será a gente já validou também, galera. Acho que é só tudo isso. Beleza? Qualquer dúvida vocês me chamam aí então que a gente vai trocando ideia e é isso. Belê?

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Fechou.

**Luiz Morais:** Beleza,

**Guilherme Malinski:** Então galera, valeu aí.

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Bom trampo para vocês.

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** Estamos junto.

**Gustavo Akira Uekita:** Agora, pessoal,

**Luiz Morais:** valeu pessoal.

**Gustavo Akira Uekita:** para trabalho.

**Luiz Morais:** Yeah.

  
  

### **A transcrição foi encerrada após 00:46:08**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr